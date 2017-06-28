## Overview
As part of the Summer '17 SA3 contract with SSCI, the Olin Robotics Lab was tasked with building a second FlameWheel F450 Quadcopter to complement SSCI's then-current platform. The following is documentation of that process. The brushless motors used in the build are too big for the F450 frame, and as such an adapter is necessary.

## Parts List
- (1x) FlameWheel ARF F450 Kit ([reference](http://www.dji.com/flame-wheel-arf/feature))
- (1x) PixRacer Autopilot ([reference](https://pixhawk.org/modules/pixracer))
- (4x) Castle Speed Controller  ([reference](http://www.castlecreations.com/en/multirotor-25-esc-010-0135-00))
- (1x) FlameWheel Landing Gear Setup ([reference](http://www.helipal.com/dji-landing-gear-for-f450-f550.html?gclid=Cj0KEQjwhMjKBRDjxb31j-aesI4BEiQA7ivN-CYVXHAmrPP2-7EX_tvg66jc5Aja4y4HsdcBbSLteOAaAu5I8P8HAQ))
- (1x) Futaba Receiver ([reference](http://manuals.hobbico.com/fut/r7008sb-manual.pdf))
- (1x) Telemetry Radio ([reference](https://www.getfpv.com/holybro-100mw-fpv-transceiver-telemetry-radio-set-915mhz.html?gclid=Cj0KEQjwhMjKBRDjxb31j-aesI4BEiQA7ivN-MMr3Ngh14YsMuzTEhC0BHer8T0CxzqKjEAHCdsHRaAaAr2Q8P8HAQ))
- (1x) GPS & Compass w/ Tower ([reference](https://3dr.com/support/articles/3dr_ublox_gps_with_compass_kit/))
- (1x) AUAV Power Module ([reference](https://store.mrobotics.io/product-p/auav-acsp5-mr.htm))
- (1x) Wifi Module ([reference](http://www.electrodragon.com/product/esp-01-esp8266-wifi-module/))
- (1x) Laser Rangefinder ([reference](http://www.robotshop.com/en/lidar-lite-3-laser-rangefinder.html?gclid=Cj0KCQjwp83KBRC2ARIsAGMWFzqHhiDrl0w1F9j98ZbgZOhoxZRqUj1r9P-mMEGam96-6aJ83DsXyNkaAjELEALw_wcB))
- (1x) 25W Switching Regulator ([reference](https://solarbotics.com/product/50222/?cid=2&gclid=Cj0KCQjwp83KBRC2ARIsAGMWFzpCluiQvcXLiPnUuHCe0n9HuAqgx42VVzSfj2LbmlB7PmzHNYjrPokaAsKLEALw_wcB))
- (4x) Quanum MT4108 Brushless Motors ([reference](https://hobbyking.com/en_us/quanum-mt-series-4108-580kv-brushless-multirotor-motor-built-by-dys.html))
- (4x) Gemfan Propeller Set ([reference](https://hobbyking.com/en_us/gemfan-propeller-11x4-5-grey-cw-ccw-2pcs.html))
- (4x) F450-Quanum MT4108 Adapter Plates ([source](https://cad.onshape.com/documents/e622578cd50d6a69b5fbab91/w/e8e767308907cbb41e21636a/e/12283701840ddc220dd376a6))
- (16x) 6-32 x 1/2 Socket Head Cap Screw ([reference](http://www.rtlfasteners.com/RC/264.html))
- (16x) H-series Short Threaded Insert ([reference](http://www.tristar-inserts.com/PDF/Tri-Star-Threaded-Inserts.pdf))
- (1x) Speaker
- (1x) Reset Button

## Process
1. Attach legs to upper deck
- Red legs in front, White legs in back
![F450 Build Step 1](https://github.com/olinrobotics/Multirotors/blob/master/images/F450_Step1.JPG)
2. Mount pixracer with front facing towards red legs
![F450 Build Step 2](https://github.com/olinrobotics/Multirotors/blob/master/images/F450_Step2.JPG)
3. Mount speed controllers and connect to pixracer
- PWM port 1 -> Forward Right
- PWM port 2 -> Back Left
- PWM port 3 -> Forward Left
- PWM port 4 -> Back Right
![F450 Build Step 3](https://github.com/olinrobotics/Multirotors/blob/master/images/F450_Step3.JPG)
4. Mount receiver to underside of upper panel left side; attach to pixracer port "PPM/sBus/DSM"
![F450 Build Step 4](https://github.com/olinrobotics/Multirotors/blob/master/images/F450_Step4.JPG)
5. Assemble motor tips onto motors
![F450 Build Step 5](https://github.com/olinrobotics/Multirotors/blob/master/images/F450_Step5.JPG)
6. Using heated insert soldering iron, insert heated inserts into inner four holes of the motor adapter plates
![F450 Build Step 6](https://github.com/olinrobotics/Multirotors/blob/master/images/F450_Step6.JPG)
7. Using provided mounting hardware with the motor and the 6-32 x 1/2 screws, mount the motors using the motor adapter plates
![F450 Build Step 7](https://github.com/olinrobotics/Multirotors/blob/master/images/F450_Step7.JPG)
8. Connect speaker and button to pixracer port "Switch"
![F450 Build Step 8](https://github.com/olinrobotics/Multirotors/blob/master/images/F450_Step8.JPG)
8. Mount telemetry radio to underside of upper panel right side; attach to pixracer port "
9. Connect telemetry radio to pixracer telemetry 1 port using the following guide:


| Pin | Signal | Volt |
|---|------|----|
|1 (red)|VCC|+5V|
|2 (blk)|TX (OUT)|+3.3V|
|3 (blk)|RX (IN)|+3.3V|
|4 (blk)|CTS (IN)|+3.3V|
|5 (blk)|RTS (OUT)|+3.3
-|5 (blk)|RTS (OUT)|+3.3|
-|6 (blk)|GND|GND|
-
-__Telemetry 915 MHz Radio (top to bottom)__
-
-| Pin | Signal |
-|---|------|
-|1 (red)|VCC|
-|2 (blk)|Rx|
-|3 (blk)|Tx|
-|4 (blk)|CTS|
-|5 (blk)|RTS|
-|6 (blk)|GND|
-
-__Telemetry to Pixracer Connection Guide__
-* Color refers to heat shrink tubing
-
-| Signal | Telemetry | Pixracer | Color |
-|------|---------|--------|-----|
-|VCC|1|1|red|
-|Rx|2|3|blue|
-|Tx|3|2|yellow|
-|CTS|4|4|green|
-|RTS|5|5|white|
-|GND|6|6|black|
-
-X. Connect GPS to Pixracer GPS port in a similar manner (using guide below)
-
-__Pixracer Ports (left to right)__
-
-| Pin | Signal |
-|---|------|
-|1 (red)|VCC|
-|2 (blk)|Tx (OUT)|
-|3 (blk)|Rx (IN)|
-|4 (blk)|I2C1 SCL|
-|5 (blk)|I2C1 SDA|
-|6 (blk)|GND|
-
-__3DR GPS Ports (left to right)__
-
-| Pin | Signal |
-|---|------|
-|1 (red)|VCC|
-|2 (blk)|Rx|
-|3 (blk)|Tx|
-|4 (blk)|GND|
-|5 (blk)|SCL|
-|6 (blk)|SDA|
-
-__GPS to Pixracer Connection Guide__
-
-| Signal | GPS | Pixracer | Color |
-|------|---|--------|-----|
-|VCC|1|1|red|
-|Rx|2|3| |
-|Tx|3|2| |
-|GND|4|6|black|
-|SCL|5|4| |
-|SDA|6|5| |

*This Github Wiki Page Under Construction* <br/>
*Sophia Nielsen last edited this page on 06/28/17* <br/>
*Connor Novak last edited this page on 06/28/17*