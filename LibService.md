`LibService` is an abstract superclass that handles the interaction with a HAP-NodeJS [`Service`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Service.js) for a homebridge dynamic platform plugin.  An actual homebridge platform plugin creates, per resource type to be exposed to HomeKit, a subclass of `LibService`, to handle the interaction with the resource.

`LibService` extends [`LibObject`](LibObject), which extends [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).

## Plugin Interface
This section describes the public properties, methods, and events `LibService` exposes to an actual homebridge platform plugin.

### Properties
`LibService` provides the following public properties:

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
[`constructor()`](#constructor) | | Initialise an instance of `LibService`.
[`debug()`](LibObject#debug) | final | Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
[`emit()`](LibObject#emit) | final | Safely emits an event, catching any errors.
[`error()`](LibObject#error) | final | Writes a formatted error message to homebridge's standard error.
[`info()`](LibObject#info) | final | Writes a formatted log message to homebridge's standard output.
[`newError()`](LibObject#newerror) | final | Returns a newly created [`Error`](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html#errors_class_error), initialised with a formatted message.
[`on()`](LibObject#on) | final | Registers an event listener.
[`warning()`](LibObject#warning) | final | Writes a formatted warning message to homebridge's standard error.

In addition to these fixed properties, homebridge-lib creates a property for the value of each associated [`LibCharacteristic`](LibCharacteristic) instance.

#### `constructor()`
Initialise an instance of `LibService`.
```javascript
constructor(parent, params)
```
Parameter | Type | Description
--------- | ---- | -----------
`parent` | [`LibAccessory`](LibAccessory) | Reference to the associated accessory delegate.
`params` | map | Accessory parameters.
`params.name` | string | Service name. <br>Stored in the `name` property.
`params.serviceName` | string | Class name of the associated `Service`.
`params.subtype` | string | Subtype of the associated `Service`.


### Events
`LibService` emits the following events:

Event | Description
----- | -----------
[`didSet`](#didset) | Emitted when a characteristic value was changed from HomeKit.

#### `didSet`
Emitted when a characteristic value was changed from HomeKit.

Parameter | Type | Description
--------- | ---- | -----------
`key` | string | The name of the associated property in `parent`.
`value` | _(depends)_ | The new value of the characteristic.
