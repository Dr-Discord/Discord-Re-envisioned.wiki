# Plugins
plugins allow the user to run js inside the client automatically without needing to open console

## Plugin MetaData
the header at the top of the plugin with details about it.
### optional
* **beta** *tag to show the plugin is in beta*
* **alpha** *tag to show the plugin is in alpha*
* **version** *show the version*
* **author** *the plugin's creators*
* **authorid** *the plugin's creators ID*
* **patreon** *the link of the xyz *
* **donate** *the link for xyz *
* **source** *the link of the plugin source code*
* **invite** *the link of the creators discord server (invite ID)*
* **website** *the link to the creators website*
* **description** *the description of the plugin*
* **name** *name of the plugin*
### needed
* name
### recommended
* name
* description
* version
* authorId

### example
```js
/**
 * @name Example plugin
 * @description DEMO
 * @author DoggyBootsy
 * @version 1.0
 * @authorId 515780151791976453
 * @beta
 */
```
---
## Plugin Object
The plugin object is what is returned so the client mod can run certain functions

example
```js
return class myPlugin {
  onStart() { console.log("Started") }
  onStoped() { console.log("Stopped") }
}
```
(Does not need to be a class, you can also construct the class)

Currently the mod uses these items from the plugin object `onLoad`, `onStart`, `onStop` and `onSettings`, none of these are needed to fully work.

### onLoad
`onLoad` is ran once the plugin is evaled.
### onStart
`onStart` is ran at the start or when the plugin is started
### onStop
`onStop` is ran when the plugin is disabled
### onSettings
`onSettings` is ran once the gear icon on the addon card is clicked. 

use ```{ showAddonSettings, setSize, progressDefault, preventDefault, size, defaultPrevented }```

#### types
> defaultPrevented: boolean
> 
> size: LARGE|MEDIUM|SMALL|DYNAMIC
> 
> preventDefault: () => false
> 
> progressDefault: () => true
> 
> setSize: (size:LARGE|MEDIUM|SMALL|DYNAMIC) => LARGE|MEDIUM|SMALL|DYNAMIC
> 
> showAddonSettings: () => void

This function has one argument which is a function if the value of `onRan` is `true` it will not open the settings menu, either of `large`/`medium`/`small` (not case sensitive) it will open a modal that size

---

## Example Plugin
```js
/**
 * @name Example plugin
 * @description DEMO
 * @author DoggyBootsy
 * @version 1.0
 * @authorId 515780151791976453
 */

const { React } = window.DrApi

return new class {
  onLoad() { console.log("Loaded") }
  onStart() { console.log("Started") }
  onStoped() { console.log("Stopped") }
  onSettings(setSize) {
    setSize("SMALL")

    return React.createElement("div", {
      style: { color: "var(--status-positive)" }
    }, "My Settings Panel")
  }
}
```
### slash commands
example
```js
DrApi.commands.register({
  name: "testertot",
  execute: () => console.log("Command 'testertot' was ran")
})
```