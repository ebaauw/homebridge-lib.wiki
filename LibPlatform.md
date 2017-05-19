`LibPlatform` is an abstract superclass that handles the interaction with homebridge for a dynamic platform plugin.  An actual homebridge plugin creates a (final) subclass of `LibPlatform`, extending it to discover the devices to be exposed to HomeKit.

### Properties
`LibPlatform ` provides the following properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
`Accessory` | | function | Inherited from [`LibObject`](LibObject).
`Characteristic` | | function | Inherited from [`LibObject`](LibObject).
`Service` | | function | Inherited from [`LibObject`](LibObject).
`name` | Y | string | Typically left empty. <br>Inherited from [`LibObject`](LibObject).
`platform` | | function | Reference to `this`. <br>Inherited from [`LibObject`](LibObject).

### Methods
`LibPlatform` provides the following public methods:

Method | Parameters | Modifier | Description
------ | --------- | --- | -----------
`configureAccessory()` | `accessory` | final | Called by homebridge to restore an accessory from persistent storage.
`constructor()` | `log`, `configJson`, `homebridge` | abstract | Called by homebridge to initialise the plugin.
`static createCharacteristic()` | `name`, `uuid`, `props` | final | Create a custom HomeKit characteristic.
`static createService()` | `name`, `uuid`, `characteristics`, `optionalCharacteristics` | final | Create a custom HomeKit service.
`debug()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`error()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`info()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`static loadPlatform()` | `homebridge`, `packageJson`, `name`, `platformConstructor` | final | Called by homebridge (through `index.js`) to load the plugin.
`msg()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`newError()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).
`on()` | `eventName`, `listener` | final | Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).
`onExit()` | `status` | | Called just before NodeJS exits.
`warning()` | `msg`, ... | final | Inherited from [`LibObject`](LibObject).

### Events

`LibPlatform` handles the following events:

Event | Parameters | Description
----- | ---------- | -----------
`didFinishLaunching` | | Emitted by homebridge when initialisation is done.
`onError` | `error` | Inherited from [`LibObject`](LibObject).
`exit` | `status` | Emitted by NodeJS when exiting.
`uncaughtException` | `error` | Emitted by NodeJS.

`LibPlatform` emits the following events:

Event | Parameters | Description
----- | ---------- | -----------
`heartbeat` | `beat` | Emitted every second.
`upnpDeviceAlive` | `address`, `response` | Emitted when a new UPnP device is found by the UPnP listener.
`upnpDeviceFound` | `address`, `response` | Emitted when a new UPnP device is found by UPnP search.