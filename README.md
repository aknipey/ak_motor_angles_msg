# motor_angles_msg

ROS 2 message package for the micro module of my [honours thesis](https://github.com/aknipey/Honours-Thesis) surgical robot. The teleoperation stack publishes `MotorAngles` and [Serial_Control](https://github.com/aknipey/Serial_Control) forwards them to the module's Arduino.

```
# msg/MotorAngles.msg
int32 proximal_pan_angle
int32 proximal_tilt_angle
int32 distal_pan_angle
int32 distal_tilt_angle
```

## Build

```bash
cd ~/ros2_ws/src
git clone https://github.com/aknipey/ak_motor_angles_msg.git
cd ~/ros2_ws
colcon build --packages-select motor_angles_msg
```
