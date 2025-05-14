Step 1 Run Driver
You can either run the driver for real hardware or simulation

For Simulation Run:
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3 robot_ip:=yyy.yyy.yyy.yyy use_fake_hardware:=true launch_rviz:=false

For Real Hardware Run:
ros2 launch ur_robot_driver ur_control.launch.py ur_type:=ur3 robot_ip:=192.168.0.195 launch_rviz:=false

NOTE: Make sure to replace ip address with the address of your robot!

STEP 2 Launch RVIZ with moveit:
ros2 launch ur_moveit_config ur_moveit.launch.py ur_type:=ur3 launch_rviz:=true

STEP 3 Launch Selfie Robot Package:
ros2 launch selfie_robot_bringup selfie_app.launch.xml

To Run the Drawing Code call the service trigger:
ros2 service call /send_raw_goals std_srvs/srv/Trigger

You can send custom points to the ur by publishing to topic:
ros2 topic pub -1 /my_point_topic geometry_msgs/msg/Point "{x: 1.0, y: 2.0, z: 3.0}"




