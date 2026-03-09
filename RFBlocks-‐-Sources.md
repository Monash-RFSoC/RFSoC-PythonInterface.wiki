## What is a Source?


## Current Sources
### Analog-To-Digital Converter (ADC)

### Arbitrary Waveform Generator (AWG)

### Pulse Blaster
**Conceptual Overview**
The RFbuilder Pulse Blaster (taking it's namesake from similar products produced by SpinCore and other companies) 
**Writing programs for the pulse blaster**

**Operating the pulse blaster**

**Hardware specs**
- Clock Frequency: 500MHz
- Sample Frequency: 8Gsps
- Bandwidth (up to -3dB point): 3GHz

**Hardware parameters**
There are a number of hardware parameters it is important to be aware of when operating the pulse blaster. While some of these are already handled in python, most are left to the user to navigate. A list of these are below

- Pulse Blaster to RF Data Convertor Latency: 32ns
- Pulse Blaster to DAC output latency: UNKNOWN
- Minimum delay resolution: 2ns
- Minimum time between instruction execution: 4ns
- Trigger Latency: 2-4ns (dependent on arrival time of external trigger signal)
- Start flag latency: 0-2ns (dependent on arrival time of external run signal) 