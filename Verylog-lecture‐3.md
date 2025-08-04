Data types
----------
1. Net Data Types (Wires)
  -Net types represent connections between hardware components (like wires).
  -These do not store values; they just carry the value driven by some source (like a gate output or continuous assignment).
  -Common net types: wire, tri, wand, wor, triand, etc.

  ex.
    wire a, b, c;
    assign c = a & b;  // c gets value from a AND b

2. Variable Data Types
   -These store values and can be used inside procedural blocks (always, initial).
   -Can be updated in time, like variables in programming languages.

   ex.
     reg x, y, z;
     always @(x or y)
         z = x ^ y; // XOR operation result stored in z

3. Constants / Literals
   -Constant values written in binary, decimal, octal, or hexadecimal.
   -Format: <size>'<base><value>
  
   ex.
    4'b1010  // 4-bit binary
    8'd255   // 8-bit decimal 255
    16'h1A2B // 16-bit hexadecimal

4. Arrays
   -Used to store multiple values of same type.
   -Can be 1D or 2D arrays.

    ex.
       reg [7:0] memory [0:255]; // 256 bytes of 8-bit memory


5. Vectors (Multibit Wires/Regs)
   -Used when we need multiple bits in a single signal (like a bus).
   -You define bit width: [msb:lsb]

   ex.
     wire [3:0] nibble; // 4-bit data bus


6. Time & Real Data Types
   -time is used for simulation time representation (64-bit).
   -real is for floating point numbers.






Here data types devided mainly into two types
1) Net 
   * Must be continuously driven
   * cannot be used store a value

   Various nets types are:
    *  wire , wand , wor , tri , supply0 , supply1






Examples ( of data flow moduling)
       module multilevel_circuit(a,b,c,y);
       input a,b,c;
       output y;             
       wire  t1;   // net t1 is declared as wire type
       assign t1=a&b
       assign y=t1&c;
       endmodule


<img width="1120" height="438" alt="Screenshot 2025-08-04 231506" src="https://github.com/user-attachments/assets/8cb242d9-0984-4a28-b30a-b2893e8b3a44" />




example ()
      module use_of_wire(a,b,c,d,y);
      input a,b,c,d;
      output y;
      wor y;


<img width="1128" height="510" alt="image" src="https://github.com/user-attachments/assets/9caa58ac-78fa-4684-8228-b8af8d03e955" />

      
      





2) Register
   * Retains the last values assigned to it.
   * In verylog , a register is a variavle that can hold a value (whereas net is continuasly driven and can't hold value)
   * Register doesn't mean the hardware register is mapped in synthesis 
   * Following register types are supported by verylog:
   ->Reg (mostly used)
   -> Integer
   -> Real
   -> time
























