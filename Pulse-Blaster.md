## Conceptual Overview

The RFbuilder Pulse Blaster (taking its name from similar products produced by SpinCore and other companies) is a control unit designed for generating TTL pulse sequences and phase/frequency modulated sine wave outputs. It has 12 TTL output lines, each of which can be toggled at 250MHz. The Pulse Blaster also contains a Direct Digital Synthesizer (DDS) which outputs a sine wave that can be controlled using a frequency word, phase offset word and amplitude word.

Like many other Pulse Blasters, the RFBuilder Pulse Blaster is controlled using a custom assembly level program written by the user before operation, and then externally triggered either via software or via a hardware trigger line. Once the start line is pulled high, the Pulse Blaster will execute the program with deterministic timing, allowing for output consistency across multiple runs of the program. Writing of these programs is done via this Python Library, and detailed instruction on how to write programs are explained in the section below.

## Creating and using the PulseBlaster
The following section assumes you have already read the [Getting Started](https://github.com/Monash-RFSoC/RFSoC-PythonInterface/wiki/Getting-Started) page of this wiki. Once you have a basic system set up, you can create an instance of `PulseBlaster`. 

To start, we will create a instance of PulseBlaster and connect it to a DataLogger block as shown below.
```py
from RFBuilder import *

board = RFSoC4x2

rf_builder = RFBuilder(board, "x.x.x.x", 8080)

pb = PulseBlaster()
rf_builder.register_block(pb)

logger = DataLogger()
rf_builder.register_block(logger)

rf_builder.register_connection(pb, logger)
```
Next, we can start adding instructions for the PulseBlaster to execute. This is done using the `add_instruction()` method. It takes 4 mandatory input fields, with a number of additional options. The 4 mandatory fields are (in order)
- Frequency (in Hz)
- Phase (in degrees)
- Opcode (a string)
- Delay (in nanoseconds)
The details of all input fields and what they do is spesified further below "Instruction Structure". For now, a very simple program is used to demonstrate this functionality

```py
scale = 10**6
pb.add_instruction(100*scale,0,"CONT",20)
pb.add_instruction(200*scale,0,"CONT",20)
pb.add_instruction(200*scale,180,"CONT",30)
pb.add_instruction(0,0,"STOP",4)
```

To confirm that the instructions that have been stored are in fact the instructions that were written, we can use `print_program()` to display the instructions and their values for each input field. Note this will display all fields in the instruction word, not just those explicitly set by the user.

```py
pb.print_program()
```
From here, the `rf_builder.update()` function can be called. This will upload all instructions currently stored in the PulseBlaster instance to be loaded onto the board. 

Finally, to then start the program running on the board, you can use the run line connected to the PulseBlaster via the TTL crossbar, see [TTL Routing](https://github.com/Monash-RFSoC/RFSoC-PythonInterface/wiki/TTL-Routing) for more details. this can be done using the `rf_builder.ttl.update_state("PIN_ALIAS",val)` method. Setting `val=2` will result in the run line being pulsed.

```py
from RFBuilder import *

board = RFSoC4x2

rf_builder = RFBuilder(board, "x.x.x.x", 8080)

pb = PulseBlaster()
rf_builder.register_block(pb)

logger = DataLogger()
rf_builder.register_block(logger)

rf_builder.register_connection(pb, logger)

scale = 10**6
pb.add_instruction(100*scale,0,"CONT",20)
pb.add_instruction(200*scale,0,"CONT",20)
pb.add_instruction(200*scale,180,"CONT".30)
pb.add_instruction(0,0,"STOP",4)

rf_builder.update()
rf_builder.ttl.update_state("PB_RUN",2)
```

## Instruction Format
### Fields in the instruction word
The PulseBlaster operated by executing a series of custom format instruction, each of which specifies a frequency, phase offset, and amplitude that the output waveform. Additionally, there are a number of flags and data fields that allow for writing efficent programs to generate complex modulation sequences. Each field in the instruction word is outlined below, in order of MSB to LSB.



#### phasehopFlag
> [!NOTE] 
> This feature is not currently implimented
- Possible values: 0 (default) or 1
- Intended use: Allows the user to add a permanent phase offset to the waveform
    - Archived by setting the frequency word to a different value the same clock cycle that phasehopFlag goes high
    - The phase will then step over dependent on the new frequency word
    - However, the actual frequency will not update, preventing any sudden spikes in the frequency domain
    - The frequency should be set back to its original value on the next clock cycle, and phasehopFlag should be deasserted
 

### resyncFlag
- Possible values: 0 or 1
- Default value: 0
- Intended use: When set to 1, this will cause the internal frequency accumulator to reset to 0
    - This signal is internally posedge triggered. As such, even if the signal is held high for multiple clock cycles, it will only reset once, then continue operating

### ampWord
- Possible values: any integer in the range of -32768 to 32767
- Default value: 32767
- Intended use: Scales the amplitude of the output waveform. 32767 results in a full scale waveform, and 0 results in a 0 output. 
    - Note even if the amplitude word is 0, the phase accumulator of the DDS inside the PulseBlaster will still increment if freqWord!=0 

### phaseWord
- Possible values: 0-360
- Default value: None
- Intended use: Add a consistent phase offset to the output of the DDS. 
    - This value must be held for subsequent instructions if the phase offset should remain the same
    - This value is treated as an absolute phase offset from 0, not a relative change between instructions.
    - If a relative or permanent phase offset is required, see the section above on the phasehopFlag

### freqWord
- Possible values: 0-7999999999.999972
- Default value: None
- Used to set the frequency of the DDS, measured in Hz
    - By setting to the maximum possible frequency (7999999999.999972), the frequency will hold over from the previous instruction, rather than updating
    - Calling `get_freq_max()` method for the `PulseBaster` will return the maximum frequency in Hz
> [!CAUTION]
> Setting freqWord  $\geq4000\cdot10^6$ will result in aliasing of the signal, as such, the practical use range is 0-4000*10**6

### ttlStates
- Possible values: 0-0b111111111111
- Default value: 0
- Intended use: Each bit of ttlStates coresponds to 1 of the 12 ttl output lines. Setting a bit to 0 sets the output ttl line low, setting a bit to 1 sets it high
    - For more information on how the ttl lines map to board outputs, see [TTL Routing](https://github.com/Monash-RFSoC/RFSoC-PythonInterface/wiki/TTL-Routing)

### dataField
- Possible values: 0-1048575
- Default value: 0
- Intended use: Used to provide the necessary data depending on the choice of opcode (detailed below)

### opcode
- Possible values: CONT, LONG_DELAY, LOOP, END_LOOP, JSR, RTS, WAIT, STOP (in each case, as a string)
- Default value: None
- Intended use: Determines any additional functionality alongside updating the frequency, phase, and amplitude words, plus control flags
    - For more details, see the section below

### delayField
- Possible values: 0-$2^32-1$
- Default value: None
- Indented use: How long, in nanoseconds, the Pulse Blaster will wait before executing the instruction AFTER the current instruction
 

## Description of opcodes




## Specs and Capabilities
**Hardware specs**
- Internal clock frequency: 500MHz
- DAC sample Frequency: 8Gsps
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



* List
- List

- List
  - List 2
  - List 2
    - List 3


> Indent Block
Test

Test outside

> [!NOTE]
> TEst


> [!DANGER]
> TEST

> [!CAUTION]
> TEST

> [!IMPORTANT]
> TEST



