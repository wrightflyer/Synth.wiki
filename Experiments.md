I wanted to prototype how some parts of the user interface were going to work.

So to test encoder reading and RGB LED control I wired both up to a traditional Arduino Uno then simply set things up so that clicking the encoder would cycle between colour adjustment. Then rotating the encoder would fade up/down the brightness of the selected colour. A short video of that here... 

[RGB LED and Encoder](https://youtu.be/_IHwLO7U4fM)

![](https://photos.google.com/share/AF1QipMuob4MQYmVwjbET_pb570nE4Om9Nr3Gx4ioqe4F97PC28dtSMch0LAKCMeC-Fzbg/photo/AF1QipPsg-KVeknV6nlSBS0sh-a_-iTGBZXN1OL7oc6u?key=ZFozc2FGUGgyQkpsTG5uZVBzZmFja3hZSGlFYjJn)

I also wanted to try out the encoder with Teensy 4 so connected it to the MIDI CC that adjusts Sustain and to replace pitch wheel and modulation wheel I wanted to try a 2 axis joystick so wired this to the control channels for Attack and Sustain. A short video of that here..

[Teensy with encoder + 2axis joystick ](https://youtu.be/fmQxh2z7Bv4)