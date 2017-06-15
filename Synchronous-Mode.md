# Synchronous Mode is the mode most like Unity and is the default mode of Input.js  





## **Getting Mouse Input:**

    Input.getMouseDown(mouseButton);
    Input.getMouse(mouseButton);
    Input.getMouseUp(mouseButton);

### Mouse Clicks: 

**mouseButton**: string: either "left", "middle", "right"  
**getMouseDown**: returns true when mouseButton has just been pressed down  
**getMouse**: return true any time mouseButton is de-pressed  
**getMouseUp**: returns true when mouseButton has just been pressed up  


### Mouse Movement: 

Mouse movement is not accessed by a function but rather an object containing the x and y velocity of the mouse

    Input.mouseVelocity.x;
    Input.mouseVelicity.y;

**Mouse Wheel**
TODO

## Getting Keyboard Input
    Input.getKeyDown(key);
    Input.getKey(key);
    Input.getKeyUp(key);
