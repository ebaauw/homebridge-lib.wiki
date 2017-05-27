`LibPlatform` is an abstract superclass that handles the interaction with homebridge for a dynamic platform plugin.  An actual homebridge platform plugin creates a (final) subclass of `LibPlatform`, extending it to discover the devices to be exposed to HomeKit.

`LibPlatform` extends [`LibObject`](./LibObject), which, in turn, extends [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).

## Plugin Interface
This section describes the public properties, methods, and events `LibPlatform` exposes to an actual homebridge platform plugin.

### Properties
`LibPlatform` provides the following public properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
`Accessory` | | class | [`Accessory`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Accessory.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS). <br>Inherited through [`LibObject`](LibObject#properties).
`Characteristic` | | class | [`Characteristic`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS). <br>Inherited through [`LibObject`](LibObject#properties).
`Service` | | class | [`Service`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Service.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS). <br>Inherited through [`LibObject`](LibObject#properties).
`name` | Y | string | Empty, as homebridge already includes the plugin name in messages. <br>Inherited from [`LibObject`](LibObject).
`platform` | | `LibPlatform` | Reference to `this`. <br>Inherited from [`LibObject`](LibObject#properties).

### Methods
`LibPlatform` provides the following public methods:

Method | Modifier | Description
------ | -------- | -----------
[`createCharacteristic()`](#createcharacteristic) | `static` final | Create a custom `Characteristic`.
[`createService()`](#createservice) | `static` final | Create a custom `Service`.
[`debug()`](./LibObject#debug) | final | Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`. <br>Inherited from [`LibObject`](LibObject).
[`emit()`](./LibObject#emit) | final | Safely emits an event, catching any errors. <br>Inherited from [`LibObject`](LibObject).
[`error()`](./LibObject#error) | final | Writes a formatted error message to homebridge's standard error. <br>Inherited from [`LibObject`](LibObject).
[`info()`](./LibObject#info) | final | Writes a formatted log message to homebridge's standard output. <br>Inherited from [`LibObject`](LibObject).
[`newError()`](./LibObject#newerror) | final | Returns a newly created [`Error`](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html#errors_class_error), initialised with a formatted message. <br>Inherited from [`LibObject`](LibObject).
[`on()`](./LibObject#on) | final | Registers an event listener.  <br>Inherited from [`LibObject`](LibObject).
[`warning()`](./LibObject#warning) | final | Writes a formatted warning message to homebridge's standard error. <br>Inherited from [`LibObject`](LibObject).

[`debug()`](./LibObject#debug) | final | Inherited from [`LibObject`](LibObject).
`emit()` | final | Inherited from [`LibObject`](LibObject).
`error()` | final | Inherited from [`LibObject`](LibObject).
`info()` | final | Inherited from [`LibObject`](LibObject).
`newError()` | final | Inherited from [`LibObject`](LibObject).
`on()` | final | Inherited from [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).
`onExit()` | Called just before NodeJS exits.
`warning()` | final | Inherited from [`LibObject`](LibObject).

#### `createCharacteristic()`
Adds a custom HomeKit characteristic, `Characteristic[id]` to HAP-NodeJS's `Characteristic`.
```javascript
static createCharacteristic(id, uuid, props, name = id)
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

## Homebridge Interface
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