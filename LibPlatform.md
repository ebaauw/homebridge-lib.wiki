`LibPlatform` is an abstract superclass that handles the interaction with homebridge for a dynamic platform plugin.  An actual homebridge plugin creates a (final) subclass of `LibPlatform`, extending it to handle the interaction with the devices exposed to HomeKit.

`LibPlatform` provides the following attributes:

