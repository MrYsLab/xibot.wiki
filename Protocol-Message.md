Xibot uses a publish/subscribe model provided by ZeroMQ that is encapsulated in the XideKit class. The messages that are published are ZeroMQ multipart messages. The first part is the topic, and the second is the message payload.

The topic is a string

The GUI publishes with a topic of 'robot' with a robot id number appended. For example: 'robot1'

The RedBot controller publishes with a topic of 'reporter'. 

The payload is a Python dictionary that is encode with MessagePack encoding prior to publishing