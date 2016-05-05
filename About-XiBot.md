XiBot builds upon the [Xideco](https://github.com/MrYsLab/xideco) project, providing a network distributable robot command and control system. It currently consists of 3 major componets, [xitk](https://github.com/MrYsLab/xibot/blob/master/gui/xitk/xitk.py), the tkinter GUI, and [xirb](https://github.com/MrYsLab/xibot/blob/master/redbot/xirb.py), the RedBot robot controller, and the [XiBot Router](https://github.com/MrYsLab/xibot/blob/master/router/xibrt.py). 

XiBot can be configured so that all of its components can reside and run on a single computer, or they may be placed on separate computers. When a future planned Android based GUI becomes available, this multi-computer configuration will come into play.

Both xitk and xirb are derived from the [XideKit](https://github.com/MrYsLab/xideco/blob/master/xideco/xidekit/xidekit.py) class.

XideKit encapsulates both [ZeroMQ](http://zeromq.org/) and [MessagePack](http://msgpack.org/index.html), simplifying the design and implementation of both xitk and xirb. ZeroMQ provides the publish/subscribe network transport mechanism allowing for the distribution of MessagePack command and telemetry protocol messages over a LAN. XideKit encodes and decodes MessagePack messages and seamlessly provides methods to receive and send these messages.

Because ZeroMQ and MessagePack are available for a huge number of computer languages, it is possible to create components written in languages other than Python and have them participate within the system.

For information on Xideco, you can read about its early days [here](http://mryslab.blogspot.com/search/label/IntroXideco).

Additional information can be found on its [Github Wiki](https://github.com/MrYsLab/xideco/wiki).

Note: xibot currently does implement a Scratch based GUI. A Scratch GUI interface, similar to [rb4s](https://github.com/MrYsLab/rb4s) may be implemented sometime in the future. 