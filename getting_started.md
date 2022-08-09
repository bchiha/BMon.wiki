# Getting Started
- [Getting Started](#getting-started)
  - [Items to collect](#items-to-collect)
  - [Burning the ROM](#burning-the-rom)
  - [Basic usage of BMON](#basic-usage-of-bmon)
    - [The DOTs are special...](#the-dots-are-special)
  - [First Program](#first-program)
  - [Compiling and Debugging Z80 Code](#compiling-and-debugging-z80-code)
  - [Keying in code from the Talking Electronic Magazines](#keying-in-code-from-the-talking-electronic-magazines)
  - [If it doesn't work](#if-it-doesnt-work)


## Items to collect
To use this amazing monitor, a few items are needed.

1. An assembled TEC-1F Z80 Computer.  Boards can be purchased on [Ebay](https://www.ebay.com.au/itm/134061207869).  Components are to be sourced yourself and assembled.  It's a fun project!
2. An 8K EEPROM.  I use an AT28C64B.  Easy to find [here](https://www.digikey.com.au/en/products/detail/microchip-technology/AT28C64B-15PU/1008529) and [here](https://au.mouser.com/ProductDetail/Microchip-Technology-Atmel/AT28C64B-15PU?qs=2VKgqYuc3OvipbcAuBcLow%3D%3D).  I got some from AliExpress and they all worked!
3. An (E)EPROM burner.  Go get yourself a TL866XX programmer.  I have a TL866II+ and it's one of the most used electronic products I use.  [Amazon](https://www.amazon.com.au/TL866II-Programmer-Universal-Compiler-components/dp/B09BQWPGZK/ref=sr_1_9?crid=3UYE8O0E2LOI&keywords=tl866ii+plus&qid=1657338145&sprefix=TL8%2Caps%2C631&sr=8-9) sell them or AliExpress
4. USB FTDI to TTL Serial Convertor.  This is not necessary but the whole point of BMon is to connect to the outside world. For something not that expensive, it's a must to get. See [Amazon](https://www.amazon.com.au/FT232RL-FTDI-Serial-Converter-Adapter/dp/B07RM767YX/) or AliExpress for something cheaper.  Depending on what type you get, it might need to be inserted into the TEC Serial connection upside down...
   
## Burning the ROM
Download the `bmon_8K.rom` file in the `roms` directory and plug the EEPROM burner into a computer.  Use the burner software to write the ROM to the Memory chip.  It only takes a few seconds to burn

I use a program called __minipro__ on macOS that allows me Command line access to my TL866ii+.  The command I use is
```
$minipro -p "AT28C64B" -w bmon_8K.rom

Found TL866II+ 04.2.128 (0x280)
Erasing... 0.02Sec OK
Protect off...OK
Writing Code...  1.75Sec  OK
Reading Code...  0.13Sec  OK
Verification OK
Protect on...OK
```
Replace the parameter for -p with your specific memory chip.

## Basic usage of BMON
Place the newly programmed EEPROM into the TEC-1F.  Ensure that memory mapping jumpers/switches are set to 8K memory space.  Set the A11 jumper to ON and clock speed to XTAL and turn it on.  A beep should be heard and on the display will be this:

<img src="img/seven_segments.png" alt="arrows" width="500">

The 4 **Address** segments display the current editing address.  Looking at the [Memory Map](memory_map.md), 0x2000 is the first location of the onboard RAM.  The 2 **Data** Segments display the contents of memory at the address displayed.  This could be anything...

On the Keypad, are keys that allow executing, moving and modifying data.   The keys do the following
- `0-F`: Enter hexadecimal into the Data or Address area
- `+`: Increase the current editing address location by one
- `-`: Decrease the current editing address location by one
- `GO`: Execute the code from the current editing address
- `AD`: Switch between Address and Data editing modes
- `RESET`: Resets the computer.
- `SHIFT`: This button held down with another button performs special functions.

Just have a play.  It is fairly obvious.

### The DOTs are special...
Looking closely at the segments, both decimal places `DOTS` are lit up on the DATA segments.  This indicates that data entry is set for DATA.  If `AD` is pressed, the dots move to the ADDRESS segments.  Data entry is now set for the ADDRESS.  Pressing `AD` alternates between DATA and ADDRESS data entry.  

When data is being entered in the DATA segments and when the second value (or nibble) is entered, only one dot appears.  This indicates that the current editing address will automatically increment to the next address when the next 0-F key is pressed.  And that value will be stored as the first number.  No need to press `+` every time a byte is entered.  If a mistake is made just press `AD` twice and the address will no increment.

One more thing.  When in Address data entry mode.  If the `GO`, `+` or `-` buttons are pressed. the Dots are set to position 1,2,3 of the address segments.  This indicates that a special function has been activated.  See [Main Features](main_features.md#special-keypad-shortcuts) for more details.

## First Program

Just to get you starting in learning Z80 Programming.  Type in these numbers from `0x2000`.  When done, press `RESET` to go back to the start and press `GO`.  Something will display on the Seven Segments.  Press any key to quit.

```
21 0F 20 11 00 3F 01 06 00 ED B0 DF 20 FD C9 6E C7 C2 C2 EB 18
```

Here is the Z80 Assembler readable version of those numbers above.  It uses the `LDIR` instruction to copy the six bytes of the message to the default display buffer at `0x3F00`.  Then calls a BMON routine to [Multiplex](https://youtu.be/v2alYQowcHg) the Seven Segments.  This loops until a key is pressed.  a `RET` at the end of the program will go back to the monitor.  Compiling this program produces the machine code above.  The Z80 understands these numbers.

```
        ORG 2000H

        LD HL,MSG       ;Message
        LD DE,3F00H     ;Display buffer
        LD BC,0006H     ;Six letters
        LDIR
LOOP:
        RST 18H         ;Scan Display Buffer and Key Check
        JR  NZ,LOOP     ;Loop if no key is pressed
        RET             ;Exit back to monitor
        
MSG:    DB  6EH,0C7H,0C2H,0C2H,0EBH,18H
```

## Compiling and Debugging Z80 Code
BMon is designed to be used in conjunction with your personal computer.  I use the following resources to produce my Z80 Code
- [ASM80](https://www.asm80.com/) - Compile, Debug Z80 code.  There is also a TEC-1 link to simulate the TEC within the application!
- [Z80 Instruction Set](https://clrhome.org/table/) - The best online look-up for all the Z80 Instructions
- [Z80 Guide](http://www.z80.info/z80code.htm) - A good summary of the Z80 instructions
- [Z80asm](https://www.nongnu.org/z80asm/) - Command line assembler for MacOSX, use `$brew install z80asm` to use.
- [How To Program the Z80](https://archive.org/details/programmingz8000zaks) - Rodnay Zaks ultimate book on the Z80
- [CoolTerm](https://freeware.the-meiers.org/) - I Use CoolTerm as my serial terminal emulator.  It works on all platforms and can transmit binary files to the TEC.

When ready, use the SIO transfer routines to upload your code to the TEC-1F.

## Keying in code from the Talking Electronic Magazines
A great way to learn how to use the TEC-1F is to key in programs that are presented in the TE Magazines Issues 10 to 15.  If they don't require any keypad input then all is okay, but if keypad is required, the program might not work using BMON.  This is because they way the keypad press is handled.  Using an older Monitor like MON-1 and MON-2 using the NMI (Non Maskable Interrupt) to trigger and save a keyboard read.  BMON uses 'Polling' instead and had `RST` calls to do all the keypad reading for you.  

Below is a conversion table that will help convert older code to work on BMON when a keypad press is required.

| Old Command | BMON replacement | Reason |
| ----------- | ---------------- | ------ |
| `HALT` | `RST 08` | RST 08 Simulates a HALT command where the program will wait until a key is pressed |
| `LOAD A,I` | `RST 20` | Keyboard is being polled and the key pressed if any is being stored in the Register 'I'.  Place it in the 'A' register to check what key has been pressed. If LOAD A,I is immediately after the HALT instruction, then just use RST 08 which does the LOAD A already. |


**Note**: Almost all code starts at addresses `0x0800` or `0x0900`.  This will need to be changed to `0x2000` for BMON.  This will effect `CALL` and `JP` commands.  A fun exercise is to go through the code and make this changes yourself.

## If it doesn't work
BMon has been tested on multiple TEC-1F builds.  It could be a hardware issue.  Ensure that the memory map is set to 8K and A11 Pin connected.  Try a different Monitor to ensure the hardware is working correctly.  Part of the fun of this hobby is trying to figure out how to fix things.  Goodluck.  Contact me if you are stuck....
