```
00 HLTC	IMM8		HLT the Cpu
01 NOOP			NO OP
02 CALL	IMM16		CALL to a new and save the addr
03 RESR			REturns from SubRoutine
04 INBY	IMM8		loads a BYte INto the port to be exe
05 OUTB			loads the c reg using the OUTput Byte
06 MOVA	IMM8		MOVes A to a reg indexed by imm8
07 MOVB	IMM8		MOVES B to a reg indexed by imm8
08 MOVC			MOVes C to a 
09 STOI	IMM8 & IMM16        STOres an Imm8 into Ram using imm16
0A PUHI	IMM8		PUsHes an Imm8 into the stack
0B PUHR	IMM8		PUsHes an Reg indexed by imm8 into the stack
0C PUHS	STRING IMM	PUsHes a String imm
0D POPR	IMM8		POPs a value out of the stack and into a Reg indexed by imm8
0E *LODA IMM8		LOaD A with an imm8
0F LOAA	IMM16		LOAD A with an Addr
10 STOA	IMM16		STOre A
11 DECR	IMM8		DEC Reg indexed by imm8
12 INCR	IMM8		INC Reg indexed by imm8
13 *CMPA IMM8		CMP A
14 *LODB IMM8		LOaD B with an imm8
15 LOAB	IMM16		LOAD B with an Addr
16 STOB	IMM16		STOre B
17 *CMPB IMM8		CMP B
18 LODC	IMM8		LOaD C with an imm8
19 LOAC	IMM16		LOAD C with an Addr
1A STOC	IMM16		STOre C
1B *CMPC IMM8		CMP C
1C *LODD IMM8		LOaD D with an imm8
1D LOAD	IMM16		LOAD D with an Addr
1E STOD	IMM16		STOre D
1F *CMPD IMM8		CMP D
20 *ADDI IMM8		ADD Imm8
21 *SUBI IMM8		SUB Imm8
22 *ADDR IMM8		ADD Reg indexed by imm8
23 *SUBR IMM8		SUB Reg indexed by imm8
24 *CMPF IMM8		CMP Flags	
25 *ANDI IMM8		AND Imm8
26 *NOTI IMM8		NOT Imm8
27 *ORIM IMM8		OR IMm8
28 *NORI IMM8		NOR Imm8
29 *ANDR IMM8		AND Reg	indexed by imm8			
2A *NOTR IMM8		NOT Reg indexed by imm8
2B *ORRE IMM8		OR REg indexed by imm8
2C *NORR IMM8		NOR Reg indexed by imm8
2D MOBA	 	        Moves the BAnk
2E *INTA IMM1		INT Addr
2F JUMP	IMM16		JUMP to an addr
30 JINZ	IMM16		Jump If Not Zero
31 JINT	IMM16		Jump If Not True
32 JIFT	IMM16		Jump IF True
33 *INTR 		INT to the Reged addr
34 *REIN 		REturn for INt
35 *UINT IMM8		Update INT
36 ROLR	IMM8		ROtate Reg Left
37 RORR	IMM8		ROtate Reg Right
38 JIFC	IMM16		Jump IF Carry
39 JINO	IMM16		Jump If Not OverFlow
3A GROM	IMM16		Get ROM
3B LSLR	IMM8		Logical shift Reg Right
3C LSRR	IMM8		Logical shift Reg Left
3D LODF	IMM8		LOaD Flags
3E LOBS	IMM8		LOad dataBuS
3F LOAR	IMM16		LOad AddRbus
40 LOGC			LOG Cpu
```
[INSTR.txt](https://github.com/bjornBES/CPUTing/blob/master/INSTR.txt) here there is a more diltaled on what they do