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

![](https://lh3.googleusercontent.com/iaWiFW6UNS9v_I15dkQkmVSHI2-AQDLQM_5oM1UoelRxYnerF4w4bvQKs1XbXkbC1HlkjzP08VmcG4Km38plEX3lxLDUP5yVm1kMv4r6-l6KtFzeAU_uQOdAktNFKdNItsv0mxL-XspXaDmvQeMocVI2oB9SQ5jYRxKar4SYPivmPWK10Kl7s9mDnjQyMmQUt934uudQkVoDxMpWIU2RLRVjbncplHGXTwH7nbVM298iPCNFunUXJip7NSc10IpXDttvdS8sNjsoWENkB8plTSZ1eXX4OLE65AfXwS_epWE918JTds8hmvyD6rhWO7eDpDKrxF9eBZS4Szapxa-woXWWb4uKYVkqTPPxzaeUmT4bktI5f9pX5V6r_55VVYTV2p7qHQrsmtOTU5lxaaHC_a2sZ2m89BaTa95QLYvirKY-NI1XjKP-cRi7BLEcwGnsBskhm8vlghBLs6buuZuNTmWbGihgovkalU0P5MWTMXyJyIZWREvyYrwL4D4bOGjROX89gTqzZ0Zwwc8VO1pLMiQkaAHgoaXDDAdsP0S1A1gUtPvdbyYlZTg7L7c3CKgDk-91sjGFQ-QIinuWgydPmc8SJBSfaR5w0QO3Tq6ZoVQB0-sOufQoSfBJXYdcHK7WtWcYTngiKOz_nvN02ITXFkoxPUergaEQOfEvRSp0YG26skjd6SkPOJS3XjdH=w1718-h836-no?authuser=0)

Another recent purchase was a job lot of 16 channel multiplexers (CD74HC4067 pre-mounted on boards) that would allow the connection of a number of encoders/joysticks to just a handful of pins on Teensy:

![](https://lh3.googleusercontent.com/UUNEVHVTAAMCQuXPkux4ssd_wZ843kHZarI7HuB_xogyn1xv3jvpHL36FkX-i-F7yDMtDHhT-XkS2RkPv72fsCOiDEy9rwfjycmoHx753hzrkqNQgQyBGrZ5L_dPrUaqFXg1cRWgjr35TCUiAIaxhvPDU8ig6eUZVC1l5colOdqcVq34of8p6gyywOuVhi2a9V7fdf58OSGwoAtt9HbZVT-SOUfYpEAfJpHpFM0EMqZ6_QcGtWlt35Q2diuxYQ2UsFl6pFqdCMLPZCZrKfibNgH5FxOElzZIU16SmIwZ74k_FTJtSmbi-vtdibODQa6hgFcSFcMjItplG_2FYGn9o2wJqRauP4nFUxOoESd_lykW7mneGiTMpy--0ee7ELIlgpEhGXW5y1EaOTnBWKakMUUSXhjKrUnV54akFOuBzOrW0vkSNn4dkmOPyFAiKzgMYomXmucuNQJXkaYqHCK1g5sHB8Vs_BL3qJCygjqsGYX3ceNjAUUeFqBxZE5yVmpylS9uiZJCtRApyCL9hjYLMhCMjg1MCPdmhyHlPOqImMysrNzRsywKx7qUWgWoxOZT8WhV-a4hN4CPiY3Mx_sfdDOrydTMwySAO7xosTgucBh2P1SlVkuEBQ9bxQ4M4ck2ajHccidwImvPZAoufVZ_vs7d4HFFsI5JLCaaBaBoylgpVbqT3j_KkrfvfNwN=w1718-h836-no?authuser=0)

Finally (for now!). To be able to use either the laptop or even a tablet as a MIDI source but without involving USB (so it plugs into the 5 pin DIN MIDI board attached to Teensy) I got a £4 USB-MIDI interface from ebay that so far seems to work very nicely..

![](https://lh3.googleusercontent.com/Jjk58ceQuQXxtlVPqaDM4yeMgzADUmuGEqo2XknnfvJCbhtZ9wcy4yIUZDeMVmtf3cCBpC4OUEdvQ3mWn2zMnSUZsk7fMNvhixmWTo4u1rJ7kDQ1BhTV5MktkLdbdD-n_w-XPceAAUESKbaPz8wtS4QpQ16ffpKlp3ibbW7pXzS_Lg3dOZygMTliNGnv7wwlHqAbB4SjLvLBMLxeK7-V12uNJjLFF0rqMjxkv_wAXxr7RrelC7cz3zuBncUyAAFe1EbdPpwyclRqA4VLIOp6ExgdmtJcGTIYU0MLME239fooQ--o6rlgTL7zcGhPYx3ozeryMB8Fqf_618z3tbKXT4hYDwbaoL9PMde5e2YMINBe0QotAjzbKvzmUnYO2lPIhRgSL1qvr1o1ZG3g9OGwkAPz0Pu9AllEjnsv4bM8pDHE3MKj-RQS160Glb038Y_hDhjbE_8LjDnWasxmFY3iYeUN_4wgamFmYDAyphkXBqNXwPQ1z_azXD0r4IvLhy6j1Z5aadYHFshiiISKdWEGBtpfqx-RRrqeFN65QPsgpiGPUln_OHfg3su-oA-MPrgpllaTudz5yCLRH1tKIF4cu7RZTqUNwemlJ0oZBUf1nz3kN4VG2Or89Vw4plk8JDCxSlj_R-P0hWgpVddVX3WeVeetf0t-qLlKYAJHFn2F7KFJTcKgFm7jeNagL_JU=w1718-h836-no?authuser=0)