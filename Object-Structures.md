# The Colorway Object
Colorways must include:
* a `name` value
* an `accent` color
* a `primary` color
* a `secondary` color
* a `tertiary` color
* an `author` tag
* an `authorID` string, that being a valid Discord User ID/snowflake
* `colors` (optional): an array that mentions what colors exist in the colorway. Required if not all 4 colors mentioned above are present

as seen in the example below:
```js
{  
    name: "Colorway",
    author: "dablulite",
    authorID: "582170007505731594",
    accent: "#7cacf8",
    primary: "#282828",
    secondary: "#474747",
    tertiary: "#3c3c3c",
    colors: ['accent', 'primary', 'secondary', 'tertiary']
}
```
## Typescript
```ts
interface Colorway {
        [key: string]: any,
        name: string,
        "dc-import": string,
        accent: string,
        primary: string,
        secondary: string,
        tertiary: string,
        original?: boolean,
        author: string,
        authorID: string,
        colors?: string[],
        isGradient?: boolean,
        sourceUrl?: string,
        sourceName?: string,
        linearGradient?: string;
}
```

# The Active Colorway Object
This object only has 4 values (Apply `null` only when disabling the colorway, in which case all values here should be `null`.):
* `id` (string | null): the `name` value of the colorway
* `css` (string | null): the theme CSS generated either by the API or a separate part of the app/website
* `sourceType` ("online" | "offline" | "temporary" | null): the type of the source of the active colorway. Used to control if the active colorway can be modified.
* `source` (string | null): the name of the source, either online or offline. Set to null if `sourceType` is "temporary"

as seen in the example below:
```js
{
    id: "Colorway",
    css: "",
    sourceType: "online",
    source: "Project Colorway"
}
```

## Typescript
```ts
interface ActiveColorwayObject {
        id: string | null,
        css: string | null,
        sourceType: "online" | "offline" | "temporary" | null,
        source: string | null 
}
```

# Sources
There are 2 types of sources: online and offline. Online sources use URLs to store colorways and have the advantage of always being up-to-date as long as the hosted file is updated. Offline colorways use an array of all the colorways they contain and have the advantage of the colorways being mutable

## Online
An online source file should be in the form of a json object and have these 2 values:
* `colorways` ([Colorway](https://github.com/DaBluLite/ProjectColorway/wiki/Object-Structures#the-colorway-object)[], required): the list of the colorways
* `name` (string, optional): can help when adding the source to storage

as seen in the example below:
```json
{
    "colorways": [
        {  
            "name": "Colorway",
            "author": "dablulite",
            "authorID": "582170007505731594",
            "accent": "#7cacf8",
            "primary": "#282828",
            "secondary": "#474747",
            "tertiary": "#3c3c3c",
            "colors": ["accent", "primary", "secondary", "tertiary"]
        }
    ]
}
```

When saved, these sources are in the form of json objects with these 2 values:
* `name` (string, required): the name of the online source
* `url` (string, required): the URL of the source file

as seen below:
```json
{ "name": "Project Colorway", "url": "https://raw.githubusercontent.com/DaBluLite/ProjectColorway/master/index.json" }
```

A proper implementation will need to fetch that URL, parse it as JSON, and get the `colorways` Array. It is also advised to have some amount of error handling for malformed sources

## Offline
An offline source should be in the form of a json object and have these 2 values:
* `name` (string, required): the name of the offline source
* `colorways` ([Colorway](https://github.com/DaBluLite/ProjectColorway/wiki/Object-Structures#the-colorway-object)[], required): the list of the colorways

as seen in the example below:
```json
{
    "name": "Custom",
    "colorways": [
        {  
            "name": "Colorway",
            "author": "dablulite",
            "authorID": "582170007505731594",
            "accent": "#7cacf8",
            "primary": "#282828",
            "secondary": "#474747",
            "tertiary": "#3c3c3c",
            "colors": ["accent", "primary", "secondary", "tertiary"]
        }
    ]
}
```