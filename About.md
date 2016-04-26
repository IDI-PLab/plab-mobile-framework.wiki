# Created for
The PLab Mobile Framework is created for educational usage in the course programming lab at [NTNU][1].

The students in this course control an Arduino through a Bluetooth connection with this app. A [Processing][2] sketch created by the students are hosted on NTNU servers, allowing the students to easily create a GUI to control their Arduino.

# Created by
The PLab Mobile Framework is created by students at [NTNU][1] on request of [NTNU][1].

# Technology Used
The project uses [Apache Cordova][3] to build and run on both Android and iOS platforms. Plugins are used to get Bluetooth and Bluetooth LE support.

To display the student created GUI, [Processing.js][4] is used. The development version after 1.4.16 release of this software is used. This version has problems with treatment of touch events, but a workaround with synthesis of mouse events have been included.

[1]: http://www.ntnu.edu "Norwegian University of Science and Technology - NTNU"
[2]: https://processing.org "Processing"
[3]: http://cordova.apache.org "Apache Cordova"
[4]: http://processingjs.org "Processing.js"