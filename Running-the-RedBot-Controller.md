The XiBot RedBot Controller is called xirb. After downloading and unzipping the [XiBot distribution](https://github.com/MrYsLab/xibot/wiki/Installing-XiBot), xirb.py may be found at:

`
xibot-master/redbot
`

To see the command line options for xirb, use the -h command line option:
```
$ ./xirb.py -h
usage: xirb.py [-h] [-a W_IP_ADDR] [-b ROBOT_ID] [-k HANDSHAKE] [-p COMPORT]
               [-r ROUTER_IP_ADDRESS] [-w W_IP_PORT]

optional arguments:
  -h, --help            show this help message and exit
  -a W_IP_ADDR          WiFly IP Address
  -b ROBOT_ID           Values of 1-3
  -k HANDSHAKE          WiFly Handshake string
  -p COMPORT            Arduino COM port - e.g. /dev/ttyACMO or COM3
  -r ROUTER_IP_ADDRESS  Router IP Address
  -w W_IP_PORT          WiFly IP Port

```
###**Running The RedBot Controller On The Same Computer As The Router**

Go to the _xibot-master/redbot directory, open a command window and type:

`
python3 xirb.py
`

or

`
python xirb.py
`

or if xirb.py is executable

`
./xirb.py
`

You should see a banner announcing the IP address of the router it will try to connect to. It should match the address announced when xibrt was invoked. It the connection to the RedBot is successful, the number of pins discovered will be announced.

![](https://github.com/MrYsLab/xibot/blob/master/documentation/images/xirb1.png)

###**Running The RedBot Controller On A Different Computer Than The Router**

To run the RedBot Controller on a computer that is different from the router, you will need to tell the RedBot Controller to use the router's IP address. To do so, add the IP address of the router to the command using "-r" command line option. 

In this example, the router is running on a computer at 192.168.2.182. 

`
./xirb.py -r 192.168.2.182
`

![](https://github.com/MrYsLab/xibot/blob/master/documentation/images/xirb2.png)

