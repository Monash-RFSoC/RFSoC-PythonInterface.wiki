## What is a Source?


## Current Sources
### Analog-To-Digital Converter (ADC)

### Arbitrary Waveform Generator (AWG)

### Pulse Blaster
**Conceptual Overview**

The RFbuilder Pulse Blaster (taking it's namesake from similar products produced by SpinCore and other companies). Like many other pulse blasters, it can be used to generate both TTL pulse sequences that can drive other experimental aparatus. Additionally, the RFBuilder Pulse Blaster has an internal Direct Digital Synthesizer (DDS). The phase offset word, frequency word, and amplitude word of this DDS is controlled by the Pulse Blaster, allowing for precise control of the phase, frequency, and amplitude of the output sine wave. The addition of a DDS internal to the RFBuilders Pulse Blaster allows for the removal of external Microwave synthesizers and IQ modulators in experimental setups (although and RF amplifier will almost certainly be needed to achieve desired power).

Like many other Pulse Blasters, the RFBuilder Pulse Blaster is controlled using a custom assembly level program written by the user before operation, and then externally triggered either via software or via a hardware trigger line. Writing of these programs is done via this Python Library, and detailed instruction on how to write programs are explained in the section below.

**Writing programs for the pulse blaster**
Setting up the Pulse Blaster for operation will not be covered in detail here, as it is explained for the general case in the Getting Started section. Once the Pulse Blaster has been set up, writing instructions can begin.
Individual instructions are written to the Pulse Blaster using the `add_instruction()` method. The `add_instruction()` method is used to spesify all of the input fields for each instruction. The input fields are described below, in their order within the `add_instruction()` method
- phasehopFlag
-- Setting this to 0 lets the Pulse Blaster run as normal
-- Setting this to 1 will prevent the frequency of the word changing for the DDS but will step the output over by the amount spesified in freqWord (described below). This allows for a global phase offset to be applied to the DDS output
-resyncFlag
-- On a positive edge of this flag, the phase accumulator inside the DDS will be set back to 0
 

**Operating the pulse blaster**

**Hardware specs**
- Clock Frequency: 500MHz
- Sample Frequency: 8Gsps
- Bandwidth (up to -3dB point): 3GHz
- Number of TTL lines: 12

**Hardware parameters**
There are a number of hardware parameters it is important to be aware of when operating the pulse blaster. While some of these are already handled in python, most are left to the user to navigate. A list of these are below

- Pulse Blaster to RF Data Convertor Latency: 32ns
- Pulse Blaster to DAC output latency: UNKNOWN
- Minimum delay resolution: 2ns
- Minimum time between instruction execution: 4ns
- Trigger Latency: 2-4ns (dependent on arrival time of external trigger signal)
- Start flag latency: 0-2ns (dependent on arrival time of external run signal) 