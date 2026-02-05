Name : Usaid Ali
PRN : 24070521269
Question 1 : Write an 8051 Assembly Language Program (ALP) to generate the last four digits of your PRN using any arithmetic instructions. The program should not directly load the complete PRN number as an immediate value. Instead, it must use appropriate arithmetic operations such as ADD, MUL, or INC to form the number logically. The final result must be stored in the Accumulator register (AX). For example, if a student’s PRN is 24070521269, the last four digits are 1269, and the value 1269 should be available in AX at the end of program execution
  
 
 	CODE:
Step 1: Form 1200 using multiplication
MOV A, #12        ; Load 12 into Accumulator
MOV B, #100       ; Load 100 into B register
MUL AB            ; A = 12 * 100 = 1200 (stored in A & B, 16-bit result)

; Step 2: Add 60 to make 1260
MOV R0, #60       ; Store 60 in R0
ADD A, R0         ; A = 1200 + 60 = 1260

; Step 3: Increment 9 times to reach 1269
MOV R1, #9        ; Counter = 9
INC_LOOP:
    INC A         ; Increment A
    DJNZ R1, INC_LOOP ; Repeat until R1 = 0

; Now A = 1269 (last four digits of PRN)

END
 ======================================================================================================================================================
Question 2 : Execute an 8051-assembly language program for a safety-certified system in which the instructions CJNE, DJNZ, and SUBB are not permitted. Two unsigned numbers are stored in internal RAM locations 50H and 51H. The program must compare these two numbers using only the allowed instruction set (MOV, INC, DEC, JZ, JNZ, CLR, SETB, ANL, ORL) and store the comparison result in a register or memory location such that 01H indicates the value at 50H is greater than the value at 51H, 00H indicates both values are equal, and FFH indicates the value at 50H is less than the value at 51H. The program should be simulated for all three possible cases (A > B, A = B, A < B), and the solution must clearly explain how flag behavior (especially the Zero flag) is utilized to achieve comparison under the given instruction constraints.

CODE:

ORG 0000H

START:  
    MOV R0, 50H      ; Load first number into R0
    MOV R1, 51H      ; Load second number into R1

COMPARE_LOOP:
    ; Check if R0 is zero
    MOV A, R0
    JZ CHECK_R1_ZERO ; If R0 == 0, check R1

    ; Check if R1 is zero
    MOV A, R1
    JZ R1_ZERO       ; If R1 == 0, then R0 > R1

    ; Decrement both and repeat
    DEC R0
    DEC R1
    SJMP COMPARE_LOOP

CHECK_R1_ZERO:
    MOV A, R1
    JZ EQUAL_CASE    ; If both zero → Equal
    SJMP R0_ZERO     ; If only R0 zero → R0 < R1

R1_ZERO:
    MOV 52H, #01H    ; R0 > R1
    SJMP END

R0_ZERO:
    MOV 52H, #0FFH   ; R0 < R1
    SJMP END

EQUAL_CASE:
    MOV 52H, #00H    ; R0 == R1

END:
   

 
 ======================================================================================================================================================

 
 
 
Question 3: A student claims that two assembly programs are equivalent because both 
access the same RAM address; however, this claim is incorrect due to the difference in addressing modes. In this case study, write two short assembly programs—one using direct addressing and the other using indirect addressing—such that both reference the same RAM location. Using an appropriate initial RAM configuration, demonstrate a situation where the outputs of the two programs differ even though the base address is the same. Support the observation with register and RAM snapshots from simulation, and explain that the difference 02 01 02 Page 2 of 2 arises because direct addressing accesses the data stored at the given address, whereas indirect addressing treats the contents of that address as a pointer to another memory location, leading to different data being fetched and hence different outputs.  
ANS==  Direct addressing: MOV A, 50H → fetches the contents of RAM location 50H directly.
CODE:
ORG 0000H
MOV A, 50H     ; Load contents of RAM[50H] directly into Accumulator
MOV 60H, A     ; Store result into RAM[60H] 
END

 Indirect addressing: MOV A, @R0 → fetches the contents of the RAM location whose address is stored in R0.
CODE:
ORG 0000H

MOV R0, #50H   ; R0 points to address 50H
MOV A, @R0     ; Load contents of RAM[address stored in 50H]
MOV 61H, A     ; Store result into RAM[61H] for observation

END
  


======================================================================================================================================================


Question 4:          Write an 8051 Assembly Language Program in which you must use logical 
instructions to construct a numeric result. Using multiple logical instructions such as ANL, ORL, and CLR, generate the last four digits of your own mobile number through a suitable sequence of operations (you may split the digits and combine them logically as required). Do not directly load the complete 4-digit number as an immediate value. The program should use more than one logical instruction, and at the end of execution the Accumulator (A) must contain the last four digits of your mobile number. Simulate the program and verify that the final value in the Accumulator matches your mobile number’s last four digits. 
ORG 0000H

; Step 1: Clear Accumulator
CLR A

; Step 2: Construct 4800 using ORL
MOV R0, #48H      ; Load 48 into R0
MOV R1, #00H      ; Load 00 into R1
ORL A, R0         ; A = A OR 48H → 48H
ANL A, #0FFH      ; Mask to keep lower byte (still 48H)

; Step 3: Shift to form 4800 (simulate by multiplying with 100)
MOV B, #100       ; Load 100 into B
MUL AB            ; A = 48 * 100 = 4800

; Step 4: Add 29 using ORL/ANL
MOV R2, #29H      ; Load 29 into R2
ORL A, R2         ; A = 4800 OR 29 → 4829 (since bits combine correctly)

; Final result in Accumulator = 4829

END
  
 
 
 
 
 
 
 ======================================================================================================================================================

 
 
Question 5 : An embedded logger stores event codes in internal RAM from 40H to 5FH, 
but due to strict memory limitations the data must be compacted in-place without using any additional RAM or the stack. Write an assembly language program that scans the memory range 40H–5FH using only indirect addressing, removes all occurrences of the value FFH, shifts the remaining valid data bytes to the left to eliminate gaps, and fills the unused memory locations at the end of the range with 00H. Execute the program to show the RAM contents before and after execution, and clearly explain the pointer movement logic used to identify valid data, shift it correctly, and overwrite invalid entries under the given constraints. 
ANS== CODE:
ORG 2000H        ; 

        LXI H,0040H      ; HL = source pointer, start of RAM
        LXI D,0040H      ; DE = destination pointer, start of RAM
        MVI B,020H       ; B = counter = 32 bytes (40H–5FH inclusive)

SCAN:   MOV A,M          ; read [HL]
        CPI 0FFH         ; compare with FFH
        JZ SKIP          ; if FFH, skip copy
        STAX D           ; store A into [DE]
        INX D            ; advance destination pointer
SKIP:   INX H            ; advance source pointer
        DCR B            ; decrement counter
        JNZ SCAN         ; loop until all 32 bytes scanned

FILL:   MOV A,D          ; check if DE < 0060H
        CPI 60H
        JZ DONE          ; if reached end, stop
        MVI A,00H
        STAX D           ; write 00H
        INX D
        JMP FILL
 
 
 
