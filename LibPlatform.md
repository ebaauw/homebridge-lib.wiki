`LibPlatform` is an abstract superclass that handles the interaction with homebridge for a dynamic platform plugin.  An actual homebridge plugin creates a (final) subclass of `LibPlatform`, extending it to discover the devices to be exposed to HomeKit.

### Attributes
`LibPlatform` provides the following attributes:

Attribute | Type | Getter | Setter | Description
--------- | ---- | ------ | ------ | -----------

### Methods
`LibPlatform` provides the following public methods:

Method | Parameters | Modifier | Description
------ | --------- | --- | -----------
`configureAccessory()` | `accessory` | final | Called by home bridge to load an accessory from persistent storage.
`constructor()` | `log`, `configJson`, `homebridge` | abstract | Called by homebridge to initialise the plugin.
`loadPlatform()` | `homebridge`, `packageJson`, `name`, `platformConstructor` | final `static` | Called by home bridge (through `index.js`) to load the plugin.

### Events

`LibPlatform` handles the following events:

Event | Parameters | Description
----- | ---------- | -----------
`didFinishLaunching` | | Emitted by homebridge when initialisation is done.
`exit` | `status` | Emitted by NodeJS when exiting.

`LibPlatform` emits the following events:

Event | Parameters | Description
----- | ---------- | -----------
`heartbeat` | `beat` | Emitted every second.
`upnpDeviceAlive` | `address`, `response` | Emitted when a new UPnP device is found by the UPnP listener.
`upnpDeviceFound` | `address`, `response` | Emitted when a new UPnP device is found by UPnP search.