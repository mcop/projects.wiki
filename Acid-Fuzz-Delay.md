This never got a proper name and so the name it lives with is more a description. It was originally designed for a friend who had just got a x0xb0x - initially just as an adapted Distortion++. I got a little carried away and added a voltage controlled delay based on the PT2399. As I played with the unit I discovered it was a lot of fun as an effect and a noise box in it's own right.

I built a few, one for my friend and two for myself - one of which got modified further to really slow down the delay as the way the sound disintegrates as the chip is run very slow is sonically very pleasing.

![unit picture](https://github.com/mcop/projects/blob/main/assets/fuzzdelay-768x601.jpg)

## Operation

### Overview

The purpose of this document is to give you an idea what the controls do. It’s meant more as an introduction to allow you to explore further. The unit is made up of three parts - a fuzz circuit, a delay circuit and a modulation source for the delay. The fuzz and delay can be used independently of each other.

The fuzz is pretty simple and was originally tweaked to sound nice when used with a TB-303 or modern clone. In testing it also sounded nice with a thumb piano (with pre-amp) and a drum machine. Really hot signals (such as modular) will just distort a lot and will need attenuating as the unit has been designed to work with instrument level signals. Instruments such as guitars may need a preamp to boost the signal level before it reaches this unit. The switched controls can be quite subtle at certain settings. Adjusting the level of the signal into the fuzz will also have an effect on the sound.

The output of the fuzz has been normalised to the input so with nothing plugged in it will self oscillate. Bear this in mind when plugging it into your mixer! Switching the fuzz to bypass or dropping the level to nothing will stop the fuzz oscillating. Moving the other controls on the fuzz will adjust the frequency of oscillation.

The first thing to note about the delay circuit is that the delay chip used in this isn’t great! That’s part of the fun. The chip was designed for consumer karaoke machines rather than good quality audio. Normally circuits using it have filtering on the output of the chip to cut the noise it creates at higher frequencies. The tilt EQ used in this circuit offers an alternative approach. Turn it one way and it boosts the bottom and cuts the top. Turn it the other way and it cuts the bottom and boosts the noisy top. Coupled with the repeats knob this means the circuit feeds back on itself to the point of oscillation.

This was intentional - use it to make noise!!! (And watch your speakers)

The modulation section is designed to be flexible. 
It can be a cycling triangle wave low frequency oscillator (LFO) with separate controls for Rise and Fall.
Or it can be a linear envelope generator triggered by either the arcade button on the front or an audio signal to trigger circuit. The input to the audio to trigger circuit is normalised to the delay’s audio input but will respond to any other rhythmic signal plugged into the external input including trigger pulses.

If it doesn’t appear to be responding the way you think it should it could be a few things.
1. Try tweaking the gain - if it’s up too high the signal won’t ever fall enough to turn off again.
1. The envelope won’t re-trigger until the Rise phase has completed. This is intentional and can be useful for dividing down faster trigger signals.
1. The signal needs dynamics (ups and downs) - percussive signals are what it’s designed for.

You may notice that the signal being sent into the delay circuit can be turned on and off by the triggering circuit - something else to play with. When used with the modulation section cycling at high speeds it can be used to create signal chopping effects.

The input of the delay is normalised to the output of the fuzz. You can take an output from the fuzz and delay at the same time and for this reason there are separate level controls for the dry and wet signals in the delay.

### Connections

* **fuzz in** - Instrument level input to the fuzz circuit. If nothing is plugged in this input is normalised to the **fuzz out**.
* **fuzz out** - Output from the fuzz circuit.
* **delay in** - Instrument level input to the delay circuit. If nothing is plugged in this input is normalised to the **fuzz out**.
* **delay out** - Output from the delay circuit.
* **ext in** - External signal input to trigger the envelope circuit. A trim control is provided to adjust the level of this signal. If nothing is plugged in, this input is normalised to the **delay in**.
* **pwr in** - 12 Volts DC input. This input is diode protected against reverse polarity.

**Please Note** - This unit is capable of producing frequencies which could be damaging to speakers. Please take precautions such as turning down mixer levels before plugging this unit into your amplification system.

![controls image](https://github.com/mcop/projects/blob/main/assets/AcidFuzzDelay-Key1.jpg)

### Controls - Fuzz

1. **bypass** - Will bypass the fuzz when something is plugged in or it will stop the fuzz self oscillating when nothing is plugged in.
2. **overdrive** - Switches an overdrive circuit into the gain stage.
3. **bottom** - Switches a boost to the bottom end into the circuit. This may not always be noticeable as it depends on the harmonic content of the circuit. 
Both of these switches will effect the frequency the Fuzz self oscillates at.
4. **drive** - Adjusts the gain of the circuit being fed to the clipping (fuzz) stage.
5. **level** - Adjusts the level coming out of the Fuzz.

### Controls - Delay

7. **bypass switch** 
    * **Up** - Signal is sent to the delay dependant on the mode selected and dry signal is taken after the switch that feeds the delay circuit.
    * **Middle (on)** - Signal is sent to the delay dependent on the mode selected and dry signal is taken before the switch that feeds the delay circuit.
    * **Down (bypass)** - No signal is sent to the delay. Signals will still come from the delay circuit until they fade away.
8. **mode switch**
    * **Up (on)** - Signal sent to the delay is constant. 
    * **Middle (fall)** - Signal is fed to the delay in the Fall cycle of the Envelope/LFO. 
    * **Down (man)** - Signal is sent to the delay when the pushbutton is pressed or when the external input is high enough to trigger the envelope depending on how the **env source** switch is set on the modulation section. This will still be the case if the modulation circuit is in cycle mode. 
9. **dry level** - Adjusts the amount of dry signal sent to the output.
10. **wet level** - Adjusts the amount of wet signal sent to the output.
11. **repeats** - Adjusts how much of the wet signal is sent back to the input of the delay stage.
12. **tilt eq** - Turned counter clockwise the low frequency is boosted and the high frequency is cut. Turned clockwise the high frequency is boosted and the low frequency is cut. As this adjusts the signal level, it also effects the amount of signal fed back into the delay.
13. **time** - Adjusts the initial delay time.
14. **mod level** - Controls the amount of modulation to the delay time. If the modulation circuit is not cycling this knob will still have an effect on the delay time.

### Controls - Modulation

15. **trim** - Adjusts the signal gain from the external input or delay input if nothing is plugged in. The circuit will work best with signals with varying dynamics such as percussive signals.
16. **env source** - Envelope trigger source.
    * Up (man/gate) - Envelope will be triggered by the pushbutton and will be held high for as long as the button is held after the rise phase of the cycle completes.
    * Middle (man/trig) - Envelope will be triggered by the pushbutton but will fully cycle through rise and fall even if the pushbutton remains held.
    * Down (ext/trig) - Envelope will be triggered when the external signal is high enough. It can't retrigger during the rise phase but the envelope will retrigger during the fall phase.
17. **env/cycle** - 
    * Up - The modulation circuit operates as an envelope generator. 
    * Down - The modulation circuit cycles as an LFO and is unaffected by the external input or push-button. 
18. **range switch** - Selects the cycle speed range of the modulation circuit.
19. **rise** - Adjust the rise speed of the modulation circuit. 
20. **fall** - Adjust the fall speed of the modulation circuit. 
21. **push-button** - Creates an 'On' signal which can be sent to the switch on the delay input and also triggers the envelope.

### Media
* [YouTube Playlist of using the unit to process things!](https://youtube.com/playlist?list=PLdCFuYXkgoB77OxXY1-sdCkAjTfT6pfhD&si=Q7CAFRPr-6q28Cpc)

### Documentation

There are modifications to the circuit shown in the schematic detailed in the wiring document.

* [Schematic](https://github.com/mcop/projects/blob/main/assets/AcidFuzzDelay-V0.2.pdf)
* [Wiring Diagram](https://github.com/mcop/projects/blob/main/assets/AcidFuzzDelay-Wiring-Diagram.pdf)
* [PCB Top image](https://github.com/mcop/projects/blob/main/assets/AFD-PCB-Top.png)
* [PCB Bottom image](https://github.com/mcop/projects/blob/main/assets/AFD-PCB-Bottom.png)

### Further modifications

On a later build I modified the circuitry that controls the delay time and modulation depth. This is the version used in the videos in the YouTube playlist.

* [Schematic](https://github.com/mcop/projects/blob/main/assets/AFD_DelayTimeMod.pdf)