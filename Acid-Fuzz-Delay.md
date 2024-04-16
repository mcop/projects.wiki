This never got a proper name and so the name it lives with is more a description. It was originally designed for a friend who had just got a x0xb0x - initially just as an adapted Distortion++, but I got a little carried away and added a voltage controlled delay based on the PT2399. As I played with the unit I discovered it was a lot of fun as an effect and a noise box in it's own right.

I built a few, one for my friend and two for myself - one of which got modified further to really slow down the delay as the way the sound disintegrates as the chip is run very slow is sonically very pleasing.


## Operation

Overview

The purpose of this document is to give you an idea what the controls do. It’s meant more as an introduction to allow you to explore further. The unit is made up of three parts - a fuzz circuit, a delay circuit and a modulation source for the delay. The fuzz and delay can be used independently of each other.

The fuzz is pretty simple and was originally tweaked to sound nice when used with a TB-303 or modern clone. In testing it also sounded nice with a thumb piano (with pre-amp) and a drum machine. Really hot signals (such as modular) will just distort a lot and will need attenuating as the unit has been designed to work with instrument level signals. Instruments such as guitars may need a preamp to boost the signal level before it reaches this unit. The switched controls can be quite subtle at certain settings. Adjusting the level of the signal into the fuzz will also have an effect on the sound.

The output of the fuzz has been normalised to the input so with nothing plugged in it will self oscillate. Bear this in mind when plugging it into your mixer! Switching the fuzz to bypass or dropping the level to nothing will stop the fuzz oscillating. 

The first thing to note about the delay circuit is that the delay chip used in this isn’t great! That’s part of the fun. The chip was designed for consumer karaoke machines rather than good quality audio. Normally circuits using it have filtering on the output of the chip to cut the noise it creates at higher frequencies. The tilt EQ used in this circuit offers an alternative approach. Turn it one way and it boosts the bottom and cuts the top. Turn it the other way and it cuts the bottom and boosts the noisy top. Coupled with the repeats knob this means the circuit feeds back on itself to the point of oscillation.
This was intentional - use it to make noise!!! (And watch your speakers)

The modulation section is designed to be very flexible. 
It can be a cycling triangle wave low frequency oscillator (LFO) with separate controls for Rise and Fall.
Or it can be a linear envelope generator triggered by either the arcade button on the front or an audio signal to trigger circuit. The input to the audio to trigger circuit is normalised to the delay’s audio input but will respond to any other rhythmic signal plugged into the external input including trigger pulses.

If it doesn’t appear to be responding the way you think it should it could be a few things.
1. Try tweaking the gain - if it’s up too high the signal won’t ever fall enough to turn off again.
1. The envelope won’t re-trigger until the Rise phase has completed. This is intentional and can be useful for dividing down faster trigger signals.
1. The signal needs dynamics (ups and downs) - percussive signals are what it’s designed for.

You may notice that the signal being sent into the delay circuit can be turned on and off by the triggering circuit - something else to play with. When used with the modulation section cycling at high speeds it can be used to create signal chopping effects.

The input of the delay is normalised to the output of the fuzz. You can take an output from the fuzz and delay at the same time and for this reason there are separate level controls for the dry and wet signals in the delay.
