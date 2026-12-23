# ☆ ★ ☆ About "MSX-BASIC Kun Turbo" Part 2 (Command) ☆ ★ ☆

This manual explains the instructions of "MSX-BASIC Kun Turbo". For the basic usage, please refer to "[About MSX-BASIC Kun Turbo Part 1 (Basic)](MSX-BASIC_Kun_Part_1.md)". Please refer to "[About MSX-BASIC Kun Turbo Part 3 (Application)](MSX-BASIC_Kun_Part_3.md)" for precautions and advanced usage.
For how to use the included sample programs, please refer to "[About the sample programs](Sample_Programs.md)".

MSX is a trademark of ASCII.  
MSX-DOS is a registered trademark of Microsoft Corporation.

## 5. Instructions with a different grammar

"MSX-BASIC Kun Turbo" is almost the same as MSX-BASIC, but some instructions are slightly restricted in order to make programs run faster. The following explanation compares the grammars of MSX-BASIC and "MSX-BASIC Kun Turbo".

### 1. CIRCLE

This is the instruction for drawing a circle. In "MSX-BASIC Kun Turbo", you cannot specify the start angle and end angle of the arc, and you cannot specify the aspect ratio.

___MSX-BASIC___

    CIRCLE (X coordinate,Y coordinate),radius,color code,start angle,end angle,ratio

___MSX-BASIC Kun Turbo___

    CIRCLE (X coordinate,Y coordinate),radius,color code

### 2. COPY

This is the instruction for copying data to various places. With "MSX-BASIC Kun Turbo", you can only copy within the screen.

___MSX-BASIC___

There are many ways to use the COPY command, so please refer to your MSX manual.

___MSX-BASIC Kun Turbo___

    COPY (X coordinate 1,Y coordinate 1)-(X coordinate 2,Y coordinate 2),source page TO (X coordinate 3,Y coordinate 3),destination page,logical operator

### 3. DEFDBL

This is the instruction for declaring double precision variables. Since double precision variables cannot be used in "MSX-BASIC Kun Turbo", even if you declare double precision, it is treated as single precision (DEFSNG).

___MSX-BASIC___

    DEFDBL variable,variable,…
        or
    DEFDBL variable-variable

___MSX-BASIC Kun Turbo___

The format is the same as MSX-BASIC, but the variables are declared as single precision.

### 4. DIM

This is the instruction for declaring array variables. Please note that the places where this instruction can be executed are limited in "MSX-BASIC Kun Turbo".

___MSX-BASIC___

You can write it anywhere, as long as it is before the array variable is used.

___MSX-BASIC Kun Turbo___

No instruction other than a declaration instruction may be executed before DIM.
The instructions that may be used before DIM are as follows.

    DEFINT  DEFSNG  DEFDBL  DATA    DIM     REM (including ')

### 5. INPUT

This is the instruction used for entering data. With MSX-BASIC, you can enter several items of data at a time, but with "MSX-BASIC Kun Turbo", you can only enter one at a time.

___MSX-BASIC___

    INPUT <"string";>variable,variable…        (<> means optional)

___MSX-BASIC Kun Turbo___

    INPUT <"string";>variable

### 6. KEY

There are many instructions containing the word KEY, but some of them cannot be used with "MSX-BASIC Kun Turbo".

___MSX-BASIC___

    KEY key number,"string"
    KEY LIST
    KEY ON/OFF
    KEY(key number) ON/OFF/STOP
    ON KEY GOSUB

___MSX-BASIC Kun Turbo___

    KEY(key number) ON/OFF/STOP
    ON KEY GOSUB

### 7. LOCATE

This is the instruction for setting the coordinate position of characters. Be sure to specify both X and Y in "MSX-BASIC Kun Turbo". Also, the cursor switch cannot be specified.

___MSX-BASIC___

    LOCATE <X coordinate>,<Y coordinate>,<cursor switch>

___MSX-BASIC Kun Turbo___

    LOCATE X coordinate,Y coordinate

### 8. NEXT

This is the instruction used as a pair with the FOR instruction. The parameter variable cannot be omitted in "MSX-BASIC Kun Turbo".

___MSX-BASIC___

    NEXT <variable>

___MSX-BASIC Kun Turbo___

    NEXT variable

### 9. PRINT

This is the screen display instruction. When displaying data using a comma (,), the amount of blank space differs between MSX-BASIC and "MSX-BASIC Kun Turbo".

___MSX-BASIC___

Display example of PRINT 10,20

    10              20

___MSX-BASIC Kun Turbo___

Display example of PRINT 10,20 (the blank space is produced with a tab (CHR$(9)))

    10      20

### 10. RUN

This is the instruction for executing a program. Variables are not initialized in "MSX-BASIC Kun Turbo".

___MSX-BASIC___

All variables are initialized.

___MSX-BASIC Kun Turbo___

The contents of variables are undefined. You need to put a routine that initializes the variables at the beginning of the program.

### 11. SCREEN

This is the instruction for switching the screen mode and setting various other functions. In "MSX-BASIC Kun Turbo", you can only set the screen mode and sprite size.

___MSX-BASIC___

    SCREEN <screen mode>,<sprite size>,<key click>,<baud rate>,<printer option>,<interlace>

___MSX-BASIC Kun Turbo___

    SCREEN <screen mode>,<sprite size>

### 12. SET

There are many instructions containing the word SET, but only two can be used with "MSX-BASIC Kun Turbo".

___MSX-BASIC___

    SET ADJUST  SET BEEP    SET DATE    SET PAGE    SET PASSWORD
    SET SCREEN  SET TIME    SET TITLE   SET VIDEO   SET SCROLL

___MSX-BASIC Kun Turbo___

    SET PAGE    SET SCROLL

### 13. STOP

This is the instruction for suspending a program. In "MSX-BASIC Kun Turbo", it is interpreted in the same way as the END instruction.

___MSX-BASIC___

After the interruption, execution can be continued with the CONT instruction.

___MSX-BASIC Kun Turbo___

Since it has the same meaning as the END instruction, execution cannot be continued.

### 14. USR

This is the instruction for executing a machine language routine. Arguments other than integers cannot be used in "MSX-BASIC Kun Turbo".

___MSX-BASIC___

    USRn(A)             (n is an integer from 0 to 9, A is a variable or number of any type)

___MSX-BASIC Kun Turbo___

    USRn(A)             (n is an integer from 0 to 9, A is an integer type variable or number)

### 15. VARPTR

This is the instruction for obtaining the memory address that contains the value of a variable, or the start address of a file control block. In "MSX-BASIC Kun Turbo", it is only possible to obtain the memory address of a variable.

___MSX-BASIC___

    VARPTR(variable name)
    VARPTR(#file number)

___MSX-BASIC Kun Turbo___

    VARPTR(variable name)

## 6. Instructions that cannot be used in "MSX-BASIC Kun Turbo"

The instructions that "MSX-BASIC Kun Turbo" cannot convert into machine language are as follows:

___MSX-BASIC___

    AUTO            BASE            BLOAD           BSAVE
    CALL            CDBL            CINT            CLEAR
    CLOAD           CLOAD?          CLOSE           CONT
    CSAVE           CSNG            DEFFN           DELETE
    DRAW            EOF             ERASE           ERL
    ERR             ERROR           FRE             GET
    INPUT#          KEY LIST        LINE INPUT#     LIST
    LLIST           LOAD            LPRINT USING    MAXFILES
    MERGE           MOTOR           NEW             ON ERROR GOTO
    ON STOP GOSUB   OPEN            PLAY            PRINT#
    PRINT# USING    PRINT USING     PUT KANJI       RENUM
    RESUME          SAVE            SPC             TAB
    TRON            TROFF           WIDTH

___MSX-Disk BASIC___

    CVD             CVI             CVS             DSKF
    FIELD           FILES           FPOS            KILL
    LFILES          LOC             LOF             LSET
    MKD$            MKI$            MKS$            NAME
    RSET

___Logical operator___

    EQV             IMP

## 7. Commands only for "MSX-BASIC Kun Turbo"

"CALL RUN / TURBO ON / TURBO OFF", introduced at the very beginning, are also instructions that can be executed only by "MSX-BASIC Kun Turbo", but the other instructions are explained here.

> ### Note
> The instructions explained here are all instructions written inside comments ("REM" or "'").

### 1. #I

Short for INLINE; it lets you write a machine language program inside "MSX-BASIC Kun Turbo".
Machine language can be embedded in the program by writing the machine language codes after "#I", like a BASIC DATA instruction. In addition to machine language codes, you can also write the names of integer type variables. In that case, the address (2 bytes) of the variable is inserted at the place where the variable name is written.

___Example: Assign 100 to the integer type variable A%___

    10 CALL TURBO ON
    20 A%=0
    30 '#I &H21,100,0
    40 '#I &H22,A%
    50 PRINT A%
    60 END

The machine language source program used in this example is as follows.

    line 30:    LD  HL, 100
    line 40:    LD  (A%), HL

> ### Caution
> When using a variable in #I, make sure the variable has already been used once in the "MSX-BASIC Kun Turbo" program.

Besides variable addresses, you can also write line numbers in the machine language code.
In this case, the address (2 bytes) of that line is inserted where the line number is written. If you put an @ mark in front of a number, that number represents a line number.

___Example:___

    10 CALL TURBO ON
    20 A%=0
    30 '#I &H21,100,0
    40 '#I &H22,A%
    50 '#I &HCD,@100
    60 END
    100 PRINT A%
    110 RETURN

The source program of line 50 is as follows.

    CALL    @100

Please note that a line number written with @ is not renumbered by the RENUM command of MSX-BASIC.

### 2. #C

Short for CLIP; it changes the upper limit of the Y coordinate on the graphic screen.
On MSX, the Y coordinate of the graphic screen ranges from 0 to 211, but if you use this instruction, you can draw lines with Y coordinates from 0 to 255. (However, the displayed area does not change.)

- #C+  
  The Y coordinate is treated in the same way as in MSX-BASIC. In this case, all values of 212 or more are treated as 211.
- #C-  
  Values of 212 or more can also be specified as coordinates as they are.

___Example: Difference between #C- and #C+___

    10 CALL TURBO ON
    20 SCREEN 8
    30 '#C+
    40 LINE (0,0)-(255,255),255
    50 IF INKEY$="" THEN 50
    60 '#C-
    70 LINE (0,0)-(255,255),255
    80 IF INKEY$="" THEN 80
    90 END

> ### Note
> For screen modes 0 to 3, the PAINT instruction, and the CIRCLE instruction, the #C specification has no effect (same as #C+).
>
> If you specify a value of 212 or more for the Y coordinate, the sprite area will be overwritten, and in some cases garbage may appear on the screen. Please understand that this program is only a sample program for checking the function of #C.

### 3. #N

Short for NEXT. It sets whether or not to include a check for overflow of the parameter variable when converting the NEXT of FOR-NEXT to machine language.

___Example:___

    10 FOR I%=0 TO &H7FFF
    20 NEXT I%
    30 END

An error will occur if this program is executed in MSX-BASIC. This is because MSX-BASIC checks, at the end of the loop, that "&H7FFF+1" overflows the integer type range.

By using "#N+" in "MSX-BASIC Kun Turbo", the overflow check is performed in the same way. However, it does not stop with an error; it just forces an exit from the loop.

If you use "#N-", overflow is not checked, but the program runs correspondingly faster. If the parameter overflows while "#N-" is specified, the program falls into an infinite loop.

If nothing is set, the "#N-" state is selected, so use "#N+" only when the parameter is expected to overflow.

(C) Copyright 1994 ASCII Corporation. All rights reserved.
