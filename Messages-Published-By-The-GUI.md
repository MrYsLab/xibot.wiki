The GUI publishes with a topic of 'robot' with a robot ID attached. For example: 'robot1'. Each robot controller would subscribe to messages for its robot ID.

The command payloads are:

**Stop Command:**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

      {"command": "stop", "stop_type": "stop type}

Where _"stop type"_ is either coast or brake.

**Move Command:**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 

    {"command": "move_robot", "direction": direction, "speed": speed}

Where direction is: forward, reverse, left, right, spin_left, spin_right and speed is a numerical value between 0 and 100.

**Play Tone**:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
     
      {"command": "play_tone", "freq": in Herz, "duration": duration in milleseconds}

**Toggle Led**:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

     {"command": "set_led", "state": 0=Off, 1=On}

