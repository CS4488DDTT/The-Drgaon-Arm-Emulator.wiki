(NOTE: This is 90% done, there are a couple small issues still to be addressed, but I'll get to them with the team and professor. Right now this is strong enough to start writing and parsing our code.)

Our project is creating an Introduction to Assembly Emulator styled after ARM, our professor also wants us add certain features present in similar projects like marie.js.org.  Considering the simplified scope, this page is to specify the use of the programming language.

# Language basics

The language is written using the instruction sets listed below, implement some Arm style notation, and is highly simplified. 

Each program is given a set amount of memory, 256 "spaces" each space can hold a 4 hexadecimal digits.
Memory spaces can thus hold: another memory address, an instruction, or a number value.

Instructions share the memory and be loaded starting at location 0.

# Registers

All registers can store 1 unit of memory, that is 4 hexadecimal digits, a signed int16.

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

Please note that while things such as the Frame Pointer, Stack Pointer, and Link Register are present, their purpose and the in-depth memory management of actual assembly truly present in this emulator; however, they have been implemented in the notation for the sake of education. It is best practice for a programmers to stick to the first few registers and the intra-procedure scratch register (ip or rc) for their work.

# Memory
The user will address memory with 2 hex digits, from 00 to ff.

In code this can be written as:
| Full Hex Notation   | Quick Notation|
| -------------- | ------------ |
| m0x00  | m00 |
| m0xa2  | ma2 |
| m0xff  | mff |


#Number Values
Users may hard code number values in Hexadecimal up to 4 digits.
These number values should take up there own line in the code, and will be placed into memory at that line.

Notated as:
| Full Hex Notation   | Quick Notation|
| -------------- | ------------ |
| #0x0000  | #0000 |
| #0x00a2  | #00a2 |
| #0x00ff  | #00ff |

Keep in mind that there is no separation of executable text and data in this emulator,
if the Program Counter gets set to this line the number value will be attemptable as code.
This is dangerous.

EXTENSIBLE FEATURE: automatic value aliasing in code as quality of life improvement for the programmer. Not present in the MVP.

# Labels

Labels as a whole are an EXTESIBLE FEATURE, but they are at the top of the list.

Any collection of symbols on a line that do note constitute code or values will be read as a label.
Labels are functionally a memory address.

When a label of characters is read in inside an instruction, the Translator will understand that to be the memory location of that label.
If the label doesn't exist (or is misspelled) the Translation will fail.

You may create a label and populate it with all the same things as a memory address: another memory address, an instruction, or a number value.

|example:| 
|----------------------|
|myLabel: m00|
|mySecondLabel: myLabel|
|myLabel: add r0 r1 r0|
|myLabel: #1234 | 


# Instructions

The Following is a specification of our instruction set.


NOTE: The last 2 instructions are NOT ready.
Load constant only using a register doesn't make sense to me,
If the emulator allows the coding of values as described above, then the instruction becomes redundant.

|Instruction Name| Quick Notation | Hex Code | Parameters | Description |  
|----------------|----------------|-----------------|------------------|-------------------------------------------------------|
| Halt | hlt | 0 | [none] | Ends the program |
| Load | ld | 1 | (Memory, Register) | Brings the value from memory location to the register. |
| Store | st | 2| (Memory, Register) | Brings the values from register to memory location. |
| Add | add | 3 | (1st Register, 2nd Register, 3rd Register) | The 1st and 2nd Registers are added, result placed in 3rd. | 
| Subtract | sub | 4 | (1st Register, 2nd Register, 3rd Register) | The 1st Register subtracts the 2nd, result placed in 3rd. | 
| Multiply | mul | 5 | (1st Register, 2nd Register, 3rd Register) | The 1st and 2nd Registers are multiplied, result placed in 3rd. | 
| Integer Divide | div | 6 | (1st Register, 2nd Register, 3rd Register) | The 1st Register is divided by the Second, result placed in 3rd. | 
| Load Indirect | ldi | 7 | (Memory, Register) | Brings the value from location Pointed at by the Memory Location to the register. |
| Store Indirect | sti | 8 | (Memory, Register)| Brings the values from register to location Pointed at by the Memory Location. |
| Branch | br | 9 | (Memory) | Unconditionally branches to Memory Location by changing the Program Counter. | 
| Branch Zero | brz | a | (Register, Memory) | If the value in Register is 0, branches to Memory Location. |
| Branch Negative | brn | b | (Register, Memory) | If the value in Register is negative, branches to Memory Location. |
| Branch Positive | brp | c | (Register, Memory) | If the value in Register is negative, branches to Memory Location. |
| Read Integer | rd | d | (Register) | Reads from Input box into Register. | 
| Write Integer | wr | e | (Register) | Writes from register to the Output box. |
| Load Constant | ldc |	f | (Register) | NOTE: I don't know how this works, Beard said, "need to be able to load -1." |

A Note on Branching Design choice, in this emulation we were suggested to use a Branch Negative and Branch Positive, adding to this we made Branch Zero. Using these 3 instead of a Branch If Equal or Branch Greater Than may seem awkward, however as a tool for introducing students to assembly, this method will force them to recognize how comparisons actually work. (Also, I'm trying to stick as close as possible to the professor's prompt. - Traae.)


Examples: 
|Instruction | Example Line of Code | Hexadecimal Translation | Result | 
|----------------|----------------|-----------------| --------------------------------------------------------|
| Halt | hlt | 0000 | Shows Over. |
| Load | ld m0e r0 | 10e0 | r0 = m0e |
| Store | st mff ip | 2ffc | mff = ip |
| Add | add r0 r1 r0 | 3010 | r0 = r0 + r1 |
| Subtract | sub r0 r1 r6 | 4016 | r6 = r0 - r1 |
| Multiply | mul r2 r2 r1 | 5221 | r1 = r2 * r2 |
| Divide | div r1 r2 r6 | 6126 | r6 = r1 / r2 | 
| Load Indirect | ldi mff r0 | 7ff0 | mff held the value 0a00, r0 now holds the value of Memory location 0a (m0a) |
| Store Indirect | sti mff r0 | 8ff0 | mff held the value 0a00, ma0 now holds the value of r0.|
| Branch | br | 9000 | Program Counter set to 00, which happens to be the start of out program. |
| Branch Zero | brz r0 med | a0ed | r0 held the value 0, Program counter set to ed. |
| Branch Negative | brn r0 m1a | b01a | r0 held the value -2, Program counter is set to 1a. |
| Branch Positive | brp r7 m5b | c75b | r0 held the value 42, Program counter is set to 5b. |
| Read Integer | rd r3 | d300 | The Input Box is awaits input. Upon entry r3 is set to the value of the Input Box. | 
| Write Integer | wr r5 | e500 | The value of r5 is written into the Output Box. |
| Load Constant | ldc |	f000 | WORK IN PROGRESS |

# Commenting Code

## Current:

All lines of code must be semi-colon (;) terminated.
All comments must be wrapped in the (@) symbol.

EXAMPLE:

add r1 r1 r1; @This line of code doubles the value in register 1 by addition@



## Goal:
The user my comment there code similar to the most recent versions of arm.

The semi-colon(;) or at(@ @)-symbol will tell the translator that everything on that line afterwards is a comment.

A line of code is either demarcated with a semi-colon(;) or a new-line. Anything written after the semi-colon will be considered a comment and discarded by the translator. 

The user may also demarcate a comment with an at(@)-symbol at the beginning and end of a sentence, everything in between will be considered a comment.

The nuance between these two symbols is that ; is used as a code line punctuation similar to C, while @ @ is a dedicated comment symbol.

While the inner workings of our emulator may protect the user from comment-notation related bugs, it is best practice to end lines of code with a semi-colon, and to use @ @ when creating a full-line comment.


