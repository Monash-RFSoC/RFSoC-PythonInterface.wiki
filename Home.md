## Welcome to RFBuilder



## Getting access to RFBuilder



## How does RFBuilder work?
At its core, the RFBuilder framework is an interconnected fabric of carefully crafted RF 'blocks' that can synthesise and process very-high bandwidth data. The system blocks are broken up into 3 categories which are classified by their behaviour:

* Source Blocks: A source block is one that *only outputs* data that is then available to other blocks. Some examples of source blocks include Analog-to-Digital Converters (ADCs) and Arbitrary Waveform Generators.

* Sink Blocks: A sink block is one that *only inputs* data that is then handled by some system. Currently, the only two sink blocks are the Digital-to-Analog Converters (DACs) and the Data Logger.

* Processing Blocks: A processing block is one that will input a stream of data, alter that stream in some way, and then output it again to be available to other blocks. Some examples of processing blocks include an FIR filter or Gain / Attentuation Blocks