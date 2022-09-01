Our project is creating an Introduction to Assembly Emulator styled after ARM, our professor aslo wants us add certain features present in similar projects like marie.js.org.  Considering the simplified scope, this page is to specify the use of the programming language usable.

# Registers
| Name        | Hex Address | Quick Address|
| -------------- | ----------- | ------------ |
| Register 0  | r0x0 | r0 |
| Register 1  | r0x1 | r1 |
| Register 2  | r0x2 | r2 |
| Register 3  | r0x3 | r3 |
| Register 4  | r0x4 | r4 |
| Register 5  | r0x5 | r5 |
| Register 6  | r0x6 | r6 |
| Register 7  | r0x7 | r7 |
| Register 8  | r0x8 | r8 |
| Register 9  | r0x9 | r9 |
| Register 10  | r0xa | ra |
| Frame Pointer | r0xb | fp, rb |
| Scratch Register | r0xc | ip, rc |
| Stack Pointer | r0xd | sp, rd |
| Link Register | r0xe | lr, re |
| Program Counter | r0xf | pc, rf |

# Memory
There is a set limit of 256 bytes of memory for our emulator.

The Following is a specification of 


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
16.	???		F
