The XiBot Router (xibrt.py) must be the first component to be invoked. All XiBot compatible components connect to the Router's well know IP address and subscriber and publisher ports.

After download and unzipping the code
xirbt.py may be found at:

`
xibot-master/router/xir
`

**Running On The Same Computer As The Router**

Go to the _xibot-master/gui/xitk_ directory and type:

`
python3 xitk.py
`

or

`
python xitk.py
`

You should a banner announcing the IP address of the router it will try to connect to. It should match the address announced when xirt was invoked.

To start the router, open a command window and type:

`
xirt
`

You should see a screen similar to this.

![](https://github.com/MrYsLab/xibot/blob/master/documentation/images/xibrt.png)

For XiBot, ignore the statements about the port_map. **DO NOT CHANGE THS FILE!**  It will not harm anything, but the XiBot components do not use this file.

Next, start the [GUI](https://github.com/MrYsLab/xibot/wiki/Running-the-GUI).
