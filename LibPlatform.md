`LibPlatform` is an abstract superclass that handles the interaction with homebridge for a dynamic platform plugin.  An actual homebridge plugin creates a (final) subclass of `LibPlatform`, extending it to discover the devices to be exposed to HomeKit.

### Attributes
`LibPlatform` maintains the following public attributes:

Attribute | Type | Getter | Setter | Description
--------- | ---- | ------ | ------ | -----------
_name_ | string | `getName()` | `setName()` | Typically left blank. <br>Inherited from [`LibObject`](LibObject).

### Methods
`LibPlatform` provides the following public methods:

Method | Parameters | Modifier | Description
------ | --------- | --- | -----------
`configureAccessory()` | `accessory` | final | Called by homebridge to restore an accessory from persistent storage.
`constructor()` | `log`, `configJson`, `homebridge` | abstract | Called by homebridge to initialise the plugin.
`createCharacteristic()` | `name`, `uuid`, `props` | final `static` | Create custom HomeKit characteristic.
`createService()` | `name`, `uuid`, `characteristics`, `optionalCharacteristics` | final `static` | Create custom HomeKit service.
`debug()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`error()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`getName()` | | | Inherited from [`LibObject`](LibObject).
`info()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`loadPlatform()` | `homebridge`, `packageJson`, `name`, `platformConstructor` | final `static` | Called by homebridge (through `index.js`) to load the plugin.
`msg()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`newError()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`on()` | `eventName`, `listener` | final | Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).
`setName()` | `name` | |Inherited from [`LibObject`](LibObject).
`warning()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).

### Events

`LibPlatform` handles the following events:

Event | Parameters | Description
----- | ---------- | -----------
`didFinishLaunching` | | Emitted by homebridge when initialisation is done.
`error` | `err` | Inherited from [`LibObject`](LibObject).
`exit` | `status` | Emitted by NodeJS when exiting.
`uncaughtException` | `err` | Emitted by NodeJS.  [Double-check if needed]

`LibPlatform` emits the following events:

Event | Parameters | Description
----- | ---------- | -----------
`heartbeat` | `beat` | Emitted every second.
`upnpDeviceAlive` | `address`, `response` | Emitted when a new UPnP device is found by the UPnP listener.
`upnpDeviceFound` | `address`, `response` | Emitted when a new UPnP device is found by UPnP search.