The Robot publishes with a topic of 'reporter' The GUI would identify which robot is reporting by looking at the 'robot_id' field. This field is populated with the keyword robot with the robot ID appended. For example, 'robot1'.

The command payloads are:

**Left Bumper State Change:**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

      {'robot_id': self.robot_id, 'info_type': 'left_bumper', 'state': Bumped | Off}

**Right Bumper State Change:**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

      {'robot_id': self.robot_id, 'info_type': 'right_bumper', 'state': Bumped | Off}

**Line Follower:**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  

      {'robot_id': self.robot_id, 'info_type': 'ir1' | 'ir2' | 'ir3', 'data': integer value of 0-1024}

**User Button State Change:"**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 

      {'robot_id': self.robot_id, 'info_type': 'push_button', 'state': 'On' | 'Off'}

**Accelerometer Axis Value Change:"**:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 

     {'robot_id': self.robot_id, 'info_type': 'accel_axis', "xg": floating point value, "yg": floating point value, "zg": floating point value,
                   "raw_x": floating point value, "raw_y": floating point value, "raw_z": floating point value,
                   "angle_x": floating point value, "angle_y": floating point value, "angle_z": floating point value}

**Accelerometer Orientation:"**:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

     {'robot_id': self.robot_id, 'info_type': 'accel_pl', 'state': 'Flat' | 'Tilt Up' | 'Tilt Down' | 'Tilt Left' | 'Tilt Right'}

**Accelerometer Bumped State:"**:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

     {'robot_id': self.robot_id, 'info_type': 'accel_tap', 'state': 'True' | 'False'}

**Wheel Encoder Report:"**:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

     {'robot_id': self.robot_id, 'info_type': 'encoders', 'left': integer number of ticks, 'right': integer number of ticks}