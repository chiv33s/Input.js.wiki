Input.js is in the form of a standard JavaScript object to try and replicate the static like functionality of unity's input.

**Initializing Input:**

`Input.initialize()`

This initializes the Input to its standard functioning and will listen for keyboard and mouse events, or touch events if on mobile.

Or

`var parameters = {`
    `alwaysTrackMovement :  true,`
    `removeContextMenu : true,`
    `listenForKeyboard : false,`
    `listenForMouse : true,`
    `eventMode : true,`
`}`

`Input.initialize(parameters)`

The parameters argument allows you to enable/disable certain aspects

* **alwaysTrackMovement**: Keeps mouse movement events on permanently instead of when clicked
* **removeContextMenu**: Stops context menu appearing when right clicking
* **listenForKeyboard**: Tells Input.js if you want to listen for keyboard input
* **listenForMouse**: Tells Input.js if you want to listen for mouse input
* **eventMode**: Tells Input.js if you want the operation to use events or not