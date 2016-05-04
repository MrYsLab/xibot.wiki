**_FirmataPlusRB_and FirmataPlusRBPixy_** are custom enhanced versions of StandardFirmata
They providea support for:

1. Wheel Encoder Support
1. Accelerometer Support
1. Piezo tone generation.
1. Motor Control.
1. Mechanical bumper monitoring.
1. Line Follower monitoring.
1. And FirmataPlusRBPixy supports the Pixy camera.


They are distributed in a zip file. You can directly download them [here](https://github.com/MrYsLab/pymata-aio/blob/master/FirmataPlus/libraries.zip). Click on the "view raw" button to download.

Open the Arduino IDE and select File/Preferences to determine your _sketchbook_ location. 

Close the Arduino IDE and extract the libraries.zip file into the sketchbook location directory.

Plug the RedBot Controller board into your computer using the USB cable.

Re-open the Arduino IDE. Select "Arduino Uno" from the Tools/Boards/Board Manager.

![standardfirmata](https://github.com/MrYsLab/rb4s/blob/gh-pages/images/uno_ide.png)

From the Tools/Port menu, select the port for the RedBot Controller.

Select File/Examples/FirmataPlusRB/FiramataPlusRB, or File/Examples/FirmataPlusRBPixy/FiramataPlusRBPixy for [Pixy](http://charmedlabs.com/default/pixy-cmucam5/) support, and upload to your RedBot Controller Board

![standardfirmata](https://github.com/MrYsLab/rb4s/blob/gh-pages/images/firmataPlusRB.png)
