## Overview
As part of the Summer '17 SA3 contract with SSCI, the Olin Robotics Lab was tasked with building a second FlameWheel F450 Quadcopter to complement SSCI's then-current platform. The following is documentation of that process.

## Parts List
- (1x) FlameWheel ARF F450 Kit ([reference](http://www.dji.com/flame-wheel-arf/feature))
- (1x) PixRacer Autopilot ([reference](https://pixhawk.org/modules/pixracer))
- (4x) Castle Speed Controller  ([reference](http://www.castlecreations.com/en/multirotor-25-esc-010-0135-00))
- (1x) FlameWheel Landing Gear Setup ([reference](http://www.helipal.com/dji-landing-gear-for-f450-f550.html?gclid=Cj0KEQjwhMjKBRDjxb31j-aesI4BEiQA7ivN-CYVXHAmrPP2-7EX_tvg66jc5Aja4y4HsdcBbSLteOAaAu5I8P8HAQ))
- (1x) Futaba Receiver ([reference](http://manuals.hobbico.com/fut/r7008sb-manual.pdf))
- (1x) Telemetry Radio ([reference](https://www.getfpv.com/holybro-100mw-fpv-transceiver-telemetry-radio-set-915mhz.html?gclid=Cj0KEQjwhMjKBRDjxb31j-aesI4BEiQA7ivN-MMr3Ngh14YsMuzTEhC0BHer8T0CxzqKjEAHCdsHRaAaAr2Q8P8HAQ))
- (1x) GPS & Compass w/ Tower ([reference](https://3dr.com/support/articles/3dr_ublox_gps_with_compass_kit/))
- (1x) AUAV Power Module ([reference](https://store.mrobotics.io/product-p/auav-acsp5-mr.htm))
- (1X) Wifi Module ([reference](http://www.electrodragon.com/product/esp-01-esp8266-wifi-module/))
- (4x) 
- (1x) Dimension Engineering adjustable regulator ([reference](https://www.dimensionengineering.com/datasheets/DE-SWADJ3.pdf))

## Process
1. Attach legs to upper deck (insert image)
- Red legs in front, White legs in back
2. Mount pixracer with front facing towards red legs (insert image)
3. Mount speed controllers and connect to pixracer (insert image)
- PWM port 1 -> Forward Right
- PWM port 2 -> Back Left
- PWM port 3 -> Forward Left
- PWM port 4 -> Back Right
4. Mount receiver to underside of upper panel left side; attach to pixracer port "PPM/sBus/DSM" (insert image)
5. Mount telemetry radio to underside of upper panel right side; attach to pixracer port "
X. Attach landing gear legs to lower deck (insert image)
X. Connect telemetry radio to pixracer telemetry 1 port using the following guide (insert image):


__Pixracer Port (Left to right)__


| Pin | Signal | Volt |
|---|------|----|
|1 (red)|VCC|+5V|
|2 (blk)|TX (OUT)|+3.3V|
|3 (blk)|RX (IN)|+3.3V|
|4 (blk)|CTS (IN)|+3.3V|
|5 (blk)|RTS (OUT)|+3.3|
|6 (blk)|GND|GND|

__Telemetry 915 MHz Radio (top to bottom)__

| Pin | Signal |
|---|------|
|1 (red)|VCC|
|2 (blk)|Rx|
|3 (blk)|Tx|
|4 (blk)|CTS|
|5 (blk)|RTS|
|6 (blk)|GND|

__Telemetry to Pixracer Connection Guide__
* Color refers to heat shrink tubing

| Signal | Telemetry | Pixracer | Color |
|------|---------|--------|-----|
|VCC|1|1|red|
|Rx|2|3|blue|
|Tx|3|2|yellow|
|CTS|4|4|green|
|RTS|5|5|white|
|GND|6|6|black|


_Last edited by Sophia Nielsen on 6/28/2017_