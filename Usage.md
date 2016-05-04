The XiBot components, that is, the Xideco Router, the GUI and the RedBot controller, may all be run on a single computer or across mulitple computers. These configurations are discussed on the pages for each component.

The Xideco Router is discussed [here](https://github.com/MrYsLab/xibot/wiki/Starting-the-Xideco-Router).

The GUI is discussed [here](https://github.com/MrYsLab/xibot/wiki/Running-the-GUI).

The RedBot Controller is discussed [here](https://github.com/MrYsLab/xibot/wiki/Running-the-RedBot-Controller).

In addition a [message monitor](https://github.com/MrYsLab/xibot/blob/master/utilities/monitor.py) is provided for debug purposes. It subscribes to all Xideco messages published to the network. Its use is totally optional and be invoked any time after the router is started.

Each component is executed in its own command window, and the order of invocation is to first bring up the Xideco Router, followed by the GUI and then the RedBot Controller.