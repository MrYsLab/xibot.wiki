The XiBot Message Monitor is called monitor. After downloading and unzipping the [XiBot distribution](https://github.com/MrYsLab/xibot/wiki/Installing-XiBot), monitor.py may be found at:

`
xibot-master/utilities
`

To see the command line options for monitor, use the -h command line option:
```
$ ./monitor.py -h
usage: monitor.py [-h] [-r ROUTER_IP_ADDRESS]

optional arguments:
  -h, --help            show this help message and exit
  -r ROUTER_IP_ADDRESS  Router IP Address

```

The monitor will display all published messages on the console.

![](https://github.com/MrYsLab/xibot/blob/master/documentation/images/monitor3.png)

###**Running On The Same Computer As The Router**

Go to the _xibot-master/utilities_ directory, open a command window and type:

`
python3 monitor.py
`

or

`
python monitor.py
`

or if monitor.py is executable

`
./monitor.py
`

You should see a banner announcing the IP address of the router it will try to connect to. It should match the address announced when xibrt was invoked.

![](https://github.com/MrYsLab/xibot/blob/master/documentation/images/monitor1.png)

###**Running The GUI On A Different Computer Than The Router**

To run the Montior on a computer that is different from the router, you will need to tell the Monitor to use the router's IP address. To do so, add the IP address of the router to the command using "-r" command line option. 

In this example, the router is running on a computer at 192.168.2.182. 

`
./monitor.py -r 192.168.2.182
`

![](https://github.com/MrYsLab/xibot/blob/master/documentation/images/monitor2.png)


The Monitor displays all published messages on the network that it is connected to. To filter the messages for one or more specific topics, modify [monitor.py](https://github.com/MrYsLab/xibot/blob/master/utilities/monitor.py) to subscribe to any messages of interest.

**Code of interest before modification:**

```
def start_monitor():
    """
    Main function for the monitor
    :return:
    """
    # noinspection PyShadowingNames

    parser = argparse.ArgumentParser()

    parser.add_argument('-r', dest='router_ip_address', default='None', help='Router IP Address')

    args = parser.parse_args()
    kw_options = {}

    if args.router_ip_address != "None":
        kw_options['router_ip_address'] = args.router_ip_address

    my_mon = MyMonitor(**kw_options)
    my_mon.set_subscriber_topic('')
```

Modifying the set_subscriber to subscribe to all robot1 messages:

```
my_mon.set_subscriber_topic('robot1')
```

You may add a call to set_subscriber for every topic you wish to monitor.