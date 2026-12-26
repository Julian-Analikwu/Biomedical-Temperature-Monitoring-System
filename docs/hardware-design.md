# Hardware Design

## 1. Overview

The hardware subsystem consists of an NTC thermistor connected to an Arduino Uno through a voltage-divider circuit.

The voltage divider converts changes in the thermistor's resistance into corresponding voltage variations, which are measured by the Arduino's built-in Analog-to-Digital Converter (ADC).

The hardware is designed around a 5V supply and a single analog input channel.

## 2. Components

| Component            | Specification                    |
| -------------------- | -------------------------------- |
| Microcontroller      | Arduino Uno                      |
| Temperature sensor   | NTC thermistor, metal-probe type |
| Fixed resistor       | 9.93 kΩ                          |
| Supply voltage       | 5V                               |
| Measurement input    | Arduino A0                       |
| Prototyping platform | Breadboard                       |

## 3. Voltage Divider Design

The thermistor and a fixed resistor are connected in series between the 5V supply and ground.

The output voltage is measured at the junction between the two components.

The circuit is configured as follows:

- NTC thermistor connected between +5V and the output junction.
- Fixed 9.93 kΩ resistor connected between the output junction and GND.
- Output junction connected to Arduino analog input A0.

### 3.1 Circuit Diagram

```text
          +5V
           |
           |
      NTC Thermistor
           |
           |
           +---------- Arduino A0
           |
           |
       9.93 kΩ
       Resistor
           |
           |
          GND
```

### 3.2 Voltage Divider Equation

The output voltage is determined by:

V<sub>out</sub> = V<sub>CC</sub> . R<sub>f</sub> / {R<sub>NTC</sub> + R<sub>f</sub>}

Where:

- V<sub>out</sub> = Voltage at the divider output.
- V<sub>CC</sub> = Supply voltage.
- R<sub>f</sub> = Fixed resistor.
- R<sub>NTC</sub> = Thermistor resistance.

Rearranging the equation to estimate thermistor resistance:

R<sub>NTC</sub> = R<sub>f</sub> . {V<sub>CC</sub> / V<sub>out</sub> - 1}

This relationship allows the Arduino to estimate the thermistor's resistance from the measured analog voltage.

## 4. Arduino Interface

The divider output is connected directly to the Arduino Uno's A0 analog input.

The Arduino's 10-bit ADC converts the input voltage into a digital value ranging from 0 to 1023.

The nominal ADC voltage relationship is:

V<sub>ADC</sub> = {ADC / 1023} . V<sub>REF</sub>

The Arduino's 5V supply is used as the ADC reference.

## 5. Electrical Measurements

The following measurements were obtained during initial hardware testing.

| Parameter                |      Measured Value |
| ------------------------ | ------------------: |
| Arduino supply voltage   |              4.995V |
| DMM supply measurement   |               5.00V |
| Fixed resistor           |             9.93 kΩ |
| Divider output (DMM)     |               2.79V |
| Divider output (Arduino) | Approximately 2.81V |

The small difference between the DMM and Arduino voltage measurements was observed during initial testing.

## 6. Design Considerations

### 6.1 ADC Resolution

The Arduino Uno uses a 10-bit ADC, providing 1024 possible digital output levels.

With a nominal 5V reference, each ADC count represents approximately 4.89mV.

### 6.2 Measurement Stability

The analog input is susceptible to small fluctuations resulting from electrical noise, ADC variation and changes in the sensor's resistance.

Digital filtering is therefore incorporated into the firmware to improve measurement stability.

### 6.3 Supply and Reference Voltage

The voltage-divider supply and ADC reference are both derived from the Arduino's 5V supply.

Using the same supply provides a ratiometric measurement arrangement, reducing the effect of small supply-voltage variations on the calculated resistance, provided the divider supply and ADC reference track each other.

## 7. Current Hardware Status

The voltage-divider circuit has been successfully implemented and tested on a breadboard.

Analog voltage acquisition through Arduino A0 has also been verified.

The current hardware implementation provides the foundation for subsequent firmware development, temperature conversion and LCD integration.

## 8. Future Hardware Improvements

- Integrate the 16×2 LCD for temperature display.
- Evaluate the need for additional analog signal conditioning.
- Investigate hardware noise reduction techniques.
- Consider a more permanent circuit implementation after prototype validation.
