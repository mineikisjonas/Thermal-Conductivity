# Thermal Conductivity Test Automation


## Program Screenshots

### Front Panel
User interface for configuring experimental parameters and monitoring real-time measurements.

![Front Panel](Screenshots/Front%20Panel.png)

### Block Diagram
Overall program architecture integrating PID control, instrument communication, and automated data acquisition.

![Block Diagram](Screenshots/Block%20Diagram.png)

## State Machine Architecture

### Start Up State
Initializes instrumentation and prepares the system for automated testing.

![Start Up State](Screenshots/Start%20Up%20State.png)

### Set Point State
Manages transitions between configured experimental power set points.

![Set Point State](Screenshots/Set%20Point%20State.png)

### Log Data State
Handles periodic measurement acquisition and automated data logging.

![Log Data State](Screenshots/Log%20Data%20State.png)

### Do Nothing State
Maintains the state machine between scheduled operations.

![Do Nothing State](Screenshots/Do%20Nothing%20State.png)

## Project Overview
Developed a LabVIEW application to automate thermal conductivity
testing on medium voltage tubular heaters through closed-loop PID 
power control, data acquisition, and Excel CSV documentation. 

These applications communicate with a Chroma 62012P DC Power Supply
to regulate power output and an Agilent 34970 Data Logger to collect
thermocouple data before uploading to an Excel CSV file.

## Key Features
- Closed-loop PID power control
- Configurable wattage set points and testing intervals
- Multichannel thermocouple data acquisition
- Voltage, current, power, and temperature monitoring
- State machine-based program architecture
- CSV data logging for post-test analysis
- Configurable data sampling intervals

## Technologies and Instrumentation Used
- NI LabVIEW 2026 64 Bit
- NI Visa
- Thermocouples
- Microsoft Excel
- Chroma 62012P
- Agilent 34970A
- PID Control

## Getting Started
1. Install the [Agilent 34970A](https://sine.ni.com/apps/utf8/niid_web_display.download_page?p_id_guid=014F4CD7EF78136AE0440003BA7CCD71) and [Chroma 62012P-80-60](https://www.chromaate.com/en/data_center/62000p_series_dc_power_supply) Labview drivers.
2. Download the States.ctl file.
3. Open `Thermal Conductivity` in NI LabVIEW and follow the instructions on the front panel.

## Author
Jonas Mineikis - Electrical Engineering | University of Illinois Urbana-Champaign
