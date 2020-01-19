HomeKit is Apple's ecosystem for home automation.
In essence, HomeKit is a database on your Apple device, that keeps the configuration and state of your home.
This database interacts with home automation devices (_accessories_ in HomeKit speak) over WiFi or Bluetooth Low Energy (BTLE), using the [HomeKit Accessory Protocol (HAP)](https://developer.apple.com/support/homekit-accessory-protocol).
Users interact with HomeKit through Siri and/or through HomeKit apps, like Apple's [Home](https://www.apple.com/ios/home) app.
These HomeKit apps use the [HomeKit Framework](https://developer.apple.com/documentation/homekit) to interact with the HomeKit database.
The HomeKit database is synchronised between your Apple devices over iCloud.

The HAP protocol is based on [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) and [Bonjour](https://en.wikipedia.org/wiki/Bonjour_(software)).
In essence, each HomeKit accessory provides a secure web server, which is announced over Bonjour.
The HomeKit database uses Bonjour to discover the accessory.
The `hap` command-line utility included in homebride-lib lists these announcements.