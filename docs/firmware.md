# Firmware Development

## 1. Overview

The firmware is responsible for acquiring temperature-sensor data, processing the measurements and displaying the calculated temperature on a 16×2 LCD.

It will run on an Arduino Uno and interface with the NTC thermistor voltage-divider circuit through the analog input A0.

## 2. Firmware Development Stages

The firmware will be developed in the following stages:

1. **ADC Acquisition:** Read analog values from the thermistor voltage divider.
2. **Digital Filtering:** Process multiple ADC samples to improve measurement stability.
3. **Resistance Calculation:** Estimate the thermistor resistance from the filtered ADC readings.
4. **Temperature Conversion:** Convert the estimated resistance into temperature using experimentally determined thermistor characteristics.
5. **LCD Interface:** Display the measured temperature on the 16×2 LCD.

## 3. Firmware Architecture

*To be documented after the firmware structure and processing sequence have been implemented.*

## 4. Implementation Details

*To be documented during firmware development.*

## 5. Testing and Validation

*To be completed after firmware testing.*

## 6. Current Limitations

*To be updated as development progresses.*
