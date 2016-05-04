XideKit encapsulates and uses the ZeroMQ event loop for sending and receiving messages. It may be necessary to integrate this functionality with external event loops, such as the _tkinter mainloop_ in the case of the GUI, or the _Python asyncio event loop_, in the case of the RedBot Controller. Integrating multiple event loops can lead to a deadly embrace condition, locking up the system.

The following is a discussion of how XiBot integrated with both the tkinter mainloop and the asyncio eventloop.

**Integrating With The tkinter mainloop**

The tkinter mainloop is fully blocking, but there is a method that tkinter provides, called _root.after_ that allows the user to interrupt the mainloop in a specified number of milliseconds. 

Let's look at some code at the end of the __init__ method for xitk

```

        self.root.after(5, self.get_message)

        self.root.mainloop()
```


Just before we call the _mainloop_, we issue a call to _root.after_ that calls the user provided method, _get_message_.

The first parameter of after is the number of milliseconds to wait before interrupting the mainloop and then calling the method specified as the second parameter.

Here is the code for the _get_message_ method:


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

The _get_message_ method issues a ZeroMQ call to check if there any messages available. If there are none, ZeroMQ raises an _Again exception_. The exception handler re-arms the _after_ method to try again in 1 ms. 

If a message is available, the message is decoded and then processed. When that is complete _after_ is again rearmed. 

Both the tkinter eventloop and the ZeroMQ event loops are being satisfied and run in a fully cooperative manner.


**Integrating With The asycnio eventloop**

To satisfy both the asyncio eventloop and the ZeroMQ event loop, we need to convert the call to ZeroMQ _recv_multipart_
into a non-blocking asyncio compatible call. To accomplish this we need to wrap _recv_multipart_ in an _asyncio future_. The future waits for some action to occur sometime in the future while allowing the asyncio eventloop to continue processing.

Let's look at some code again.

```
    def receive_loop(self):
        """
        This is the receive loop for zmq messages. It is written as "non-asyncio" so that it can be called
        directly without having to worry about the asyncio event loop.
        :return: Never Returns
        """

        while True:
            # retrieve the next XiBot message
            next_message = self.loop.run_until_complete(self.get_next_message())

            # Process a message when returned
            if next_message:
                self.loop.run_until_complete(self.incoming_message_processing(next_message[0], next_message[1]))

            # retrieve the accelerometer data within this loop
            self.loop.run_until_complete(self.rb_control.get_accel_data())

    async def get_next_message(self):
        """
        This method uses an async future to retrieve the next message from the network.
        :return: If not message is available, None is returned, else the message is returned as a list containing
        the topic and payload.
        """
        # create an asyncio Future
        future = asyncio.Future()

        try:
            # get the next available message
            data = self.subscriber.recv_multipart(zmq.NOBLOCK)

            # get the topic and unpack the payload
            topic = data[0].decode()
            payload = umsgpack.unpackb(data[1])

            # place them into a list
            message = [topic, payload]

            # place the message in the future result
            future.set_result(message)

            # wait until the future reports that it is complete and then return the topic, payload list
            while not future.done():
                await asyncio.sleep(.01)
            return future.result()
        except zmq.error.Again:
            # if no message is available, zmq throws the Again exception, so just return None
            return None
```

Here the XideKit non-asyncio receive_loop method is overwritten to retrieve messages from ZeroMQ by making a call to the asyncio method get_next_message. The receive loop makes this call using an asyncio _loop.run_until_complete_ call to _get_next_message_. 

The _get_next_message_ method creates a future for the call to _recv_multipart_. When a message appears, the future completes and returns the message. While a message is not available, _asyncio sleep_ is called that allows the asyncio event loop to proceed without being blocked.

Both event loops are satisfied and run in a fully cooperative manner.