# homebridge-lib


The homebridge-lib library provides a number of abstract superclasses, for a homebridge platform plugin, and for delegates of a HomeKit accessory, a HomeKit service, and a HomeKit characteristic:

Abstract Class                           | Extends        | Delegate for        | HomeKit
---------------------------------------- | -------------- | ------------------- | -------------
[`LibPlatform`](LibPlatform)             | `LibObject`    | --                  | --
[`LibAccessory`](LibAccessory)           | `LibObject`    | `PlatformAccessory` | accessory
[`LibService`](LibService)               | `LibObject`    | `Service`           | service
[`LibCharacteristic`](LibCharacteristic) | `LibObject`    | `Characteristic`    | characteristic
[`LibObject`](LibObject)                 | `EventEmitter` | --                  | --

A homebridge plugin based on homebridge-lib extends these classes, providing the device-specific logic.

A homebridge plugin, `MyPlatform`, based on homebridge-lib consists of the following files:

File                   | Description
---------------------- | -----------
[`index.js`](index.js) | Load the plugin.
`package.json` | Standard `npm` package definition as needed for any plugin.
[`lib/MyPlatform.js`](platform.js) | Initialise the plugin, discover devices.
[`lib/MyAccessory.js`](accessory.js) | Expose device as HomeKit accessory, discover resources per device.
[`lib/MyService.js`](service.js) | Expose device resource as HomeKit service, discover attributes.
[`lib/MyCharacteristic.js`](characteristic.js) | Expose resource attribute as HomeKit characteristic.

## Helper Classes

The homebridge-lib library also provides a number of helper classes, to support plugins:

Helper class                               | Description
------------------------------------------ | ------------------
[`CustomHomeKitTypes`](CustomHomeKitTypes) | Abstract superclass for custom HomeKit services and characteristics.
[`EveHomeKitTypes`](EveHomeKitTypes)       | Custom HomeKit services and characteristics used by the [Eve](https://www.evehome.com/en/eve-app) app. <br>Extends `CustomHomeKitTypes`.
[`JsonFormatter`](JsonFormatter)           | JSON formatter.
[`MyHomeKitTypes`](MyHomeKitTypes)         | My own collection of custom HomeKit services and characteristics. <br>Extends `CustomHomeKitTypes`.
[`OptionParser`](OptionParser)             | Parser for an `options` object (and other parameters, like `config.json`).
[`RestClient`](RestClient)                 | REST API client connection.
[`UpnpMonitor`](UpnpMonitor)               | UPnP monitor.
