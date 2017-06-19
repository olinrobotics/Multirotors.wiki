### Overview
The flight control software typically used as a base station by the Olin Robotics Lab is Mission Planner. This software allows visual inspection of drone flight settings, voltages, satellite connections, GPS, flight path, etc. The software also allows configuration of autonomous flight paths and numerous settings for various robotic platforms.
### Installation
To install Mission Planner for Windows, go to the [ArduPilot website](http://ardupilot.org/planner/docs/common-install-mission-planner.html) and follow the instructions. Once the software is installed, open it (it will run a terminal for a bit, just let it boot into it's typical window).
### Connecting to Quadcopter
Each MultiRotor in the lab has its own transmitter radio, most frequently a [3DR 915 MHz Transmitter](https://3dr.com/wp-content/uploads/2013/10/3DR-Radio-V2-doc1.pdf). To connect to the drone, power up the drone, then plug in the transmitter to your computer. Go to mission planner and, in the upper right hand corner, select whichever new channel shows up. Typically, the channel will be named COM#, where # is some integer value (ex. COM5). If you're unsure which channel is your transmitter, unplug the transmitter, inspect the list, then re-plug the transmitter and re-open the drop-down list again. Whichever channel changes is your transmitter. <br/>
Once you've chosen your channel, choose 57600 as your baud rate and click connect. A pop-up window should appear trying to connect to the drone, followed by a windows called Getting Params that is pulling parameters from the platform.
### Flight Mode Configuration
Olin Robotics Lab uses specific flight modes connected to specific toggle switches. **IMPORTANT:**
- Always check these settings before flight to ensure they have not changed
- If you ever need to change these settings for a mission, change them back before returning the drone to the lab. <br/>
The four modes are: Stabilize, Loiter, Autonomous, and Return to Launch (RTL).
- Autonomous: This mode runs whatever autonomous mission is loaded onto the drone platform when it is enabled. If you do not know which mission is enabled, **DO NOT ENABLE AUTONOMOUS**. One Iris, upon enabling autonomous, attempted to travel to Cape Cod, where it's last mission waypoint was located, and caused significant trouble. See The Wiki Page on constructing autonomous missions for further details.
- Loiter: Loiter is the most stable RC flight mode. In Loiter, the pilot flies a point in 3D space that the drone attempts to follow. This means that when the throttle is in the middle position, the drone will maintain a single position until given further instructions. The drone will also fight drift due to wind.
- RTL: Upon enabling RTL, the drone will autonomously fly up to the programmed flight ceiling (27 m standard for Olin Robotics Lab operations), return to the GPS coordinates of it's location of arming, and land. This operation can be aborted at any time by flipping the switch out of RTL. This switch is useful if you don't know the heading of the drone, or if you are concerned it might hit an obstacle.
- Stabilize: Stabilize is the most difficult flight mode to fly in. Rather than control z-position, the throttle stick only controls speed of the propellers. This fact means that the drone will not hold position or altitude, and the pilot must remain constantly vigilant for any deviation from accepted airspace by the drone. Not for beginners.
### Troubleshooting
- Problem: Mission Planner times out while connecting to the drone
  - Make sure you have the correct baud rate, 57600
  - Make sure you have the correct channel for the transmitter. Check by un-plugging and re-plugging.

*This Github page is currently under construction. Last edited on 6/19/17 by Connor Novak.*