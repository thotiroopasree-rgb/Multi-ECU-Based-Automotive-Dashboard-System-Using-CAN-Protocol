# Multi-ECU Based Automotive Dashboard System Using CAN Protocol

## Project Overview

This project is based on an automotive dashboard system developed using Embedded C and the PIC18F4580 microcontroller. The main purpose of the project is to monitor and display important vehicle parameters such as speed, gear position, engine RPM and indicator status.

The system is divided into three Electronic Control Units (ECUs), with each ECU handling different operations. CAN (Controller Area Network) protocol is used for communication between the controllers. The collected information is intended to be displayed on a character LCD as part of the vehicle dashboard.

## Project Architecture

The project consists of three ECUs:

### ECU 1 – Speed and Gear Control

- Reads analog input through ADC to calculate vehicle speed.
- Uses a matrix keypad for gear selection.
- Processes speed values and gear position.
- Includes CAN communication modules for transmitting information.

### ECU 2 – RPM and Indicator Control

- Reads analog input through ADC to calculate engine RPM.
- Displays RPM using a four-digit seven-segment display.
- Uses a digital keypad to select left and right indicators.
- Controls indicator LEDs with a counter-based blinking mechanism.

### ECU 3 – Dashboard Display

- Includes CAN communication modules for receiving vehicle information.
- Identifies different information using CAN message identifiers.
- Uses a character LCD for dashboard display.
- Contains display handling for speed, gear, RPM and indicator information.

## Communication Protocol

CAN (Controller Area Network) is used as the communication protocol in this project.

Different message identifiers are defined for vehicle parameters such as speed, gear, RPM, engine temperature and indicator status.

The message identifier helps the receiving controller identify the type of information being communicated. CAN communication is useful in automotive applications because multiple controllers can exchange information over a common communication bus.

## Real-Time Application Example

Consider a car travelling on a road.

When the driver accelerates the vehicle, the speed sensor input changes. ECU1 reads the analog input through ADC, processes the value and calculates the vehicle speed. The gear selection is also handled through the matrix keypad.

When the engine speed changes, ECU2 reads the corresponding analog input and calculates the RPM value. The calculated RPM is displayed on the seven-segment display. If the driver selects the left or right indicator, the corresponding LEDs start blinking.

ECU3 is designed to receive vehicle information through CAN communication and display the corresponding parameters on the dashboard LCD.

This arrangement demonstrates how different vehicle monitoring and control operations can be handled by separate controllers.

## Technologies Used

- Embedded C
- PIC18F4580 Microcontroller
- MPLAB X IDE
- XC8 Compiler
- ADC
- CAN Protocol
- Matrix Keypad
- Digital Keypad
- Character LCD
- Seven-Segment Display
- GPIO Interfacing

## Concepts Learned

- Working with microcontroller registers and peripheral configurations.
- Reading and processing analog inputs using ADC.
- Understanding CAN message identifiers and data communication.
- Interfacing keypads, LCD and seven-segment displays.
- Implementing display multiplexing and LED blinking.
- Developing modular Embedded C programs.
- Understanding the responsibilities of different ECUs in automotive applications.

## Project Folder Structure

```text
Multi-ECU-Automotive-Dashboard/
│
├── ECU1/
│   └── Source and header files
│
├── ECU2/
│   └── Source and header files
│
├── ECU3/
│   └── Source and header files
│
└── README.md
```

## Development Environment

The project was developed using MPLAB X IDE and the XC8 compiler for the PIC18F4580 microcontroller.

## Project Status

The individual ECU modules and peripheral functionalities have been developed. CAN communication and dashboard display modules are included in the source code. Complete integration and end-to-end communication between all three ECUs are still under development.

## Author

T. Roopasree

thotiroopasree@gmail.com
