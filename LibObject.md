`LibObject` is an abstract superclass that serves as a base class for all homebridge-lib classes.  It provides basic functionality for logging and error handling, common to `LibPlatform`, `LibAccessory`, `LibService`, and `LibCharacteristic`.

### Properties
`LibObject` provides the following properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
`Accessory` | | class | Alias for `PlatformAccessory` from homebridge.
`Characteristic` | | class | Alias for `Characteristic` from HAP-NodeJS.
`Service` | | class | Alias for `Service` from HAP-NodeJS.
`name` | Y | string | Object name. <br>Any message written by `error()`, `warning()`, `info()`, or `debug()` is prepended with _name_.
`platform` | | object | `LibPlatform` instance to which this object belongs.

### Methods
`LibObject` provides the following public methods:

Method | Parameters | Modifier | Description
------ | --------- | --- | -----------
`constructor()` | `platform`, `name` | abstract | Initialises an instance of `LibObject` for `platform` and with `name`.
`debug()` | `msg`, ... | final | Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
`emit()` | `eventName`, ... | final | Emits an event, catching any errors. <br>Extended from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).
`error()` | `msg`, ... | final | Writes a formatted error message to homebridge's standard error.
`info()` | `msg`, ... | final | Writes a formatted log message to homebridge's standard output.
`msg()` | `msg`, ... | final | Returns a formatted message.
`newError()` | `msg`, ... | final | Returns a newly created `Error`, initialised with a formatted message.
`on()` | `eventName`, `listener` | final | Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).
`warning()` | `msg`, ... | final | Writes a formatted warning message to homebridge's standard error.

### Events

`LibObject` handles the following events:

Event | Parameters | Description
----- | ---------- | -----------
`error` | `error` | Writes the error to homebridge's standard error.

`LibObject` does not emit any events.