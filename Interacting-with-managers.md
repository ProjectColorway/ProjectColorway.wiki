Interacting with manager apps, such as Colorish, involves the use of a WebSocket connection, and additionally the creation of a bound key.

# WebSocket
To establish a connection with a manager, create a WebSocket instance that connects to `ws://localhost:6124/`. It is recommended to write a function that tries to autoconnect to a manager on a set interval if not already connected. After that, it's as easy as parsing the messages sent from the manager as JSON and taking action accordingly.

## Event handler
Before we begin, you should start writing your event handler. The recommended way is by using `switch(data.type)` to parse the events:

```tsx
ws.onmessage = ({ data: d }) => {
        const data: {
            type: "change-colorway" | "remove-colorway" | "manager-connection-established" | "complication:remote-sources:received" | "complication:remote-sources:update-request" | "complication:manager-role:granted" | "complication:manager-role:revoked",
            [key: string]: any;
        } = JSON.parse(datta);

        switch(data.type) {
                // add your handlers here
        }
}
```

## Basic Events
Managers have a set amount of messages that they can send to clients. These messages can be identified by the `type` value of the message object. Some of these message types are:

### `change-colorway`
The `change-colorway` event is the most basic of the events. Expect the object to have an `active` value of [ColorwayObject](https://github.com/ProjectColorway/ProjectColorway/wiki/Object-Structures#the-active-colorway-object) type, with a `color` value always present.
You should now use the colors available in the `active.colors` object to generate your stylesheet and set it on your app:

```tsx
Colorways.set({ ...data.active, css: genCSS(data.active.colors) })
```

It should be noted that if a colorway with the same ID and source is sent, it should still be applied nonetheless to avoid inconsistencies with the rest of the clients. Only remove the colorway if the colorway object sent has a null ID.

### `remove-colorway`
This is another basic event that, as the name implies, requests of the client to remove its active colorway. This event will have no additional data attached to it. Using PCAPI, you can use the colorways API as follows:

```tsx
Colorways.remove()
```

### `manager-connection-established`
The `manager-connection-established` event is an optional event and it doesn't need to be handled if the only thing concerning you is the color changing aspect. This event is where the client-manager bond is established, for things like app-specific events and complications. This event will be accompanied by an `MID` value, which is the manager ID. You now need to set up and check your store for bound keys. Bound keys are a combination of the Manager ID and a unique-to-each-manager ID in the form of stringified JSON (`{ "MIDt2et7e": "myapp.h3r78y387.456" }`). This key allows the manager to specifically communicate to your manager and needs to be provided on response messages as a `boundKey` value for all events regarding complications and app-specific events that may be supported by the manager in use. A sub-API for PCAPI will soon be available to handle bound key generation and storage, but for now, this is an example handler using the `DataStore` API:

```tsx
DataStore.get("colorwaysBoundManagers").then((boundManagers: { [managerKey: string]: string; }[]) => {
    if (data.MID) {
        const boundSearch = boundManagers.filter(boundManager => {
            if (Object.keys(boundManager)[0] == data.MID) return boundManager;
        });
        if (boundSearch.length) {
            boundKey = boundSearch[0];
        } else {
            const id = { [data.MID]: `myApp.${Math.random().toString(16).slice(2)}.${new Date().getUTCMilliseconds()}` };
            DataStore.set("colorwaysBoundManagers", [...boundManagers, id]);
            boundKey = id;
        }
        ws?.send(JSON.stringify({
            type: "client-sync-established",
            boundKey,
            complications: []
        }));
    }
});
```

You have now established a bound connection with the manager. This is a good point to initialize some functions to handle things such as complications:
```tsx
// outside your connect() function
export let sendColorway: (obj: ColorwayObject) => void = () => { };
export let requestManagerRole: () => void = () => { };
export let updateRemoteSources: () => void = () => { };
// remember to set these functions back to their initial states when the connection is closed

// inside your switch handler
DataStore.get("colorwaysBoundManagers").then((boundManagers: { [managerKey: string]: string; }[]) => {
    if (data.MID) {
        const boundSearch = boundManagers.filter(boundManager => {
            if (Object.keys(boundManager)[0] == data.MID) return boundManager;
        });
        if (boundSearch.length) {
            boundKey = boundSearch[0];
        } else {
            const id = { [data.MID]: `myApp.${Math.random().toString(16).slice(2)}.${new Date().getUTCMilliseconds()}` };
            DataStore.set("colorwaysBoundManagers", [...boundManagers, id]);
            boundKey = id;
        }
        updateBoundKey(typeof boundKey == "string" ? JSON.parse(boundKey) : boundKey);
        ws?.send(JSON.stringify({
            type: "client-sync-established",
            boundKey,
            complications: [
                "remote-sources",
                "manager-role",
                "ui-summon"
            ]
        }));
        DataStore.getMany([
            "colorwaySourceFiles",
            "customColorways"
        ]).then(([
            colorwaySourceFiles,
            customColorways
        ]) => {
            ws?.send(JSON.stringify({
                type: "complication:remote-sources:init",
                boundKey,
                online: colorwaySourceFiles,
                offline: customColorways
            }));
        });
        sendColorway = (obj) => ws?.send(JSON.stringify({
            type: "complication:manager-role:send-colorway",
            active: obj,
            boundKey
        }));
        requestManagerRole = () => ws?.send(JSON.stringify({
            type: "complication:manager-role:request",
            boundKey
        }));
        updateRemoteSources = () => DataStore.getMany([
            "colorwaySourceFiles",
            "customColorways"
        ]).then(([
            colorwaySourceFiles,
            customColorways
        ]) => {
            ws?.send(JSON.stringify({
                type: "complication:remote-sources:init",
                boundKey,
                online: colorwaySourceFiles,
                offline: customColorways
            }));
        });
    }
});
```

Speaking of:

## Complications
Complications are optional events that the client can handle to enhance the things shared between the client and the manager. As of writing this, there are 3 available complications:
* `remote-sources`
* `manager-role`
* `ui-summon`

Complications events always have the form of `complication:some-feature:some-action`

Each supported complication must be listed on the `complications` value when sending a `client-sync-established` response, as shown above. Let's go over how to handle them:

### Remote Sources
The remote sources complication allows your client to send any kind of online or offline resources to the manager. The 3 instances that your client needs to send over its sources are:
* When the connection has been established, after the `client-sync-established` event
* On `complication:remote-sources:update-request`
* When a new colorway is colorway source is created

The event used when sending sources is ALWAYS the `complication:remote-sources:init` event, followed by the `boundKey` value, an `online` value with a `{ name: string, url: string }[]` type and an `offline` value with a type of `{ name: string, colorways: Colorway[] }[]`

An example of sending sources over to the manager, using the `DataStore` API looks something like this:
```tsx
DataStore.getMany([
    "colorwaySourceFiles",
    "customColorways"
]).then(([
    colorwaySourceFiles,
    customColorways
]) => {
    ws?.send(JSON.stringify({
        type: "complication:remote-sources:init",
        boundKey: yourBoundKey,
        online: colorwaySourceFiles,
        offline: customColorways
    }));
});
```

### Manager Role
This complication allows for a client to be treated as a pseudo-manager by the manager, allowing it to change colorways to all connected apps.
There are 2 events that the manager can send to the client to control the manager role:
* `complication:manager-role:granted`
* `complication:manager-role:revoked`
These are mainly to lock/unlock the client UI, as the actual check for the manager role happens on the manager. There is also the `complication:manager-role:request` event that the client can send to the manager to request the manager role, as well as the `complication:manager-role:send-colorway` event, accompanied by an `active` [Colorway Object](https://github.com/ProjectColorway/ProjectColorway/wiki/Object-Structures#the-active-colorway-object). Both of these events need to be accompanied by the current bound key as a `boundKey` value.

### UI Summon
The `complication:ui-summon:summon` event of this complication allows you to open the Client Colorway Selector, if present, from the manager.