HomeKit is Apple's ecosystem for smart homes.
Despite Apple's marketing focus on the [Home](https://www.apple.com/ios/home/) app, HomeKit is much more.
It consists of four types of components:
- HomeKit daemons, that keep the configuration of the smart home;
- Home hubs, that run automations and allow remote access to accessories;
- HomeKit accessories, the smart devices that make up your smart home.
- HomeKit apps (including Home and Siri), that provide a user interface to the smart home;

## HomeKit Daemon
A HomeKit daemon is the core of HomeKit.
In good Apple tradition, it's completely hidden and locked away from users and developers alike.
The description below is my understanding.

A HomeKit daemon is a system service, `homed`, that runs exclusively on Apple devices.
It is an integral part of iOS, iPadOS, watchOS, tvOS, HomePodOS, and macOS, and cannot be installed separately.

A HomeKit daemon keeps the smart home configuration.
It synchronises this configuration with other HomeKit daemons, on other Apple devices, over iCloud.
It connects to HomeKit apps and HomeKit accessories, over two distinct [APIs](https://developer.apple.com/homekit/):
- For Apps: the [HomeKit framework](https://developer.apple.com/documentation/homekit);
- For Accessories: the [HomeKit Accessory Protocol (HAP)](https://developer.apple.com/homekit/specification/).

HomeKit used to be described as a database.
You could say that the HomeKit daemon is this database, running distributed on multiple Apple devices, using iCloud for synchronisation.

#### Known Issues
- HomeKit daemons of different versions don't always play nicely together.
Best update all devices used with HomeKit at the same time.
- The synchronisation between HomeKit daemons breaks when the configuration becomes too large.
[Allegedly](https://developer.apple.com/forums/thread/64682), it needs to fit a single CloudKit record (of 1MB).
I'm not sure what counts towards this limit, nor whether this limit is per home or per iCloud account.
In practice, the synchronisation tends to break when nearing 200 accessories, well before the hard limit of 1,000 accessories per home.

## Home Hubs
A [Home hub](https://support.apple.com/en-us/HT207057) provides added functionality on top of the HomeKit daemon.
Like the HomeKit daemon, it's completely hidden and locked away from users and developers alike.
The description below is my understanding.

The home hub is an integral part of tvOS, HomePodOS, and iPadOS, and cannot be installed separately.
Only one home hub is active concurrently, other home hubs are on standby.
For reliability, best use an Apple TV that is wired to the local network.
Unfortunately, there's no way to force the active home hub.
HomeKit seems to prefer my HomePod mini over my wired Apple TV 4K.
If you use an iPad, make sure it's connected to power at all times, so the HomeKit daemon doesn't go to sleep.

#### Known Issues
- HomeKit automations won't fire, unless the active home hub has a connection to the accessory triggering the automation.  Typically, this is a direct connection, but it might also be a relayed connection through another HomeKit daemon.  In that case, the automation only fires, when the other daemon is active (i.e. when you have a HomeKit app open on another Apple device).
- Sometimes the synchronisation of new automations to the home hub fails.  In that case, disable the automations, wait a couple of minutes for this change to propagate to the other devices, and then re-enable the automations.
- While it's tempting to use an old iPad as home hub to avoid investing in yet another Apple device, this might cause issues when the old iPad no longer supports the latest iPadOS version.  HomeKit daemons of different versions don't always play nice together.

## HomeKit Accessories
A HomeKit accessory is a smart device that implements the [HomeKit Accessory Protocol (HAP)](https://developer.apple.com/homekit/specification/).
Basically, the accessory provides a HAP server, to which the HomeKit daemon connects,
over the local network (WiFi or wired Ethernet), Thread, or Bluetooth Low Energy (BLE).

#### Known Issues
- Network accessories are located using multicast DNS (mDNS, a.k.a. Bonjour), which uses a local-link multicast address.
So your accessories and Apple devices need to be on the same subnet, unless you setup a mDNS reflector.

### Native Accessories

### Bridge Accessories

### HAP-NodeJS

### Homebridge

### HomeKit Apps
A HomeKit app provides a user interface, so users can interact with the smart home.
A HomeKit app runs exclusively on Apple devices, and connects to the local Apple daemon, using the [HomeKit framework](https://developer.apple.com/documentation/homekit).

Apple bundles the [Home app](https://www.apple.com/ios/home/) with iOS, iPadOS, watchOS, and macOS.
Other HomeKit apps need to be installed through the app store for the device.

#### Home App
Apple's Home app is both the best and the worst HomeKit app in existence.
It provides HomeKit features that aren't available to any other HomeKit apps, like inviting others to the smart home, or handling TV accessories.
It also provides features based on other frameworks, like [AirPlay](https://www.apple.com/airplay/).
However, it only supports a limited set of HomeKit features.

#### Other HomeKit Apps



### Accessory Reachability
The HAP protocol is based on [HTTP](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol) and [Bonjour](https://en.wikipedia.org/wiki/Bonjour_(software)).
In essence, each HomeKit accessory provides a secure web server, which is announced over Bonjour.
The HomeKit database uses these Bonjour announcements to discover the accessory.
Use the `hap` command-line utility included in homebride-lib to see these announcements.

Bonjour is based on multicast DNS, which only works on the local network.
Because of this, HomeKit accessories cannot be accessed remotely, not even through a VPN connection.
To interact remotely with your home, you need to setup a [Home Hub](https://support.apple.com/en-us/HT207057).
The HomeKit database on your remote device connects over iCloud to the HomeKit database on your local Home Hub, which in turn connects to the local accessories.

Most issues with unreachable accessories are caused by the HomeKit database not seeing the accessory's Bonjour announcement.
Consumer-grade routers and switches tend to optimise your network traffic, by only forwarding multicast traffic to interfaces with devices that have actually subscribed to the multicast address.
Best turn off this feature (usually called IGMP snooping).
If your router doesn't allow this (e.g. Fritz!Box devices), make sure all your WiFi access points are connected to the same network interface on your router.

### Home Configuration
HAP only supports interacting with HomeKit accessories.
Other HomeKit objects, likes Rooms, Groups, Scenes, and Automations can only be accessed through the HomeKit API.
This HomeKit API only runs on secure Apple devices (iOS, iPadOS, tvOS, watchOS, and with the recent releases, macOS).