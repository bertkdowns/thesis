---
id: 7s7ivn97oduzwaxoof5ai7p
title: Data Explanation
desc: ''
updated: 1790030033733
created: 1789964373755
---


We record a wide variety of data from the steam generating heat pump.

# PLC

The plc data is stored in the MQTT topic tags `PLC/...` using the following schema:


## System
The first two letters represent the system it is part of: 

Acronym | Meaning
-- | --
WW | Warm Water
CW | Cooling Water
SO | Source loop
HP | Heat Pump
HW | Hot Water
ST | Steam line


## Sensor Type

The next two letters represent the type of sensor. We have consistent units across the sensor types

Acronym | Meaning | Units
-- | -- | --
TT | Temperature Transmitter | 0.1 degC
PT | Pressure Transmitter | kPa gauge
LT | Level Transmitter | %
GV | Globe Valve | 0.1 %
VF | Volume Flow | 0.1 L/min
MF | Mass Flow  | kg/h
TC | Thermocouple | 0.1 degC

The WW and CW Valves also have output values (GVXXO) as the normal value is the return feedback signal. The output value is the value set by the PLC.

## ID numbers

Each component is also given an ID number associated with it. This is two numbers, and typically the first number cooresponds to the system, and the second number is it's index. E.g WWTT41: 4 means it's in system 4 (warm water loop) and 1 means it's the first temperature sensor.

All the sensors are labelled on the P&ID diagrams so that is the best way to see where they are.

# PHNIX

Under the topic `PHNIX/+` a variety of other tags are also published. This includes:

The target setpoint, `PHNIX/HEATING_TARGET_TEMPERATURE`,
`PHNIX/OUTLET_WATER_TEMPERATURE`, `PHNIX/INLET_WATER_TEMPERATURE`, `PHNIX/SYSTEM_1_COMPRESSOR_FREQUENCY` and `PHNIX/SYSTEM_2_COMPRESSOR_FREQUENCY`.

Note that in the PHNIX documentation, the name "Exhaust Air" is mistranslated: a better translation would be "Discharge Gas" as these properties relate to the propane on the high side of the compressor.

The PHNIX physical panel has a default password of 22, and there are more factory parameters that you can access under the password 66. These are not avaliable online currently, but allow you to tune the saftey limits and the response time.

# Power Meter

The power meter data is available under the topic `/power/meter1/measurements`. The units are in base SI units: Hz, Watts, Amps, Volts.



