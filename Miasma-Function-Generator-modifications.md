
These notes document the modifications I made to my build of the original PCB's for the Sin Phi Miasma Function Generator. The panel and boards were kindly given to me by a friend and apart from the changes noted here the module was built according to the documentation on the Sin Phi site. I believe the PCB's have been updated since so this information is provided here for reference.

If I were to build this again, I'd build it without the AD633 as it's a function I never really use on this module. After building this I built a few of the CGS/Serge Slope Generators which is what this and the Rampage were based on and much prefer that circuit in use in my systems and would build more of these rather than another Miasma or Rampage.

## 4QX output modification
I decided to go for the [AD633](https://www.analog.com/en/products/ad633.html) 4 quadrant multiplier build version and although it worked I noticed that the output was inverted and clipped slightly as the gain seemed to be to much on the op-amp following the AD633. This would mean envelopes would range from 0 volts down to about -10 volts. As this wasn’t much use to me I decided to modify the circuit so the output would be a positive signal.

![miasma01](https://github.com/mcop/projects/blob/main/assets/miasma-4QX-00.jpg)

Here we have the original inverting circuit and the modified non inverting circuit with the gain adjusted so it no longer clips.

![miasma02](https://github.com/mcop/projects/blob/main/assets/miasma-4QX-01.jpg)

My modification in all its messy glory!
Firstly, ignore the link wire to pin 12 of U8 – I removed a pad here while removing the chip I’d trashed while experimenting and had to make a little fix!

It will be easier to implement this mod before fitting U8. Pin 10 needs to be lifted as its normally connected to 0v. This is easier to do by straightening the leg before fitting the chip. Alternatively, the traces below the chip could be cut so the pad is no longer connected to 0v – but do check this with a multi-meter before fitting the chip.

R67 need to be replaced. It’s originally 220k and needs to be swapped for a 24k.
R60 isn’t fitted buts its pads are used for the mod. Solder a link from the R60 pad connected to pin 5 of U9 to pin 10 of U8.
Solder a through-hole 62k resistor between the other R60 pad and the end of R41 which is connected to 0v.

![miasma03](https://github.com/mcop/projects/blob/main/assets/miasma-4QX-02.jpg)

Same modification from a slightly different angle!

## Cycle Input modification
I’m not sure how the Cycle input was intended to work but it did nothing unless a trigger was applied to the trigger input at the same time as applying a gate to the Cycle input.

This modification changes things so that applying a gate to the cycle input also triggers the circuit to start it cycling.

![miasma04](https://github.com/mcop/projects/blob/main/assets/miasma-cycle02.jpg)

The modification is very simple and involves fitting 2x 1N4148 diodes between the cycle inputs and the trigger switch legs for that channel. Only thing to watch out for is the switch legs being on the opposite side from the cycle inputs. Wire is soldered to one of the diode legs so the mod will reach!

![miasma05](https://github.com/mcop/projects/blob/main/assets/miasma-cycle01.jpg)

You may also notice the wire link in the bottom left corner. This is a modification highlighted in the [ModWiggler build thread](https://www.modwiggler.com/forum/viewtopic.php?t=178637&sid=ccfae9815cf1c24ff8eed8bc2b8e5640) as the 0v pin of one of the jacks isn’t connected to 0v.

