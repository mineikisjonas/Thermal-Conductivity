# Thermal Conductivity Test Automation

## Program Screenshots

### Front Panel
![Front Panel](Screenshots/Front_Panel.png)

### Block Diagram
![Block Diagram](Screenshots/Block_Diagram.png)

### PID Control
![PID Control](Screenshots/PID_Control.png)

### Data Logging
![Data Logging](Screenshots/Data_Logging.png)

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
