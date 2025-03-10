This was originally designed to be another 7dials module but never saw the light of day.

A 4HP utility module with two inputs that gives the full range of logical outputs. The inputs are based around comparators so any modular signal can be fed into them for interesting results.

![Logic](https://github.com/mcop/projects/blob/main/assets/Logic.jpg)

## Operation

**Inputs** - A & B, both inputs are identical, comparator based and able accept bipolar signals so can be used with any signal along with a gate or trigger.

**Outputs** - All outputs are Gate outputs.
* **NOT A & NOT B** - Logical inversions of each input. These outputs will be high whenever the input is below the comparator threshold and low whenever it is above.
* **OR** - Output will be high when either input is high. When both inputs are low then the output will be low.
* **NOR** - Output will be low when either input is high. When both inputs are low then the output will be high.
* **AND** - Output will be high when both inputs are high. If either one or none of the inputs are high the output will be low.
* **NAND** - Output will be low when both inputs are high. If either one or none of the inputs are high the output will be high.
* **XOR** - Output will be high if either but not both inputs are high. If both inputs are high or low the output will be low.
* **XNOR** - Output will be high if either but not both inputs are low. If both inputs are high or low the output will be high.

![truth table](https://github.com/mcop/projects/blob/main/assets/Logic-Truth-Table.png)

### Documentation

* [Schematic](https://github.com/mcop/projects/blob/main/assets/4HP-Logic-2.pdf)
