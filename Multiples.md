The same circuit in two different form factors. Two channels in 4HP and 4 channels in 6HP.

The circuit is designed around precision op-amps with very low offsets. While it may not be not perfect, I'm more than happy with the results for my own use. It will still work with jellybean op-amps like a TL074 but don't expect accuracy!

The precision op-amps may seem expensive when you're looking at approximately £4 for a chip. But to get the same level of accuracy with a TL074 there needs to be a lot more circuitry including trimers, which could collectively cost as much as a precision op-amp - and you'd still have to spend time calibrating each channel.

On both of these designs, due to the very high input impedance, if you plug a lead into the input which isn't connected to anything else, you will get a signal on the output which is enough to make your oscillators wobble! This goes away when the other end of the lead is plugged into say a sequencer but could be fun to play with. It's nothing to worry about.

# 4HP Dual Multiple

This was my first design based around precision Op-Amps. At the time I settled on using the OPA4192 but since then I've switched to the cheaper OPA4197 which seems to be accurate enough for my needs.

![multiples](https://github.com/mcop/projects/blob/main/assets/multiples.jpg)

### Documentation

* [PCB](https://www.mcop.co.uk/iBoms/*.html)
* [Google Sheets BOM](https://docs.google.com/spreadsheets/d/14T63sZCTughdijqJv2K0LNZ6jQed-34n3I4RFgkVb68/edit?usp=sharing)

# 6HP Quad Multiple

This is my newer design, Essentially the same circuit but I realised I could get twice as many channels in just 2HP more than the earlier version - and who doesn't like more for less.

![4 multiples](https://github.com/mcop/projects/blob/main/assets/4xMult-01.jpg)

There's a minor error on the jack PCB's - the silkscreen for most of the headers is on the wrong side! It should be assembled as shown in the next image.

![4 multiples](https://github.com/mcop/projects/blob/main/assets/4xMult-02.jpg)

### Documentation

* [Jack PCB](https://www.mcop.co.uk/iBoms/PrecisionMultipleV7-J.html)
* [Circuit PCB](https://www.mcop.co.uk/iBoms/PrecisionMultipleV7-C.html)
* [Google Sheets BOM](https://docs.google.com/spreadsheets/d/1909DVpPYaYbW65mnK-NT8sRFflwjN4wdK-M_kRbJIUw/edit?usp=sharing)
* [Schematic](https://github.com/mcop/projects/blob/main/assets/PrecisionMultipleV7.pdf)