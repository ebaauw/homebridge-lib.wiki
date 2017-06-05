`LibAccessory` is an abstract superclass that handles the interaction with a homebridge [`PlatformAccessory`](https://github.com/nfarina/homebridge/blob/master/lib/platformAccessory.js) for a homebridge dynamic platform plugin.  An actual homebridge platform plugin creates, per device type to be exposed to HomeKit, a (final) subclass of `LibAccessory`, extending it to handle the interaction with the device.

`LibAccessory` extends [`LibObject`](LibObject), which extends [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).

## Plugin Interface
This section describes the public properties, methods, and events `LibAccessory` exposes to an actual homebridge platform plugin.

### Properties
`LibAccessory` provides the following public properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
`Accessory` | | class | [`Accessory`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Accessory.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Characteristic` | | class | [`Characteristic`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Service` | | class | [`Service`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Service.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`context` | | map | Accessory context.  Persisted across homebridge sessions.
`firmware` | Y | string | Accessory firmware revision. <br>Exposed as `Firmware Revision` in the `Accessory Information` service.
`hardware` | Y | string | Accessory hardware revision. <br>Exposed as `Hardware Revision` in the `Accessory Information` service.
`id` | | string | Accessory unique ID. <br>Exposed as `Serial Number` in the `Accessory Information` service. <br>The homebridge-lib library uses this to identify the accessory.  The HomeKit accessory UUID is based on this.  It's value must remain constant over time, so use the device serial number or mac address instead of the name or IP address.
`manufacturer` | Y | string | Accessory manufacturer. <br>Exposed as `Manufacturer` in the `Accessory Information` service.
`model` | Y | string | Accessory model. <br>Exposed as `Model` in the `Accessory Information` service.
`name` | Y | string | Accessory name. <br>Exposed as `Name` in the `Accessory Information` service.
`platform` | | `LibPlatform` | Reference to the platform plugin.
`software` | Y | string | Accessory software revision. <br>Exposed as `Software Revision` in the `Accessory Information` service.
`storagePath` | | string | Path for homebridge user files. <br>Typically `~/.homebridge`.

A subclass of `LibAccessory` may access these properties through `this.`_property_.

### Methods
`LibPAccessory` provides the following public methods:

Method | Modifier | Description
------ | -------- | -----------
[`constructor()`](#constructor) | abstract | Initialise an instance of `LibAccessory`.
[`debug()`](LibObject#debug) | final | Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
[`emit()`](LibObject#emit) | final | Safely emits an event, catching any errors.
[`error()`](LibObject#error) | final | Writes a formatted error message to homebridge's standard error.
[`info()`](LibObject#info) | final | Writes a formatted log message to homebridge's standard output.
[`newError()`](LibObject#newerror) | final | Returns a newly created [`Error`](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html#errors_class_error), initialised with a formatted message.
[`on()`](LibObject#on) | final | Registers an event listener.
[`warning()`](LibObject#warning) | final | Writes a formatted warning message to homebridge's standard error.

#### `constructor()`
Initialise an instance of `LibAccessory`.
```javascript
constructor(platform, params)
```
Parameter | Type | Description
--------- | ---- | -----------
`platform` | [`LibPlatform`](LibPlatform) | Reference to the platform plugin. <br>Stored in the `platform` property.
`params` | map | Accessory parameters.
`params.category` | number | Accessory category. <br>See [`Accessory.Categories`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Accessory.js#L85).
`params.firmware` | string | (optional) Accessory firmware revision. <br>Stored in the `firmware` property.
`params.hardware` | string | (optional) Accessory hardware revision. <br>Stored in the `hardware` property.
`params.id` | string | Accessory unique ID. <br>Stored in the `id` property.
`params.manufacturer` | string | Accessory manufacturer. <br>Stored in the `manufacturer` property.
`params.model` | string | Accessory model. <br>Stored in the `model` property.
`params.name` | string | Accessory name. <br>Stored in the `name` property.
`params.software` | string | (optional) Accessory software revision. <br>Stored in the `software` property.

### Events
`LibAccessory` emits the following events:

Event | Description
----- | -----------
`identify` | Emitted when `Identify` in the `Accessory Information` service is selected.

## Homebridge Interface
`LibAccessory` uses the following events to interact with homebridge.

### Events
`LibAccessory` handles the following events from homebridge:

Event | Parameters | Description
----- | ---------- | -----------
`identify` | `paired`, `callback` | Emitted by homebridge when a HomeKit app issues `Identify` of the accessory.