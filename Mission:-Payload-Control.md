## Overview
As a first step in the development of the IMPACT-HCP contract for summer 2017, The Olin Robotics Lab has set up an experiment to learn how to control a payload with an RC drone. Using an Iris quadcopter, a pilot will lift payloads of varying sizes suspended about 6 feet below the drone and move them to different locations, then land them.
Following this capability, a payload release mechanism actuated using a servo motor will be attached to the drone, allowing release of the suspended payload upon pilot command.
## Equipment
The first experiment used [Urania](https://github.com/olinrobotics/Multirotors/wiki/Platform:-Iris) with a basket payload adapter (see images) attached in place of a gimbal, operating in a similar fashion to the [K-MAX helicopter](https://www.youtube.com/watch?v=Zj95SHZCkbM). The payload was represented by a wire office supplies basket suspended 6 feet below the belly of the drone with twine and filled with packs of cards, each weighing 100g. The Iris itself is rated to a 400g payload ([citation](http://voices.nationalgeographic.com/2015/03/19/what-you-should-know-about-the-iris-quadcopter/)), and the payload basket itself weighed 78g, implying that an Iris should be able to comfortably lift three decks of cards.
### Parts
- Castle RX Battery Eliminator ([reference](http://www.castlecreations.com/cc-bec-010-0004-00))
- HiTEC HS-422 Servo ([reference](http://www3.towerhobbies.com/cgi-bin/wti0001p?&I=LXN580&P=FR&atrkid=V3ADW3A24148B_10642245165_aud-149163720045:pla-69845187950__36556522365_g_c_pla_with_promotion__1o1&gclid=CjwKCAjw2NvLBRAjEiwAF98GMfnhx9bx_1JRyrURoYfyX0jCTr-gMc5XdAbFMT257bZAKzcUsHnDzxoC69QQAvD_BwE))
- Camera Configuration w/ Mission Planner ([reference](http://ardupilot.org/copter/docs/common-camera-shutter-with-servo.html#common-camera-shutter-with-servo))
## Results
The first flight test of the hardware occurred on June 22nd, 2017 behind the LPB. Despite winds of 10-15 mph, Urania comfortably lifted a 300g payload in the attachment. The pilot determined that the best manner of liftoff was similar to that of a K-MAX, where the payload stands off a ways, the drone takes off, and then hovers over the package and lifts it. For this to be practical, the cable between the drone and the payload should be around 6 feet long, where currently it is about 5 feet. Other improvements could be made in the attachment between the rope and the drone, namely with the use of a small carabiner. 
## Images
![Iris Payload Mount for Basket Attachment](https://github.com/olinrobotics/Multirotors/blob/master/images/170619_BasketAttachment1.jpg)
![Iris Basket Attachment](https://github.com/olinrobotics/Multirotors/blob/master/images/170619_BasketAttachment2.jpg)
![Iris Flying w/ Basket Attachment](https://github.com/olinrobotics/Multirotors/blob/master/images/170620_PayloadTest.JPG)
## Video
TODO

## Links
- Ardupilot Servo Documentation ([link](http://ardupilot.org/copter/docs/common-servo.html))
- Adafruit Spraypainting Drone Howto ([link](https://learn.adafruit.com/quadcopter-spray-can-mod/control-servo-with-iris-plus))

*This Github page is currently under construction*
*Connor Novak last edited on 07/25/17*