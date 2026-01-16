I've wanted a joystick controller for some time and finally got around to designing one. I'm rather pleased with the result and now have 3 across my cases and have a lot of fun using them for modulating and mixing signals as I play.

![vca image](https://github.com/mcop/projects/blob/main/assets/Joystick-Wiki.png)

## Operation

The joystick controller has two functions - firstly as a CV generator and secondly as a VCA based signal mixer.

Two CV signals are produced for each axis of the joystick's movement with four bipolar LED’s showing the status of each output - Green for positive voltages and red for negative voltages.

On the horizontal X axis we have:

* +X with the signal increasing as you move the joystick from left to right.
* -X with the signal increasing as you move the joystick from right to left.

On the vertical Y axis we have:

* +Y with the signal increasing as we move the joystick from bottom to top.
* -Y with the signal increasing as we move the joystick from top to bottom.

When the joystick is in the centre position all outputs will be at approximately half the output range for Unipolar signals and 0V for Bipolar signals.

The output range for each axis can be switched between 5V and 10V (+/- 2.5V and +/- 5V  in Bipolar mode)

The VCA’s are set up as linear crossfaders. The output is the fade between two inputs on each axis. Additionally there’s a ‘Both’ output which is the sum of both axis.

The VCA’s are DC coupled so will accept CV signals as well as audio.

## Documentation

Gerbers are for personal use only - you are welcome to get boards made for your own use but you may not sell them.

* [Schematic 1 - Control PCB](https://github.com/mcop/projects/blob/main/assets/Joystick-v005aControls.pdf)

* [Schematic 2 - Voltage Processing PCB](https://github.com/mcop/projects/blob/main/assets/Joystick-v005aVolts.pdf)

* [Schematic 3 - VCA's PCB](https://github.com/mcop/projects/blob/main/assets/Joystick-v005aVCAs.pdf)

* [BOM](https://docs.google.com/spreadsheets/d/1QRXReoiJqo6z_cM6Prh1duELl15iQNs6uhnlgTyeMCo/edit?usp=sharing)

* [Front Panel Gerbers](https://github.com/mcop/projects/blob/main/assets/Joystick-Panel_gerber.zip)

* [Control PCB Gerbers](https://github.com/mcop/projects/blob/main/assets/Joystick-v005aC_gerber.zip)

* [Voltages PCB Gerbers](https://github.com/mcop/projects/blob/main/assets/Joystick-v005aV_gerber.zip)

* [VCA's PCB Gerbers](https://github.com/mcop/projects/blob/main/assets/Joystick-v005b_gerber.zip)

PCB's have been verified by my own builds. It is assumed you know what you're doing with regards to ordering and building the boards. I accept no responsibility for anything that goes wrong with your builds. No files are available for assembly by PCB manufacturers - you will have to solder by hand.
