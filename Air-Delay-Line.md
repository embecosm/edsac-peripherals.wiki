The basic air delay line is quite simple to make but will suffer large amounts of information loss due to reflections in the tube. A more complex design can include parity bits to restore the information. For the chip hack, I created a simple design that used an active buzzer that could generate a sinusoidal wave that could be easily received by the microphone and included a interrupt function to make the information flow as fast as possible.

---
### Compounds list ###

* Tube (use a small diameter so as to reduce echos and reflections)
* Microphone circuit ([CPC site](http://cpc.farnell.com/velleman-kit/vma309/sound-sensor-module-for-arduino/dp/SC14406), [data sheet download from Elegoo Upgraded 37-in-1 Sensor Kit V2.0, small sound](https://www.elegoo.com/download/))
* Speaker/ buzzer circuit ([CPC site](http://cpc.farnell.com/velleman-kit/vma319/active-buzzer-module-for-arduino/dp/SC14416?ost=sc14416&searchView=table&iscrfnonsku=false&ddkey=http%3Aen-CPC%2FCPC_United_Kingdom%2Fsearch), [data sheet download from Elegoo Upgraded 37-in-1 Sensor Kit V2.0, active buzzer](https://www.elegoo.com/download/))
* Arduino Cuttlefish (can use any Arduino)
     ** ([Buy from Ground Electronics](https://groundelectronics.com/products/cuttlefish-kit))
* Wires longer than the tube (both circuits will need GROUND, +5V, and SIGNAL)
* LEDs (mainly for testing purposes, so that output or input of each circuit can be seen from the other end of the tube)
* Oscilloscopes are very useful for circuit testing (recommend: TBS 1072B)
* Breadboards are also useful

---
### Further ideas for another day ###

Over the course of making the delay line there have been a number of ideas that have been removed from the design to simplify to due to time pressure. If you are making your own delay line and would like a challenge, please try including some of these ideas in your designs.

* Try using light instead of sound
* Parity bits and edge case fixers
* Remake the microphone or speaker circuits
* Volume control for speaker

---
For [[Blog Post]( http://www.embecosm.com/2017/08/31/air-delay-lines/ ‎)]