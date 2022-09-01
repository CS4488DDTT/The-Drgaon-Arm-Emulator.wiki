# Functional Requirements
* The user provides a .txt file with the assembly code
  * extendable to an in-program text editor
* emulator translates into 4hex digit machine code     NOTE: NEED TO LEARN ARM TO HEX
  * loaded starting at memory location 0
  * "the memory for the program beginning after the last assembly instruction"   NOTE: ??? So, the lr for the OS, Irrelevant for an emulator?
* The Display Shows
  * the assembly program {The Code}
  * The Machine Code in the first column of Memory
  * The program counter (starting at zero)
  * The Other registers (as we see fit)
* Instructions are excecuted on a step by step basis
  * A 'next' button is press, the emulator executes the instruction
  * AND displays the resulting memory changes in the next 'column' of memory.
  * the next instruction to be execute must be highlighted
* Memory:
  * displayed in 4 hex digits
  * displayed in a 2D grid with horizontal/vertical scroll bars. 
    * Each column represents the memory
    * with each sequential column to the right showing the memory after the state change
    * The top of each column indicates the instruction HEX Number that was executed to create the column below.
* Output is in a label
* Test box entry for input
* Buttons for user commands
* All I/0 are 16bit integers displayed as 4 hex digits
  * can display numbers in base ten
* Provide a hex to/from **signed int16** converter gadget in the corner of the screen.   NOTE: Signed 16 bit integers are shorts in Java





# Non Functional Requirements
* Minimalist Arm assembly
  * similar to a 16 bit version IBM 360 of 1130
  * Similar to Marie  https://marie.js.org/


# Suggested ARM CODE


**You may decide to alter the assembly below or replace it with something better.** Memory addresses are 2 Hex digits (0-255). 16 registers so need 1 hex digit to address a register. Memory is 16 bits and can store an address, a signed int16, or an instruction. Initially use hard addresses both for any array type access (increment a pointer) and for branching. You could add a base-register offset gadget eventually. If there is any way to add labels for branching, that would be better

Inst	 OPCode	Operand	Operand	Operand
1.	Halt 		0	
2.	Load		1	<Hex mem> 	<1Hex reg>
3.	Store		2	<Hex mem>	<1Hex reg>
4.	Add		3	<1Hex reg>	<1Hex reg>	<1Hex reg>	//or could replace 2nd reg content
5.	Subt		4	<1Hex reg>	<1Hex reg>	<1Hex reg>	
6.	Mult		5	<1Hex reg>	<1Hex reg>	<1Hex reg>    
7.	IntDivide	6	<1Hex reg>	<1Hex reg>	<1Hex reg>
8.	Load Indirect	7	<2Hex mem> 	<1Hex reg>
9.	Store Indirect	8	<2Hex mem> 	<1Hex reg>
10.	Branch		9	<2Hex mem>
11.	BranchNeg	A	<1Hex reg>	<2Hex mem>	
12.	BranchPos	B	<1Hex reg>	<2Hex mem>
13.	LoadConstant	C	<1Hex reg>	need to be able to load -1
14.	ReadInt	D	<1Hex reg>				// reads from textbox into register 
15.	WriteInt	E	<1Hex reg>				// writes from register to label
16.	???		F    // NOTE: COMPARE we need Compare. OR Branch hequal
