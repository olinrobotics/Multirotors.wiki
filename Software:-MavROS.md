## Overview
In order to fullfill the IMPACT-HCP contract, the team needs the ability to send GPS waypoints to quadcopters over telemetry link so as to be able to fly to a location, randevous with Kubo for package drop, and fly back to land.

## Installation & Setup
1. Install MavROS package following instructions from this link: ([link](https://dev.px4.io/en/ros/mavros_installation.html))
2. Install QGroundControl Linux AppImage from this link: ([link](https://docs.qgroundcontrol.com/en/getting_started/download_and_install.html))
3. Enable Off-board Firmware Control following instructions from this link: ([link](https://dev.px4.io/en/ros/offboard_control.html))
4. In `/opt/ros/kinetic/share/mavros/launch` open `node.launch` and verify the radio baud rate is set to `57600`


## Command Line Use
Command line use of mavROS is covered on the ROS wiki page for the mavros package ([reference](http://wiki.ros.org/mavros)). To use the commands, the copter has to be in Guided mode. <br/>

#### Enable Guided Mode: 
1. Change one controller mode to Guided using QGroundControl or MissionPlanner. When flying lab drones, the allowable mode to replace is Auto
2. Setup the drone to fly (props, safety check, etc)
3. Start necessary nodes with the `px4.launch` file. <br/>
`roslaunch mavros px4.launch`
4. Check the current flight mode by echoing the State topic. <br/>
`rostopic echo /mavros/state`
5. Change the mode to Guided by sending a mode command. <br/>
`rosrun mavros mavsys mode -c GUIDED`

#### Send Commands From Terminal:
1. Close out of QGroundControl to release the radio
2. Start necessary nodes with the `px4.launch` file. <br/>
`roslaunch mavros px4.launch`
3. Send an arming command to the drone <br/>
`rosrun mavros mavsafety arm`
4. Send a disarming command to the drone <br/>
`rosrun mavros mavsafety disarm` <br/>
For a more complete list of possible commands, see part 5 of the mavros wiki page ([reference](http://wiki.ros.org/mavros))

## Links
- Ardupilot Guided Mode Overview: ([link](http://ardupilot.org/copter/docs/ac2_guidedmode.html))
- Ardupilot Guided Mode Copter Commands: ([link](http://ardupilot.org/dev/docs/copter-commands-in-guided-mode.html))
- ROS Wiki Mavros Overview: ([link](http://wiki.ros.org/mavros#Nodes))
- PX4 Developers Guide MavROS Overview: ([link](https://dev.px4.io/en/ros/mavros_installation.html))
- PX4 Developers Guide MavROS Example: ([link](https://dev.px4.io/en/ros/mavros_offboard.html))
- MavROS Message & Service List: ([link](http://wiki.ros.org/mavros_msgs))
- QGroundControl Setup w/ RTK GPS: ([link](https://docs.px4.io/en/advanced_features/rtk-gps.html#supported-rtk-devices))
- Mavlink/Mavros Github: ([link](https://github.com/mavlink/mavros/tree/master/mavros))
- Mission Script Creation Example: ([link](http://docs.erlerobotics.com/simulation/vehicles/erle_copter/tutorial_3))