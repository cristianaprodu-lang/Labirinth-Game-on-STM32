# Labirinth-Game-on-STM32
The project consists of creating an interactive maze-type game displayed on a 20×4 character text LCD, controlled by an STM32F103CBT6 microcontroller. The player navigates an avatar through the maze using 4 tactile buttons for the four directions: Up, Down, Left, and Right.  The goal is to reach the exit marked on the screen.

## Operating Logic
At startup, the microcontroller initializes the LCD and generates a fixed maze, stored in Flash memory as a 2D array of ASCII characters. The wall is represented by the character #, the free space by a space character, the player avatar by @, and the exit by X.

When a button is pressed, the microcontroller reads the state of the corresponding GPIO pin, with the internal pull-up enabled, and updates the avatar’s position if the movement is valid, meaning it does not hit a wall. The screen is redrawn after each valid movement by moving the LCD cursor to the new position. The game ends when the avatar reaches the exit coordinates.

The game works in a continuous loop, following these simple steps:

Start: The board turns on, initializes the LCD screen, loads the first map, and places the player, represented by the @ symbol, at the starting line.

Waiting: The program waits for one of the buttons to be pressed.

Movement: When a button is pressed, for example Left, the program checks the map to see what is located to the left.

If it is a wall, #, the player is blocked and nothing happens.

If the path is free, the program deletes the @ character from the old position, moves it to the new position, and updates the screen.

Winning: If the player reaches the final destination cell, X, the game stops. The message “You won! Finished Labirinth. Moves = _ . USER=RESTART” appears, the LED turns green, and if the USER button is pressed, the game resets and loads a new map. I made 5 maps in total.

## Input/Output Methods (I/O)

Inputs:
4 tactile push-buttons connected to GPIO pins configured with internal pull-up resistors. Pressing a button connects the pin to GND, resulting in logic level 0, which means the button is pressed.

Outputs:
LCD 2004 display, with 20 columns and 4 rows, yellow-green backlight, connected in 4-bit data mode to GPIO pins using an I2C Adapter.

Debugging / PC Communication:
USB-UART adapter, (vendor: Optimus Digital), connected to the USART1 port of the STM32, PA9-TX and PA10-RX, used for sending debug messages through a serial terminal.

## Planned Connections for Directional Buttons

<img width="1833" height="240" alt="image" src="https://github.com/user-attachments/assets/b168ed86-6650-4a6f-ac1e-dfcab730b656" />

## Initial Setup
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/c2e6ea33-9535-4d75-8cb9-d132b54846c3" />

A. Interfacing the LCD Screen with the I2C Adapter Module

I soldered an I2C module onto the back of the LCD screen in order to make communication between the microcontroller and the display easier. Also, instead of having to use 16 wires for the screen, we now use only 4: Vcc, Vss, SCL – pin B6 of the microcontroller, and SDA – pin B7 of the microcontroller.

<img width="796" height="1061" alt="image" src="https://github.com/user-attachments/assets/68a6abde-de90-442f-9163-eeb6f6e8eb51" />

B. Pin Configuration in STM32CubeMX
I configured the microcontroller pins in CubeMX: PA1–PA4 as GPIO Input pins, so that we can control the player using the buttons: PA1 = left, PA2 = right, PA3 = down, PA4 = up. For communication with the screen, pins PB6 and PB7 were configured as I2C1_SCL and I2C1_SDA.

<img width="471" height="394" alt="image" src="https://github.com/user-attachments/assets/003719ac-49c9-433e-a3a2-a41e93bec27c" />

C. Mounting and Soldering of Pin Headers, Back View

I soldered a pin header next to each button and on pins PA1–PA4 and PB6–PB7, so that I could connect the buttons to the microcontroller pins as easily as possible and also reuse the board for a future project. On the top side of the board, I made the connections between the pins and the buttons, while on the bottom side of the board, I made the connection between the buttons and GND.

<img width="816" height="1087" alt="image" src="https://github.com/user-attachments/assets/65258bdf-281c-44fa-b18b-49457106ae3c" />

## Final result

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/d5c4e280-b457-41ec-b7b5-16cb72771789" />
<img width="816" height="692" alt="image" src="https://github.com/user-attachments/assets/cebfff6e-d2a4-4b8d-8a40-c0ad89ee2a2c" />

## Bill of Materials

<img width="1833" height="676" alt="image" src="https://github.com/user-attachments/assets/5278e1ad-52b4-402b-931c-e8c28194f508" />



