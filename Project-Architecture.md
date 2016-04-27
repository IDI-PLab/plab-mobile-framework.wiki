# Revision history
* 2016-04-27: Update file structure description. Update architecture description with updated description of settings, version of Processing.js, and event handle override. Valid for commits to branch 2.1.x. Expected to be merged into master as is, and released as v.2.2.0.
* 2015-08-03: Initial description extended with Processing and Additional Features. Valid for v.2.0.1.
* 2015-07-31: Initial description. Valid for v.2.0.1.

# Main Goal
The main goal for this document is to give an initial description of the architecture of an app. The app in question is named PLab, from the Norwegian name for the course it is made for, "ProgrammeringsLab". The main objective for this app is to present for students a simple way of creating user interfaces (UIs) on their mobile devices for control of Arduinos through Bluetooth or Bluetooth Low Energy.

# Project File Structure
The primary file structure of the project. File structure is descriped as
- folder/file - _description_
  - subfolder/file - _description_

Structure:
- / - _root folder_
  - hooks/ - _Cordova hooks. No changes from default_
  - res/ - _Resources. Contains app icons etc._
  - www/ - _Main app folder_
    - css/ - _CSS definitions folder_
      - plab.css - _All app CSS definitions_
    - img/ - _Inside app images folder_
    - js/ - _App javascript folder_
      - bt-plugins/ - _Bluetooth plugins folder_
        - btle.js - _Bluetooth Low Energy support plugin_
        - bts.js - _Bluetooth serial (SPP) support plugin_
      - processing.js/ - _Processing.js folder_
        - AUTHORS - _Processing.js documentation_
        - CHANGELOG - _Processing.js documentation_
        - LICENCE - _Processing.js documentation_
        - LICENCE-HEADER - _Processing.js documentation_
        - processing.min.js - _Processing.js version used. Currently development version after 1.4.16 release_
      - accelerometer.js - _Support for accessing the device accelerometer_
      - bluetooth.js - _Bluetooth support. Bluetooth plugin API. All bluetooth plugins should only communicate through this for communication functionality. Settings and language are exempt from this rule_
      - eventhandling.js - _Overrides default touch event handling, and synthesise mouse events based on touch events. Due to impossible stopping of default behaviour of events related to checkboxes and their labels, when touch event target is either input or label node, no override occur. This file allow for newer versions of Processing.js to be run_
      - index.js - _Core app. Currently also holds injection object for Processing sketches. The latter may be moved in future release to processingfunc.js or a new file, as it is semantically the top layer of the app_
      - internet.js - _Internet connectivity check code_
      - language.js - _Multi language support. Holds ALL strings used in app UI_
      - plcup.js - _PLCUP support. Implements PLCUP as described in this wiki_
      - processingfunc.js - _Responsible for loading, caching and cleaning up after Processing sketches_
      - settings.js - _API for in-app settings. Store and load settings as key-value pairs. Also work as an observable model in the MVC pattern for stored setting values_
    - lib/ - _App included Processing libraries_
      - InterfacesInc.pde - _Processing interfaces available for user_
    - index.html - _App html. All app initial content here_
  - LICENCE.md - _Project licence_
  - README.md - _Project readme_
  - config.xml - _Project configurations. See [Cordova](https://cordova.apache.org) config explanations for more info_

# Architecture Overview
To get an initial overview of the architecture, we have decided to present it as a layered view.

## Layered View
The architecure of the app can be abstracted as a layered architecture. Every element in each layer can only communicate with other elements in the same layer (communication direction is shown with arrow (->) or no communication (|)), or with elements in the layer directly beneath. When no layer above should communicate directly to an element (actual sub element of other element in same layer), this is indicated as _this_.

Layers:
* (User code)
* API definition | Processing environment
* Phone feature support | Communication support -> _Bluetooth support plugins_
* Core app

Here "User code" refers to the code the user presents to be run in the app.  
"API definition" is the API the app exposes to the user, defined in the `plabPjsBridge` object, located in _index.js_.  
"Processing environment" refers to Processing.js.  
"Phone feature support" refers to accelerometer, vibrator and similar features.  
"Communication support" refers to the `plabBT` object, located in _bluetooth.js_.  
"Bluetooth support plugins" should be seen as a sub-element of "Communication support", and should contain support for different Bluetooth (or possible other communcation ways). Any element here should implement the functionality described by the `plabBTMode` object, located in _bluetooth.js_.  
"Core app" is the basic functionality of the app, in which all other features are dependent.

Below follows a more detailed description on each of these elements.

### Known Exceptions/Faults in Architecture
* API definition `disconnect()` surpasses the layer beneath and communicates directly to the core app.

## Namespace Considerations
The entire project is written in javascript. As of such, all objects have global scope. To avoid namespace cluttering, all functionality and objects are either prefixed with `plab` or placed inside the `plab` object itself.

# Core App
The app has as its main objective to allow for fast development of UIs written in Processing and communicate through Bluetooth or Bluetooth Low Energy with external devices, in particular Arduinos.

To achieve these goals, the app has defined some of its core features, in which all other functionality is dependent on. Here we will treat the most significant ones. Unless otherwise is stated, everything here is located in _index.js_.
* Diplaying different screens with options to the user (`showIntro()`, `showConnect()`, `showUserSelect()`, `showProcessing()`). Running each of these may trigger callback functions, for example disconnecting from Bluetooth device.
* Exposing an API to register setting items, see below.
* Exposing an API to create multi language support, see below.

## Multi Language
The app is originally created for a Norwegian university first year course. Therefore the main language of the app is considered Norwegian. To help students that may not be fluent in Norwegian or other people interested in functionality the app provides, an English translation has been created. An API to get current language strings have been created to support runtime changes in UI.

All language support is located in _language.js_. To supply an additional translation of the app, fill in a meta object an place it in `plabLang.meta` array. The meta information required is: `text-key`, `icon` and `value`. The information is currently only used for check to see if the language is supported, but future releases should use the information in this object to generate the set language button. The current way of adding selection of language is to hard code `plabLangSupport.setLanguage(text-key)` in _index.html_. The translated strings should be filled in in the `plabLang` object, with proper `text-key : translation` pairs.

For a string to be translatable, it must be located in a DOM object with attribute `data-text-key` set to the text key. A DOM object with this attribute should not have any children. Upon translation, any DOM element with this attribute has every text node removed, and a new text node with the translated text is inserted as a child of the given node.

`plabLangSupport` is the API interface to change language and to get current language string.
* `getText(key)` - gets the text with the given key.
* `setLanguage(lang)` - sets the language to the one identified by lang.
* `loadLanguage()` - loads the previous used language (called on app init).
* `updateAll()` - Translates all translatable text available.
* `updateFromNode(node)` - tranlates all translatable text from, but not including the DOM node argument.

## Settings
To get one standardized way of creating elements for the settings menu and storing their values, the `plab.settingsController` has been created. It is the responsibility of this object to build, hide and show the settings screen. It has also the responsibility to store and retrieve values of the settings.

Considering the description above, the name `settingsController` may be misleading. In the MVC pattern, this object will in future changes mainly be used as an observable model for settings. However, it does maintain the responsibility of building the settings view, with controllers and listeners to underlying model. Such the name is retained.

The code responsible for treating settings is located in _settings.js_.

To add an additional setting item or group, call `plab.settingsController.addSettingItem(item)`. The structure of the expected item, and which setting types (text/checkbox etc.) that are supported is documented in _settings.js_, directly beneath licence text.

All methods prefixed with `create` are used for building DOM objects internally.

`showSettings()`, `hideSettings()` and `toggleSettings()` can be used to show or hide settings screen.

`addSettingsItem(item)` adds a new item to the menu, as said above.

`addChangeListener(id, listener)` and `removeChangeListener(id, listener)` adds or removes a listener to changes in the value of a setting identified by `id`. The listener signature is `function(id, oldVal, newVal)` where `id` refers to the identifier of the setting being changed, `oldVal` refers to the previous stored value, and `newVal` refers to the new value stored. Change events will only be fired when `oldVal !== newVal`.

`getSettingValue(id)` and `setSettingValue(id, val)` should be used to get or set a setting value externally. When settings change with these calls, a change event is fired.

## Event Overrides
To get Processing.js to work with the use of mouse events in app, overrides of default touch event handling has been written. These overrides is located in `eventhandling.js`.

This file causes touch events to be replaced by synthetic mouse events. Only _one_ touch event is tracked at any given moment. When the target of a touch event is either `<input>` or `<label>`, no override is performed. No override is done here, as it is impossible to override default behaviour on checkboxes. Firing a synthetic mouse event after a touch event (which is consumed before it hits the checkbox or corresponding label), will most likely to toggle state of the checkbox back to its original value. No workaround for this was found, and such behaviour of app is still a bit sluggish as mouse events that trigger changes is delayed about 0.3 seconds after completion of touch event cycle.

The event overrides are placed on the `body` element of the document.

Fields:
- `lastStartTarget` follow the last started touch event. Used to determine if a click event should be created after mouse up has been dispatched.
- `screenStart` stores the location of the last touch start event. Used to determine if a click event should be fired after mouse up has been dispatched.
- `sqMaxDistance` static definition of the squared distance between a touch start and end that can fire a click event.

Functions:

`touchToMouseDispatch` translate a touch event to a mouse event and dispatches it.

`killNonSelfDispatched` is a special listener that has the responsibility to stop all mouse events _not_ synthesised from reaching any elements further down in the DOM. Events targeted to inputs or labels are not considered.

`updateEventOverrideListeners` starts/refreshes all event override functionality.

All functions prefixed `handle` are event handlers corresponding to the touch event they are named after.

# Bluetooth Connection
The app has as a target to allow a user to easily communicate to either a Bluetooth or Bluetooth Low Energy device. As such, a standardized way of communicating with communication devices has been created.

In order to support communications from multiple communication providers, an interface for such devices has been created. A communication controller called `plabBT` located in _bluetooth.js_ has the responsibility to keep track of all such registered implementing proxies (reffered to as "plugin" or "mode"). This controller also has the responsibility to update the DOM with the neccesary elements to select such a plugin.

Every plugin MUST implement every element of the `plabBTMode` prototype which is located and documented in _bluetooth.js_. It is the plugins responsibility to register itself with `plabBT` using the method `addMode(mode)`.

`plabBT` contains methods for selecting mode by id, unset mode (remove all knowledge of previous connections), adding new modes, listing devices available for connections from the current set mode, cancel listing of devices (`stopListDevices`), creation of device descriptors (as used by `plabBT` itself), connecting to a device by id, disconnecting from a device, sending a message to remote device, and registering a callback functions for when messages are received from remote device.

Currently there are two known modes/plugins. One supporting serial over normal Bluetooth (SPP) and one supporting serial over Bluetooth Low Energy. Allthough only Bluetooth implementations are currently known, there is no reason (but practical use cases) for limiting this communication protocol to Bluetooth.

## Bluetooth Plugins
The following plugins/modes are included in the project:

### Bluetooth
Located in _bt-plugins/bts.js_. This plugin give support for normal Bluetooth communication.

It has the peculiar behaviour of lising all paired Bluetooth devices immediately.

Only Android has support for serial over Bluetooth (SPP), and therefore this plugin can (and SHOULD) be REMOVED if building to iOS. On iOS the plugin might support Nordic Semiconductor serial service over Bluetooth Low Energy, but this is already supported by the Bluetooth Low Energy plugin.

### Bluetooth Low Energy
Located in _bt-plugins/btle.js_. This plugin give support for Bluetooth Low Energy communication.

This plugin adds a setting item where you can select Bluetooth Low Energy service for serial communication. This is done to support as many Bluetooth Low Energy devices as possible. The current supported services are:
* Default (FFE0): The service used by HM-10 devices by default.
* Nordic Semiconductor: The service used by Nordic Semiconductor devices for serial communication.

To add additional services, in _btle.js_ modify the `plabAddBT4_0()` function. The following modifications are neccesary:
* Extend `btMode.supportedServices` with a service identified with a descriptive identifier and correct values for service UUID (service), transmit UUID (descriptor) and receive UUID (descriptor).
* Almost at the end, modify where the setting item is added to include your service (the statement `plab.settingsController.addSettingItem(...);`) by filling in an additional option in `options` array.

# Processing
To allow the user to program a simple user interface very fast, Processing has been selected as Graphical User Interface (GUI) language. The Processing language is a derivate from the Java language, and to translate it to browser runnable (javascript) code, Processing.js has been selected. Processing.js version used in app is 1.4.16.  All Processing.js functionality described in this section is located in _processingfunc.js_ unless stated otherwise.

The Processing sketch is drawn to one canvas that exists in the app. The canvas is never replaced.

Adding multiple files as sources is done in _index.js_ through `showAddFile()` and `acceptAddFile()`. The latter has as responisbility to build the additional files complete URL and store it in a list for actual load.

Starting to load a new Processing sketch is issued from _index.js_ `showProcessing()`. This function has responsibility to select between cached and new sources. When loading from new sources, this function reads the main sketch source location and builds its complete URL. It then passes control to `plab.processingFunc.startLoadURLs()`.

`startLoadURLs()` builds an array with file locations, including local `InterfacesInc.pde` as first element, and if specified external library as second element. The array holding these file location is then passed to actual load stage, and a callback to check status of loaded files and processing sketch is started.

To allow for caching of previous sketch, a custom load function has been created. This function is a modified version of Processing.js v.1.4.15 `loadSketchFromSources`, and is named `loadAndCacheSketchFromSources`. This function starts with clearing the cached data, and asynchronous load all files requested. When all files are successfully loaded, their content is concatenated. The concatenated content is then cached and passed to Processing.js for translation.

After Processing.js has loaded the new sketch, the first timeout of callback started by `startLoadURLs()` has the responsibility to inject `plabPjsBridge` from _index.js_ into the running sketch.

# Additional Features
In this section we describe some additional features, and how they are created in the app.

## Internet Connectivity
To allow for a better user experience, the app checks the state of Internet connectivity. The check itself only modifies Internet connectivity status `data-text-key` attribute, asks language support to update this nodes text and changes CSS classes of document. All user interface changes are done through CSS selectors, defined in _plab.css_.

## Vibrate Support
Vibration support is added through a plugin. The plugin claims to follow W3C standards. Calls to vibrate are directly passed on to this plugin.

## Orientation Listening
To allow the user to be aware of orientation of device, html5 `deviceorientation` listening is used directly. _InterfacesInc.pde_ show user accessible data from the generated events.

## Acceleration Listening
To allow the user to be aware of device motion, an acceleration plugin is used. _accelerometer.js_ wraps the functionality of this plugin and has as responsibility to generate listening support for multiple registered listeners.