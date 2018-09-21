# `lib/MyPlatform.js`
To use `LibPlatform`, create a `lib/MyPlatform.js` module that exposes your platform class as a subclass of `LibPlatform`:
```javascript
const homebridgeLib = require('homebridge-lib')

// Called by homebridge when initialising the plugin from config.json.
module.exports = class MyPlatform extends homebridgeLib.LibPlatform {
  constructor(log, configJson, homebridge) {
    super(log, configJson, homebridge)
    // Setup MyPlatform.
  }
}
```

### Parse `config.json`
Use [`OptionParser`](OptionParser) to parse and validate your plugin's settings in `config.json`.  In the example below, `myKey` is a mandatory, non-empty string, and `timeout` is an integer between 1 and 60, which defaults to 5:
```javascript
module.exports = class MyPlatform extends homebridgeLib.LibPlatform {
  constructor(log, configJson, homebridge) {
    super(log, configJson, homebridge)

    // Object to collect parameters from config.json.
    this.config = {
      name: 'MyName',
      timeout: 5
    }
    // Setup OptionParser instance to parse config.json settings into this.config.
    const optionParser = new homebridgeLib.OptionParser(this.config, true)
    optionParser.stringKey('myKey', true)
    optionParser.stringKey('name')
    optionParser.stringKey('platform')
    optionParser.intKey('timeout', 1, 60)
    optionParser.on('usageError', (message) => {
      // Issue warning messages for ignored entries.
      this.warn('config.json: %s', message)
    })
    try {
      optionParser.parse(configJson)
      if (this.config.myKey == null) {
        throw new Error('config.json: myKey missing')
      }
    } catch (error) {
      this.fatal(error)
    }
  }
}
```

Note that quitting homebridge when `myKey` is missing might be a but harsh.  It would be better to issue an error message and disable the plugin, allowing homebridge to continue with the other plugins.

### Restore Accessories
During startup, homebridge restores the previously exposed HomeKit accessories from persistent storage, including their associated services and characteristics.  However, the corresponding delegates are not restored and need to be re-created by your plugin.

For each accessory restored, `LibPlatform` issues an `accessoryRestored` event.  Your plugin needs to provide a listener to re-create the accessory delegate on this event:
```javascript
const MyAccessory = require('./MyAccessory')

module.exports = class MyPlatform extends homebridgeLib.LibPlatform {
  constructor(log, configJson, homebridge) {
    super(log, configJson, homebridge)
    this.accessoryDelegates = {}
    this.on('accessoryRestored', (className, context) => {
      const AccessoryDelete = require('./' + className)
      this.accessoryDelegates[context.id] = new AccessoryDelete(this, context)
    })
  }
}
```

Note that there's no need to `try` / `catch` the code in the listener, as `LibPlatform` uses safe `emit()`.

### Cleanup Accessories
Before uninstalling your plugin, the accessories it exposed need to be removed from persistent storage.  `LibPlatform` does this automatically, when your plugin is no longer included in homebridge's config.json.  It will issue an `accessoryRemoved` event for each removed accessory.  Your plugin might provide a listener to this event, if it needs to do additional cleanup:
```javascript
    this.on('accessoryRemoved', (className, context) => {
      // Cleanup
    })
```


### Device Polling
After homebridge has started, `LibPlatform` emits a `heartbeat` event every second, passing the sequence number of the heartbeat event.  To receive the heartbeat, simply add a listener to the `heartbeat` event in your platform constructor:
```javascript
class MyPlatform extends LibPlatform {
  constructor(log, configJson, homebridge) {
    super(log, configJson, homebridge)
    // Setup MyPlatform.
    this.on('heartbeat', (beat) => {
      if (beat % 10 === 0) {
        // Poll devices every 10 seconds.
      }
    })
  }
}
```

By using a variable instead of a hard-coded constant, the polling rate can be changed at runtime.  By exposing this variable as a characteristic, the rate can even be set from HomeKit, see [homebridge-hue](https://github.com/ebaauw/homebridge-hue) as an example.

If your plugin needs to do some additional setup after homebridge has started, add a on-time listener to the `heartbeat` event:
```javascript
    this.once('heartbeat', (beat) => {
      //
    })
```

### UPnP Device Discovery
When Universal Plug and Play device discovery is enabled, `LibPlatform` listens for UPnP _alive_ messages.  It issues a `upnpDeviceAlive` event on each message received.  It's up to the plugin to check whether the device is already known.
To enable UPnP device discovery, simply add a listener to the `upnpDeviceAlive` event in your platform constructor:

```javascript
class MyPlatform extends LibPlatform {
  constructor(log, configJson, homebridge) {
    super(log, configJson, homebridge)
    // Setup MyPlatform.
    // Enable UPnP listener
    this.on('upnpDeviceAlive', (ipaddress, response) => {
      // Setup the device.
    })
  }
}
```

 ItOn startup, it issues a UPnP device discovery request and listens for the responses.  For any new root device found, homebridge-lib issues a `upnpDeviceFound` event, passing the device's IP address and the contents of alive message or the discovery response.  
To enable UPnP device discovery, simply add a listener to the `upnpDeviceFound` event in your platform constructor:

```javascript
class MyPlatform extends LibPlatform {
  constructor(log, configJson, homebridge) {
    super(log, configJson, homebridge)
    // Setup MyPlatform.
    // Enable UPnP listener
    this.on('upnpDeviceAlive', (ipaddress, response) => {
      // Setup the device.
    })
    // Enable UPnP search
    this.on('upnpDeviceFound', (ipaddress, response) => {
      // Setup the device.
    })
  }
}
```
