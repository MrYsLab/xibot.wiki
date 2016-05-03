The Robot publishes with a topic of 'reporter' The GUI would identify which robot is reporting by looking at the 'robot_id' field. This field is populated with the keyword robot with the robot ID appended. For example, 'robot1'.

The command payloads are:

**Left Bumper State Change:**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    {'robot_id': self.robot_id, 'info_type': 'left_bumper', 'state': Bumped | Off}

**Right Bumper State Change:**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    {'robot_id': self.robot_id, 'info_type': 'right_bumper', 'state': Bumped | Off}

**Line Follower:**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  {'robot_id': self.robot_id, 'info_type': 'ir1' | 'ir2' | 'ir3', 'data': integer value of 0-1024}

**User Button State Change"**:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {'robot_id': self.robot_id, 'info_type': 'push_button', 'state': 'On' | 'Off'}

**Toggle Led"**:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {"command": "set_led", "state": 0=Off, 1=On}
