The XiBot GUI is called xitk. After downloading and unzipping the [XiBot distribution](https://github.com/MrYsLab/xibot/wiki/Installing-XiBot), xitk.py may be found at:

`
xibot-master/gui/xitk
`

To see the command line options for xitk, use the -h command line option:
```
$ ./xitk.py -h
usage: xitk.py [-h] [-r ROUTER_IP_ADDRESS]

optional arguments:
  -h, --help            show this help message and exit
  -r ROUTER_IP_ADDRESS  Router IP Address
```

###**Running On The Same Computer As The Router**

Go to the _xibot-master/gui/xitk_ directory, open a command window and type:

`
python3 xitk.py
`

or

`
python xitk.py
`

or if xitk.py is executable

`
./xitk.py
`

You should see a banner announcing the IP address of the router it will try to connect to. It should match the address announced when xibrt was invoked.

![](https://github.com/MrYsLab/xibot/blob/master/documentation/images/xitk2.png)

The GUI should appear on your screen.

![](https://github.com/MrYsLab/xibot/blob/master/documentation/images/xitk.png)


Proceed to invoking the [RedBot Controller](https://github.com/MrYsLab/xibot/wiki/Running-the-RedBot-Controller).

###**Running The GUI On A Different Computer Than The Router**

To run the GUI on a computer that is different from the router, you will need to tell the GUI to use the router's IP address. To do so, add the IP address of the router to the command using "-r" command line option. 

In this example, the router is running on a computer at 192.168.2.182. 

`
./xitk.py -r 192.168.2.182
`

![](https://github.com/MrYsLab/xibot/blob/master/documentation/images/xitk3.png)

Again the GUI should appear. 

Proceed to invoking the [RedBot Controller](https://github.com/MrYsLab/xibot/wiki/Running-the-RedBot-Controller).

![](https://github.com/MrYsLab/xibot/blob/master/documentation/images/xitk.png)

###**The GUI Controls**

The GUI consists of 3 panels. On the left is the _sensors panel_, the center is the _robot motion control_ panel and the right is the _actuator and options selection_ panel.

### _**The Sensors Panel**_

_**Encoder Counts and Reset Button**_

This section will display the current number of encoder counts for each wheel. The counts may be reset to zero by pressing the _Reset Encoder Counters_ button. If the _Encoder Stop Options_ is enabled on the right panel, the count is reset to zero. 

_**Push Button State**_

This field displays the current state of the on-board push button.


_**Front Bumper States**_

The current state of each bumper is displayed.

_**Accelerometer Values**_

The accelerometer section displays:

* _Accelerometer Bump Detection State_
  * After a bump event, the state is automatically reset after 1 second.
* _Robot Orientation_
  * Flat, Tilt Up, Tilt Down, Tilt Left, Tilt Right
* _X, Y and Z Axis Values_
  * Expressed as raw values, angular values or values in Gs.
* _Axis Units Display Selection_
  * Select the _Display Units_ for the axis values using this control.

_**Line Follower Values**_

The value for each of the 3 line sensors is displayed. The values range from 0 to 1023.

### _**The Robot Motion Control Panel**_

_**Direction Push Buttons**_

* _Motion Buttons_
  * The robot will move in the selected direction as long as the button is pressed. When a button is released the robot will brake using the _Stop Type_ selected on the right hand panel. Forward and reverse speeds are controlled by a single speed slider, and turning speeds are controlled by a separate slider.
* The Stop Button
  * Apply the selected Stop Type (right hand panel) to the motors.

Keyboard keypresses may be used instead of the on-screen buttons. A key legend is provided in the lower right portion of the GUI.

**NOTE: Depending on motor speed and other factors, the wheels may continue to spin after brakes are applied. The encoder counts will increase until the motors fully stop turning**

_**Motor Speed Controls**_

A separate slider is provided for straight line motion (forward and reverse) and turning motion (left, right and spin).

### _**The Actuator and Options Selection Panel**_

_**Robot ID Selector**_

This control selects the ID of the current robot associated with the GUI.

_**Stop Type Selector**_

Stop type can either be _coast_ or _full brake_.

_**Encoder/Stop Option Selector**_

The encoder/stop option allows one to select a maximum number of encoder ticks to be reached before the motors are automatically braked. When either motor achieves the value set, the brakes are applied. Because of hysterisis, after braking, the number of ticks displayed in the encoder counts section may exceed the number selected.

This acts as a _one-shot_ and the option will need to be rearmed for repeated use.

_**Board LED Toggle**_

This button toggle the board LED on and off.

_**Tone Configuration and Play Tone Button**_

Select the _tone frequency_ (in Hz) and _duration_ (milliseconds) and then press the _Play Tone button_ to hear a tone.