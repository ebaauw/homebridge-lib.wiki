`LibObject` is an abstract superclass that serves as a base class for all homebridge-lib classes.  It provides basic functionality for logging and error handling, common to `LibPlatform`, `LibAccessory`, `LibService`, and `LibCharacteristic`.

### Properties
`LibObject` provides the following public properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
`Accessory` | | class | [`Accessory`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Accessory.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Characteristic` | | class | [`Characteristic`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Service` | | class | [`Service`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Service.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`name` | Y | string | Object name. <br>When set, used by `error()`, `warning()`, `info()`, and `debug()`.
`platform` | | `LibPlatform` | Reference to object's platform.

### Methods
`LibObject` provides the following public methods:

Method | Modifier | Description
------ | -------- | -----------
`constructor()` | abstract | Initialises an instance of `LibObject`.
`debug()` | final | Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
`emit()` | Safely emits an event, catching any errors. <br>Extended from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).
`error()` | final | Writes a formatted error message to homebridge's standard error.
`info()` | final | Writes a formatted log message to homebridge's standard output.
`msg()` | final | Returns a formatted message.
`newError()` | final | Returns a newly created `Error`, initialised with a formatted message.
`on()` | final | Registers an event listener.  Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).
`warning()` | final | Writes a formatted warning message to homebridge's standard error.

#### `constructor()`
Initialises an instance of `LibObject`.
```javascript
obj = new LibObject(platform, config)
```
Parameter | Type | Description
--------- | ---- | -----------
return value | `LibObject` | Newly created `LibObject` instance.
`platform` | `LibPlatform` | Reference to object's platform.  Stored in `platform` property.
`params` | object | Object parameters.
`params.name` | string | Object name.  Stored in `name` property.

#### `debug()`
Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
```javascript
this.debug(msg, ...)
```
Parameter | Type | Description
--------- | ---- | -----------
`msg, ...` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v6.x/docs/api/util.html#util_util_format_format_args).

#### `emit()`
Safely emits an event, catching any errors.  Extended from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).
```javascript
this.emit(eventName, ...args);
```

#### `error()`
Writes a formatted error message to homebridge's standard error.
```javascript
this.error(msg, ...args)
```
Parameter | Type | Description
--------- | ---- | -----------
`msg` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v6.x/docs/api/util.html#util_util_format_format_args).
`...args` | | Arguments

#### `error()`
Writes a formatted error message to homebridge's standard error.
```javascript
this.error(msg, ...)
```
Parameter | Type | Description
--------- | ---- | -----------
`msg, ...` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v6.x/docs/api/util.html#util_util_format_format_args).

#### `info()`
Writes a formatted log message to homebridge's standard output.
```javascript
this.error(msg, ...)
```
Parameter | Type | Description
--------- | ---- | -----------
`msg, ...` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v6.x/docs/api/util.html#util_util_format_format_args).

### Events

`LibObject` handles the following events:

Event | Parameters | Description
----- | ---------- | -----------
`error` | `error` | Writes the error to homebridge's standard error.

`LibObject` does not emit any events.