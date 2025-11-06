I've recently given my Roland Juno 6 a full service and as part of it, fitted the Tubbatec Juno-66 modification to expand what the synth can do.

## 40 Year Service

![Modified Juno 6](https://github.com/mcop/projects/blob/main/assets/juno6.jpg)

My Juno was in pretty good shape despite being over 40 years old now. I decided to change all of the electrolytic capacitors on the power lines despite the majority still testing fine. My thinking being that this should give another 40 years! The quality of components originally used to build the synth appeared to be very good.

The main processor board was pretty delicate when it came to de-soldering and despite being very careful, quite a lot of solder mask came off as I removed some of the capacitors. Luckily the copper was fine so I tinned it but decided to lay most of the replacement capacitors on their side so I could keep an eye on the traces.

The envelope/gate switch was broken when I got this in the early 90's and I replaced it with a bodged toggle switch at the time. I've had a replacement for over 10 years - so that finally got fitted!

As I had all of the boards out, all of the sliders and pots got the full DeoxIT F5 treatment. The spray to clean them followed by the 100% liquid lubricant with the needle dispenser and the fader grease to restore a bit of resistance to the feel of the faders.

I already knew the manual LFO trigger button on the bender board didn't work but this was an easy fix. I de-soldered the switch and took it apart and then used a repair kit for remote control conductive rubber keypads to re-coat the conductive pad in the switch and a fine abrasive to clean the metal contacts.

## Tubbatec Juno-66

![processor wide view](https://github.com/mcop/projects/blob/main/assets/J66-1_2250×1500.jpg)

The Tubbatec upgrade for the Juno 6 and 60 replaces the original processor used in the Juno and adds MIDI and additional voicing and controls. Full details can be found via the links below. I also got the little controller they do which gives you controls for the additional features along with USB MIDI. See the second link for more details.

[Tubbatec Juno-66](https://tubbutec.de/juno-66/)

[Tubbatec Juno-66 Controller](https://tubbutec.de/juno-66-controller/)

![processor square view](https://github.com/mcop/projects/blob/main/assets/J66-2_1500×1500.jpg)

Getting the old processor out was quite an ordeal and involved a heat gun, solder wick, solder sucker, a couple of lolly sticks and a lot of care as well as the soldering iron. It took about 30 minutes and isn't something I want to do again in a hurry! It came out fine though and the chip still worked when I tried it back in the newly fitted socket.

I did a lot of the wiring that connects to the new processor before I got the kit as I already had the Juno apart and as I wanted to store the old processor inside the synth I added a bit of stripboard to hold the chip and a header that connected to the wiring I'd already installed.

For the pitch bend mod, I realised there was a spare pin (19) on one of the headers on the bender board so connected the loose end of the 30k resistor to pin 19 on the header and as I have crimps and tooling for that kind of connector, added a wire into the housing which I ran back through the existing loom. The filter mod and MIDI connectors were fitted as described in the installation manual except I used 7/0.2 wire and terminated it in a header which connected to the added stripboard.

![bender board wire](https://github.com/mcop/projects/blob/main/assets/J66-4_1500×1500.jpg)

It was only when I went to test the new features that I realised the Key Transpose was only working intermittently and quite often double triggering when it did work. Using a continuity checker I sussed that the switch was a double switch and the other side was working fine. So, with a refresh of all the solder joints and a few link wires installed on the back of the PCB, I had a fully working button again - which as the Key Transpose button becomes the function button for the upgrade, was a bit of a relief!

![key transpose fix](https://github.com/mcop/projects/blob/main/assets/J66-3_1500×1500.jpg)

The Juno66 controller for the mods fits perfectly in the empty space next to the Chorus controls. I added sticky backed magnetic tape to mine to keep it securely in place although it does come with rubber feet.

![Juno66 Controller](https://github.com/mcop/projects/blob/main/assets/juno66controller.jpg)
