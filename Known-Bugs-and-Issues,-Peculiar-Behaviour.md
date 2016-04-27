# Known Bugs
* First selecting "Connect to Bletooth", return to start menu, and select "Connect to Bluetooth LE" causes Bluetooth LE plugin to fail. This lead to no devices listed as found. Reason unknown. Manually close app resolves problem.

# Known Issues

## Mouse Events
The app is designed to run on mobile devices without a mouse. Touch events are interpreted as mouse events. A simple touch is generally interpreted as a mouse click. Similarities and differences to normal Processing code includes use of mouseX and mouseY for current location, pmouseX and pmouseY for previous location. Also it is worth noting this behaviour of event callbacks:

### mouseDragged()
Called when moving finger across screen. Is not called on simple tap.

### mouseMoved()
Only called when placing finger on screen, before you move it. Moving finger after initial touch will cause a mouseDragged() event.

### mouseDragged(MouseEvent e) / mouseMoved(MouseEvent e) / mouseClicked(MouseEvent e) etc.
The methods are called, but the event is an undefined object. Referencing it would cause an exception. Therefore you are adviced to use the method calls without the argument.

# Peculiar Behaviour

## Numbers
The app uses Processing.js to interpret the sketch. This means that different types of numbers do not exists. Therefore if your code is dependent on using integers, explicit casting is neccessary.
    int(number)

## Images
The app uses a asyncrounous file model, while Processings' model is synchrounous. So image loading is different by nature. Also, referencing images by relative paths does not work, as this would presume the image existed within the framework of the app itself. So you must use absolute paths to reference an image. You are recommended to use a pattern as this:

    String imageURL = "http://folk.ntnu.no/USERNAME/PATH";
    PImage im;
    void setup() {
      loadImage(imageURL);
    }
    void draw() {
      background(0);
      image(im, 0, 0);
    }