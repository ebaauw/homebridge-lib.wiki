`LibObject` is an abstract superclass that serves as a base class for the other homebridge-lib classes.  It provides basic functionality for logging and error handling, common to [`LibPlatform`](LibPlatform), [`LibAccessory`](LibAccessory), [`LibService`](LibService), and [`LibCharacteristic`](LibCharacteristic).

`LibObject` extends [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).

## Plugin Interface
This section describes the public properties, methods, and events `LibObject` exposes to an actual homebridge platform plugin.

### Properties
`LibObject` provides the following public properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
`Accessory` | | class | [`Accessory`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Accessory.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Characteristic` | | class | [`Characteristic`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Service` | | class | [`Service`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Service.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`name` | Y | string | Object name, used when formatting messages by `debug()`, `error()`, `info()` and `warning()`. 
`platform` | | [`LibPlatform`](LibPlatform) | Reference to the platform plugin.
`storagePath` | | string | Path for homebridge user files. <br>Typically `~/.homebridge`, but can be overwritten by `homebridge -U path`.

### Methods
`LibObject` provides the following public methods:

Method | Modifier | Description
------ | -------- | -----------
[`constructor()`](#constructor) | | Initialises an instance of `LibObject`.
[`debug()`](#debug) | final | Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
[`emit()`](#emit) | final | Safely emits an event, catching any errors. <br>Extended from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_emitter_emit_eventname_args).
[`error()`](#error) | final | Writes a formatted error message to homebridge's standard error.
[`info()`](#info) | final | Writes a formatted log message to homebridge's standard output.
[`newError()`](#newerror) | final | Returns a newly created [`Error`](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html#errors_class_error), initialised with a formatted message.
[`on()`](#on) | final | Registers an event listener.  Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_emitter_on_eventname_listener).
[`warning()`](#warning) | final | Writes a formatted warning message to homebridge's standard error.

#### `constructor()`
Initialises an instance of `LibObject`.
```javascript
obj = new LibObject(platform, name)
```
Parameter | Type | Description
--------- | ---- | -----------
return value | `LibObject` | Newly created `LibObject` instance.
`platform` | [`LibPlatform`](LibPlatform) | Reference to the platform plugin.  Stored in the `platform` property.
`name` | string | Object name.  Stored in `name` property.

#### `debug()`
Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
```javascript
this.debug(msg, ...args)
```
Parameter | Type | Description
--------- | ---- | -----------
`msg, ...args` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v6.x/docs/api/util.html#util_util_format_format_args).

#### `emit()`
Safely emits an event, catching any errors.  Extended from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_emitter_emit_eventname_args).
```javascript
status = this.emit(eventName, ...args);
```
Parameter | Type | Description
--------- | ---- | -----------
return value | boolean | `true` if event has listeners.
`eventName` | string | Name of the event.
`...args` | | Arguments passed to event listeners.

#### `error()`
Writes a formatted error message to homebridge's standard error.
```javascript
this.error(msg, ...args)
```
Parameter | Type | Description
--------- | ---- | -----------
`msg, ...args` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v6.x/docs/api/util.html#util_util_format_format_args).

#### `info()`
Writes a formatted log message to homebridge's standard output.
```javascript
this.error(msg, ...args)
```
Parameter | Type | Description
--------- | ---- | -----------
`msg, ...args` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v6.x/docs/api/util.html#util_util_format_format_args).

#### `newError()`
Returns a newly created [`Error`](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html#errors_class_error), initialised with a formatted message.
```javascript
myError = this.newError(msg, ...args);
```
Parameter | Type | Description
--------- | ---- | -----------
return value | [`Error`](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html#errors_class_error) | Newly created `Error`.
`msg, ...args` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v6.x/docs/api/util.html#util_util_format_format_args).

#### `on()`
Registers an event listener.  Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_emitter_on_eventname_listener).
```javascript
this.on(eventName, listener);
```
Parameter | Type | Description
--------- | ---- | -----------
`eventName` | string | Name of the event.
`listener` | function | Listener to be invoked when event is emitted.

#### `warning()`
Writes a formatted warning message to homebridge's standard error.
```javascript
this.warning(msg, ...args)
```
Parameter | Type | Description
--------- | ---- | -----------
`msg, ...args` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v6.x/docs/api/util.html#util_util_format_format_args).

### Events
`LibObject` does not emit any events.