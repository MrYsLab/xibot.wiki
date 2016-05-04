The Xideco Router must be the first component to be invoked when using XiBot or any other Xideco based application. All Xideco/XideKit compatible components connect to the Router's well know IP address and subscriber and publisher ports.

The Xideco Router is an application that installed with the Xideco distribution. It has no command line options.

To start the router, open a command window and type:

`
xirt
`

You should see a screen similar to this.

![](https://github.com/MrYsLab/xibot/blob/master/documentation/images/xirt.png)

Next, start the GUI.

For XiBot, ignore the statements about the port_map. **DO NOT CHANGE THS FILE!**  It will not harm anything, but the XiBot components do not use this file.

If all three XiBot components are run on the same machine, each will detect the IP address

