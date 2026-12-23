# ☆ ★ ☆ About the sample programs ☆ ★ ☆

This manual explains how to use the sample programs that come with "MSX-BASIC Kun Turbo". For the basic usage, please refer to "[About MSX-BASIC Kun Turbo Part 1 (Basic)](MSX-BASIC_Kun_Part_1.md)". For information on how to use the instructions, please refer to "[About MSX-BASIC Kun Turbo Part 2 (Command)](MSX-BASIC_Kun_Part_2.md)". In addition, please refer to "[About MSX-BASIC Kun Turbo Part 3 (Application)](MSX-BASIC_Kun_Part_3.md)" for precautions when using "MSX-BASIC Kun Turbo" and advanced usage.

MSX is a trademark of ASCII.  
MSX-DOS is a registered trademark of Microsoft Corporation.

## Introduction

Sample programs are included on the "MSX-BASIC Kun Turbo" disk. Please use them to try out the power of "MSX-BASIC Kun Turbo" and as a reference for programming.  
It is recommended to back up the disk before using these sample programs.

> ### Caution
>
> 1. You may copy and modify the sample programs included with "MSX-BASIC Kun Turbo" within the scope of your own personal use. However, distributing copied or modified sample programs is prohibited.
> 2. When executing the following sample programs, garbage may be displayed on the screen. These are sprites. If this garbage appears, execute the following instruction.
>
>        VDP(9)=VDP(9) OR 2
>
>    This instruction disables sprite display. Note that enabling / disabling sprite display cannot be set with the SCREEN statement or similar.
>    To display sprites again, execute:
>
>        VDP(9)=VDP(9) AND &HFD

## Sample A: Maze

*Program name*: MAZE.BAS  
*Compatible models*: MSX2+ / MSX turbo R

### Commentary

Execute with the "RUN" command. First, you will be asked how to generate the maze, so please answer with a number. When the maze is complete, press the space bar. Next, you will be asked how to solve it. Please enter a number for this as well. If you select "Solve by yourself (3D)", use the cursor keys to move from the start point to the goal. When you press the space bar, the 2D maze scrolls in horizontally. Your position is represented by a red square. Press the space bar again to return to the original 3D maze.
The cursor keys are assigned as follows:

    [↑] … Move forward
    [→] … Go to the right
    [←] … Go to the left

On the 2D screen, up is north, down is south, right is east, and left is west.

### Algorithm

- High-speed type  
  Consider one square. Then, draw one line from its center towards either the top, bottom, left, or right (Figure 1).
  This is the basis of this algorithm. Now try doing the same thing with two of these squares placed side by side (Figure 2). What you have to watch out for here is that the two walls must not overlap. When walls overlap, a so-called "island" is created: a wall that is not connected to the outer frame. Next, extend it further vertically (Figure 3).

        + - - - +                   + - - - + - - - +
        |       |                   |               |
        |  * →  |                   |   * - - → *   |
        |       |                   |           ↓   |
        + - - - +                   + - - - + - - - +
        Figure 1                    Figure 2


        + - - - + - - - +           + - - - + - - - +
        |               |           |               |
        |   * - - → *   |           |   * - - → *   |
        |           |   |           |   ↑       |   |
        +           |   +           +   |       |   +
        |           ↓   |           |   |       ↓   |
        | ← *       * → |           |   * ← - - *   |
        |               |           |               |
        + - - - + - - - +           + - - - + - - - +
        Figure 3                    Figure 4

    Another point to watch out for is the case shown in Figure 4. In order not to create such an "island", there is a restriction that "from the second row onward, a line must not be extended upward".
    That is the algorithm. In the actual program, line 350 handles "which way to extend?", the POINT instructions on lines 370 to 430 handle "do the walls overlap?", and "Y=8+K" on line 370 handles "is this the top row?".

- Wall extension type  
  The algorithm of this one is simpler than the high-speed type, but the program is a little more complicated.
  As before, this algorithm also starts by setting reference points inside the square (Figure 5). Then a line is extended from point to point for as far as it can go (Figure 6). When this line runs into a wall that is connected to the outer frame, a new line is started from the next base point (Figure 7). If the line gets enclosed by the line it has drawn itself (Figure 8), it goes back to the first point and starts drawing again.

        + - - - - - - - +           + - - - - - - - +
        |               |           |               |
        |   *   *   *   |           |   * → *   * → |
        |               |           |       ↓   ↑   |
        |   *   *   *   |           |   *   * → *   |
        |               |           |               |
        |   *   *   *   |           |   *   *   *   |
        |               |           |               |
        + - - - - - - - +           + - - - - - - - +
        Figure 5                    Figure 6


        + - - - - - - - +           + - - - - - - - - -
        |               |           |
        |   * - +   + - |           |   * → * → * → *
        |       |   |   |           |   |
        |   *   + - +   |           |   + - + - +   *
        |   ↓           |           |           |
        |   * → * → *   |           |   + → *   +   *
        |           ↓   |           |   |       |
        + - - - - - - - +           |   + - + - +   *
        Figure 7                    Figure 8

    In every case, including that of Figure 7, when the line being extended hits a wall that is connected to the outer frame, the line just drawn becomes a "wall connected to the outer frame" and the same process is repeated from the next base point.
    In the actual program, the line currently being extended is displayed in red, and the walls connected to the outer frame are displayed in white.

### How to solve

A modified version of the so-called "left-hand method" is used. While the left-hand method always turns left, this program turns randomly. Paths that turned out to be dead ends are marked with a line in color code 1 (set to black). Therefore, the same path is never taken twice.

### Tips for porting to MSX2

This program is for MSX2+ / MSX turbo R, so it will not work on MSX2 as it is. The main problem is the screen switching by horizontal scrolling on lines 2430 to 2570. By using the SET PAGE instruction for this part, it can be made to run on MSX2 as well.  
The Kanji parts also need to be changed, such as the CALL KANJI instruction and the Kanji messages in the PRINT statements. If you have Kanji BASIC (built into the "Japanese Cartridge" (Sony), "Japanese MSX-DOS2" (ASCII), etc.), you do not need to change the Kanji parts.

### Variable table

| Variable | Description |
| -------- | ----------- |
| AL       | Maze generation algorithm selection |
| D        | The direction you are currently facing |
| FLG3D    | Indicates whether you solve it yourself or the MSX solves it |
| K        | Width of the path |
| K1-K6    | State of the walls around you |
| KH       | Half the width of the path |
| KX       | X coordinate of the rightmost side of the outer frame |
| KY       | Y coordinate of the leftmost side of the outer frame |
| I        | For various work purposes |
| S        | State of the cursor keys |
| SC       | The screen on which the maze is currently displayed |
| X        | The X coordinate currently used as reference |
| XX       | X coordinate of the wall extending from X |
| Y        | The Y coordinate currently used as reference |
| YY       | Y coordinate of the wall extending from Y |

## Sample B: Quick line

*Program name*: Q.BAS  
*Compatible models*: MSX2 / MSX2+ / MSX turbo R

### Commentary

This is a program that draws lines. Execute it with the "CALL RUN" instruction.
It can also be executed as it is in MSX-BASIC with the "RUN" command, so please see for yourself how fast "MSX-BASIC Kun Turbo" is.

### Algorithm

Lines 140 to 160 initialize the array variables to random positions for the number of lines to draw, and line 170 determines the direction in which the whole set of lines moves. C and O on line 180 are the amounts of movement in the direction determined on line 170. Line 200 erases the previously drawn line, and lines 220 to 230 determine the start point of the new line to draw. If it is about to go off the screen, the direction is reversed, independently for vertical and horizontal. The end point uses the start point of the line drawn the previous time; this is handled on line 240. Then the line is drawn and the newly calculated start point is stored.
After that, this process is repeated.

### Variable table

| Variable | Description |
| -------- | ----------- |
| X()      | X coordinate of the start point |
| Y()      | Y coordinate of the start point |
| A()      | X coordinate of the end point |
| B()      | Y coordinate of the end point |
| N        | Number of lines to move |
| K        | Direction in which the whole set of lines moves (X coordinate) |
| L        | Direction in which the whole set of lines moves (Y coordinate) |
| C        | Increment of K |
| O        | Increment of L |
| P        | Line color |

The array variables X(), Y(), A() and B() hold the coordinates for 100 lines.

## Sample C: Graphic screen character output

*Program name*: GRPCHR.BAS  
*Compatible models*: MSX / MSX2 / MSX2+ / MSX turbo R

### Commentary

Since "OPEN" and "PRINT#" cannot be used in "MSX-BASIC Kun Turbo", this is a program that outputs characters to the graphic screen to make up for that. This program is executed with "CALL RUN".

    10 DEFINT A-Z
    20 SCREEN 5
    30 X=100:Y=100
    40 '#I &H2A,X,&H22,&HB7,&HFC,&H2A,Y,&H22,&HB9,&HFC
    50 FOR I=65 TO 69
    60 '#I &H3A,I,&HCD,&H8D,&H00
    70 NEXT I
    80 IF LEN(INKEY$) THEN END
    90 GOTO 80

Line 30 determines the output position, and line 40 sets that value in the graphic accumulator (GRPACX, GRPACY). Then line 50 puts the code of the character to display into I, and line 60 calls GRPPRT in the BIOS (the entry that displays a character on the graphic screen) to display the character.
Below is the assembler listing of lines 40 and 60.

___Line 40___

    LD      HL, (X)
    LD      (GRPACX), HL
    LD      HL, (Y)
    LD      (GRPACY), HL

___Line 60___

    LD      A, (I)
    CALL    GRPPRT

> ### Caution
>
> 1. X and Y can be given other variable names, but they must be integer type.
> 2. GRPACX (FCB7H) is the work area that holds the X coordinate on the graphic screen.
> 3. GRPACY (FCB9H) is the work area that holds the Y coordinate on the graphic screen.

## Sample D: Mandelbrot set

*Program name*: MANDEL.BAS  
*Compatible models*: MSX2 / MSX2+ / MSX turbo R

### Commentary

This program calculates and displays the Mandelbrot set, based on the fractal geometry pioneered by B. B. Mandelbrot of the IBM Watson Research Center in the United States.  
Generating the Mandelbrot set requires a mind-boggling number of repeated calculations. Therefore, even with "MSX-BASIC Kun Turbo", it takes a considerable amount of time to finish drawing a single picture. For example, the overall view of the Mandelbrot set that is the basis of this program (magnification 1x, X=-2, Y=1.25) takes about 2 hours and 30 minutes on MSX2 / MSX2+ and about 18 minutes on MSX turbo R.

This program is executed with the "RUN" instruction, but once it has started, it cannot be stopped halfway. When you run it, you are first asked for the file name under which to save the finished picture of the Mandelbrot set. Please enter a suitable file name. If you don't need to save it, press the Return key.  
Next, enter the magnification and the target X and Y coordinates (these are not MSX graphic coordinates). This program supports the following ranges, so please answer the questions at program start within these ranges.

    Magnification …  1     to 256
    Range of X    …  -2    to +0.5
    Range of Y    …  -1.25 to +1.25

This disk contains two sample data files created with MANDEL.BAS.

| File name   | Magnification | X     | Y    |
| ----------- | ------------- | ----- | ---- |
| MANDEL1.PIC | 1             | -2    | 1.25 |
| MANDEL2.PIC | 64            | -0.25 | 0.73 |

To view this sample data, please execute the following program.

    10 SCREEN 8:SET PAGE 1,1:CLS:VDP(9)=VDP(9) OR 2
    20 BLOAD "filename",S
    30 GOTO 30

(C) Copyright 1994 ASCII Corporation. All rights reserved.
