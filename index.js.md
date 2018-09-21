# `index.js`
A plugin, `MyPlatform`, based on homebridge-lib needs an `index.js` with the following code to load the plugin:
```javascript
const MyPlatform = require('./lib/MyPlatform');
const packageJson = require('./package.json');

// Called by homebridge when loading the plugin from /usr/lib/node_modules.
module.exports = function(homebridge) {
  MyPlatform.loadPlatform(homebridge, packageJson, 'MyName', MyPlatform);
};
```
Note that `MyName` is the platform name used in `config.json`:

```json
{
  "platforms": [
    {
      "platform": "MyName"
    }
  ]
}
```
