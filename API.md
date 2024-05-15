The api consists of 4 sub-APIs with the purpose of helping the main colorway API work, as well as making it easier to use colorways without too many additions on top of this api. This is why the Project Colorway API offers:
* A Dispatcher, to monitor acitve colorway changes, as well as subscribe to any other events
* A Styles API, to easily add, edit and remove stylesheets
* A DataStore API, to store settings and colorways, and
* The Colorways API, which will take care of most of the things and simplify the implementation process

# Colorways API
This API offers the following functions:
## `set(obj)`
This function accepts an [Active Colorway Object](https://github.com/DaBluLite/ProjectColorway/wiki/Object-Structures#the-active-colorway-object), then updates the active colorway

### APIs Used
* Dispatcher
* Styles
* DataStore

### Syntax
```js
Colorways.set({ id: "Colorway", css: "", sourceType: "online", source: "" });
```

## `setGenerated(obj)`
This function accepts a parial [Active Colorway Object](https://github.com/DaBluLite/ProjectColorway/wiki/Object-Structures#the-active-colorway-object), along with 4 colors (accent, primary, secondary, tertiary), as well as a css string that will generate the colorway (optional), then updates the active colorway

### APIs Used
* Dispatcher
* Styles
* DataStore

### Syntax
```js
Colorways.setGenerated({ id: "Colorway", sourceType: "online", source: "", accent: "", primary: "", secondary: "", tertiary: "", genString: "" });
```

### Notes
* The `genString` CSS string needs a specific format to generate the colors, eg:
    * Where accent, enter `{{accent}}`

## `setGenerator(genString)`
This function accepts a string, which is used as a default genString for `setGenerated()`

### APIs Used
* DataStore

### Syntax
```js
Colorways.setGenerator(genString);
```

## `remove()`
Removes the active colorway

### APIs Used
* Styles
* DataStore

### Syntax
```js
Colorways.remove();
```

## `get()`
Returns the [Active Colorway Object](https://github.com/DaBluLite/ProjectColorway/wiki/Object-Structures#the-active-colorway-object)

### APIs Used
* DataStore

### Syntax
```js
Colorways.get();
```

### Notes
* This function is a promise

# Styles API
This API offers the following functions:
## `setStyle(id, css)`
Add a stylesheet with an ID, accepts an id and the CSS
### Syntax
```js
Styles.setStyle("active-colorway", "");
```
## `removeStyle(id)`
Removes a stylesheet with an ID
### Syntax
```js
Styles.removeStyle("active-colorway");
```

# Dispatcher API
This API offers a few functions, but I'll focus on the one most useful for the implementation:
## `onColorwayChanged(func)`
Accepts a function with one variable that gets executed when the active colorway changes, returning a [Active Colorway Object](https://github.com/DaBluLite/ProjectColorway/wiki/Object-Structures#the-active-colorway-object) as said variable
### Syntax
```js
Dispatcher.onColorwayChanged(activeColorwayObject => {
    console.log(activeColorwayObject) // example of return value: => { id: "hi", css: "", sourceType: "offline", source: "" }
})
```

I won't document the DataStore API, as it is not important