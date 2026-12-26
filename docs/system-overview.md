# System Overview

## 1. Introduction

The Biomedical Temperature Monitoring System is an Arduino-based temperature-sensing project that uses a Negative Temperature Coefficient (NTC) thermistor as its sensing element.

The system is designed to measure temperature by monitoring changes in the thermistor's electrical resistance, processing the resulting analog signal and presenting the calculated temperature on a 16×2 LCD.

The target measurement range is **30°C–45°C**, with a desired display resolution of **0.1°C**.

## 2. Operating Principle

The system operates through four main stages:

### 2.1 Temperature Sensing

An NTC thermistor is used as the temperature-sensitive element.

Its resistance decreases as temperature increases and increases as temperature decreases. This property provides the basis for temperature measurement.

### 2.2 Analog Signal Acquisition

The thermistor is connected in a voltage-divider configuration with a fixed resistor.

Changes in thermistor resistance produce corresponding changes in the divider output voltage.

This voltage is supplied to the Arduino Uno's analog input (A0), where the built-in Analog-to-Digital Converter (ADC) converts it into a digital value.

### 2.3 Digital Signal Processing

The acquired ADC readings are processed by the Arduino.

Digital filtering is used to improve measurement stability. The resulting measurements are then used to estimate thermistor resistance and, subsequently, temperature.

Temperature conversion and calibration are part of the ongoing development.

### 2.4 Temperature Display

A standard 16×2 LCD is intended to display the calculated temperature in degrees Celsius, with a target display resolution of 0.1°C.

## 3. System Architecture

The intended signal flow is illustrated below:

```text
       Temperature
            |
            v
      NTC Thermistor
            |
            v
     Voltage Divider
            |
            v
       Arduino A0
            |
            v
       ADC Conversion
            |
            v
    Digital Filtering
            |
            v
   Resistance Estimation
            |
            v
 Temperature Calculation
            |
            v
       16×2 LCD
            |
            v
   Temperature Display
```

## 4. Design Specifications

| Parameter | Target / Implementation |
|---|---|
| Sensing element | NTC Thermistor |
| Controller | Arduino Uno |
| Signal acquisition | 10-bit ADC |
| Analog input | A0 |
| Supply voltage | 5V |
| Measurement range | 30°C–45°C |
| Display | 16×2 LCD |
| Display resolution | 0.1°C |
| Desired accuracy | ±0.5°C |

*Note: The accuracy specification is a design objective and has not yet been experimentally verified.*

## 5. Development Status

| Subsystem | Status |
|---|---|
| Thermistor characterization | Initial characterization completed |
| Voltage-divider circuit | Implemented |
| Analog signal acquisition | Implemented |
| Digital measurement filtering | Initial implementation completed |
| Temperature conversion | Pending |
| LCD integration | Pending |
| Calibration and validation | Pending |

## 6. Scope and Intended Application

This project explores the practical implementation of a temperature-monitoring subsystem using commonly available electronic components.

Development focuses on sensor characterization, analog interfacing, digital signal processing, temperature conversion and measurement evaluation.

The resulting prototype is intended for educational and engineering demonstration purposes and is not a clinically validated medical thermometer.
