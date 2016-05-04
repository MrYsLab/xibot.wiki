XideKit encapsulates and uses the ZeroMQ event loop for sending and receiving messages. It may be necessary to integrate this functionality with external event loops, such as the tkinter mainloop in the case of the GUI, or the Python asyncio event loop, in the case of the RedBot Controller. Integrating multiple event loops can lead to a deadly embrace condition, locking up the system.

The following is a discussion of how XiBot integrated with both the tkinter mainloop and the asyncio eventloop.

**Integrating With The tkinter mainloop**

The tkinter mainloop is fully blocking, but there is a method that tkinter provides, called _root.after_ that allows the user to interrupt the mainloop in a specified number of milliseconds. 

Let's look at some code at the end of the __init__ method for xitk

```

        self.root.after(5, self.get_message)

        self.root.mainloop()
```


Just before we call the mainloop, we issue a call to root.after that calls the user provided method, _get_message_.

The first parameter of after is the number of milliseconds to wait before interrupting the mainloop and then calling the method specified as the second parameter.

Here is the code for the get_message method:


```
    def get_message(self):
        """
        This method is called from the tkevent loop "after" call. It will poll for new zeromq messages
        :return:
        """
        try:
            data = self.subscriber.recv_multipart(zmq.NOBLOCK)
            self.incoming_message_processing(data[0].decode(), umsgpack.unpackb(data[1]))
            time.sleep(.001)
            self.root.after(1, self.get_message)

        except zmq.error.Again:
            try:
                time.sleep(.001)
                self.root.after(1, self.get_message)

            except KeyboardInterrupt:
                self.root.destroy()
                self.publisher.close()
                self.subscriber.close()
                self.context.term()
                sys.exit(0)
        except KeyboardInterrupt:
            self.root.destroy()
            self.publisher.close()
            self.subscriber.close()
            self.context.term()
            sys.exit(0)
```

The get_message method issues a ZeroMQ call to check if there any messages available. If there are none, ZeroMQ raises an Again exception. The exception handler re-arms the _after_ method to try again in 1 ms. 

If a message is available, the message is decoded and then processed. When that is complete _after_ is again rearmed. 

Both the tkinter eventloop and the ZeroMQ event loops are being satisfied in a synchronized fashion, allowing both to coexist.


**Integrating With The asycnio eventloop**

To satisfy both the asyncio eventloop and the ZeroMQ event loop, we need to convert the ZeroMQ _recv_multipart_
into a non-blocking asyncio compatible call. To this we need to wrap _recv_multipart_ in an _asyncio future_. 