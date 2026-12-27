# IOT_Smart_Energy_Meter
IoT Based Smart Energy Meter using ESP32, INA219, OLED Display and ThingSpeak Cloud.

## Project Overview

This project monitors electrical parameters using an ESP32 and INA219 current sensor. It displays real-time readings on an OLED display and uploads the data to ThingSpeak IoT Cloud using Wi-Fi.

## Components Used

- ESP32 DevKit V1
- INA219 Current Sensor
- 0.96-inch OLED Display
- 12V DC LED Module
- 12V DC Adapter
- Connecting Wires

## Features

- Real-time voltage measurement
- Current measurement
- Power measurement
- OLED monitoring
- Wi-Fi connectivity
- ThingSpeak cloud monitoring

## Technologies Used

- Arduino IDE
- ESP32
- I2C Communication
- ThingSpeak IoT Cloud
- C++ / Arduino

## Working Principle

The INA219 measures voltage and current consumed by the connected load. The ESP32 calculates power and displays the readings on the OLED. Using Wi-Fi, the ESP32 uploads measurements to ThingSpeak for remote monitoring and visualization.

## Results

The prototype successfully measured and displayed electrical parameters and transmitted readings to ThingSpeak.

## Future Scope

- Multiple-load monitoring
- Energy consumption calculation in kWh
- Electricity bill estimation
- Overload alerts
- Mobile application integration
