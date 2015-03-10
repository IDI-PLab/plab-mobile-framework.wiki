# Prerequisites
To build one must have [Apache Cordova][1] installed.

## The Apache Cordova Command Interface
All installation and build details are provided for use of the [Apache Cordova command-line interface](http://cordova.apache.org/docs/en/4.0.0/guide_cli_index.mt.html). Follow the link to read the documentation.

# Installation

## Adding Platforms
Add the platform you wish to build to (iOS or Android).
* `cordova platform add android`
* `cordova platform add ios`

## Dependent Plugins

### Bluetooth LE Support
Depends on plugins [org.apache.cordova.device][3] and
[com.randdusing.bluetoothle][2].

### Bluetooth Support (Android only)
Depends on plugin [com.megster.cordova.bluetoothserial][4]

### Installation of Plugins With Command-Line Interface
In console, type:
* `cordova plugin add org.apache.cordova.device`
* `cordova plugin add https://github.com/randdusing/BluetoothLE`
* `cordova plugin add com.megster.cordova.bluetoothserial`

# Build
Build to one or more platforms
* `cordova build`

## Run on Android Device
* `cordova run android`

[1]: http://cordova.apache.org			"Cordova"
[2]: https://github.com/randdusing/BluetoothLE	"Randdusing BluetoothLE"
[3]: http://plugins.cordova.io/#/package/org.cordova.device	"device"
[4]: http://plugins.cordova.io/#/package/com.megster.cordova.bluetoothserial "Bluetooth serial"