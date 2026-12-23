# CAN Protocol-Based Battery Management System (BMS)

### Hardware Implementation and Communication Efficiency

## Project Overview

This project demonstrates the implementation of the Controller Area Network (CAN) protocol in a Battery Management System (BMS) using Arduino microcontrollers.

The system integrates two Arduino Uno boards configured as master and slave nodes, communicating through MCP2515 CAN bus modules.

An ACS712 current sensor and DHT11 temperature sensor are incorporated to monitor battery-related parameters, while an I2C LCD provides real-time information during battery charging.

The project focuses on demonstrating CAN-based communication, sensor integration, and battery monitoring in an embedded hardware environment.

## Problem Statement

Battery Management Systems require reliable communication between monitoring and control units to ensure effective supervision of battery operating conditions.

Conventional communication interfaces may present limitations when implementing distributed battery monitoring systems.

This project investigates the integration of CAN communication with microcontroller-based battery monitoring to support reliable data exchange and real-time parameter visualization.

## Project Objectives

- Implement CAN communication between two Arduino Uno microcontrollers.
- Configure master and slave communication using MCP2515 CAN bus modules.
- Integrate sensors for battery current and temperature monitoring.
- Monitor battery-related parameters during charging and discharging.
- Display battery information through an I2C LCD.
- Demonstrate CAN-based communication in a BMS hardware prototype.
- Evaluate the functionality of the integrated monitoring and communication system.

## Technologies Used

- **Communication Protocol:** Controller Area Network (CAN)
- **Microcontrollers:** Arduino Uno R3 (2 Units)
- **CAN Controllers:** MCP2515 CAN Bus Modules (2 Units)
- **Current Sensor:** ACS712 20A
- **Temperature Sensor:** DHT11
- **Display:** I2C LCD
- **Battery:** 3.7V Rechargeable Battery
- **Battery Management:** Dedicated BMS Module
- **Communication Interfaces:** SPI, I2C

## System Architecture

The system consists of two Arduino Uno microcontrollers operating as master and slave nodes.

### Master Node
- Interfaces with the ACS712 current sensor.
- Acquires temperature measurements from the DHT11 sensor.
- Processes battery monitoring information.
- Communicates with the slave node through CAN.
- Updates the LCD with battery-related information.

### Slave Node
- Communicates with the master through an MCP2515 CAN module.
- Receives CAN messages and executes the configured operations.

### CAN Communication
- Two MCP2515 modules establish communication between the Arduino nodes.
- SPI is used for communication between each Arduino and its CAN controller.
- CAN provides message-based communication between the nodes.

## Working Principle

The Battery Management System monitors a rechargeable battery using an Arduino-based hardware arrangement.

The ACS712 sensor measures electrical current, while the DHT11 sensor provides temperature information.

The master Arduino processes the acquired sensor data and communicates with the slave Arduino through the CAN bus using MCP2515 modules.

An LCD connected through I2C displays battery-related information, including voltage and temperature during charging.

The system demonstrates communication and monitoring functionality within a CAN-enabled BMS prototype.

## Methodology

The project implementation involves five stages:

1. **Hardware Integration**
   - Interface two Arduino Uno boards with MCP2515 CAN modules.
   - Connect the current sensor, temperature sensor, and LCD.
   - Integrate the rechargeable battery and BMS module.

2. **CAN Communication Configuration**
   - Configure the CAN modules for communication between nodes.
   - Establish master-slave data exchange.

3. **Sensor Integration**
   - Acquire current measurements using ACS712.
   - Monitor temperature using DHT11.

4. **Data Processing and Display**
   - Process battery monitoring information using Arduino.
   - Display relevant parameters through the I2C LCD.

5. **System Testing**
   - Evaluate communication between the Arduino nodes.
   - Observe battery monitoring outputs.
   - Verify sensor data visualization during operation.

## Key Features

- CAN-based communication between embedded controllers
- Master-slave Arduino architecture
- MCP2515 CAN controller integration
- Battery current monitoring
- Real-time temperature monitoring
- I2C LCD-based parameter visualization
- Rechargeable battery monitoring
- Modular embedded hardware architecture

## Results and Outcomes

- Implemented CAN communication between two Arduino Uno microcontrollers.
- Integrated MCP2515 CAN modules for inter-controller data exchange.
- Developed a hardware prototype incorporating battery monitoring sensors.
- Demonstrated temperature and battery-related measurements.
- Displayed monitoring information through an I2C LCD.
- Observed sensor readings and system behavior during hardware testing.
- Demonstrated the feasibility of integrating CAN communication into a microcontroller-based Battery Management System.

## Conclusion

This project demonstrates the implementation of CAN protocol communication within a microcontroller-based Battery Management System.

By integrating Arduino Uno controllers, MCP2515 CAN modules, battery monitoring sensors, and an I2C LCD, the system provides a practical demonstration of distributed embedded communication and battery parameter monitoring.

The project highlights the application of CAN networking and sensor interfacing in battery management systems, with relevance to automotive electronics and energy storage applications.
