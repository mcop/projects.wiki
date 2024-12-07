This was an early circuit that developed through tweaking and adding to the delayed pulse generator circuit from Ian Fritz's excellent 4x4 Envelope Generator as I used it. At it's heart are two 555 based timers that can either be used individually or are normalled so one feeds into the other.

I'm just posting the schematic here along with a description of operation in case anyone is tempted to tweak and add themselves. The Doepfer A-162 Dual Trigger Delay appears to be a simular dual version of the 555 timer.

## Operation

![Dual Timer Panel](https://github.com/mcop/projects/blob/main/assets/Time-Legend.jpg)

* **A.** Pushbutton for top channel.
* **B.** Pulse length for top channel. Trigger pulse to @3sec.
* **C.** This switch selects whether channel one responds to the leading edge of a signal applied to it or the entire length of the signal. When in the first position the output will be determined solely by the length control (B). When in the second position the output will be either the length of signal sent to it or the length defined by the length control (B) - whichever is longer. NOTE: the two channels will not oscillate if the switch is in the second position.
* **D.** Input for top channel. This is logically OR’d with the pushbutton. As this (and the input to the lower section) is a comparator based, any signal that passes the circuit signal can be used as an input. So that could be an LFO, VCO, noise circuit or anything else you can think of.
* **E.** Output for the top channel.
* **F.** This switch controls whether the output of the lower channel is fed back to the input of the top channel. When switch (C) is to the left and the input of the top channel is held high (by either the pushbutton or a gate) the two channels will oscillate with the rate determined by the two length controls. When this switch is to the right, the button isn't pressed and nothing is connected to either input, the two channels will oscillate. Pressing the button or plugging anything into eiter input will stop the oscillation. To restart oscillation re-activate the switch.
* **G.** Pulse length for bottom channel. Again, trigger pulse to @3sec.
* **H.** Input for lower channel. With nothing inserted this is normalised to the output of the top channel.
* **I.** Output of the lower channel.

## Possible Uses

1. Two independent trigger or fixed length gate extractors.
1. With the lower channel feeding back into the upper channel it can be used to generate a stream of pulses whenever a gate (or the button) holds the input of the upper section high.
1. Again with the lower channel feeding the upper section which is being used to extract trigger pulses from an input, this can be interrupted by the the lower section to create breaks in the stream.
1. Send a stream of trigger pulses to the input of the upper section and also to an OR gate. Also send the output of the lower section to the OR gate. Feed the output of the OR gate to an envelope and use it to create closed/open hi-hat style rhythms.
1. Using the push button on the upper section to create either fixed length triggers and gates or with the switch in the second position a gate for as long as the button is held.
1. Use the two sections as a trigger delay.
1. Feed the two outputs to a DC mixer and then send the output of the mixer to the exponential FM input of an oscillator.
1. Use the module to divide down a faster clock stream.



### Schematic

* [Schematic](https://github.com/mcop/projects/blob/main/assets/4HP_Timer_Modded.pdf)