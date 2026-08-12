# MICROWAVE_OVEN
PIC16F877A based Microwave Oven Controller using Embedded C, CLCD, Matrix Keypad and Timer2

## Project Brief

This project is a simulated Microwave Oven Controller developed using the PIC16F877A microcontroller and Embedded C.

The system provides different cooking modes and allows the user to set cooking time using a matrix keypad. The cooking process is controlled using a Timer2 based countdown mechanism, with CLCD used for displaying the menu, selected mode, time and cooking status.

The project is simulated and tested using PICSimLab.

## Features

- Splash screen during power ON
- Home menu with multiple cooking modes
- Micro mode with 900W power display
- Grill mode
- Convection mode
- Quick Start option
- Minute and second time setting
- START / PAUSE / STOP control
- Timer2 based one-second countdown
- Fan control during cooking
- CLCD based user interface
- Matrix keypad based user input
- Cooking completion status

## Hardware / Microcontroller

- PIC16F877A Microcontroller
- 16x2 Character LCD (CLCD)
- 4x3 Matrix Keypad
- Fan
- Buzzer
- PICSimLab for simulation

## Software and Tools

- Embedded C
- MPLAB X IDE
- XC8 Compiler
- PICSimLab
- GitHub

## Pin Configuration

| Component | PIC16F877A Pin |
|-----------|----------------|
| CLCD Data | PORTD |
| CLCD RS | RE2 |
| CLCD EN | RE1 |
| Matrix Keypad | PORTB / PORTD |
| Buzzer | RC1 |
| Fan | RC2 |

## Working Flow

```text
Power ON
   ↓
Splash Screen
   ↓
Home Menu
   ↓
Select Cooking Mode
   ↓
Set Minutes
   ↓
Set Seconds
   ↓
Ready Screen
   ↓
START
   ↓
Cooking + Countdown
   ↓
PAUSE / RESUME / STOP
   ↓
Time Completed
   ↓
Cooking Completed
