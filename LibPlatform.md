`LibPlatform` is an abstract superclass that handles the interaction with homebridge for a dynamic platform plugin.  An actual homebridge platform plugin creates a (final) subclass of `LibPlatform`, extending it to discover the devices to be exposed to HomeKit.

## Plug-in Interface
`LibPlatform` provides the properties, methods, and events described in this section to a plugin.

### Properties
`LibPlatform ` provides the following public properties to a plugin:

Property | Set | Type | Description
-------- | --- | ---- | -----------
`Accessory` | | class | [`Accessory`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Accessory.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS). <br>Inherited through [`LibObject`](LibObject).
`Characteristic` | | class | [`Characteristic`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS). <br>Inherited through [`LibObject`](LibObject).
`Service` | | class | [`Service`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Service.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS). <br>Inherited through [`LibObject`](LibObject).
`name` | Y | string | Left empty. <br>Inherited from [`LibObject`](LibObject).
`platform` | | `LibPlatform` | Reference to `this`. <br>Inherited from [`LibObject`](LibObject).

A subclass of `LibPlatform` may access these properties through `this.`_property_.

### Methods
`LibPlatform` provides the following public methods to a plugin:

Method | Parameters | Modifier | Description
------ | --------- | --- | -----------
`static createCharacteristic()` | `id`, `uuid`, `props`, `name` | final | Create a custom `Characteristic`.  `name` is optional and defaults to `id`.
`static createService()` | `id`, `uuid`, `characteristics`, `optionalCharacteristics` | final | Create a custom `Service`.
`debug()` | `message`, ... | final | Inherited from [`LibObject`](LibObject).
`emit()` | `eventName`, ... | final | Inherited from [`LibObject`](LibObject).
`error()` | `message `, ... | final | Inherited from [`LibObject`](LibObject).
`info()` | `message `, ... | final | Inherited from [`LibObject`](LibObject).
`msg()` | `message `, ... | final | Inherited from [`LibObject`](LibObject).
`newError()` | `message `, ... | final | Inherited from [`LibObject`](LibObject).
`on()` | `eventName`, `listener` | final | Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).
`onExit()` | `status` | | Called just before NodeJS exits.
`warning()` | `message `, ... | final | Inherited from [`LibObject`](LibObject).

A subclass of `LibPlatform` may call these methods through `this.`_method_`()`.  Abstract methods must be extended by the subclass.  Final methods must not be extended.  An extended method must invoke `super.`_method_`()` before doing anything else.

#### `createCharacteristic()`
Adds a custom HomeKit characteristic, `Characteristic[id]` to HAP-NodeJS's `Characteristic`.
```javascript
static createCharacteristic(id, uuid, props, name = id) { ... }
```
Parameter | Type | Description
--------- | ---- | -----------
return value | -- | None.
`id` | string | The ID for the custom characteristic.
`uuid` | string | The UUID for the custom characteristic.
`props` | object | The properties for the custom characteristic.
`props.format` | string | Format of the characteristic value.  See [`Characteristic.Formats`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js#L63).
`props.unit` | string | Unit of the characteristic value.  See [`Characteristic.Units`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js#L79).
`props.maxValue` | number | Maximum allows value for the characteristic.
`props.minValue` | number | Minimum allowed value for the characteristic.
`props.minStep` | number | Step value for the characteristic.
`props.validValues` | array | Valid values for the characteristic.
`props.perms` | array of string | Characteristic permissions.  See [`Characteristic.Perms`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js#L89).
`name` | string | The name for the custom characteristics, as displayed in HomeKit apps.

#### `createService()`
Adds a custom HomeKit service, `Service[id]` to HAP-NodeJS's `Service`.
```javascript
static createService(id, uuid, characteristics, optionalCharacteristics) { ... }
```
Parameter | Type | Description
--------- | ---- | -----------
return value | -- | None.
`id` | string | The ID for the custom service.
`uuid` | string | The UUID for the custom service.
`characteristics` | array of `Characteristic` classes | The mandatory characteristics for the custom service.
`optionalCharacteristics` | array of `Characteristic` classes | The optional characteristics for the custom service.

### Events
`LibPlatform` emits the following events to a plugin:

Event | Parameters | Description
----- | ---------- | -----------
`accessoryRestored` | `context` | Emitted when an accessory has been restored from persistent storage.
`heartbeat` | `beat` | Emitted every second.
`upnpDeviceAlive` | `address`, `message` | Emitted when a new UPnP device is found by the UPnP listener.
`upnpDeviceFound` | `address`, `response` | Emitted when a new UPnP device is found by UPnP search.

A subclass of `LibPlatform` may implement listeners for these events, though `this.on()`.

## Homebridge
`LibPlatform` uses the following methods and events to interact with homebridge.

### Methods
`LibPlatform` provides the following public methods to homebridge:

Method | Parameters | Modifier | Description
------ | --------- | --- | -----------
`configureAccessory()` | `accessory` | final | Called by homebridge to restore an accessory from persistent storage.
`constructor()` | `log`, `config`, `homebridge` | abstract | Called by homebridge to initialise the platform plugin.
`static loadPlatform()` | `homebridge`, `pkg`, `name`, `Platform` | final | Called by homebridge (through `index.js`) to load the platform plugin.

### Events
`LibPlatform` handles the following events from homebridge (and NodeJS):

Event | Parameters | Description
----- | ---------- | -----------
`didFinishLaunching` | | Emitted by homebridge when initialisation is done.
`exit` | `status` | Emitted by NodeJS when exiting.
`uncaughtException` | `error` | Emitted by NodeJS.