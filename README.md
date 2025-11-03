# MPMC-SKILL-ASSESSMMENT--1
## Aim:
To write an assembly language program in 8051 to exchange the contents of two memory blocks of equal length
## Aparatus Required:
LAPTOP WITH KEIL SOFTWARE
## Program:
```
ORG 0000H
11MOV R0, #30H      
MOV R1, #40H    
MOV R2, #05H      
NEXT: MOV A, @R0   
      MOV B, @R1   
      MOV @R0, B   
      MOV @R1, A  
      INC R0       
      INC R1       
      DJNZ R2, NEXT
HERE: SJMP HERE    
END

```
## Output:
<img width="1405" height="824" alt="Screenshot 2025-11-03 190643" src="https://github.com/user-attachments/assets/0614eef5-6572-4545-9c72-0733a648ba74" />
<img width="1402" height="808" alt="Screenshot 2025-11-03 190806" src="https://github.com/user-attachments/assets/069e8415-5a52-40f4-8224-d23d1180c293" />
## Result:
The program successfully exchanges the contents of two memory blocks of equal length, and the result is verified in the Keil µVision memory window.
