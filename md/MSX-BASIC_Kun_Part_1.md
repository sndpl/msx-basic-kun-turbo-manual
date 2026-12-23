# ☆ ★ ☆ About "MSX-BASIC Kun Turbo" Part 1 (Basic) ☆ ★ ☆

This manual explains the basic usage of "MSX-BASIC Kun Turbo". For how to use each command, please refer to "[About MSX-BASIC Kun Turbo Part 2 (Command)](MSX-BASIC_Kun_Part_2.md)". Please refer to "[About MSX-BASIC Kun Turbo Part 3 (Application)](MSX-BASIC_Kun_Part_3.md)" for precautions and advanced usage. For how to use the included sample programs, please refer to "[About the sample programs](Sample_Programs.md)".

MSX is a trademark of ASCII.  
MSX-DOS is a registered trademark of Microsoft Corporation.

## 1. Introduction

"MSX-BASIC Kun Turbo" is software for turning BASIC programs into machine language. Software that converts a program into machine language in this way is called a "compiler".

With "MSX-BASIC Kun Turbo", programs run up to 15 to 20 times faster than in MSX-BASIC, although this depends on the model and the program. With this, you can even make games in the BASIC you always use. Of course, real numbers and graphic-related instructions can also be used, so even computer graphics that require a large amount of complicated calculations can be processed at high speed in a short time.

However, in exchange for its high speed, "MSX-BASIC Kun Turbo" differs from MSX-BASIC in the following ways, which you should be aware of.

- Double precision variables cannot be used.
- It uses more memory for character variables than MSX-BASIC.
- Instructions for file input / output such as cassettes and disks cannot be used.
- You cannot switch between Kanji mode and ANK (alphanumeric) mode within a program.
- The program converted to machine language cannot be saved.
- Processing cannot be interrupted by pressing [CTRL] + [STOP].
- There are instructions that are used differently.
- A program that is too large cannot be converted to machine language.

There are points to be aware of like these, but you can also leave the processing of the parts that cannot be done with "MSX-BASIC Kun Turbo" to BASIC.

Please read this manual carefully and make full use of the functions of "MSX-BASIC Kun Turbo".

## 2. Differences between "MSX-BASIC Kun", "MSX-BASIC Kun Plus" and "MSX-BASIC Kun Turbo"

Until now, ASCII has released BASIC compilers called "MSX-BASIC Kun" and "MSX-BASIC Kun Plus". The differences between these products and "MSX-BASIC Kun Turbo" are as follows.

- MSX-BASIC Kun → MSX-BASIC Kun Plus
    - Supports the new screen modes (SCREEN 10-12) of MSX2+.
    - Supports VDP functions for the registers added in the V9958.
    - Supports the scroll command (SET SCROLL).
    - A sample disk is included.
- MSX-BASIC Kun Plus → MSX-BASIC Kun Turbo
    - Supports the multiplication instructions of the new R800 CPU.
    - Supplied on disk instead of the ROM cartridge used up to "MSX-BASIC Kun Plus".

> ### Note
> Previously, this "MSX-BASIC Kun Turbo" was included in "MSX Magazine May 1992 Program Service" (ASCII Publishing Bureau). The BASIC compiler itself included in that program service is the same as the BASIC compiler itself of the newly released "MSX-BASIC Kun Turbo".

## 3. How to use "MSX-BASIC Kun Turbo"

First, insert the "MSX-BASIC Kun Turbo" system disk into the MSX disk drive, and then turn on or reset the MSX. When MSX-BASIC starts up, "MSX-BASIC Kun Turbo" is automatically loaded from the disk. When loading is complete, the instructions of "MSX-BASIC Kun Turbo" are ready to use.

"MSX-BASIC Kun Turbo" has three instructions related to speeding up programs. They are explained in order.

### 3.1 CALL RUN

"CALL RUN" is an instruction that converts the entire program written in BASIC into machine language and then executes it. It corresponds to the BASIC "RUN" instruction. Please enter the following example.

    10 SCREEN 8
    20 LINE -(RND(1)*256,RND(1)*212),255
    30 IF INKEY$="" THEN 20
    40 END

Compare running this program with "RUN" and with "CALL RUN". You can see that "CALL RUN" is faster.

### 3.2 CALL TURBO ON

As mentioned earlier, there are instructions that "MSX-BASIC Kun Turbo" cannot convert into machine language. In such a case, "CALL RUN" cannot be used, so use "CALL TURBO ON", which lets you run only the parts you want to speed up with "MSX-BASIC Kun Turbo". Try entering the following program.

    10 SCREEN 8
    20 COLOR 255
    30 OPEN "GRP:" FOR OUTPUT AS #1
    40 PRESET (0,0):PRINT #1,"ﾅﾆｶ ﾎﾞﾀﾝｦ ｵｼﾃｸﾀﾞｻｲ"
    60 IF INKEY$="" THEN 60
    70 LINE -(RND(1)*256,RND(1)*212),255
    80 IF INKEY$="" THEN 70
    90 END

This is the previous program with a message added (the message reads "Please press any button"). Now, try running this with "CALL RUN". It stops with the message "Syntax error in 30". But there is nothing wrong with the program. This means that the "OPEN" instruction cannot be used in "MSX-BASIC Kun Turbo". That's where the "CALL TURBO ON" mentioned earlier comes into play. Let's add this instruction to the current program.

    50 CALL TURBO ON

Run it with the ordinary "RUN". This time it should work without any errors. Since "MSX-BASIC Kun Turbo" converts only the part of the program after "CALL TURBO ON" into machine language, no error occurs.

### 3.3 CALL TURBO OFF

This does not mean that you can do anything as long as you have "CALL TURBO ON". In the previous example, the instruction that cannot be used in "MSX-BASIC Kun Turbo" happened to be at the beginning, but when you actually write programs, you will often want to use such an instruction in the middle. In such a case, please use "CALL TURBO OFF". This will also be explained using an example. Please add the following lines to the previous program.

    90 CLS
    110 PRESET (0,0):PRINT #1,"ﾓｳ ｲﾁﾄﾞ ﾔﾘﾏｽｶ? (Y/N)"
    130 I$=INKEY$
    140 IF I$="Y" THEN 170
    150 IF I$="N" THEN END
    160 GOTO 130
    170 LINE -(RND(1)*256,RND(1)*212),255
    180 IF INKEY$="" THEN 170

If you try to run this with "RUN", you should get the error "Syntax error in 110" (the message on line 110 reads "Do it once more? (Y/N)"). This time, it means that the "PRINT #" instruction cannot be used. To use an instruction that cannot be used, you can use "CALL TURBO OFF", so let's add the following two lines.

    100 CALL TURBO OFF
    120 CALL TURBO ON

The reason for executing "CALL TURBO ON" again on line 120 is to make everything other than the unusable instruction run fast. When an unusable instruction comes up, sandwich it between "OFF" and "ON" like this; only that part will run at the same speed as BASIC, but it will never be impossible to process.

> ### Note: Installation on hard disk
>
> As purchased, "MSX-BASIC Kun Turbo" boots from a floppy disk, but it can also be installed on a hard disk. In this case, copy the following file from the "MSX-BASIC Kun Turbo" disk to the directory on the hard disk where you want to install "MSX-BASIC Kun Turbo".
>
>     XBASICTR.BIN
>
> If you install it in this way, execute the following command from MSX-BASIC before loading a program that uses "MSX-BASIC Kun Turbo".
>
>     BLOAD "XBASICTR.BIN",R
>
> If you install it in a subdirectory, don't forget the directory path before the filename.

## 4. Important notes

Please note the following when using "MSX-BASIC Kun Turbo".

### 4.1 ON / OFF cannot be used with multi-statements

"CALL TURBO ON / OFF" cannot be used in multi-statements.
So don't write other instructions on the same line as "CALL TURBO ON / OFF".

### 4.2 Different variables with the same name

When running under "CALL TURBO ON" and when running under "CALL TURBO OFF", variables and arrays are different variables inside the MSX, even if they have the same name. This is because the variable area of BASIC (the memory area where the MSX stores variables) and the variable area of "MSX-BASIC Kun Turbo" are different. However, the data of integer type variables (variables with % in the name) and integer type arrays can be passed across. When you want to receive the data of the integer type variable A% and the integer type array variable E%, write:

    CALL TURBO ON(A%, E%())

If you have first declared the variables as integer type with the DEFINT instruction, you can omit the % as follows.

    CALL TURBO ON(A, E())

### 4.3 Valid range of real variables

In "MSX-BASIC Kun Turbo", the variables of the real type are slightly different from MSX-BASIC. The only type is the single precision type represented by "!", and there is no double precision real type. The precision of this single precision real number is about 4.5 digits, and the range is from 2.939E-39 to 1.701E+38, positive or negative. Floating point numbers of 10000 or more are displayed in "E format". Since all real type functions and operations conform to this type, the results of operations will be slightly different from those of MSX-BASIC.

### 4.4 Small array variable

In MSX-BASIC, array variables with subscripts (numbers in parentheses) of 10 or less can be used without declaring them, but in "MSX-BASIC Kun Turbo", they must be declared. Also, when using an array variable, declare it immediately after the first "CALL TURBO ON".

### 4.5 Infinite loop break

An infinite loop is a process that never ends. For example:

    10 GOTO 10

This process has no end. In such a case, you can interrupt the process by pressing [CTRL] + [STOP] in BASIC, but you cannot interrupt it in "MSX-BASIC Kun Turbo". This is because a program that has been converted to machine language is being executed.
If you want to be able to interrupt the process, do the following:

    10 CALL TURBO ON
    20 ON KEY GOSUB 100
    30 KEY(1) ON
    40 GOTO 40
    100 END

This uses a feature called function key interrupt. If you put the same process after every "CALL TURBO ON", you can interrupt the process at any time. If you are not familiar with "MSX-BASIC Kun Turbo", please try to include such processing as much as possible. Also, running a program with "MSX-BASIC Kun Turbo" is the same as running a machine language program, so it is important to SAVE the program before running it. Please do not forget it even if it is troublesome.

> ### Note
> In MSX-BASIC, a program almost never runs out of control (crashes) even if it contains a programming mistake, but since "MSX-BASIC Kun Turbo" is a compiler, crashes due to programming mistakes are unavoidable. Therefore, be sure to SAVE the program to a floppy disk before executing it. For how to SAVE, refer to the BASIC manual of your MSX.

### 4.6 Correspondence of FOR-NEXT

In MSX-BASIC, it is not necessary to specify the parameter of the NEXT statement (the variable used in FOR-NEXT), but be sure to specify it in "MSX-BASIC Kun Turbo". If it is not specified, the program cannot be converted to machine language. For example:

    10 FOR I=0 TO 10
    20 NEXT

will not work, but if you write it as:

    10 FOR I=0 TO 10
    20 NEXT I

it will.

(C) Copyright 1994 ASCII Corporation. All rights reserved.
