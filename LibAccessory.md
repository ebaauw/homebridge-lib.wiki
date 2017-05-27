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
`context` | | object | Accessory context.  Persisted across homebridge sessions.
`firmware` | Y | string | Accessory firmware revision.  Exposed as `Firmware Revision` in the `Accessory Information` service.
`hardware` | Y | string | Accessory hardware revision.  Exposed as `Hardware Revision` in the `Accessory Information` service.
`id` | | string | Accessory unique ID.  Exposed as `Serial Number` in the `Accessory Information` service.  The homebridge-lib library uses this to identify the accessory.  The HomeKit accessory UUID is based on this.  It's value must remain constant over time, so use device serial number or or mac address.
`manufacturer` | Y | string | Accessory manufacturer.  Exposed as `Manufacturer` in the `Accessory Information` service.
`model` | Y | string | Accessory model.  Exposed as `Model` in the Accessory Information service.
`name` | Y | string | Accessory name.
`platform` | | `LibPlatform` | Reference to `this`.
`software` | Y | string | Accessory software revision.  Exposed as `Software Revision` in the `Accessory Information` service.

A subclass of `LibAccessory` may access these properties through `this.`_property_.

### Methods
`LibPAccessory` provides the following public methods:

Method | Parameters | Modifier | Description
------ | --------- | --- | -----------
`constructor()` | `platform`, `request` | abstract | Initialise an instance of `LibAccessory` for `LibPlatform` `platform` and an accessory specified by `request`.  If a `PlatformAccessory` for `request` was already created or loaded, it is linked to this `LibAccessory` instance.  Otherwise, a `PlatformAccessory` is created from `request`. <br>Extended from [`LibObject`](LibObject).
`debug()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`error()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`emit()` | `eventName`, ... | final | Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter) through [`LibObject`](LibObject).
`info()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`msg()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`newError()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`on()` | `eventName`, `listener` | final | Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).
`warning()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).

A subclass of `LibAccessory` may call these methods through `this.`_method_`()`.  Abstract methods must be extended by the subclass.  Final methods must not be extended.  An extended method must invoke `super.`_method_`()` before doing anything else.

### Events

`LibAccessory` handles the following events:

Event | Parameters | Description
----- | ---------- | -----------
`error` | `error` | Inherited from [`LibObject`](LibObject).
`identify` | `paired`, `callback` | Emitted by homebridge when a HomeKit app issues `Identify` of the accessory.

`LibAccessory` emits the following events:

Event | Parameters | Description
----- | ---------- | -----------
`heartbeat` | `beat` | Emitted every second.
`identify` | | Emitted when `Identify` in the `Accessory Information` service is selected.
`upnpDeviceAlive` | `address`, `response` | Emitted when a new UPnP device is found by the UPnP listener.
`upnpDeviceFound` | `address`, `response` | Emitted when a new UPnP device is found by UPnP search.