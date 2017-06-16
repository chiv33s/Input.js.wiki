Input.js is in the form of a standard JavaScript object to try and replicate the static like functionality of unity's input.

**Initializing Input:**

`Input.initialize()`

This initializes the Input to its standard functioning and will listen for keyboard and mouse events, or touch events if on mobile.

Or

    var parameters = {
        alwaysTrackMovement :  true,
        removeContextMenu : true,
        listenForKeyboard : false,
        listenForMouse : true,
        eventMode : true,
    }

`Input.initialize(parameters)`

The parameters argument allows you to enable/disable certain aspects

* **alwaysTrackMovement**: Keeps mouse movement events on permanently instead of only when clicked **(default false)**
* **removeContextMenu**: Stops context menu appearing when right clicking **(default true)**
* **listenForKeyboard**: Tells Input.js if you want to listen for keyboard input **(default true)**
* **listenForMouse**: Tells Input.js if you want to listen for mouse input **(default true)**
* **eventMode**: Tells Input.js if you want the operation to use events or not **(default false)**

### Updating Input:

    Input.update();

This update must be placed at the end of the render or game loop  
It also doesn't need to be used if in event mode.