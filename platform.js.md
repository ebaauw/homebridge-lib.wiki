To use `LibPlatform`, create a `lib/MyPlatform.js` module that exposes your platform class as a subclass of `LibPlatform`:
```javascript
const homebridgeLib = require('homebridge-lib');

// Called by homebridge when initialising the plugin from config.json.
module.exports = class MyPlatform extends homebridgeLib.LibPlatform {
  constructor(log, configJson, homebridge) {
    super(log, configJson, homebridge);
    // Setup MyPlatform.
  }
};
```

Attribute | Description
--------- | -----------
`config` |
`config.maxAccessories` | Maximum number of HomeKit accessories per HomeKit bridge (99).
`config.maxServices` | Maximum number of HomeKit services per HomeKit accessory (99).
`config.name` | The platform name, as specified in `index.js` and used in `config.json`.
`config.packageJson` | The contents of `package.json`.
`homebridge` | The homebridge API object.

Method | Description
------ | -----------
`getAccessory(context)` | Return the previously created or restored `PlatformAccessory` with ID `context.id` or a newly created `PlatformAccessory` from `context`.
`removeAccessory(accessory)` | Remove `PlatformAccessory` `accessory`.

### UPnP Device Discovery
When Universal Plug and Play device discovery is enabled, homebridge-lib listens for UPnP _alive_ messages.  On startup, it issues a UPnP device discovery request and listens for the responses.  For any new root device found, homebridge-lib issues a `upnpDeviceFound` event, passing the device's IP address and the contents of alive message or the discovery response.  
To enable UPnP device discovery, simply add a listener to the `upnpDeviceFound` event in your platform constructor:

```javascript
class MyPlatform extends LibPlatform {
  constructor(log, config, api) {
    super(log, config, api);
    // Setup MyPlatform.
    this.on('upnpDeviceFound', function(ipaddress, response) {
      // Setup the device.
    }.bind(this));
  }
};
```

### Device Polling
When heartbeat is enabled, homebridge-lib emits a `heartbeat` event every second, passing the sequence number of the heartbeat event.  
To enable the heartbeat, simply add a listener to the `heartbeat` event in your platform constructor:
```javascript
class MyPlatform extends LibPlatform {
  constructor(log, config, api) {
    super(log, config, api);
    // Setup devices.
    this.on('heartbeat', function(beat) {
      if (beat % 10 === 0) {
        // Poll devices every 10 seconds.
      }
    }.bind(this));
  }
};
```
By using a variable instead of a hard-coded constant, the heartrate can be changed at runtime.  By exposing this variable as a characteristic, the heartrate can even be set from HomeKit, see [homebridge-hue](https://github.com/ebaauw/homebridge-hue) as an example.
