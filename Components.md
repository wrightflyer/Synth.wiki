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

![](https://lh3.googleusercontent.com/MOMIwCI7IVqVbFwJcJ16rooVO7mwuQCvBqwqdcGc5BlfrHbh8EPEvtqC_YWigjtdCx9piERQFzHZeFTa4OEdaHEPcPgM8XbEzOqcIqEbpvqVpMTnuqvxMxGfkGquIrPJ6zsZm5PRn0AUYOAdJotO2vY2wbjg8GrcHbqg3R8G0raNMLwGtlzhPRWJXYhvJjTFe4ysszNrNVdxr7ZhO_E_KMErncH0kpX-vczVjNwjMkR6OXqzH513ZkqfhPvSzjByVF9k1ZuKoDI6Mwlt-uqL9hHPH9mSzdJSkCSS6LcNBh0KpIaoJA0peYGSEa7Obj4E2wqtWPYlksKc4Txoj6v7qga_n5BUKgsLDivmG0MmZKtrTscsWSJz-78yY5a1zWbyitnSzXYnKLze3WAlJRD4XLyetHjUHIvnLdDTJVNegL3rWehxmQr0OIesgqGli4eamrLMYJfjEP0rBzl0LixViijUO6VqBKCyh-5pOPNfcrr_Pd5pWlsLpvNt5Bd4My2R25Mg-jzyCPffasX_Fbruiz6_BSPgJHdDJnUfC63dYRCJhCK1izsTMHDmWXNVNwfaSiaJ7i97rx9zepIkPrVqh2oZ7X2FM-pDFS_-Tp4lKMaFQIh7LAa6Y6EivPR5HiO-JGI14QiG6fQTF-MzgCGYka5XUs0tEE8gwmcchBQ-z0FV-MYB2TsLOb7JshAv=w1366-h665-no?authuser=0)

Another recent purchase was a job lot of 16 channel multiplexers (CD74HC4067 pre-mounted on boards) that would allow the connection of a number of encoders/joysticks to just a handful of pins on Teensy:

![](https://lh3.googleusercontent.com/E6aeYPViQmwHSM_gBM2OK-FBlkBs-gMpe9b0nUxL-C7MXEnK9NiL_hR1L0l5r1wlyWxS6k2GsVFSeQdN1WfMkynuAQdJj1WODmA9rB4_jWd7UmDSyCVczkiMn_4qmOctX-6rutqbgR5lZRKJlUEaFCQ3VLLuijKYukbILRNyCI1AETD-Gx4jNT9vb5OSsL3Q3U2C3s0O6eynR_lHksThj_65PFXwSFtXWWtxn9vHbLaKis7K3GNu3lq0T8dgzEDxwRndBg6DjkTIThEnbQBeMAAe8IWJDgjVsO5IOROGaAarKGUHBHKeXMJXQbCOpTV8NNNWqcB3ifgX7ej9xStjbpnSdj8nkDuMw8yTp8hvuHyuxnr803L6Bd07KlGQKXPm66FdHNvhEunXuwSKmR9SZmTbZoXFs7VhJ7f_XywPNnAEeyxi29JWDqBTMWi60jrKtrytlexhJuSfYKYCtJYnYnDVA5PPC1_OW7W7xCdx9aPHkXGRqs90yPG9i5prZEIwXVLyqEACXBtXYZda2TTqBA_ekMjrsSRVcGMK0sil9xzSiT9ZCQgfStt5kTwgDXcOZwO4hXCvrJy5C9zeDErm_eRj8Qq8KETBpMe1ZXoHoGJYyQhrVqoW8KrEsleuLEx1vC5kaL2_B-8e3MP1t4EJEWU4VXNrZuv5DbyH39YHktUc1Wpl7vf4lnskCc5j=w1366-h665-no?authuser=0)

Finally (for now!). To be able to use either the laptop or even a tablet as a MIDI source but without involving USB (so it plugs into the 5 pin DIN MIDI board attached to Teensy) I got a £4 USB-MIDI interface from ebay that so far seems to work very nicely..

![](https://lh3.googleusercontent.com/5QBjlTFFKL7UCe8PDFIwIH9Zl6HIrJG3-H1PEtcsdsTCImu02ZyFITlcwZRzJZrrI4g_Edu5yTgPsKjAZ2OfGEN_3cA0r3B7b8I49FRRseyF3og2Wv0utNUup7dusti0GIgo6YB17-Fv4XXas4nh9osDR1mi2_VbFt1WsaOaCV5GDlqlma4afeN-nALIKWc5Ha6B2_HQGo2JbvWYvim2rCAghv4e90I3qkTTUGcw6UdPG4a0arZtEH4_Zu6l19L5mUUI2OA46dGD698RxZ33DQbk7h_opvtwvas7nIjb7zwwUXGBFWGFstsiaqPSvwII1tagRjns4aVitjKPMLIOkSuHBrTvWhML9QA3y_avIrw4tn2AbSD5EotSBwb6lJlrxp1TKrRQo1Wu9nlm9_pf8gx-VyCZ9QODJdMENDqsEUhw_karQekKG05mo0DQVX5SMC_vt5PlTekGplsk5U8dgdC95GjqoUqk71a0H86qS0uPQm3Jni-bRQl6NUqGA6i5yn7bxKaO_JMAM8IlQ1UtpkJm18C4PH9INb_0pohw1I9FOyNzL9VGfH1kL1XapxzCTZ_DC9PVnT27_8m7GmoyrZMWBBqpe_ZEeursNvPdBRAFDsDhS5iR74PaKnM3NxtmTQkViUHAdKoMroA7qEchRQkPXDCcga-AaQVTskmnHJ_v88-EFUi8LXZUAFXd=w1366-h665-no?authuser=0)