S900 Ref: [link](http://wiki.dji.com/en/index.php/Spreading_Wings_S900-Setting_up_the_Landing_Gear)

Pixhawk Ref: [link](http://ardupilot.org/copter/docs/landing-gear.html)

# Setting Up Transmitter

1. Connect any of AUX1 - AUX4 (AUX1 recommended) on Pixhawk to "IN" port on S900 control board [insert picture]
2. Open mission planner and connect too Pixhawk either through USB cable or ground radio/telemetry. 
3. Under the Config/Tuning tab, open Full Parameter List.
4. Set the following parameters:
* If using AUX1, set RC9_FUNCTION to 29 for "Landing Gear" (RC10_FUNCTION for AUX2, RC11_FUNCTION for AUX3, RC12_FUNCTION for AUX3).
* Set LGR_SERVO_DEPLOY to 1750 pwm.
* Set LGR_SERVO_RETRACT to 1250 pwm.
5. Also under the Config/Tuning tab, open Extended Tuning. 
6. Using the drop-down menu Change Ch7 opt to Landing Gear.

_last edited by Sophia Nielsen on 6/19/2017_
