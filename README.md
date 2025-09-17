# IoT Based Smart Energy Meter

An ESP32-based smart energy monitoring system that provides real-time measurement and remote monitoring of electrical energy consumption through IoT connectivity.

## Project Overview

This project presents a low-cost IoT energy monitoring solution designed for power billing, smart grid energy management, and home automation applications. The system uses an ESP32 microcontroller interfaced with non-invasive sensors to measure voltage, current, active power, and cumulative power consumption, transmitting data to a Blynk server over the internet.

## Team Members

- **Anuska Pattnaik** (SIC: 22bee82)
- **Aslesha Dash** (SIC: 22beej54)
- **Selina Mohanty** (SIC: 22beed21)
- **Sudeshna Nayak** (SIC: 22beed47)
- **Tanushree Sahu** (SIC: 22beee34)

*Department of Electrical and Electronics Engineering*  
*Silicon University, Odisha*

## Features

- **Real-time Monitoring**: Continuous measurement of voltage, current, and power consumption
- **IoT Connectivity**: Data transmission to cloud platform via Wi-Fi
- **Mobile Interface**: Remote monitoring through Blynk mobile application
- **Non-invasive Design**: Uses clamp-on current sensors without rewiring
- **Local Display**: 16x2 LCD for real-time parameter display
- **Data Storage**: EEPROM-based energy consumption logging
- **Cost-effective**: Low-cost components suitable for widespread deployment

## System Architecture

### Block Diagram
The system consists of:
- ESP32 microcontroller (main processing unit)
- SCT-013 current transformer (current measurement)
- ZMPT101B voltage sensor (voltage measurement)
- 16x2 I2C LCD display (local data display)
- Blynk cloud platform (remote monitoring)

## Hardware Components

### 1. ESP32 Microcontroller
- **Operating Voltage**: 2.2 to 3.6V
- **GPIO Ports**: 36 ports
- **ADC**: 14 ports
- **Flash Memory**: 16 MB
- **SRAM**: 250 KB
- **Clock Speed**: Up to 240 MHz
- **Wi-Fi**: 2.4 GHz
- **Sleep Current**: 2.5 µA

### 2. SCT-013 Current Transformer
- **Input Current**: 0-30A AC
- **Output Signal**: DC 0-1V
- **Non-linearity**: 2-3%
- **Turn Ratio**: 1800:1
- **Working Temperature**: -25°C to +70°C
- **Dielectric Strength**: 1000V AC / 1 min 5mA

### 3. ZMPT101B AC Voltage Sensor
- **Output Signal**: 0-5V
- **Operating Voltage**: DC 5V-30V
- **Measurement Range**: Up to 250V AC
- **Rated Input Current**: 2mA
- **Operating Temperature**: -40°C to +70°C

### 4. 16x2 I2C LCD Display
- **Resolution**: 16x2 characters
- **Interface**: I2C communication
- **Connections**: VCC, GND, SDA, SCL

## Software Requirements

### Development Environment
- **Arduino IDE**: Open-source development platform
- **ESP32 Package**: Added to Arduino IDE
- **Libraries**:
  - EmonLib (Energy monitoring calculations)
  - Blynk libraries (IoT connectivity)
  - LiquidCrystal_I2C (LCD display)
  - WiFi and EEPROM libraries

### Key Libraries

#### EmonLib Library
- Continuous monitoring of electrical energy
- Voltage and current measurement processing
- Real-time average value calculations
- Background measurement processing

#### Blynk Libraries
- IoT platform connectivity for 400+ hardware models
- Android and iOS mobile application support
- Custom graphical user interface creation
- Real-time data visualization

## System Objectives

- Calculate Root Mean Square (RMS) voltage
- Calculate Root Mean Square (RMS) current
- Calculate power and energy consumption
- Provide real-time monitoring capabilities
- Enable remote data access via mobile application

## Circuit Implementation

### Pin Connections
- **Voltage Sensor**: Connected to ESP32 GPIO35
- **Current Sensor**: Connected to ESP32 GPIO34
- **LCD Display**: I2C connection (SDA/SCL)
- **Power Supply**: 5V to sensors, 3.3V to ESP32

### Calibration Constants
- **Voltage Calibration**: 103.5
- **Current Calibration**: 0.003

## Code Structure

### Main Functions

#### Setup Function
- Initialize serial communication (115200 baud)
- Connect to WiFi and Blynk
- Initialize LCD display and EEPROM
- Configure energy monitor sensors
- Set timer for 5-second data updates

#### Main Loop
- Maintain Blynk connection
- Execute timer-based functions

#### Energy Data Processing
- Calculate voltage, current, and apparent power
- Compute cumulative energy consumption (kWh)
- Store data to EEPROM for persistence
- Send data to Blynk virtual pins
- Update LCD display with measured values

#### EEPROM Functions
- `readEnergyDataFromEEPROM()`: Load stored energy data
- `saveEnergyDataToEEPROM()`: Save current measurements

### Program Algorithm

1. **Library Inclusion and Configuration**
   - Import EmonLib, WiFi, Blynk, and LCD libraries
   - Define calibration constants and credentials

2. **System Initialization**
   - Start serial communication and WiFi connection
   - Initialize LCD, EEPROM, and sensors
   - Configure voltage (pin 35) and current (pin 34) inputs

3. **Continuous Monitoring Loop**
   - Maintain Blynk connection
   - Execute 5-second timer for data collection

4. **Data Processing**
   - Calculate RMS values using emon.calcVI()
   - Compute energy consumption over time
   - Store data persistently in EEPROM

5. **Data Transmission and Display**
   - Send measurements to Blynk virtual pins (V0-V3)
   - Update LCD display in alternating cycles
   - Print debug information to serial monitor

## Installation and Setup

### Hardware Setup
1. Connect SCT-013 current sensor to ESP32 GPIO34
2. Connect ZMPT101B voltage sensor to ESP32 GPIO35
3. Wire 16x2 LCD using I2C interface
4. Ensure proper power supply connections
5. Install current sensor around single live/neutral wire

### Software Configuration
1. Install Arduino IDE and ESP32 board package
2. Install required libraries (EmonLib, Blynk, LiquidCrystal_I2C)
3. Create Blynk account and obtain authentication token
4. Configure WiFi credentials in code
5. Upload code to ESP32

### Blynk App Setup
1. Download Blynk app on mobile device
2. Create new project with ESP32 device
3. Add gauge widgets for voltage (V0), current (V1), power (V2), and energy (V3)
4. Configure widget settings and run project

## Business Advantages

### For Households
- Automated meter readings eliminate manual processes
- Real-time energy consumption monitoring
- Better understanding of usage patterns
- Energy efficiency optimization
- Cost reduction through informed usage decisions

### For Businesses
- Automated energy monitoring for industrial processes
- Reduced operational costs through efficiency improvements
- Better energy management and planning
- Compliance with energy regulations
- Data-driven decision making for energy optimization

## Results and Performance

The implemented system successfully demonstrates:
- Accurate measurement of RMS voltage and current
- Real-time power consumption monitoring
- Cumulative energy consumption tracking
- Reliable data transmission to cloud platform
- User-friendly mobile interface for remote monitoring

## Future Enhancements

- Integration of machine learning for appliance identification
- Advanced energy usage profiling and analytics
- Support for three-phase power systems
- Enhanced security features for data transmission
- Integration with smart home automation systems
- Power quality monitoring capabilities

## Technical Specifications

### Measurement Accuracy
- Voltage measurement precision with calibrated sensors
- Current measurement using non-invasive CT technology
- Power calculation based on RMS values
- Energy accumulation with timestamp tracking

### Communication Protocol
- WiFi 2.4GHz for internet connectivity
- Blynk protocol for cloud communication
- I2C communication for LCD display
- Serial communication for debugging

## Project Structure

```
IoT-Smart-Energy-Meter/
├── src/
│   └── smart_energy_meter.ino
├── hardware/
│   ├── circuit_diagram.png
│   └── component_list.md
├── documentation/
│   ├── project_report.pdf
│   └── user_manual.md
├── images/
│   ├── prototype_photos/
│   └── blynk_screenshots/
└── README.md
```

## License

This project is developed as part of academic curriculum at Silicon University, Odisha. All rights reserved to the project team and institution.

## Acknowledgments

Special thanks to:
- **Mr. Sachin Das** - Project Guide and Professor
- **Silicon University** - Department of Electrical and Electronics Engineering
- Fellow classmates for valuable feedback and support
- Family and friends for continuous encouragement

## References

[1] Landi, C.; Merola, P.; Ianniello, G, "ARM-based energy management system using smart meter and Web server", IEEE Instrumentation and Measurement Technology Conference, pp. 1-5, May 2011

[2] Garrab, A.; Bouallegue, A.; Ben Abdallah, "A new AMR approach for energy saving in Smart Grids using Smart Meter and partial Power Line Communication", IEEE First International Conference on Renewable Energies and Vehicular Technology (REVET), pp. 263-269, March 2012

[3] Additional references as listed in project documentation

---

**Contact Information**  
For questions or collaboration opportunities, please reach out through the Silicon University official channels.

**Project Status**: Completed (May 2025)  
**Version**: 1.0  
**Last Updated**: May 2025
