# SMART
S.M.A.R.T. (Solar-powered Mobile Appliance-Ready Tracker) – A solar-powered tracking and energy monitoring system featuring automatic panel alignment, actuator-driven positioning, and a mobile appliance-ready power setup with web-based monitoring.


### Project Description

S.M.A.R.T. (Solar-powered Mobile Appliance-Ready Tracker) is a solar-powered system designed to improve solar energy utilization through automatic solar panel positioning and integrated energy monitoring.

The system uses four Light Dependent Resistors (LDRs) to detect differences in sunlight intensity. An Arduino UNO processes the sensor readings and controls the panel's positioning through a linear actuator and motor driver. A separate ESP32-based subsystem, together with an INA219 power sensor, provides wireless monitoring of electrical parameters through a web dashboard.

The system also integrates a rechargeable battery, solar charge controller, and inverter to support mobile appliance operation.

### Key Features

- **Automatic Solar Tracking:** Uses four LDR sensors to detect the direction of stronger sunlight.
- **Motorized Panel Positioning:** Uses a 12 V linear actuator and BTS7960 motor driver for vertical panel adjustment.
- **Horizontal Tracking:** Uses a servo motor for left-and-right panel positioning.
- **Energy Monitoring:** Uses an INA219 sensor to monitor voltage, current, power, and accumulated energy.
- **Wireless Dashboard:** Uses an ESP32-hosted Wi-Fi access point for browser-based monitoring.
- **Portable Power System:** Integrates a battery, solar charge controller, and 200 W inverter for appliance-ready power output.

### Hardware Components

- Arduino UNO
- ESP32 development board
- Four LDR sensors
- INA219 current and voltage sensor
- 60 W solar panel
- 12 V linear actuator
- BTS7960 motor driver
- Servo motor for horizontal positioning
- 12 V 25 Ah battery
- 10 A solar charge controller
- 200 W inverter
- 12 V to 5 V buck converter
- Plywood and steel support structure
- 3D-printed sensor divider

### Technology Stack

- **Microcontroller:** Arduino UNO and ESP32
- **Programming Language:** C++ (Arduino framework)
- **Light Sensing:** LDR sensors
- **Motor Control:** BTS7960 motor driver and servo motor
- **Energy Monitoring:** INA219 sensor
- **Wireless Connectivity:** ESP32 Wi-Fi Access Point
- **Web Interface:** HTML, CSS, and JavaScript
- **Persistent Storage:** Arduino EEPROM for saved tracking position

### Repository Contents

- `README.md` – Project overview and setup information.
- `01_Source_Code/` – Microcontroller firmware source code.
- `03_Documentation/` – System Technical Overview and supporting documentation.

### Installation and Setup

#### Requirements

- Arduino IDE
- Arduino UNO board support
- ESP32 board support package for the monitoring subsystem
- Required libraries used by the respective firmware
- Compatible USB data cables

#### Basic Setup

1. Download or clone the repository.
2. Open the Arduino tracking firmware in Arduino IDE.
3. Install the required libraries, including Servo and EEPROM support.
4. Select Arduino UNO as the board.
5. Select the appropriate COM port.
6. Connect the Arduino UNO through USB.
7. Compile and upload the firmware.
8. Connect and configure the remaining hardware components according to the system wiring documentation.

The ESP32 monitoring subsystem should be configured and uploaded separately using its corresponding firmware.

### System Operation

The four LDR sensors detect variations in sunlight intensity from different directions. The Arduino UNO processes the sensor readings and determines the required panel adjustment.

The BTS7960 motor driver controls the linear actuator responsible for vertical positioning, while the servo motor provides horizontal positioning.

The separate ESP32 and INA219 subsystem monitors electrical parameters, including voltage, current, power, and accumulated energy. These values are made available through a browser-based dashboard hosted by the ESP32.

The solar panel supplies energy through the charge controller to the battery. The inverter provides 220 V AC output for compatible appliances.

### Technical Documentation

Refer to the `03_Documentation/` folder for the System Technical Overview, which contains the system architecture, hardware configuration, power distribution, firmware structure, tracking algorithms, and operating interfaces.

---


