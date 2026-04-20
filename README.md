# Smart-Doorlock-System

## Abstract
This project presents the design and implementation of a microcontroller-based smart door locking system using Arduino. The system ensures secure access control through a password authentication mechanism using a matrix keypad. Upon successful verification, the system actuates a locking mechanism via a relay, providing a reliable and cost-effective security solution.

## Objectives
* To design a secure and user-friendly door locking system
* To implement password-based authentication using embedded systems
* To integrate input, display, and control modules efficiently
* To develop a low-cost and scalable security solution
  
## Hardware Components
* Arduino Uno (ATmega328P)
* 4x4 Matrix Keypad
* 16×2 LCD Display
* Relay Module / Electronic Lock (Solenoid)
* Buzzer
* Breadboard
* Connecting Wires
* Power Supply
  
## System Architecture
The system consists of three main modules:

1. Input Module – Keypad for password entry
2. Processing Unit – Arduino microcontroller for validation
3. Output Module – LCD display, buzzer, and relay-controlled lock

## Working Methodology
* The system prompts the user to enter a passkey via the keypad
* The entered input is processed and compared with a predefined password
* If the authentication is successful:
  
    &rarr; The relay is activated to unlock the door

    &rarr; A confirmation message is displayed on the LCD

* If authentication fails:
  
    &rarr; Access is denied

    &rarr; An audible alert is generated using the buzzer

## Software Implementation
The system is programmed using the Arduino IDE in Embedded C. Key libraries used:

* Keypad.h for matrix keypad interfacing
* LiquidCrystal.h for LCD control

The software logic includes:

* Key scanning and input buffering
* Password validation
Output control (LCD, relay, buzzer)

## Execution Procedure
1. Assemble the circuit as per the design
2. Upload the Arduino code using Arduino IDE
3. Power the system
4. Enter the password via keypad
5. Observe system response on LCD and lock mechanism.

## Block Diagram 
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/924dd94d-259a-4417-bdcf-05f7d8635acd" />
  
## Output 
<img width="800" height="530" alt="image" src="https://github.com/user-attachments/assets/79468ef0-8a95-41d5-8a18-8dd28abf2b1d" />

   
