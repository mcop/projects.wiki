Two SSI2164 based linear VCA's based on Mike Irwin's classic design with added switchable normalisation to control the VCA's.

Originally designed to be a 7dials module, it was put on hold as the Covid pandemic impacted the availability of the op-amps to be used in the project. As I decided to stop working with 7dials it never went any further but many live happily getting regular use in the systems of myself and other friends who built them.

![vca image](https://github.com/mcop/projects/blob/main/assets/vca2-1.jpg)

## Operation

**Controls** (from top to bottom).

* VCA A - CV A - Attenuverter
* VCA A - BIAS - 0-5V
* Switch to select CV from VCA B fed to VCA A
    * Left - CV B input
    * Centre - Off
    * Right - Output of VCA B
* VCA B CV level

Jacks
* CV, In and Out connections for each VCA

## Why the switch?

The switch has been added to allow some normalised functionality without additional patching.

* When the switch is set to 'CV B', a control voltage put into the CV input for channel B will be fed to both channels. This could be used so that 1 envelope could open both channels at the same time or as the CV
* When the switch is set to ‘Out B’, the output of VCA B is routed to control VCA A. This could be used for instance to modulate an envelope with a Velocity CV or to fade in an LFO for Tremolo effects.

In both instances a signal can be sent into the CV input for channel A simultaneously with the two signals being summed together.


The PCB also has headers for two additional inputs per channel. These are summed with the normal input for each channel.

![another vca image](https://github.com/mcop/projects/blob/main/assets/vca2-2.jpg)

## Documentation

* [Google Sheets BOM](https://docs.google.com/spreadsheets/d/1uBFbuDs-kVvFDZtQCn2cW9xy_PaEtBwQ9WEZxYELvG8/edit?usp=sharing)
* [Schematic](https://github.com/mcop/projects/blob/main/assets/Slim-VCA-V2164-v2-2-Schematic.pdf)
