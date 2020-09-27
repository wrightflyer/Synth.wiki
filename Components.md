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