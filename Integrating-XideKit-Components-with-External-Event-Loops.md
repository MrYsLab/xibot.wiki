XideKit encapsulates and uses the ZeroMQ event loop for sending and receiving messages. It may be necessary to integrate this functionality with external event loops, such as the tkinter mainloop in the case of the GUI, or the Python asyncio event loop, in the case of the RedBot Controller. Integrating multiple event loops can lead to a deadly embrace condition, locking up the system.

The following is a discussion of how XiBot integrated with both the tkinter mainloop and the asyncio eventloop.

**Integrating With The tkinter mainloop**

**Inegrating With The asycnio eventloop**

