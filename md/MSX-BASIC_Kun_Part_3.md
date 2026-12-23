# ☆ ★ ☆ About "MSX-BASIC Kun Turbo" Part 3 (Application) ☆ ★ ☆

This manual explains points to note when using "MSX-BASIC Kun Turbo" and advanced usage. For the basic usage, please refer to "[About MSX-BASIC Kun Turbo Part 1 (Basic)](MSX-BASIC_Kun_Part_1.md)". For how to use each command, please refer to "[About MSX-BASIC Kun Turbo Part 2 (Command)](MSX-BASIC_Kun_Part_2.md)". For how to use the included sample programs, refer to "[About the sample programs](Sample_Programs.md)".

MSX is a trademark of ASCII.  
MSX-DOS is a registered trademark of Microsoft Corporation.

## 8. When it doesn't run

"MSX-BASIC Kun Turbo" is made to be compatible with MSX-BASIC, but because it is a compiler, there are parts where the specifications differ. In cases such as "it worked in MSX-BASIC, but in MSX-BASIC Kun Turbo it gives an error and doesn't run" or "there is no error, but it behaves differently from MSX-BASIC", please check the following points.

- "Illegal function call" appears and it stops  
    Are you using variables that have never been used, or array variables that have not been declared, as arguments? When passing data with "CALL TURBO ON / OFF", be sure to use variable names that have already been used once. Also, when using an array variable, be sure to declare it.

- "String formula too complex" appears and it stops  
    Have you written a long expression with character variables? MSX-BASIC has 10 string stacks (places that hold the intermediate results of an expression), but "MSX-BASIC Kun Turbo" has only one. If a character expression becomes complicated, split it into several expressions.

- Even though the variable type was declared, the calculation result comes out as a different type
    1. Is it declared using DEFDBL?  
        In "MSX-BASIC Kun Turbo", all double precision variable declarations are treated as single precision variable declarations.
    2. Is the variable type declared after an executable instruction?  
        In "MSX-BASIC Kun Turbo", the declaration instructions must be at the very beginning of the program that is converted to machine language.

- The calculation result is completely different  
    Is the answer of an integer type expression overflowing? For example, the following calculation gives a different answer from MSX-BASIC.

        10 A%=200
        20 PRINT A%*A%

    This is because the result exceeds the range of values that can be handled by the integer type. In such a case, MSX-BASIC automatically converts the answer to a real type and displays it, but "MSX-BASIC Kun Turbo" calculates on the assumption that an integer type expression always gives an integer type answer, except in special cases. Therefore, the value will be different from the actual answer. To avoid this, do the following.

        10 A%=200
        20 PRINT 1!*A%*A%

    If you do this, the expression itself is treated as a real expression. (Attach the real number to the operator with the highest priority.) The special cases are those where the answer can become a real number, for example division and exponentiation.

- It runs out of control (hangs) when run
    1. Are you using #N-?  
        If the FOR-NEXT parameter overflows (exceeds &H8000) while #N- is in use, the program can no longer get out of the loop. If this is the cause, specify #N+ for that part only.

        Note that such a program does not work in MSX-BASIC either, so we recommend that you review the program.
    2. Are you using the USR instruction?  
        If the USR routine is written so that it uses the internals of MSX-BASIC, its operation cannot be guaranteed. This is because the memory map is different from when MSX-BASIC is running. Please note that while running under "MSX-BASIC Kun Turbo", "MSX-BASIC Kun Turbo" is switched in on page 1 (4000H-7FFFH).

- It works, but it doesn't get faster  
    Are you using interrupt instructions? Using interrupt instructions increases execution time.

- It behaves strangely  
    Are you using instructions of a higher model? If you use MSX2+ or MSX turbo R instructions on an MSX2, or MSX turbo R instructions on an MSX2+, the operation is not guaranteed.

- It works on another MSX, but not on this one  
    If the system configuration is different, for example when many floppy disk drives are connected, compilation may not be possible because of the amount of free memory.

- It does not work at all  
    Have you started MSX-DOS after installing "MSX-BASIC Kun Turbo"? "MSX-BASIC Kun Turbo" is installed in memory that MSX-DOS uses.
    For this reason, once you start MSX-DOS, "MSX-BASIC Kun Turbo" disappears from memory.

## 9. Aiming for a faster program

"MSX-BASIC Kun Turbo" converts BASIC programs into machine language as they are. Therefore, depending on how you write expressions and on the types of the variables, it may not be able to show its full capability.
Here, we explain programming techniques for getting the most out of "MSX-BASIC Kun Turbo".

### 1. Use integer variables as much as possible

The Z80/R800 CPU, the brain of the MSX, has no floating point arithmetic. When calculating with real type variables, the real number calculation routines provided inside "MSX-BASIC Kun Turbo" are used. Also, even if the value of a real type variable that appears in an expression is a whole number, the execution speed does not change, because the internal representation is a real number (for example, 5 is represented as 5.0).
If you know in advance that the values handled by a variable are integers, using an integer type variable will dramatically improve the calculation speed. Also, if you don't use real numbers anywhere in the program, you can write "DEFINT A-Z" at the very beginning of the program and all variables will be treated as integer type.

> ### Note
> If you write "DEFINT A-Z", you can omit the "%" in variable names. If you want to use a real variable in that case, add "!". For a character type variable, add "$".

### 2. Use `\` rather than `/` for division

MSX has two division signs, `/` and `\`. `/` is real number division and `\` is integer division. Since the Z80/R800 cannot handle real numbers directly, using `\` will improve the calculation speed.

> ### Note
> If you use `\`, the fractional part of the result is discarded.

### 3. Substitute `^` with `*` as much as possible

`^` is the operator for raising to the Nth power. For example, the expression `A=A^4` is rewritten to the form `A=A*A*A*A` inside "MSX-BASIC Kun Turbo" before it is executed.
Therefore, if you write the expression as `A*A*A*A` from the start, execution will be faster by the time saved on converting the expression.

### 4. Divide integer variables by a power of 2 as much as possible

The Z80/R800 has no division instruction. However, when dividing by a power of 2, the calculation can be done at high speed by using shift instructions. Therefore, dividing by a power of 2 will improve the calculation speed.

### 5. On MSX2/2+, also multiply integer variables by a power of 2 as much as possible

The Z80 has no multiplication instruction. However, as with division, when multiplying by a power of 2, the calculation can be done at high speed by using shift instructions.
Also, unlike division, multiplication by the following values, which are not powers of 2, is processed at high speed as well.

    3, 5, 6, 7, 9, 10, 20, 25, 40, 50, 80, 100, 200, 257

### 6. Make the size of arrays a power of 2 as much as possible

Array variables are allocated in a contiguous area of memory. So when an element of an array variable is accessed, multiplication is used. Therefore, when defining an array with DIM, using one of the values explained in 5. minus 1 will speed up processing. If you really cannot use a suitable value, declare the array so that that value is written as the rightmost subscript.

### 7. Do not repeat "CALL TURBO ON / OFF" too much

If you use "CALL TURBO OFF", the program is executed by MSX-BASIC, so it naturally becomes slower, but in addition to that, compilation (creating the machine language program) takes time. Every time "CALL TURBO ON" is used, compilation is performed again, so for programs that need to be especially fast, try to use ON / OFF as little as possible.

## 10. About memory limit

When using "MSX-BASIC Kun Turbo", the BASIC program (source program) and the program converted into machine language (object program) exist in main RAM at the same time. Therefore, if you try to compile a large program, it may not be possible because there is no room for the object program. Although it depends on the contents of the program, as a rough guide, source programs up to about 10KB can be compiled and executed.
However, the restrictions are even stricter in the following cases.

### 1. In the case of an advanced system configuration

When disk drives or other peripherals have been added, each peripheral device needs a work area in order to operate, so the freely usable memory (free area) is reduced.

### 2. When the CLEAR and MAXFILES instructions are used

The CLEAR instruction sets aside a place for machine language programs other than "MSX-BASIC Kun Turbo". Naturally, the free area is reduced, so please do not use it except when using a machine language program other than "MSX-BASIC Kun Turbo".
The MAXFILES instruction sets the number of files used by BASIC. This also reserves a work area for handling files, so the free area is reduced.

### 3. In the case of a program that makes heavy use of multi-statements

A source program that uses no comments at all and squeezes the most out of memory with multi-statements may not compile even if it is within the 10KB range.

### 4. When using interrupt instructions

If you use timer interrupts, function key interrupts, or sprite interrupts, a large machine language routine has to be included, so the area available for your program is greatly reduced.

### 5. When using many character variables or large array variables

For the sake of speed, "MSX-BASIC Kun Turbo" consumes 256 bytes of memory for each character variable. Also, since the memory for an array variable is reserved at the moment it is declared, very large arrays affect the program area.

## 11. How to increase the free area

There are two main ways to increase the free area. One is to make the program smaller and the other is to make the work area smaller.

- How to make the program smaller
    1. Make heavy use of subroutines  
       Combine similar processing into subroutines as much as possible.
    2. Use multi-statements  
       Parts of the program that can be put together on one line should be put together as much as possible.
    3. Eliminate comments  
       If a comment can be removed entirely, remove it. If you really don't want to remove it, do the following.  
       (a) Reduce the number of characters in the comment.  
       (b) Change "'" (3 bytes internally) to "REM" (1 byte internally).
    4. Eliminate extra spaces  
       Remove the spaces between instructions. The program becomes harder to read, but the free area becomes larger.

- How to make the work area smaller
    1. Remove additional disk drives and the RS-232C interface, if fitted  
       If you have only one disk drive, you can disable the 2-drive simulator function by starting the MSX while holding down the [CTRL] key. Drive B can then no longer be used, but about 3.5KB of memory is saved.
    2. Reduce the parameter of MAXFILES  
       MAXFILES is only needed when using the OPEN instruction. This number is set to 1 at power-on, so set "MAXFILES=0" if you do not open any files. Note that MAXFILES consumes 267 bytes of memory for each increment of 1 in its setting.
    3. Make the character variable area of MSX-BASIC smaller  
       If a program run with "CALL RUN", or the part that runs under "CALL TURBO OFF", does not use character variables, remove the character variable area with "CLEAR 0". The character variable area is set to 200 bytes at power-on.
    4. Make the machine language area smaller (Part 1)  
       If another program was run before the program you are about to run, that program may have reserved a machine language area with the CLEAR instruction. In such a case, turn the power off once or reset the MSX before running the program. This gives you the largest free area available on your MSX.
    5. Make the machine language area smaller (Part 2)  
       The method introduced here is very dangerous, so please use it only if you have a thorough understanding of the MSX system or know how to program in assembler.

       By executing "CLEAR character variable area,&HF380", the upper limit of the free area can be moved right up to the edge of the system area. However, this increases the free area by tricking the MSX system, so nothing at all is guaranteed if you use disks or have machine language programs installed. Also, if the hook at address &HFD9F (H.TIMI, the 1/60 second interval timer interrupt hook) does not contain &HC9, the timer interrupt is calling a program located at or below address &HF380, so be sure to rewrite this hook to &HC9 before executing CLEAR.

## 12. Internal format of variables

Here, for those who want to make more advanced use of the compiler, we explain how variables are represented internally.

- Integer type  
    Represented in 2 bytes. The representation is the same as 16-bit data of the Z80/R800, with the MSB (Most Significant Bit) as the sign flag.

- Real number type  
    Represented in 3 bytes. In order from the lowest address, these are the exponent, the mantissa Low byte, and the mantissa Hi byte. The relationship between the exponent and the mantissa is as follows.

        Mantissa × 2^Exponent

    For the exponent, 80H represents 0, and the power of minus 1 is 7FH.

        Exponent:                 …  -2  -1   0  +1  +2  …
        Internal representation:  …  7E  7F  80  81  82  …

    The mantissa is represented as a number greater than or equal to 0.5 and less than 1. In other words, the MSB stands for 0.5, the next bit for 0.25, and so on. Represented this way, the MSB would always be 1.
    That would make this bit meaningless, so it is used as the sign flag instead. So, to find out the value of a variable by actually looking at memory, you calculate

        (Mantissa+0.5) × 2^Exponent

    or

        (Mantissa-0.5) × 2^Exponent

    The contents of the mantissa are as follows.

                    MSB                                         LSB
        Bit:        15      14      13      12      11      …
        Value:      Sign    2^-2    2^-3    2^-4    2^-5    …

    ___Example___  
    The number 1 is represented as follows.  
    We start from the expression "1×2^0". First, 1 is a number that does not fit in the mantissa, so we raise the exponent by one to make the mantissa smaller. Since the exponent expresses a power of 2, raising the exponent by 1 means dividing the mantissa by 2. In other words:

        (1÷2)×2^(0+1) = 0.5×2^1

    Furthermore, since 0.5 is automatically added to the mantissa, the internal representation becomes:

        (0.5-0.5)×2^1 = 0×2^1

    Written in hexadecimal according to the internal format described above, this is:

        81H, 00H, 00H

    For minus 1, the sign of the mantissa is inverted, so it is:

        81H, 00H, 80H

    With this representation, "0" cannot be expressed by the mantissa. Therefore, an exponent byte of "0" is treated as the real number "0". The mantissa has no meaning in this case, whatever its value.

- Character type  
    Character variables are represented in 256 bytes. The first byte holds the length of the string. The 2nd to 256th bytes hold the actual character data. The address returned by VARPTR points to the byte that holds the length of the string.

(C) Copyright 1994 ASCII Corporation. All rights reserved.
