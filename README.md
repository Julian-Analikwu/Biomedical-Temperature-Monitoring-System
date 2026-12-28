# Biomedical Temperature Monitoring System Using an NTC Thermistor

## 1. Project Overview

This project focuses on the development of a biomedical temperature monitoring system using an NTC thermistor and an Arduino Uno.

The system is designed to acquire temperature-dependent resistance changes, process the resulting analog signals, calculate temperature and display the measurements digitally.

The project emphasizes practical implementation and engineering evaluation of a temperature-sensing subsystem, including sensor characterization, signal acquisition, digital filtering, calibration and measurement accuracy.

**Project Status:** In Progress

## 2. Project Objectives

- Characterize the NTC thermistor and investigate its temperature-dependent resistance.
- Implement a voltage-divider circuit for analog temperature sensing.
- Acquire and process sensor signals using an Arduino Uno.
- Develop a temperature conversion algorithm.
- Implement digital filtering to improve measurement stability.
- Display temperature readings on a 16×2 LCD.
- Evaluate measurement accuracy, resolution, response time and stability.
- Investigate calibration and measurement uncertainty.

## 3. Hardware Components

| Component | Purpose |
|---|---|
| Arduino Uno | Signal acquisition and processing |
| NTC Thermistor | Temperature sensing |
| 10kΩ Resistor | Voltage-divider network |
| 16×2 LCD | Temperature display |
| Breadboard | Circuit prototyping |
| Digital Multimeter | Electrical measurements |

Additional components may be incorporated as development progresses.

## 4. Development Progress

### Phase 1: Sensor Characterization

The NTC thermistor was initially characterized through resistance measurements at ambient conditions and during manual heating.

Initial observations:
- Resistance after approximately 10 minutes at ambient conditions: 7.84kΩ.
- Lowest resistance observed during finger warming: approximately 6.69kΩ.
- Resistance gradually increased after removing the heating source.

The thermistor's exact nominal resistance and Beta coefficient have not yet been established.

### Phase 2: Analog Signal Acquisition

A voltage-divider circuit was implemented using the NTC thermistor and a fixed resistor.

The divider output is connected to the Arduino Uno's analog input for resistance estimation and subsequent temperature processing.

Measured component values:
- Fixed resistor: 9.93kΩ.
- Arduino supply voltage: approximately 5.00V.

### Phase 3: Digital Measurement Filtering

Digital filtering was introduced to improve the stability of the acquired analog measurements.

Averaging and statistical evaluation of ADC readings were used to investigate measurement fluctuations.

Latest recorded stable measurement:

| Parameter | Value |
|---|---:|
| Average ADC | 591 |
| Minimum ADC | 591 |
| Maximum ADC | 591 |
| Standard deviation | 0.000 |
| Estimated thermistor resistance | 7.258kΩ |

### Upcoming Development

- Implement temperature conversion.
- Integrate the 16×2 LCD.
- Investigate sensor calibration.
- Evaluate measurement accuracy and response time.
- Perform system-level testing.

## 5. Project Limitations

The thermistor's exact specifications and calibration characteristics have not yet been established. Consequently, the current resistance measurements should not be interpreted as validated temperature measurements.

This project is an engineering prototype for educational and technical development. It is not a clinically validated or certified medical thermometer.

## 6. Future Documentation

Detailed technical documentation, circuit diagrams, firmware, experimental measurements and testing results will be added to this repository as development progresses.

## 7. Project Gallery

### Circuit Schematic

## 8. Author

Julian Analikwu C
