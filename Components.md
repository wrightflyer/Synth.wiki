To start out I bought a few bits and pieces..

This £20 marvel, Teensy 4.0, is a 600MHz computer. I still find this utterly incredible. I remember when IBM PCs were 4.77MHz !! This is 125 times as fast and is about as big as two large postage stamps...
![](https://lh3.googleusercontent.com/pw/ACtC-3fd7eEDhSciF4HuMcYfTIXeU_bJxjdsuAZEOHbia2XxRwSQlFY9vCkVv6GcfIupU_eHC7IpLSyDLAhsx0yyk3vnNUsvT-3uWxmBrXlE44OSLUphRIAuROa87C9_5ZFqMxvym8uNODB3xpM3smLYbNOb=w1236-h695-no?authuser=0)

To accompany the Teensy I also got the Audio Adapter..
![](https://lh3.googleusercontent.com/pw/ACtC-3eURuk9JUa1FADpS0OzwVAM2AqBWxjSs_Wa4kpgoItcZ4jxSJ6pDIHdjrFtI7PUN8hzFPoUM5evSdqwB8GW-Hoh9K7nJcfNiTx8-IE8KnV5oEz_yTkuBkonLO4pyy9S_tANyuOxw4VEc1wYFwmyMOl_=w1236-h695-no?authuser=0)

As the pictures maybe already show I got a bunch of header pins to solder to the boards. I wanted to make them "Stackable" so waited a couple of days to get hold of some stackable headers which really are worth getting..
![](https://lh3.googleusercontent.com/pw/ACtC-3eGuQqxRghPPli4ALfNdchWZqLLDgQvwdqxQNsgYz2XoJxaaXRUXqvWqn6zMTk-v7d-VVsr9tnzlMXfhaNVMuYTKAfmtRjunhZaV1UP7biY7w58Qih9E0hWpk4DVSxymScJSZ2izXXn9aD_oUjtXWhj=w1236-h695-no?authuser=0)

While I could win awards for exactly how piss poor my soldering is I eventually ended up with a sandwich... (and it only worked!!)...
![](https://lh3.googleusercontent.com/pw/ACtC-3evCY7Wolv5PWNc1gtEc976elGj4vS6eFbgHFUjKXxJQYDa2RS9aZXNoSNrbcUnNvVy287Dhdsuo6E0jkMCJEVetkAvxY1lCa2E8BZA9dxjxfRbKjejpNdm6LPCItS4Psy6AdgRh_yFinj15_qX-SOw=w1236-h695-no?authuser=0)

BTW one "trick" I came across when researching this was that to make sure pins are parallel you can mount the pins you are about to solder into a breadboard, put the little board on top then solder it...
![](https://lh3.googleusercontent.com/pw/ACtC-3fG6IFTcaiSR4tKnJshdU83L4RzQE_4B0RSFYvvqKVAJo-6PZumXAAftB-n3jILe6b-GRLVF8ZRO98Y-rC7USOvTmIhGT_oWPM_fAXjAjN5m9N3_39yIZ4-1TqTOOeX1gyH-lCm9GJuwDRM3jeXCw6n=w1236-h695-no?authuser=0)

The next idea I had was that it would be great to have an LCD display for the user interface of the synth. I wanted it big but "portable" so these £5-£10 320x240 displays you can get from eBay looked great. They even have a touch interface on the front that could, optionally, be used to interact with the synth (imagine "drawing" ADSR curves for example!). So I ordered one but because I was itching to get started, rather than waiting for a delivery from China/Hong Kong I ordered a Prime next day delivery from Amazon at twice the price (£10)...

![](https://lh3.googleusercontent.com/pw/ACtC-3e9NaRikZSGMkZQAmRUJIBntAq3ubzRWjdZaQYBWOIfshQgsm_A-_c2hM8bK2VXbNyWls05fZEGO0R7rQk50XXndnPKUxEDSotOJGAiQWZglC2lvkukYNylM86Lsjbn_n08FdKbo8v3wGKOyDRemRt7=w1236-h695-no?authuser=0)

I spent an entire weekend trying to get that to work but simply failed. What's more, while it's true it did say it in the Amazon description, I failed to spot that this didn't have the touch interface fitted. As a back up I also ordered two £5 displays from China thinking they'd take weeks to get here. They only took 10 days in fact so arrived shortly after my first experiments with the first display. I plugged one into the same wiring and it worked immediately. While this photo is very fuzzy it shows the very first output I managed to get from my prototype Synth sketch...

![](https://lh3.googleusercontent.com/pw/ACtC-3dKe3GOvQTrr7u6Fom6dt3UnSE85fnFzj09KN7Oo9B0HmpvK2T90jLKr0Zvqeg4DXLhrqt5i0JoWxBo8apRniMMe-dfVvnXu1idZlmm5ccbnrZ3vdvhC1u3KS6UjcwSSejTC-Q05nb2gwt8WO0H8LMx=w1236-h695-no?authuser=0)

After that I started to try to make some more "synth like" displays which was particularly easy using the ILI9341_t3 library which is closely related to Adafruit_GFX...

![](https://lh3.googleusercontent.com/pw/ACtC-3f5T6BpSSPJG3yQolqabndPHFd4igpTifc7VOBGg1KKGlnE0wT5fKIpK5CvEwAwRBI_N7jCGIUKEq-761dPouKR48r09kAve-AsyL0ofL0jEot7p9MhSUM6s8BHUaXVw2ilka8KzaKB0rsGsGd15ey8=w1236-h695-no?authuser=0)

The quality of this screen has to be seen to be believed (and this is even though there's a touch interface on top!)..

![](https://lh3.googleusercontent.com/pw/ACtC-3cvOjqYyW6uGnznLk01_htZImxCkm-45kQRquVZ752tSv4HEnD4fLngxDUOuKdcjEdzx2mcNLtXWN11G97SpnZ3Ajf8OFF7zMf27bFJbB9g294lZpQZhq-trXk_r7FIuhsBTjCwonMI7yS2WXasbfcz=w1236-h695-no?authuser=0)

Other components I ordered, some "just in case", included tact switches (180 of the things!) partly with the idea of building a piano keyboard with these..

![](https://lh3.googleusercontent.com/pw/ACtC-3dXSn9LXzKxXA6IpdrhsR8QTQ-Eh9FND5w0d1vRQWFwA1BsQB-ifhqaIs1_1VvvbSJT57vHEQJBpwQOTgp8by7OTTMTFqYGjY2KgW1QOfzLyBcRrIIFzeHovPDY0iz1wFZ1Nar_Je2lAAF6YVoR5drg=w1236-h695-no?authuser=0)
![](https://lh3.googleusercontent.com/pw/ACtC-3eCU0PfeGKZuLKQFtJpRonyWLbSYUClSHjClv6RwRy8j0KlU0SN43m_4-JihNBDqyqb7UsO9WLSj1qsJE642Xb2h0eJlMRDZ7PE8KrsWrc-IkP_SwgFIntQ1_Vl98RF6Cu9rrQNhqfTNBXva97rYOt-=w1236-h695-no?authuser=0)

Also a bunch of potentiometers to make a "bank of knobs" for adjusting things like oscillators, ADSR, LFOs etc...
![](https://lh3.googleusercontent.com/pw/ACtC-3dM7k7Rm7_SbulJ07f1UwO9rnr2QwYFn6UBMtjd5mCIJrzhwPXtudML837T1t06gx2p27EguiE8hJsSlhq6KvrUUDYqDcxm4QkxfudoGrv_B6D3zEB2nLlTeju_VCrXN8bWUlhutbrVhS73DxA3YbC7=w1236-h695-no?authuser=0)

But actually I much prefer the idea of "encoders" (as they can be "soft assigned" to various tasks and don't hold a setting (that is in the software) so I got 8 of these and some really nice black aluminium knobs to go on them..

![](https://lh3.googleusercontent.com/pw/ACtC-3c2PNnGZppxwAsZPceoxCffXvxUM85mldYXK5SMq6u9aaCc-eAJLjNagqOdcfRPIHQ2rivsHMMpH8P99DEvvwHthRyyenW5jyG_6XCzOPv4CFgIE444tQdE8a4HuljecQ9MfBiuEGFNJPVlcbMw9fYx=w1236-h695-no?authuser=0)

A possibly even whackier idea (though I later discovered the Akai MPK already does this) was to replace the usual pitch and modulation sliders/controls with a dual axis joystick (like a PS4 controller joystick) so I bought a bag full for half nothing...
![](https://lh3.googleusercontent.com/pw/ACtC-3eu3r14Ix4UctbunfMCpWCaErzAxwTchRXqFqM1yBfOJKHeYNRASeNr9gUVN2zKdEAVSYYwGk5vhg7blYACvoFVTFqJQq3dg2bS1yuLv_9PRLW3YDUXdNHgn5D_XO3537tFFw3F4emWkIxCegM7TO_H=w1236-h695-no?authuser=0)

A few more things I got were stuff like connector wires, some RGB LEDs (every piece of electronics needs an LED to flash!!) and I had followed Dave's videos about making a MIDI-In using an 6N138 opto isolator but in the end I just got a ready-made board so I could connect a 5pin DIN MIDI keyboard to my synth to control it (maybe from a "controller keyboard") but in the end there are so many ways to "feed" input into the things this may not be necessary...
![](https://lh3.googleusercontent.com/pw/ACtC-3c1n3-nZ2Xumh0pusrcdfUVOR6WyFXY0l6G33asPKTkbS5XlHjMCzgmDystOUHh4mEclBT8_OZ4YsJg1PCxgNOyb5C4r9plrwYX3hDI8yt35tL6dpiZXnWZDu52DGhypuLNNkRn0_OQPKLumrlIw1Bb=w1236-h695-no?authuser=0)

Now I'm not sure if I can actually make any use of this but for £6 (yup just six pounds) on ebay I got this brand new item:

![](https://lh3.googleusercontent.com/pw/ACtC-3dJBzHW-XtfMqacnpx0707xHHTS8wpWFPujbEDtc5jCEUU4zPmdgVLm_BytERbaQDOmct4D8G0UiCSPKR_Irz3qugEwvq2dyDvzNkNDfRmiFkO-zYG_ePplCZrR41eB0_V0irZ4ZgIBAeeRYkq0Itxz=w1718-h967-no?authuser=0)

It irritates our cat Amelia so I probably can't play it but I have opened it up to see if I can simply re-use the keyboard plastics from it. There is a wide ribbon cable across from the keyboard part to the main PCB so I may be able to "buzz out the matrix" and hack into it there. But on the other hand the PCB with the actual keyboard buttons is only held against the keys by mounts moulded into the plastic so I don't think it can be fully extracted to be used separately. So I may look at alternatives for creating a keyboard. One idea is to pull a part one of two Akai SynthStation 25's I have...

![](https://community.atmel.com/sites/default/files/pm_files/akai25.png)
<br>(stock photo!)

As many of the "mini boards" I had already got have mounting holes and as I planned to mount everything together on some kind of "back board" I got a set of "mounting pillars"...

![](https://lh3.googleusercontent.com/pw/ACtC-3eZTEjUXneDVnbyzGcUfn8m38lVMORmhQL8p_z2pr9SFvNNKTaKXDIOjgab4VU_ZM2Hq7iTStgPx3CGvGZ9dM-VWAP4Ela8MW83qgqpQgK_sMT3sEIAdl3tQZ-r5DzoMQhaJ8eFOKmEUAU76BEATeeE=w1718-h836-no?authuser=0)

Another recent purchase was a job lot of 16 channel multiplexers (CD74HC4067 pre-mounted on boards) that would allow the connection of a number of encoders/joysticks to just a handful of pins on Teensy:

![](https://lh3.googleusercontent.com/pw/ACtC-3cq_oHkwAjJX5O4cDle9wyf2KHQIrIsH47rxdQe5xR4_aMpF35tZUDs9zagXZ5PaOD9nHEou-1eA6kox8xeyGqp0mUUYH4NzxRa5k8fqEBKxBi8DmO9ocdQqe9xVABu3bxr3h2fHxAhb2Wdjo08DafN=w1718-h836-no?authuser=0)

Finally (for now!). To be able to use either the laptop or even a tablet as a MIDI source but without involving USB (so it plugs into the 5 pin DIN MIDI board attached to Teensy) I got a £4 USB-MIDI interface from ebay that so far seems to work very nicely..

![](https://lh3.googleusercontent.com/pw/ACtC-3fzuu6oZUkmKne44NNP-hKC_YDXcYGaIEZ9cK5S-s_uMkYUVOQSccDocc20itaCbV0zd-N7Ldze8R6crOJWSl65VYghG8HKK2Hlu89CjmCQ2GWd9AKdCNf-PscVg4Mv1qLoQxcmyR_TZN1xylI7t8xA=w1718-h836-no?authuser=0)

In order to let the synth connect wirelessly to my main Sony HT-XT1 sound system and also my Sony WH-CH700N headphones I used the fact that Amazon where having a "Prime Day" to pick this Bluetooth transmitter up for a bargain price:

![Bluetooth adapter](https://lh3.googleusercontent.com/pw/ACtC-3cwMzM4QTifhGsR-w4Aij8gBAf9wtF1KlnuMeW2nPfGpoeL42q0nZe_8GZgTTYXaONvAs7SqpOaZ1YnkM63sSmKa2G4siyZP9_B2UWkLe52rCsMgXaOc1BTB0HbEu8_DN03zGeH5lICxsKtXQhEsZxF=w616-h896-no?authuser=0)

It's surprisingly small (the jack in the picture is a 3.5mm stereo jack to give an idea of scale) but it works wonderfully and allows the Teensy Audio adapter to connect to a powerful sound system. So while I have used a wired connection to a Logitech Mini Boombox previously this allows for the kind of deep sound system the output deserves. I can also use it to connect to non-Bluetooth devices like my old Ymaha SY-35 synthesizer which will allow me to play that through the sound system too. (I got a 3.5mm to 1/4" jack adapter on Prime Day too).

Perhaps my best buy so far is a bargain I got in a £40 eBay auction - an Alesis QX25...

![Alesis QX25](https://camo.githubusercontent.com/da7a0125168d5376e41534ea40eff4bbd00434d1/68747470733a2f2f6c68332e676f6f676c6575736572636f6e74656e742e636f6d2f70772f414374432d336478303078796956535a39454e536e4f5a545270464a56366c793278626d7a6f766b517866393170584a34304f354d535f644a2d68395262484e774653344e5343734e626b39324173496d32642d595a6a4a4b4d77786e4571736b564a415361735f2d3037627256617750657458367056352d303342452d5752436b6c3379396e4b563255703030565f76714a4d4830645359356b593d77313731382d683833362d6e6f3f61757468757365723d30)

This is a nice size when working alongside the other bits and pieces and most useful of all are the 8 encoder knobs and the assignable slider which can be used to deliver 9 of the most important synth controlling CCs. Most important of all is that unlike all the modern day usbMIDI interfaced keyboard controllers that are available this has the good old fashioned 5 pin MIDI DIN output plug that can either plug straight into the MIDI interfaced attached to Teensy or it can go into the USB interface above, through a program like Ctrlr that adds control changes to the data then back out to the synth.