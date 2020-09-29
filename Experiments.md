I wanted to prototype how some parts of the user interface were going to work.

So to test encoder reading and RGB LED control I wired both up to a traditional Arduino Uno then simply set things up so that clicking the encoder would cycle between colour adjustment. Then rotating the encoder would fade up/down the brightness of the selected colour. A short video of that here... 

[RGB LED and Encoder](https://youtu.be/_IHwLO7U4fM)

[![](https://lh3.googleusercontent.com/pw/ACtC-3cOc4c6OumND5UW4U-4C3LjpvSXfbimkCePhq-eAKt0Q_1pyIHxTuWEgDoFpmnDg9U3fLA5bN3LhcpZ1uBUQ8nkh_FNjAJQPioYHVMxhhtxF60IgIlNQhQVhs39Nx6bO6f6Mvt9vCw2VZvEzc0udBca=w644-h527-no?authuser=0)](https://youtu.be/_IHwLO7U4fM)

I also wanted to try out the encoder with Teensy 4 so connected it to the MIDI CC that adjusts Sustain and to replace pitch wheel and modulation wheel I wanted to try a 2 axis joystick so wired this to the control channels for Attack and Sustain. A short video of that here..

[Teensy with encoder + 2axis joystick ](https://youtu.be/fmQxh2z7Bv4)

[![](https://lh3.googleusercontent.com/pw/ACtC-3cCVSukzT8oUxi63f6AjY7uKJjAFQlYemVxnO8_j7hmHbkptFZ9uJmowjnbfpbsbI-2hd07cI74eA3aKVju48YgBZR3dJX9LgQZ4gQHk2S3nFZOl9UhBnSt0EvJMtDRKyvfXCo24P44zJwaloDvHF64=w653-h485-no?authuser=0)](https://youtu.be/fmQxh2z7Bv4)

I also ran an experiment to test the touch interface of the ILI9341 display. The trickiest bit of this was getting the calibration right. I posted the code to https://github.com/wrightflyer/mouse_graphics which has both a Visual Studio 2013 project for a mouse driven Windows program then also "teensy_touch" which is a Teensy 4 sketch to try something similar on the ILI9341+Teensy 4. It records touches in a point array then can play it back later "animated" and with a pen of varying width. My idea is that the power on "splash screen" will ultimately animate drawing the name of the synth in this way. So here's the video of the Teensy recording/replaying..

[Teensy records and replays screen touches](https://www.youtube.com/watch?v=JX2qGT2LkCs)

[![](https://lh3.googleusercontent.com/pw/ACtC-3dvUTgbeXnfX5Q_is1xhCHpbnBumw6jVa7Npo6vNi7gTkJXOxkGVQx9fW753BPr__3ZzibXaaeXWCUgnMKTbG6n4Crr3nUEg6lXzc4nN2L7iZI3BaCXOvFdtMRg8-nWMLr266Oe8mpnRHVf0SJcg8QX=w893-h560-no?authuser=0)](https://www.youtube.com/watch?v=JX2qGT2LkCs)