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

The GUI consists of 3 panels. On the left is the _sensors panel_, the center is the _motor control_ panel and right is the _actuator and options selection_ panel.