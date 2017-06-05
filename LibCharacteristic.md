`LibCharacteristic` is an abstract superclass that handles the interaction with a HAP-NodeJS [`Characteristic`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js) for a homebridge dynamic platform plugin.  An actual homebridge platform plugin creates, per attribute type to be exposed to HomeKit, a subclass of `LibCharacteristic`, to handle the interaction with the resource.

`LibCharacteristic` extends [`LibObject`](LibObject), which extends [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).

## Plugin Interface
This section describes the public properties, methods, and events `LibCharacteristic` exposes to an actual homebridge platform plugin.

### Properties
`LibCharacteristic` provides the following public properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
`Accessory` | | class | [`Accessory`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Accessory.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Characteristic` | | class | [`Characteristic`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Service` | | class | [`Service`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Service.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`name` | Y | string | Service name. <br>Exposed as `Name`.
`platform` | | `LibPlatform` | Reference to the platform plugin.
`storagePath` | | string | Path for homebridge user files. <br>Typically `~/.homebridge`.

### Methods
`LibService` provides the following public methods:

Method | Modifier | Description
------ | -------- | -----------
[`constructor()`](#constructor) | | Initialise an instance of `LibCharacteristic`.
[`debug()`](LibObject#debug) | final | Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
[`emit()`](LibObject#emit) | final | Safely emits an event, catching any errors.
[`error()`](LibObject#error) | final | Writes a formatted error message to homebridge's standard error.
[`info()`](LibObject#info) | final | Writes a formatted log message to homebridge's standard output.
[`newError()`](LibObject#newerror) | final | Returns a newly created [`Error`](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html#errors_class_error), initialised with a formatted message.
[`on()`](LibObject#on) | final | Registers an event listener.
[`warning()`](LibObject#warning) | final | Writes a formatted warning message to homebridge's standard error.

#### `constructor()`
Initialise an instance of `LibCharacteristic`.
```javascript
constructor(parent, params)
```
Parameter | Type | Description
--------- | ---- | -----------
`parent` | [`LibService`](LibService) | Reference to the associated service delegate.
`params` | map | Characteristic parameters.
`params.charName` | string | Characteristic name.
`params.default` | _(depends)_ | Default value in case the characteristic is newly created. <br>The type depends on the characteristic.
`params.key` | string | Name for the associated property in `parent`.
`params.unit` | string | Subtype of the associated `Service`.
`params.value` | _(depends)_ | Value for the characteristic. <br>The type depends on the characteristic.

### Events
`LibCharacteristic` emits the following events:

Event | Description
----- | -----------
[`didSet`](#didSet) | Emitted when the characteristic value was changed from HomeKit.

#### `didSet`
Emitted when the characteristic value was changed from HomeKit.

Parameter | Type | Description
--------- | ---- | -----------
`key` | string | The name of the associated property in `parent`.
`value` | _(depends)_ | The new characteristic value.
