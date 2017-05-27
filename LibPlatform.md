`LibPlatform` is an abstract superclass that handles the interaction with homebridge for a dynamic platform plugin.  An actual homebridge platform plugin creates a (final) subclass of `LibPlatform`, extending it to discover the devices to be exposed to HomeKit.

`LibPlatform` extends [`LibObject`](LibObject), which extends [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).

## Plugin Interface
This section describes the public properties, methods, and events `LibPlatform` exposes to an actual homebridge platform plugin.

### Properties
`LibPlatform` provides the following public properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
`Accessory` | | class | [`Accessory`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Accessory.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Characteristic` | | class | [`Characteristic`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Service` | | class | [`Service`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Service.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`name` | Y | string | Empty, as homebridge already includes the plugin name in messages.
`platform` | | `LibPlatform` | Reference to `this`.

### Methods
`LibPlatform` provides the following public methods:

Method | Modifier | Description
------ | -------- | -----------
[`createCharacteristic()`](#createcharacteristic) | `static` final | Create a custom `Characteristic`.
[`createService()`](#createservice) | `static` final | Create a custom `Service`.
[`debug()`](LibObject#debug) | final | Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
[`emit()`](LibObject#emit) | final | Safely emits an event, catching any errors.
[`error()`](LibObject#error) | final | Writes a formatted error message to homebridge's standard error.
[`info()`](LibObject#info) | final | Writes a formatted log message to homebridge's standard output.
[`newError()`](LibObject#newerror) | final | Returns a newly created [`Error`](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html#errors_class_error), initialised with a formatted message.
[`on()`](LibObject#on) | final | Registers an event listener.
[`onExit()`](#onexit) |  | Called just before NodeJS exits.
[`warning()`](LibObject#warning) | final | Writes a formatted warning message to homebridge's standard error.

#### `createCharacteristic()`
Adds a custom HomeKit characteristic, `Characteristic[name]`, to `Characteristic`.
```javascript
static createCharacteristic(name, uuid, props, displayName = name)
```
Parameter | Type | Description
--------- | ---- | -----------
`name` | string | The name for the custom characteristic.
`uuid` | string | The UUID for the custom characteristic.
`props` | object | The properties for the custom characteristic.
`props.format` | string | Format of the characteristic value.  See [`Characteristic.Formats`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js#L63).
`props.unit` | string | Unit of the characteristic value.  See [`Characteristic.Units`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js#L79).
`props.maxValue` | number | Maximum allowed value for the characteristic.
`props.minValue` | number | Minimum allowed value for the characteristic.
`props.minStep` | number | Step value for the characteristic.
`props.validValues` | array | Valid values for the characteristic.
`props.perms` | array of string | Characteristic permissions.  See [`Characteristic.Perms`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js#L89).
`displayName` | string | The name for the custom characteristics, as displayed in HomeKit apps.  Defaults to `name`.

#### `createService()`
Adds a custom HomeKit service, `Service[name]`, to `Service`.
```javascript
static createService(id, uuid, characteristics, optionalCharacteristics)
```
Parameter | Type | Description
--------- | ---- | -----------
`name` | string | The name for the custom service.
`uuid` | string | The UUID for the custom service.
`characteristics` | array of `Characteristic` classes | The mandatory characteristics for the custom service.
`optionalCharacteristics` | array of `Characteristic` classes | The optional characteristics for the custom service.

### Events
`LibPlatform` emits the following events to a plugin:

Event | Description
----- | -----------
[`accessoryRestored`](#accessoryrestored) | Emitted when an accessory has been restored from persistent storage.
[`heartbeat`](#heartbeat) | Emitted every second.
[`upnpDeviceAlive`](#upnpdevicealive) | Emitted when a new UPnP device is found by the UPnP listener.
[`upnpDeviceFound`](#upnpdevicefound) | Emitted when a new UPnP device is found by UPnP search.

#### `accessoryRestored`
Emitted when an accessory has been restored from persistent storage.

Parameter | Type | Description
--------- | ---- | -----------
`class` | string | The name of the class of the accessory.  This is a subclass of [`LibAccessory`](LibAccessory).
`context` | object | The persisted `context` property of the accessory.

#### `heartbeat`
Emitted every second.

Parameter | Type | Description
--------- | ---- | -----------
`beat` | integer | This sequence number for this heartbeat.

#### `upnpDeviceAlive`
Emitted when a new UPnP device is found by the UPnP listener.

Parameter | Type | Description
--------- | ---- | -----------
`ipaddress` | string | The IP address of the device.
`message` | object | The `ssdp:alive` message sent by the device.

#### `upnpDeviceFound`
Emitted when a new UPnP device is found by UPnP search.

Parameter | Type | Description
--------- | ---- | -----------
`ipaddress ` | string | The IP address of the device.
`response` | object | The response the device sent to the UPnP search request.

## Homebridge Interface
`LibPlatform` uses the following methods and events to interact with homebridge.

### Methods
`LibPlatform` provides the following public methods to homebridge:

Method | Modifier | Description
------ | -------- | -----------
[`configureAccessory()`](#configureaccessory) | final | Called by homebridge after restoring an accessory from persistent storage.
[`constructor()`](#constructor) | abstract | Called by homebridge to initialise the platform plugin.
[`loadPlatform()`](#loadplatform) | final | Called by homebridge (through `index.js`) to load the platform plugin.

#### `configureAccessory()`
Called by homebridge after restoring an accessory from persistent storage.
```javascript
configureAccessory(accessory)
```
Parameter | Type | Description
--------- | ---- | -----------
`accessory` | `PlatformAccessory` | A reference to the restored accessory.

#### `constructor()`
Called by homebridge to initialise the platform plugin.
```javascript
constructor(log, configJson, homebridge)
```
Parameter | Type | Description
--------- | ---- | -----------
`log` | [`Logger`](https://github.com/nfarina/homebridge/blob/master/lib/logger.js) | A reference to the logger homebridge created for the plugin.
`config` | object | The `config.json` object corresponding to this plugin.  This is the object in the `platforms` array whose `name` matches the platform name passed to `loadPlatform()`.
`homebridge` | class | A reference to the homebridge [API](https://github.com/nfarina/homebridge/blob/master/lib/api.js).

#### `loadPlatform()`
Called by homebridge (through `index.js`) to load the platform plugin.
```javascript
static loadPlatform(homebridge, packageJson, name, Platform)
```
Parameter | Type | Description
--------- | ---- | -----------
`homebridge` | class | A reference to the homebridge [`API`](https://github.com/nfarina/homebridge/blob/master/lib/api.js).
`packageJson` | object | The contents of the plugin's `package.json` file.
`name` | string | Platform name (as used in `config.json`).
`Platform` | `LibPlatform` | A reference to the platform constructor.

### Events
`LibPlatform` handles the following events from homebridge (and NodeJS):

Event | Parameters | Description
----- | ---------- | -----------
`didFinishLaunching` | | Emitted by homebridge when initialisation is done.
`exit` | `status` | Emitted by NodeJS when exiting.
`uncaughtException` | `error` | Emitted by NodeJS.