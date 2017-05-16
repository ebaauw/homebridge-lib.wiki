`LibObject` is an abstract superclass that serves as a base class for all homebridge-lib classes.  It provides basic functionality for logging and error handling, common to `LibPlatform`, `LibAccessory`, `LibService`, and `LibCharacteristic`.

### Attributes
`LibObject` maintains the following public attributes:

Attribute | Type | Getter | Setter | Description
--------- | ---- | ------ | ------ | -----------
_name_ | string | `getName()` | `constructor()` <br>`setName()` | Object name. <br>Any message written by `error()`, `warning()`, `info()`, or `debug()` is prepended with _name_.

### Methods
`LibObject` provides the following public methods:

Method | Parameters | Modifier | Description
------ | --------- | --- | -----------
`constructor()` | `platform`, `name` | abstract | Initialises an instance of `LibObject` for `platform` and with `name`.
`debug()` | `msg`, ... | final | Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
`error()` | `msg`, ... | final | Writes a formatted error message to homebridge's standard error.
`getName()` | | | Returns the value of _name_.
`info()` | `msg`, ... | final | Writes a formatted log message to homebridge's standard output.
`msg()` | `msg`, ... | final | Returns a formatted message.
`newError()` | `msg`, ... | final | Returns a newly created `Error`, initialised with a formatted message.
`on()` | `event`, `callback` | final | Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).
`setName()` | `name` | | Sets the value of _name_ to `name`.
`warning()` | `msg`, ... | final | Writes a formatted warning message to homebridge's standard error.

Note that `LibObject` extends [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter), so the methods provided by that class are also provided through `LibObject`, notably `on()` and `emit()`.

### Events

`LibObject` handles the following events:

Event | Parameters | Description
----- | ---------- | -----------
`error` | `err` | 

`LibObject` does not emit any events.