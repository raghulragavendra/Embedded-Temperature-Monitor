# Embedded Temperature Monitoring System

This project measures temperature using an LM35 sensor connected to an Arduino microcontroller. The system reads analog voltage from the sensor, converts it to digital using the ADC, and transmits the temperature data to a PC via UART (Serial Monitor).

## Features
- Temperature sensing using LM35
- Analog-to-Digital Conversion (ADC)
- UART communication via Serial Monitor
- Embedded C programming on Arduino

## Hardware Requirements
- Arduino Uno (or compatible microcontroller)
- LM35 Temperature Sensor
- Jumper Wires
- USB Cable
- Breadboard (optional)

## Software Requirements
- Arduino IDE

## Circuit
- LM35 VCC → 5V
- LM35 GND → GND
- LM35 OUT → A0 (analog input)
- USB → PC for Serial communication

## Tools & Technologies
- Arduino IDE
- Embedded C
