# Building my own synth.

Long story short. I owned a Casio VL-1 VLTone...
![VL-1](https://encyclotronic.com/uploads/monthly_2016_12/Casio_tone_vl_1.jpg.df4fc87e7dd4fa23220b38502c5db283.jpg)
It was too cool for cucumbers. Google it if you don't know it. Ostensibly a calculator but with a piano keyboard, a number of tones, a number of rhythms and possibly coolest of all... an **ADSR**. If you just said "WTF?" you may be in the wrong place.

My VL-1 died, something about the zebra strip that connected the small LCD to the main PCB.

Ever since I've wanted a portable keyboard that would have a small set of keys and some way to fiddle with noise sources to "shape" the tone.

This idea resurfaced recently and I started to wonder how one could build a "synth" from scratch. At first I looked at the old Yamaha chips used in home computers and whether something like that could be bolted onto a micro to make a "noise box". But then I hit sites where others who wanted to build their own synths were asking how to do it. Perhaps key to all this was this page:

[5 Things to consider when building your own synth](https://ask.audio/articles/5-things-to-consider-when-building-your-own-digital-hardware-synthesiser)

This particular site was a bit of revelation as the 4 types of "brain" it suggested for the heart of your synth were:

1. Axoloti
2. Arduino (Uno)
3. Teensy
4. Linux SBC (like RPi etc)

As I have strong interest in AVR micros then 2 interested me most but as the original Teensy were just "small Arduino" but also with AVR CPUs I thought that was possible but surely neither an Arduino nor a Teensy have the kind of sound processing power you might need for a Synth and would need some kind of additional hardware support like some kind of "sound chip". How wrong I was.

Now by a strange irony I was actually the author of this thread: 

https://www.avrfreaks.net/forum/whatever-next-fastest-arduino-so-far

In that I pointed out to AVR users that there was an "Arduino" but instead of the usual 16/20/32MHz AVR it had a 600MHz ARM processor. Now that is the kind of computing power that could do a LOT of realtime audio processing.

So I looked into Teensy and found that the Teensy 4.0 and Teensy 4.1 (for about £20 and £28 resp) also had an "Audio Adapter" which is basically a fancy DAC that uses I2S (serial interface specifically for PCM audio) to connect to the I2S peripheral in the Teensy and act as a sound output (and possibly input).

So I started to look at what you could do with Teensy 4 + Audio Adapter to make a synth and that's when I found this inspirational set of YouTube videos by Dave at "Notes & Volts":

* Pt 1, details: https://www.notesandvolts.com/2018/05/teensy-synth-part-1.html 
  video: https://youtu.be/UJcZxyB5rVc
* Pt 2, details: https://www.notesandvolts.com/2018/06/teensy-synth-part-2.html 
  video: https://youtu.be/qWd60HWCCVI
* Pt 3, details: https://www.notesandvolts.com/2018/06/teensy-synth-part-3-keyboard.html 
  video: https://youtu.be/IoADj8dvTQc
* Pt 4, details: https://www.notesandvolts.com/2018/07/teensy-synth-part-4-adsr.html
  video: https://youtu.be/wHkcb9NAnzs
* Pt 5, details: https://www.notesandvolts.com/2018/07/teensy-synth-part-5-waveform-select.html
  video: https://youtu.be/RQWKPd6XH54
* Pt 6, details: https://www.notesandvolts.com/2018/08/teensy-synth-part-6-filter.html
  video: https://youtu.be/6VDNHlFealo
* Pt 7, details: https://www.notesandvolts.com/2018/08/teensy-synth-part-7-pitch-bend.html
  video: https://youtu.be/O1TU3DiBy4E
* Pt 8, details: https://www.notesandvolts.com/2018/09/teensy-synth-part-8-lfo.html
  video: https://youtu.be/zphkBTkOIyQ
* Pt 9, details: https://www.notesandvolts.com/2018/11/teensy-synth-part-9-midi-input.html
  video: https://youtu.be/l34CNfwfuIY
* Pt 10, details: https://www.notesandvolts.com/2019/01/teensy-synth-part-10-hardware.html
  video: https://youtu.be/Inwbu9DgVeU

Thus inspired I ordered up some [Components](https://github.com/wrightflyer/Synth/wiki/Components)

I then tried some initial [Experiments](https://github.com/wrightflyer/Synth/wiki/Experiments)