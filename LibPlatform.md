# `LibPlatform`
`LibPlatform` is an abstract superclass that handles the generic functionality of a homebridge dynamic platform plugin.  An actual plugin creates a (final) subclass of `LibPlatform`, extending it to discover the devices to be exposed to HomeKit.

`LibPlatform` extends [`LibObject`](LibObject), which extends [`EventEmitter`](https://nodejs.org/dist/latest-v8.x/docs/api/events.html#events_class_eventemitter).

`LibPlatform` provides the following features to a platform plugin:
- Check the versions of NodeJS and homebridge;
- Check whether a newer version of the plugin has been published to the NPM registry;
- Handle the administration of the bridged HomeKit accessories exposed by the plugin through homebridge;
- Persist HomeKit accessories across homebridge restarts;
- Support for device polling;
- Support for UPnP device discovery;
- Support for logging and error handling;
- Access to standard and custom HomeKit services and characteristics.

To use `LibPlatform`, create a [`lib/MyPlatform.js`](platform.js) module that exposes your platform class as a subclass of `LibPlatform`.

## Plugin Interface
This section describes the public properties, methods, and events `LibPlatform` exposes to an actual homebridge platform plugin.

### Properties
`LibPlatform` provides the following public properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
[`Accessory`](LibObject#propertyaccessory) | | map | Provides access to HomeKit accessories.
[`Characteristic`](LibObject#propertycharacteristic) | | map | Provides access to standard and custom HomeKit characteristics.
[`Service`](LibObject#propertyservice) | | map | Provides my custom Services and Characteristics, see [`MyHomeKitTypes`](MyHomeKitTypes).
`name` | Y | string | Name to be prepended to messages issued by `debug()`, `error()`, `fatal()`, `log()`, and `warn()` methods.
`platform` | | [`LibPlatform`](LibPlatform) | Reference to the platform plugin.


### Methods
`LibPlatform` provides the following public methods:

Method | Modifier | Description
------ | -------- | -----------
[`debug()`](LibObject#methoddebug) | final | Writes a formatted debug message to homebridge's standard output, when homebridge was started with `-D`.
[`emit()`](LibObject#methodemit) | final | Safely emits an event, catching any errors.
[`error()`](LibObject#methoderror) | final | Writes a formatted error message to homebridge's standard error.
[`fatal()`](LibObject#methodfatal) | final | Writes a formatted error message to homebridge's standard error and shuts down homebridge.
[`log()`](LibObject#methodlog) | final | Writes a formatted log message to homebridge's standard output.
[`warn()`](LibObject#methodwarn) | final | Writes a formatted warning message to homebridge's standard error.

### Events
`LibPlatform` emits the following events:

Event | Description
----- | -----------
[`accessoryRestored`](#eventaccessoryrestored) | Emitted when an accessory has been restored from persistent storage.
[`accessoryRemoved`](#eventaccessoryremoved) | Emitted when an accessory is removed from homebridge.
[`exit`](#eventexit) | Emitted just before NodeJS exits.
[`heartbeat`](#eventheartbeat) | Emitted every second.
[`shutdown`](#eventshutdown) | Emitted when homebridge is shutting down.
[`upnpDeviceAlive`](#eventupnpdevicealive) | Emitted when the UPnP listener receives an alive message from a UPnP device.
[`upnpDeviceFound`](#eventupnpdevicefound) | Emitted when a UPnP devices responds to the UPnP search request.

#### Event `accessoryRestored`
Emitted when an accessory has been restored from persistent storage.

On receipt of this event, the plugin should re-create the accessory delegate.

Parameter | Type | Description
--------- | ---- | -----------
`name`    | string | The name of the restored accessory.
`className` | string | The class name of the restored accessory's delegate.  This is a subclass of [`LibAccessory`](LibAccessory).
`id` | string | The unique ID of the restored accessory.
`context` | map | The persisted `context` property of the restored accessory's delegate.

#### Event `accessoryRemoved`
Emitted when an accessory is removed from homebridge.

On receipt of this event, the plugin should cleanup any persistent configuration of the accessory.

Parameter | Type | Description
--------- | ---- | -----------
`name`    | string | The name of the removed accessory.
`className` | string | The class name of the removed accessory's delegate.  This is a subclass of [`LibAccessory`](LibAccessory).
`id` | string | The unique ID of the removed accessory.
`context` | map | The persisted `context` property of the removed accessory's delegate.

#### Event `exit`
Emitted just before NodeJS exits.

Note that only synchronous calls will be executed while handling this event.

#### Event `heartbeat`
Emitted every second.

Parameter | Type | Description
--------- | ---- | -----------
`beat` | number | This sequence number for this heartbeat.

#### Event `shutdown`
Emitted when homebridge is shutting down.

On receipt of this event, the plugin should close any connections, cancel any subscriptions, and flush any persisted storage.

#### Event `upnpDeviceAlive`
Emitted when the UPnP listener receives an alive message from a UPnP device.

On receipt of this event, the plugin could expose the device, if supported and not already exposed.

Parameter | Type | Description
--------- | ---- | -----------
`ipaddress` | string | The IP address of the device.
`obj` | map | The `ssdp:alive` message sent by the device.

#### Event `upnpDeviceFound`
Emitted when a UPnP devices responds to the UPnP search request.

On receipt of this event, the plugin could expose the device, if supported and not already exposed.

Parameter | Type | Description
--------- | ---- | -----------
`ipaddress ` | string | The IP address of the device.
`obj` | map | The response the device sent to the UPnP search request.

## Homebridge Interface
`LibPlatform` uses the following methods and events to interact with homebridge.

### Methods
`LibPlatform` provides the following public methods to homebridge:

Method | Modifier | Description
------ | -------- | -----------
[`configureAccessory()`](#configureaccessory) | final | Called by homebridge after restoring an accessory from persistent storage.
[`constructor()`](#constructor) | | Called by homebridge to initialise the platform plugin.
[`loadPlatform()`](#loadplatform) | final | Called by homebridge (through `index.js`) to load the platform plugin.

#### Method `configureAccessory()`
Called by homebridge after restoring an accessory from persistent storage.
```javascript
configureAccessory (accessory)
```
Parameter | Type | Description
--------- | ---- | -----------
`accessory` | `PlatformAccessory` | A reference to the restored accessory.

#### `constructor()`
Called by homebridge to initialise the platform plugin.
```javascript
constructor (log, configJson, homebridge)
```
Parameter | Type | Description
--------- | ---- | -----------
`log` | [`Logger`](https://github.com/nfarina/homebridge/blob/master/lib/logger.js) | A reference to the logger homebridge created for the plugin.
`config` | map | The `config.json` map corresponding to this plugin.  This is the map in the `platforms` array whose `name` value matches the platform name passed to `loadPlatform()`.
`homebridge` | class | A reference to the homebridge [`API`](https://github.com/nfarina/homebridge/blob/master/lib/api.js).

#### Static method `loadPlatform()`
Called by homebridge (through `index.js`) to load the platform plugin.
```javascript
static loadPlatform (homebridge, packageJson, name, Platform)
```
Parameter | Type | Description
--------- | ---- | -----------
`homebridge` | class | A reference to the homebridge [`API`](https://github.com/nfarina/homebridge/blob/master/lib/api.js).
`packageJson` | map | The contents of the plugin's `package.json` file.
`name` | string | Platform name (as used in `config.json`).
`Platform` | class | A reference to the platform plugin class, which is a subclass of `LibPlatform`.

### Events
`LibPlatform` handles the following events from homebridge and NodeJS:

Event | Parameters | Description
----- | ---------- | -----------
`didFinishLaunching` | | Emitted by homebridge when initialisation is done.
`exit` | `status` | Emitted by NodeJS when exiting.
`shutdown` | | Emitted by homebridge when shutting down.
`uncaughtException` | `error` | Emitted by NodeJS when it encounters an unhandled error.
