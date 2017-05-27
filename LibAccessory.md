`LibAccessory` is an abstract superclass that handles the interaction with a homebridge `PlatformAccessory` for a homebridge dynamic platform plugin.  The plugin creates a (final) subclass of `LibAccessory` per device type to be exposed to HomeKit, extending each subclass to handle the interaction with the device.

### Properties
`LibAccessory` provides the following properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
`Accessory` | | class | Inherited from [`LibObject`](LibObject).
`Characteristic` | | class | Inherited from [`LibObject`](LibObject).
`Service` | | function | class from [`LibObject`](LibObject).
`context` | Y | object | Accessory context.  Persisted across homebridge sessions.
`firmware` | Y | string | Accessory firmware revision.  Exposed as `Firmware Revision` in the `Accessory Information` service.
`hardware` | Y | string | Accessory hardware revision.  Exposed as `Hardware Revision` in the `Accessory Information` service.
`id` | | string | Accessory unique ID.  Exposed as `Serial Number` in the `Accessory Information` service.  The homebridge-lib library uses this to identify the accessory.  The HomeKit accessory UUID is based on this.  It's value must remain constant over time, so use device serial number or or mac address.
`manufacturer` | Y | string | Accessory manufacturer.  Exposed as `Manufacturer` in the `Accessory Information` service.
`model` | Y | string | Accessory model.  Exposed as `Model` in the Accessory Information service.
`name` | Y | string | Accessory name. <br>Inherited from [`LibObject`](LibObject).
`platform` | | function | `LibPlatform` instance to which this accessory belongs. <br>Inherited from [`LibObject`](LibObject).
`software` | Y | string | Accessory software revision.  Exposed as `Software Revision` in the `Accessory Information` service.

### Methods
`LibAccessory` provides the following public methods:

Method | Parameters | Modifier | Description
------ | --------- | --- | -----------
`constructor()` | `platform`, `request` | abstract | Initialise an instance of `LibAccessory` for `LibPlatform` `platform` and an accessory specified by `request`.  If a `PlatformAccessory` for `request` was already created or loaded, it is linked to this `LibAccessory` instance.  Otherwise, a `PlatformAccessory` is created from `request`. <br>Extended from [`LibObject`](LibObject).
`debug()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`error()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`emit()` | `eventName`, ... | final | Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter) through [`LibObject`](LibObject).
`info()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`msg()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`newError()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`warning()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).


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
`upnpDeviceAlive` | `address`, `response` | Emitted when a new UPnP device is found by the UPnP listener.
`upnpDeviceFound` | `address`, `response` | Emitted when a new UPnP device is found by UPnP search.