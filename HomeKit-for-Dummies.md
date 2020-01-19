HomeKit is Apple's ecosystem for home automation.
In essence, HomeKit is a database on your Apple device, that keeps the configuration and state of your home.
This database interacts with home automation devices (_accessories_ in HomeKit speak) over WiFi or Bluetooth Low Energy (BTLE), using the [HomeKit Accessory Protocol (HAP)](https://developer.apple.com/support/homekit-accessory-protocol).
Users interact with HomeKit through Siri and/or through HomeKit apps, like Apple's [Home](https://www.apple.com/ios/home) app.
These HomeKit apps use the [HomeKit Framework](https://developer.apple.com/documentation/homekit) to interact with the HomeKit database.
The HomeKit database is synchronised between your Apple devices over iCloud, using a protocol that hasn't been published.

### Bonjour
The HAP protocol is based on [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) and [Bonjour](https://en.wikipedia.org/wiki/Bonjour_(software)).
In essence, each HomeKit accessory provides a secure web server, which is announced over Bonjour.
The HomeKit database uses these Bonjour announcements to discover the accessory.
Use the `hap` command-line utility included in homebride-lib to see these announcements.

Bonjour is based on multicast DNS, which only works on the local network.
HomeKit accessories cannot be reached remotely, not even through a VPN connection.
To interact remotely with your home, you need to setup a [Home Hub](https://support.apple.com/en-us/HT207057).
The HomeKit database on your remote device connects over iCloud to the HomeKit database on your local Home Hub, which in turn connects to the local accessories.


The HomeKit Framework only runs on secure Apple devices (iOS, iPadOS, tvOS, watchOS, and with the recent releases, macOS).