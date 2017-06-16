# Event Mode

To use event mode, just set eventMode to true in the initialize function for Input.js

    Input.initialize({eventMode: true})

All the functions from synchronous mode now will be disabled and input will be sent as an event using:

    Input.on(event, function)

**event**: string of the event name
**function**: function that is called when event is fired

### List of events:
* **keyDown** : fires when any key is pressed down, passes the key that is pressed
* **keyUp** : fires when any key is pressed up, passes the key that is pressed
* **mouseDown** : fires when any mouse is pressed down
* **mouseUp** : fires when any mouse is pressed up
* **leftMouseDown** : fires when the left mouse button is pressed down
* **middleMouseDown** : fires when the middle mouse button is pressed down
* **rightMouseDown** : fires when the right mouse button is pressed down
* **leftMouseUp** : fires when the left mouse button is pressed up
* **middleMouseUp** : fires when the middle mouse button is pressed up
* **rightMouseUp** : fires when the rightmouse button is pressed up
* **mouseWheel** : fires when the mouse wheel is moved, passes the delta of the wheel position
* **mouseMove** : fires when the mouse moves when clicked, or if alwaysTrackMovement is true it fires all the time
* **doubleClick** : fires when either left mouse or touch has double clicked
* **touch** : fires when a touch has occurred on the screen
* **touchMove** : fires when a touch moves
* **touchEnd** : fires when a touch ends



