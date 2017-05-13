The homebridge-lib library provides a number of abstract superclasses, that act as delegate for homebridge platform plugins and for HomeKit accessories, services, and characteristics:

Abstract Class                           | Extends        | Delegate for        | HomeKit
---------------------------------------- | -------------- | ------------------- | -------------
[`LibPlatform`](LibPlatform)             | `LibObject`    | --                  | --
[`LibAccessory`](LibAccessory)           | `LibObject`    | `PlatformAccessory` | accessory
[`LibService`](LibService)               | `LibObject`    | `Service`           | service
[`LibCharacteristic`](LibCharacteristic) | `LibObject`    | `Characteristic`    | characteristic
[`LibObject`](LibObject)                 | `EventEmitter` | --                  | --

A homebridge plugin based on homebridge-lib extends these classes, providing the device-specific logic.

A homebridge plugin based on homebridge-lib consists of the following files:

File                   | Description
---------------------- | -----------
[`index.js`](index_js) | Loading the plugin.
`package.json` | Standard `npm` package definition as needed for any plugin.
[`lib/MyPlatform.js`](platform_js) | Initialising the plugin, device discovery, managing the collection of accessories.
[`lib/MyAccessory.js`](accessory_js) | Creating a Homekit accessory for each device, resource discovery,  and discovering the device's resources or endpoints.
[`lib/MyService.js`](service_js) | Creating a HomeKit service for a resource and discovering attributes.
[`lib/MyCharacteristic.js`](characteristic_js) | Creating a HomeKit characteristic for an attribute.
