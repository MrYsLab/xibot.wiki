The Robot publishes with a topic of 'reporter' The GUI would identify which robot is reporting by looking at the 'robot_id' field. This field is populated with the keyword robot with the robot ID appended. For example, 'robot1'.

The command payloads are:

**Left Bumper State Change:**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    {'robot_id': self.robot_id, 'info_type': 'left_bumper', 'state': Bumped | Off}

**Right Bumper State Change:**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    {'robot_id': self.robot_id, 'info_type': 'right_bumper', 'state': Bumped | Off}

**Line Follower:**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  {'robot_id': self.robot_id, 'info_type': 'ir1' | 'ir2' | 'ir3', 'data': integer value of 0-1024}

**User Button State Change:"**:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {'robot_id': self.robot_id, 'info_type': 'push_button', 'state': 'On' | 'Off'}

**Accelrometer Axis Value Change?"**:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {'robot_id': self.robot_id, 'info_type': 'accel_axis', "xg": datax, "yg": datay, "zg": dataz,
                   "raw_x": x, "raw_y": y, "raw_z": z,
                   "angle_x": angle_xz, "angle_y": angle_xy, "angle_z": angle_yz}
