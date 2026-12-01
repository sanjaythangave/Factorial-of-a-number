# Factorial-of-a-number

## AIM
To write and execute an Assembly language program to perform the factorial of a number using 8051 Keil.

---

## APPARATUS REQUIRED
- Personal computer with Keil software

---

## ALGORITHM
1.Start the program.

2.Initialize the Data Pointer (DPTR) with external memory address 4500H.

3.Read the 8-bit number from external memory location 4500H into accumulator A.

4.Copy the number from accumulator A into register R0.

5.Initialize the 16-bit factorial result as 0001H:
   
    - Store 01H in internal memory location 30H (lower byte).
    
    - Store 00H in internal memory location 31H (higher byte).

6.Load the lower byte of the result from memory location 30H into accumulator A.

7.Copy the contents of register R0 into register B.

8.Execute MUL AB to multiply the lower byte by R0.

9.Store the multiplication result:
  
    - Lower byte (A) in memory location 32H.
  
    - Higher byte (B) in memory location 33H.

10.Load the higher byte of the factorial result from memory location 31H into accumulator A.

11.Copy R0 into register B and execute MUL AB.

12.Add the contents of memory location 33H to accumulator A using ADD A, 33H.

13.Store the updated higher byte in memory location 31H.

14.Copy the lower byte from memory location 32H into memory location 30H.

15.Decrement R0 using DJNZ R0, LOOP. If R0 is not zero, repeat Steps 6–14.

16.Initialize DPTR with external memory address 4501H.

17.Transfer the lower byte of the factorial result from memory location 30H into accumulator A and store it at external memory location 4501H.

18.Increment DPTR to point to external memory location 4502H.

19.Transfer the higher byte of the factorial result from memory location 31H into accumulator A and store it at external memory location 4502H.

20.Execute SJMP HERE to stop further execution using an infinite loop.

21.End


---

## FLOWCHART
<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/c66845b9-0254-45a7-86e1-3570c0cab5cd" />



---

## PROGRAM
```asm
ORG 0000H
MOV DPTR,#4500H
MOVX A,@DPTR
MOV R0,A
INC DPTR
ACALL FACTORIAL
MOVX @DPTR,A
SJMP THIN
FACTORIAL:DEC R0
CJNE R0,#01H,PRODUCT
SJMP THICK
PRODUCT:MOV B,R0
MUL AB
ACALL FACTORIAL
THICK: RET
THIN:RET
END

```
## OUTPUT

<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/7c0a3512-9ca4-4133-9a62-3f0dccd8be20" />


---
## MANUAL CALCULATIONS

<img width="1026" height="1146" alt="image" src="https://github.com/user-attachments/assets/714a7254-fffc-433f-b8ca-e4a71abfd052" />



## RESULT

Thus, the factorial of a number was calculated and executed successfully using 8051 Keil.

---
