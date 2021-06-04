The keyboard teleoperation is an alphanumeric user interface that can be used by the user to teleoperate the robot using the keyboard. 

To launch the keyboard teleoperation viewer (for example, for the robot namespace `drone7`), the command is:

     $ roslaunch keyboard_teleoperation_with_pid_control keyboard_teleoperation_with_pid_control.launch --wait drone_id_namespace:=drone7 

This interface is presented in a window terminal and admits three different control modes: ground speed, pose and attitude. These modes can be selected by pressing respectively the keys 1, 2 or 3. The meaning of the pressed keys change according to the control mode as it is described by each screen as it is presented below:

[[Files/KeyboardTeleoperationSpeed.png]]

[[Files/KeyboardTeleoperationPose.png]]

[[Files/KeyboardTeleoperationAttitude.png]]
