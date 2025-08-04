HDL - Hardware description language .
Structure of verylog language
Identifiers
comments
white spaces

HDL - it is used to describe a hardware .
there are 2 HDLs are IEEE standard : Verylog HDL, VHDL

In the Verylog language , we can excute multiple instruction at a time (advantage) unlike software languages

Structure of verylog language
module name_of_moduel (input /output port of module);
// declaration of input ports
//declaration of output ports
//other declaration
//statements for description hardeware language
.............................................
.............................................
.............................................
.............................................

-> How to make module ??
naming condition ( identifiers ) name of any data , functions we can say naming style of any function , data , method called identifiers.

->styles of giving comments
-short comment: Begin with double slash ,//, and continues to the end of the line
-long comment: Multiple lines are written inside the delimeters /* and */

examples
..................
/* this is a Verylog code of
two input AND gate */

module and(a,b,z);
input a,b; // a and b are declaraed as input ports
output z; // z is a declared as output pots
assign z=a&b; // & is used as a symble of logic AND

White spaces
-> White spaces character such as space , tabs and blank lines are ignores by the verylog computer.
-> multiple statements can be written on a single line.

examples
...................

input a; output z;