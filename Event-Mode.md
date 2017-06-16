# Event Mode

To use event mode, just set eventMode to true in the initialize function for Input.js

    Input.initialize({eventMode: true})

All the functions from synchronous mode now will be disabled and input will be sent as an event using:

    Input.on(event, function)

**event**: string of the event name
**function**: function that is called when event is fired

### List of events:
* 'keyDown'
* 'keyUp'
* 'keyUp'
* 'keyUp'
* 'keyUp'
* 'keyUp'

