`LibAccessory` is an abstract superclass that handles the interaction with a homebridge `PlatformAccessory` for a homebridge dynamic platform plugin.  The plugin creates a (final) subclass of `LibAccessory` per device type to be exposed to HomeKit, extending each subclass to handle the interaction with the device.

### Attributes
`LibAccessory` provides the following attributes:

Attribute | Type | Getter | Setter | Description
--------- | ---- | ------ | ------ | -----------
`config` | object | `getConfig()` | `setConfig()` | Accessory configuration.  Persisted across homebridge sessions.
`id` | string | `getID()` | `constructor()` | Accessory unique ID.  Exposed as `Serial Number` in the `Accessory Information` service.  The homebridge-lib library uses this to identify the accessory.  The HomeKit accessory UUID is based on this.  It's value must remain constant over time, so use device serial number or or mac address.
`manufacturer` | string | `getManufacturer()` | `constructor()` | Accessory manufacturer.  Exposed as `Manufacturer` in the `Accessory Information` service.
`model` | string | `getModel()` | `constructor()` | Accessory model.  Exposed as `Model` in the Accessory Information service.
`name` | string | `getName()` | `constructor()` <br>`setName()` | Accessory name.  Exposed as `Name` in the `Accessory Information` service.

Any attributes starting with `_` are private to homebridge-lib.  A plugin must not use these.

### Methods
`LibAccessory` provides the following public methods:

Method | Parameters | Modifier | Description
------ | --------- | --- | -----------
`constructor()` | `platform`, `context` | abstract | Initialise an instance of `LibAccessory` for `LibPlatform` `platform` and an accessory specified by `context`.  If a `PlatformAccessory` for `context` was already created or loaded, it is linked to this `LibAccessory` instance.  Otherwise, a `PlatformAccessory` is created from `context`. <br>Extended from `LibObject`.
`debug()` | `msg`, ... | final | Prints a `printf()`-style debug message, when homebridge was started with `-D`. <br>Inherited from `LibObject`.
`error()` | `msg`, ... | final | Inherited from `LibObject`. <br>Prints a `printf()`-style error message.
`getContext()` | `key` | final |
`getID()` | | final | 
`getManufacturer()` | | final | 
`getModel()` | | final | 
`getName()` | | final |
`info()` | `msg`, ... | final | Inherited from `LibObject`. <br>Prints a `printf()`-style information message.
`msg()` | `msg`, ... | final | Inherited from `LibObject`. <br>Returns a `printf()`-style message.
`newError()` | `msg`, ... | final | Returns a newly created `Error`, initialised with a `printf()`-style message.
`setContext()` | `key`, `value` | final | 
`setName()` | `name` | final | Inherited from `libObject`. <br>Sets `name` attribute.
`warning()` | `msg`, ... | final | Inherited from `LibObject`.  <br>Prints a `printf()`-style warning message.

Note that the javascript doesn't support `final` nor `abstract`.  A plugin may not overwrite any method listed as _final_ and must extend all methods listed as _abstract_.  Methods listed as neither final nor abstract may be extended.  Note that the extended method must call `super()` before referring to `this`.

Any methods starting with `_` are private to homebridge-lib.  A plugin must not use these.