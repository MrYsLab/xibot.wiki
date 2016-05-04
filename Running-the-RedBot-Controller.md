The XiBot RedBot Controller is called xirb. After downloading and unzipping the [XiBot distribution](https://github.com/MrYsLab/xibot/wiki/Installing-XiBot), xirb.py may be found at:

`
xibot-master/redbot
`


###**Running On The Same Computer As The Router**

Go to the _xibot-master/redbot directory and type:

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

###**Running The GUI On A Different Computer Than The Router**