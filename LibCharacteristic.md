`LibCharacteristic` is an abstract superclass that handles the interaction with a HAP-NodeJS [`Characteristic`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js) for a homebridge dynamic platform plugin.  An actual homebridge platform plugin creates, per attribute type to be exposed to HomeKit, a subclass of `LibCharacteristic`, to handle the interaction with the resource.

`LibCharacteristic` extends [`LibObject`](LibObject), which extends [`EventEmitter`](https://nodejs.org/dist/latest-v6.x/docs/api/events.html#events_class_eventemitter).

## Plugin Interface
This section describes the public properties, methods, and events `LibCharacteristic` exposes to an actual homebridge platform plugin.

### Properties
`LibCharacteristic` provides the following public properties:

Property | Set | Type | Description
-------- | --- | ---- | -----------
`Accessory` | | class | [`Accessory`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Accessory.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Characteristic` | | class | [`Characteristic`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Characteristic.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`Service` | | class | [`Service`](https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/Service.js) from [HAP-NodeJS](https://github.com/KhaosT/HAP-NodeJS).
`name` | Y | string | Service name. <br>Exposed as `Name`.
`platform` | | `LibPlatform` | Reference to the platform plugin.
`storagePath` | | string | Path for homebridge user files. <br>Typically `~/.homebridge`.
