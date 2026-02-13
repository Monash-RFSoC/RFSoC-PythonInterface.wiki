## Installing RFBuilder


## Configuring the Board
There are a few things you will need to do to load the RFBuilder firmware / hardware onto your RFSoC.

To configure your board to run the RFBuilder firmware and hardware, you must first load the files onto a micro SD card.
1. Go to the latest release of the RFBuilder library (link TBD), and download all of the files.
2. Load a micro SD card into your computer. It must be in FAT32 file format, with nothing in the root directory.
3. Place all RFBuilder files onto the SD card, there should be 4 files with extensions `.bit`, `.bif`, `.BIN`, and `.cfg`.
4. Configure the network settings on your board by following the steps below:
   - Plug the RFSoC directly into your computer using an Ethernet cable.
   - Open command prompt / your terminal of choice, and type `ipconfig` (`ifconfig` for UNIX systems)
   - Find the network interface that corresponds to your board (if you do not know which one it is, unplug the board and see which one dissapears!)
   - Take note of the following values: `ipv4 address`, and `subnet mask`
   - Open the `RFBuilder.cfg` file that was downloaded with the board, and replace the ip address and subnet mask fields with the values you just found.
   - Save and Exit.
4. Ensure the `BOOT` switch on your RFSoC board is set to `SD` instead of `UART`.
5. Load the SD card into the slot on your board, and power it on. You will know RFBuilder is loading if the OLED display lights up with `RFBuilder!`.
6. Once the board has fully initialised, the OLED display will show the IP address that it has been assigned.



## First RFBuilder System


