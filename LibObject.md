# `LibObject`
`LibObject` is an abstract superclass that serves as a base class for other homebridge-lib classes.  It provides basic functionality for logging and error handling, common to [`LibPlatform`](LibPlatform), [`LibAccessory`](LibAccessory), [`LibService`](LibService), and [`LibCharacteristic`](LibCharacteristic).

`LibObject` extends [`EventEmitter`](https://nodejs.org/dist/latest-v8.x/docs/api/events.html#events_class_eventemitter).

## Plugin Interface
This section describes the public properties, methods, and events `LibObject` exposes to an actual homebridge platform plugin.

### Properties
`LibObject` provides the following public properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
[`Accessory`](#propertyaccessory) | | map | Provides access to HomeKit accessories.
[`Characteristic`](#propertycharacteristic) | | map | Provides access to standard and custom HomeKit characteristics.
[`Service`](#propertyservice) | | map | Provides my custom Services and Characteristics, see [`MyHomeKitTypes`](MyHomeKitTypes).
`name` | Y | string | Name to be prepended to messages issued by `debug()`, `error()`, `fatal()`, `log()`, and `warn()` methods.
`platform` | | [`LibPlatform`](LibPlatform) | Reference to the platform plugin.

#### Property `Accessory`
This property provides access to HomeKit accessories.

Key | Type | Description
--- | ---- | -----------
`hap` | class | `Accessory` from [`HAP-NodeJS`](https://github.com/KhaosT/HAP-NodeJS).

#### Property `Characteristic`
This property provides access to standard and custom HomeKit characteristics.

Key | Type | Description
--- | ---- | -----------
`hap` | | `Characteristic` from [`HAP-NodeJS`](https://github.com/KhaosT/HAP-NodeJS).
`eve` | map | Custom characteristics used by the [Eve](https://www.evehome.com/en/eve-app) app, see [`EveHomeKitTypes`](EveHomeKitTypes).  The value for each key is a subtype of `Characteristic` from [`HAP-NodeJS`](https://github.com/KhaosT/HAP-NodeJS).
`my` | map | My own collection of custom characteristics, see [`MyHomeKitTypes`](MyHomeKitTypes).  The value for each key is a subtype of `Characteristic` from [`HAP-NodeJS`](https://github.com/KhaosT/HAP-NodeJS).

#### Property `Service`
This property provides access to standard and custom HomeKit services.

Key | Type | Description
--- | ---- | -----------
`hap` | | `Service` from [`HAP-NodeJS`](https://github.com/KhaosT/HAP-NodeJS).
`eve` | map | Custom services used by the [Eve](https://www.evehome.com/en/eve-app) app, see [`EveHomeKitTypes`](EveHomeKitTypes).  The value for each key is a subtype of `Service` from [`HAP-NodeJS`](https://github.com/KhaosT/HAP-NodeJS).
`my` | map | My own collection of custom services, see [`MyHomeKitTypes`](MyHomeKitTypes).  The value for each key is a subtype of `Service` from [`HAP-NodeJS`](https://github.com/KhaosT/HAP-NodeJS).

### Methods
`LibObject` provides the following public methods:

Method | Modifier | Description
------ | -------- | -----------
[`constructor()`](#constructor) | | Initialises an instance of `LibObject`.
[`debug()`](#methoddebug) | final | Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
[`emit()`](#methodemit) | final | Safely emits an event, catching any errors.
[`error()`](#methoderror) | final | Writes a formatted error message to homebridge's standard error.
[`fatal()`](#methodfatal) | final | Writes a formatted error message to homebridge's standard error and shuts down homebridge.
[`log()`](#methodlog) | final | Writes a formatted log message to homebridge's standard output.
[`warn()`](#methodwarn) | final | Writes a formatted warning message to homebridge's standard error.

#### `constructor()`
Initialises an instance of `LibObject`.
```javascript
obj = new LibObject(platform, name)
```
Parameter | Type | Description
--------- | ---- | -----------
return value | `LibObject` | Newly created `LibObject` instance.
`platform` | [`LibPlatform`](LibPlatform) | Reference to the platform plugin.  Stored in the `platform` property.
`name` | string | Name to be prepended to messages issued by `debug()`, `error()`, `fatal()`, `log()`, and `warn()` methods.  Stored in `name` property.

#### Method `debug()`
Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
```javascript
this.debug(format, ...args)
```
Parameter | Type | Description
--------- | ---- | -----------
`format, ...args` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v8.x/docs/api/util.html#util_util_format_format_args).

#### Method `emit()`
Safely emits an event, catching any errors.  Extended from [`EventEmitter`](https://nodejs.org/dist/latest-v8.x/docs/api/events.html#events_emitter_emit_eventname_args).
```javascript
status = this.emit(eventName, ...args);
```
Parameter | Type | Description
--------- | ---- | -----------
return value | boolean | `true` if event has listeners.
`eventName` | string | Name of the event.
`...args` | | Arguments passed to event listeners.

#### Method `error()`
Writes a formatted error message to homebridge's standard error.
```javascript
this.error(format, ...args)
this.error(error)
```
Parameter | Type | Description
--------- | ---- | -----------
`format, ...args` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v8.x/docs/api/util.html#util_util_format_format_args).
`error` | `Error` | [`Error`](https://nodejs.org/dist/latest-v8.x/docs/api/errors.html#errors_class_error) to be printed.

#### Method `fatal()`
Writes a formatted error message to homebridge's standard error and shuts down homebridge.
```javascript
this.fatal(format, ...args)
this.fatal(error)
```
Parameter | Type | Description
--------- | ---- | -----------
`format, ...args` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v8.x/docs/api/util.html#util_util_format_format_args).
`error` | `Error` | [`Error`](https://nodejs.org/dist/latest-v8.x/docs/api/errors.html#errors_class_error) to be printed.

#### Method `log()`
Writes a formatted log message to homebridge's standard output.
```javascript
this.log(format, ...args)
```
Parameter | Type | Description
--------- | ---- | -----------
`format, ...args` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v8.x/docs/api/util.html#util_util_format_format_args).

#### Method `warn()`
Writes a formatted warning message to homebridge's standard error.
```javascript
this.warn(format, ...args)
this.warn(error)
```
Parameter | Type | Description
--------- | ---- | -----------
`format, ...args` | string | `printf`-style message for [`util.format()`](https://nodejs.org/dist/latest-v8.x/docs/api/util.html#util_util_format_format_args).
`error` | [`Error`](https://nodejs.org/dist/latest-v8.x/docs/api/errors.html#errors_class_error) | `Error` to be written.  Writes a full stack trace for programming errors

### Events
`LibObject` does not emit any events.
