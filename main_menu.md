# Main Menu (`SHIFT-0`)

The Main Menu contains the main routines built into BMon.  To access the Main Menu press `SHIFT-0`.  This is one of the special SHIFT commands.  Menu access is easy.  Press `+` or `-` to move through the menu items, press `GO` to select the item and `AD` to exit the menu.

The Main Menu items are as follows
| Item | Description |
| ---- | ----------- |
| SIO-IN | Serial I/O input routine |
| SIO-OT | Serial I/O output routine |
| INTEL | Intel HEX format input routine |
| ALTKEY | Alternate Keyboard toggle |
| BANNER | ASCII Text Scrolling routine |
| MINT | MINT Programming Language |
| BASIC | Tiny Basic Programming Language |
| GAMES | Games, who loves games!! |

# Serial I/O Routines

To connect the TEC-1F to the outside world a [USB to Serial adaptor](getting_started#items-to-collect) is needed.  Also, a serial terminal emulator to receive and transmit data to the TEC.  Serial connection to the TEC is configured as:
```
     4800-8-N-2

     Which is:
        A Baud Rate of 4800
        8 Bits per packet
        No Parity
        and 2 Stop Bits
```

Ensure that the speed of the TEC-1F is set to 4Mhz.  A simple way to test the connection is to use the SIO out routine to send data from the TEC-1F.  Compare the data sent to what is stored on the TEC.

__Note__: In the `resources/transfer_tool/` directory is a c++ program that can be used to send Z80 Binary or Intel Hex files straight from the command prompt.  This routine can be used instead of a Serial Terminal Emulator if on data is being sent to the TEC.

## Serial I/O Input Routine

This routine receives data from an external computer to the TEC-1F.  It requires a START and END address to where the data is to be stored on the TEC.  A data entry style menu will be shown with `xxxx -S` for the start address and `xxxx -E` for the end address.  Key in the address, and press `+` or `-` to access the next address.  Press `GO` when ready.

The TEC screen will go blank and wait for data of length END-START to be transmitted.  Send the data using the Serial Terminal Emulator.  When all bytes are received, the TEC will beep and go back to the monitor.  The data will now be loaded at the START address.

## Serial I/O Output Routine

This routine transmits data from the TEC-1F to an external computer.  It requires a START and END address similar to the SIO Input routine.  Press `GO` to transmit the data.  

This routine is useful for storing programs that are written on the TEC that are to be saved permanently on your computer.  This does away with using a Non-Volatile RAM Add-On.

Set up the Serial Terminal Emulator to 'Capture' data into a file.  This file can be saved and sent back to the TEC using the SIO Input routine.

**Note:** Due to the Serial Transmit connection being Bit 6 of the Segment Output port, the last byte of transmission will always be a `0x00`, or `NOP` command.  It can be either removed or ignored as `NOP` is interpreted by the Z80 as No Operation.

## Intel HEX Input Routine.

An ASCII-based format for 8-bit data was developed by [INTEL](https://en.wikipedia.org/wiki/Intel_HEX).  The format is commonly used for these types of systems.  [ASM80.com](https://www.asm80.com) creates this file by default on a compilation.

Using this routine, press `GO` and the TEC will go blank and wait for an INTEL file to be transmitted.  During transmission, the current address where the data is being sent will dimly flash on the TEC.  This will give a loading status of how far the loading is progressing.  Once done, a `PASS` or `FAIL` message will appear.  Press `AD` to exit.  If the load fails it will be due to the Checksum being different to what was loaded.  Please check the completion of the Intel HEX file.

# Other Menu Items

## Alternate Keyboard Layout
Some users of the TEC have mentioned that the keypad layout on the board isn't user-friendly.  I've created a 'Keypad Patch' where after a key has been pressed, it can be modified to map to another key.  By setting the Alternate keypad option, it will toggle between these two layouts.

```
   STANDARD LAYOUT           ALTERNATE LAYOUT
|----|---|---|---|---|    |----|---|---|---|---|
| AD | 3 | 7 | B | F |    | AD | 7 | 8 | 9 | A | 
|----|---|---|---|---|    |----|---|---|---|---|
| GO | 2 | 6 | A | E |    | GO | 4 | 5 | 6 | B | 
|----|---|---|---|---|    |----|---|---|---|---|
| -  | 1 | 5 | 9 | D |    | -  | 1 | 2 | 3 | C | 
|----|---|---|---|---|    |----|---|---|---|---|
| +  | 0 | 4 | 8 | C |    | +  | 0 | F | E | D | 
|----|---|---|---|---|    |----|---|---|---|---|
```

The layout will remain until a [Hard Reset](main_features.md#soft--hard-reset) is performed.  The Monitor can be modified to make the alternate layout the default if you desire.  Or make your own customised keypad layout.

## ASCII Scrolling Routine

There is nothing like having a TEC-1F but can't show it off.  This routine will scroll ASCII characters on the Seven Segment display.  It will ask for a Start address of where the ASCII characters are stored.  To terminate the message place a Carriage Return or `0x0D` at the end of the message.  The Scrolling will repeat until a key is pressed.  

One easy way to get ASCII text into the TEC is to use the SIO-IN routine and type the text directly into the Serial terminal.  Press return to end your message.

**Note:** Seven Segment displays aren't the best at displaying text.  Some letters are an approximation of what it normally looks like.

This routine can be called directly from the source code.  Simply place the address of the message at `0x3F98` and `CALL 0x0056`.  Some of the games in BMon call this routine to display a scrolling message.

## MINT, BASIC and GAMES

These items are big enough to have their own pages.  Look at the sidebar for more information on these menu items.

<img align="right" src="img/notes.png" alt="arrows" width="100">

## Music Routine

This is technically not on the menu, but it is worth noting here.  It will play a series of `notes` to the TEC Speaker.  It works similar to the ASCII scrolling routine.  Place the address of where the notes are stored at `0x3F9A` and either press `SHIFT-D` or `CALL 0x0059` in the code.

I have include sample tunes in the resources directory.  Use the INTEL Hex loading routine to load them to the TEC and set the `0x3F9A` address.  Then run the routine and enjoy the music...  