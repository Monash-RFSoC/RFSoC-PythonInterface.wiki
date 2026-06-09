## Conceptual Overview

The RFbuilder MicroBlaster is a control unit designed for generating TTL pulse sequences and phase/frequency modulated sine wave outputs. It has 12 TTL output lines, each of which can be toggled at 250MHz. The MicroBlaster also contains a Direct Digital Synthesizer (DDS) which outputs a sine wave that can be controlled using a frequency word, phase offset word, and amplitude word.

The RFBuilder MicroBlaster is controlled using a custom assembly-level program written by the user before operation, and then externally triggered either via software or via a hardware trigger line. Once the start line is pulled high, the MicroBlaster will execute the program with deterministic timing, allowing for output consistency across multiple runs of the program. Writing of these programs is done via this Python Library, and detailed instructions on how to write programs are explained in the section below.

## Creating and using the MicroBlaster
The following section assumes you have already read the [Getting Started](https://github.com/Monash-RFSoC/RFSoC-PythonInterface/wiki/Getting-Started) page of this wiki. Once you have a basic system set up, you can create an instance of `MicroBlaster`. 

To start, we will create an instance of MicroBlaster and connect it to a DataLogger block as shown below.
```py
from RFBuilder import *

board = RFSoC4x2

rf_builder = RFBuilder(board, "x.x.x.x", 8080)

ub = MicroBlaster()
rf_builder.add(ub)

logger = DataLogger()
rf_builder.add(logger)

rf_builder.connect(ub, logger)
```
Next, we can start adding instructions for the MicroBlaster to execute. This is done using the `add_instruction()` method. It takes 4 mandatory input fields, with a number of additional options. The 4 mandatory fields are (in order)
- Frequency (in Hz)
- Phase (in degrees)
- Opcode (a string)
- Delay (in nanoseconds)
The details of all input fields and what they do is spesified further below "Instruction Structure". For now, a very simple program is used to demonstrate this functionality

```py
MHz = 10**6
maxAmp = ub.get_max_amp()
ub.add_instruction(0,100*MHz,0,maxAmp,20)
ub.add_instruction(0,200*MHz,0,maxAmp,20)
ub.add_instruction(0,200*MHz,180,maxAmp,30)
ub.add_instruction(0,0,0,0,4)
```

To confirm that the instructions that have been stored are in fact the instructions that were written, we can use `print_program()` to display the instructions and their values for each input field. Note this will display all fields in the instruction word, not just those explicitly set by the user.

```py
ub.print_program()
```
From here, the `rf_builder.update()` function can be called. This will upload all instructions currently stored in the MicroBlaster instance to be loaded onto the board. 

Finally, to start the program running on the board, you can use the run line connected to the MicroBlaster via the TTL crossbar, see [TTL Routing](https://github.com/Monash-RFSoC/RFSoC-PythonInterface/wiki/TTL-Routing) for more details. this can be done using the `rf_builder.ttl.update_state("PIN_ALIAS",val)` method. Setting `val=2` will result in the run line being pulsed.

```py
from RFBuilder import *

board = RFSoC4x2

rf_builder = RFBuilder(board, "x.x.x.x", 8080)

ub = MicroBlaster()
rf_builder.add(ub)

logger = DataLogger()
rf_builder.add(logger)

rf_builder.connect(ub, logger)

MHz = 10**6
maxAmp = ub.get_max_amp()
ub.add_instruction(0,100*MHz,0,maxAmp,20)
ub.add_instruction(0,200*MHz,0,maxAmp,20)
ub.add_instruction(0,200*MHz,180,maxAmp,30)
ub.add_instruction(0,0,0,0,4)

rf_builder.update()
rf_builder.ttl.update_state("UB_RUN",2)
```
## Instruction Format
### Fields in the instruction word
The MicroBlaster operated by executing a series of custom format instruction, each of which specifies a frequency, phase offset, and amplitude that the output waveform. Additionally, there are a number of flags and data fields that allow for writing efficent programs to generate complex modulation sequences. All fields which are common to each instruction are listed below. Keep in mind some instructions has fields unique to them, which is described in the **Description of instruction types** section below.


#### ttl
- Possible values: 0 to 0b111111111111
- Units: NA
- Intended use: Each bit of ttl corresponds to 1 of the 12 ttl output lines. Setting a bit to 0 sets the output ttl line low, setting a bit to 1 sets it high
    - For more information on how the ttl lines map to board outputs, see [TTL Routing](https://github.com/Monash-RFSoC/RFSoC-PythonInterface/wiki/TTL-Routing)

#### freq
- Possible values: -4000000000 to 4000000000 Hz
- Units: Hertz
- Used to set the frequency of the DDS, measured in Hz
    - By setting to the maximum possible frequency (7999999999.999972), the frequency will hold over from the previous instruction, rather than updating
    - Calling `get_freq_max()` method for the `MicroBlaster` will return the maximum frequency in Hz


#### phase
- Possible values: -180 to 180
- Units: Degrees
- Intended use: Add a consistent phase offset to the output of the DDS. 
    - This value must be held for subsequent instructions if the phase offset should remain the same
    - This value is treated as an absolute phase offset from 0, not a relative change between instructions.
    - If a relative or permanent phase offset is required, see the section above on the phasehopFlag

#### amp
- Possible values: any integer in the range of -32768 to 32767
- Units: NA
- Intended use: Scales the amplitude of the output waveform. 32767 results in a full scale waveform, and 0 results in a 0 output. 
    - Note even if the amplitude word is 0, the phase accumulator of the DDS inside the MicroBlaster will still increment if freqWord!=0 

#### delay
- Possible values: Even numbers from 4ns to 8 seconds (input must be specified in ns)
- Units: NA
- Indented use: How long, in nanoseconds, the MicroBlaster will wait before executing the instruction AFTER the current instruction
    - When using with delayMode set to AddMode.ADD, this value can be negative but should not exceed 4 seconds. Subtracting below 0 will result in overflowing to the maximum delay.

#### resync (optional)
- Possible values: 0 or 1
- Default value: 0
- Intended use: When set to 1, this will cause the internal frequency accumulator to reset to 0
    - This signal is internally posedge triggered. As such, even if the signal is held high for multiple clock cycles, it will only reset once, then continue operating

#### prepend (optional)
- Possible values: True or False 
- Default value: False
- Intended use: When set to True, the instruction will be added at the start of the instruction list rather than the end

#### label (optional)
- Possible value: String type
- Default value: None
- Intended use: Used as a way to refer to this instruction using the branch or jump_subroutine instructions (more details below). The label must be unique, two instructions cannot have the same label

#### freqMode, phaseMode, ampMode, delayMode (optional)

- Possible values: AddMode.IMM, AddMode.ADD, AddMode.SET
- Default value: AddMode.IMM
- Intended use: Allows the user to spesify if the freq/phase/amp/delay in the instruction should be directly passed to the DDS and/or ttl flags, or if it should be used to set/add to a register which is then passed to the DDS and/or ttl flags.
  - When the mode for one of freq/phase/amp/delay is set to AddMode.IMM, the value in that field of the instruction will be used as the input to the DDS and ttl flags for that instruction
  - When the mode is set to AddMode.SET, the corresponding value in the instruction is used to set the value of an internal register, which then gets used as the input to the DDS and/or the ttl flags
  - When the mode is set to AddMode.ADD, the corresponding value in the instruction is added to the internal register for that parameter, and the register is used as the input to the DDS and/or ttl flags

### Description of instruction types
Currently, there are 9 different instruction types, each with different functionalities. Some instructions additionally require an input argument. It should be noted while each instruction type will result in slightly different behavior, there is some functionality common across all opcodes. Whenever an instruction is executed, the phase, frequency, and amplitude words are updated immediately, along with all the flags. In most cases, the processor will then wait an amount of time specified by the delay field before moving to the next instruction (the only instruction types that deviate from this behavior are stop and wait).     

#### add_instruction
- Additional inputs: None
- Function: Continue to the next instruction
    - This opcode adds no additional functionality on top of the basic instruction execution
    - When an instruction with the "CONT" opcode is executed, the phase, frequency, and amplitude words, along with all flags will be updated on the clock edge the instruction is read
    - The processor will then wait an amount of time specified by the delay field of the instruction before moving onto the next instruction
- Example call: `ub.add_instruction(ttlVal,freqVal,phaseVal,ampVal,delayVal)`

#### end_program
- Additional inputs: None
- Function: Halt the program execution
    - When a STOP instruction is executed, the phase, frequency, amplitude, and flags are updated as normal
    - After the values are updated, the program halts execution, it will return to the starting memory address and wait for the rising edge of the run line before executing the program again
    - Currently supports no more than 8 deep nested loops
- Example call: `ub.end_program(ttlVal,freqVal,phaseVal,ampVal,delayVal)`

#### start_loop
- Additional inputs: loops
    - The number of times for the proceeding code to loop
- Function: Will loop the code in between the LOOP instruction and the next END_LOOP instruction a number of times equal to the value in the data field of the LOOP instruction
- Example call: `ub.add_instruction(ttlVal,freqVal,phaseVal,ampVal,delayVal,loopNum)`


#### end_loops
- Additional inputs: None
- Function: Used to indicate where a loop (started using a start_loop instruction) ends
- Example call: `ub.end_loop(ttlVal,freqVal,phaseVal,ampVal,delayVal)`

#### jump_subroutine
- Additional inputs: addr
    - the label of the instruction to jump to
    - The label must be set using the optional *label* field in the instruction you wish to jump to 
- Function: Will jump to the instruction with the given label
- Example call: `ub.jump_subroutine(ttlVal,freqVal,phaseVal,ampVal,delayVal,labelToJumpTo)`

#### return_subroutine
- Additional inputs: None
- Function: Will return to the instruction after the last JSR was called
> [!CAUTION]
> If JSR is called twice, only the most recent return address will be saved
- Example call: `ub.return_subroutine(ttlVal,freqVal,phaseVal,ampVal,delayVal)`

#### branch
- Additional inputs: addr
    - The label for the instruction you wish to branch to
    - The label must be set using the optional *label* field in the instruction you wish to jump to 
- Function: Unconditional branch that will jump program execution to the instruction with the given label
- Example call: `ub.branch(ttlVal,freqVal,phaseVal,ampVal,delayVal,labelToBranchTo)`

#### long_delay
- Additional inputs: mult
    - Value to multiply the delay field by
- Function: When used, the processor will wait for data*delay nanoseconds before executing the next instruction, rather than simply using delay
- Example call: `ub.long_delay(ttlVal,freqVal,phaseVal,ampVal,delayVal,delayMultiplier)`

#### wait
- Additional inputs: None
- Function: Program execution will pause at the current instruction, and wait until a rising edge on the trigger input line
    - Once a rising edge has been detected, the processor will still wait for the specified time in the delay field before continuing to the next instruction
    - This opcode is the only one for which a delay of 0 or 2 ns can be used
- Example call: `ub.wait(ttlVal,freqVal,phaseVal,ampVal,delayVal)`




