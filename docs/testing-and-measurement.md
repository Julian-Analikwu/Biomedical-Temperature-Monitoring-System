# Testing and Measurements

## 1. Objective

This document records the experimental testing and measurement results obtained during the development of the biomedical temperature monitoring system.

The tests focus on analog signal acquisition, ADC measurement stability, digital filtering and thermistor resistance estimation.

## 2. Experimental Setup

The initial measurements were performed using the following hardware:

- Arduino Uno.
- NTC thermistor probe.
- 9.93 kΩ fixed resistor.
- Voltage-divider circuit.
- Digital multimeter.
- Arduino Serial Monitor.

The thermistor was connected to the Arduino through a voltage divider, with the output connected to analog input A0.

The Arduino acquired the analog signal and processed the readings to estimate the thermistor's resistance.

## 3. ADC Signal Acquisition

The Arduino Uno features a 10-bit ADC, providing 1024 possible output levels (0–1023).

With a nominal 5V reference, the corresponding voltage resolution is approximately:

**ADC voltage resolution:**

`5V / 1023 ≈ 4.89 mV per ADC count`

The ADC reading is used to estimate the voltage-divider output.

### 3.1 Initial Voltage Measurements

The following measurements were obtained during initial testing:

| Parameter | Measurement |
|---|---:|
| Arduino supply voltage | 4.995V |
| DMM supply measurement | 5.00V |
| Fixed resistor | 9.93 kΩ |
| Divider output (DMM) | 2.79V |
| Divider output (Arduino) | Approximately 2.81V |

The measurements confirmed that the voltage-divider output was being successfully acquired by the Arduino.

## 4. Digital Measurement Filtering

Digital filtering was introduced to improve the stability of the acquired ADC measurements.

The implementation involved collecting multiple ADC samples and evaluating their average value and statistical variation.

The following parameters were monitored:

- Average ADC value.
- Minimum ADC value.
- Maximum ADC value.
- Standard deviation.
- Estimated thermistor resistance.

### 4.1 Measurement Evaluation

The standard deviation was used to evaluate the variation in ADC readings during each measurement interval.

A lower standard deviation indicates less variation among the acquired samples.

The average ADC reading was subsequently used for thermistor resistance estimation.

### 4.2 Resistance Estimation

Since the thermistor is connected above the fixed resistor in the voltage-divider circuit, its resistance can be estimated directly from the ADC reading:

R<sub>NTC</sub> = R<sub>FIXED</sub> × (1023 / ADC - 1)

Where:

- R<sub>NTC</sub> = Estimated thermistor resistance.
- R<sub>FIXED</sub> = Fixed resistor value (9.93 kΩ).
- ADC = Average ADC reading.

This calculation uses the ratiometric relationship between the voltage-divider supply and the Arduino ADC reference.

## 5. Experimental Results

### 5.1 Initial Measurement Stability

During initial testing, the ADC readings showed some variation between measurement intervals.

Digital averaging was introduced to obtain a more representative ADC value and reduce the influence of individual sample fluctuations.

### 5.2 Stable Measurement Observation

During a subsequent stability test, the following results were obtained:

| Parameter | Measured Value |
|---|---:|
| Average ADC | 591 |
| Minimum ADC | 591 |
| Maximum ADC | 591 |
| Standard deviation | 0.000 |
| Estimated resistance | 7.258 kΩ |

The measurements were obtained after allowing the thermistor to remain undisturbed under ambient conditions.

The identical minimum, maximum and average ADC values indicate that no variation was observed in the recorded samples during that measurement interval.

### 5.3 Interpretation

The results demonstrate stable ADC acquisition under the observed test conditions.

However, a standard deviation of zero over a finite sample interval does not establish absolute measurement accuracy or guarantee that the sensor output is free from noise.

Further testing under varying temperatures and environmental conditions will be required to evaluate the overall measurement performance.

## 6. Limitations

The following limitations remain:

- The thermistor's exact resistance-temperature characteristics have not been established.
- No independent reference thermometer was available during initial testing.
- ADC stability has not yet been evaluated across the full target temperature range.
- Measurement accuracy has not been experimentally established.
- The temperature conversion algorithm has not yet been validated.

## 7. Next Steps

The following tests are planned as development progresses:

1. Complete temperature conversion firmware.
2. Evaluate ADC stability at different temperatures.
3. Investigate the effect of different digital filtering parameters.
4. Integrate the 16×2 LCD and verify displayed readings.
5. Perform temperature measurements against a reference thermometer.
6. Evaluate measurement error, repeatability and response time.
7. Document calibration results and system performance.
