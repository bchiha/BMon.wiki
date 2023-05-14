# BMON on a TEC-1D

A 2K version on BMON has been provided to use on a TEC-1D and TEC-1F with 2K memory mapping selected.

The 2K version contains the Serial Routines, alternate keypad patch and the ASCII Banner routine.  `SHIFT-0` is still the way access to these routines is done.

In terms of memory allocation. `0x0000` to `0x07FF` is used for BMON.  `0x0800` to `0x08FF` is reserved RAM for BMON. and the Starting user address is `0x0900`.  Any reference to addresses in this documentation starting with `0x3Fxx` is now at `0x08xx`  where `xx` is the same.

## TEC-1F mods

Ideally, the 8K version of BMON should be used on the TEC-1F, but a 4K 2732 EPROM will work.  This will allow BMON and another TEC Monitor to work.  To use a 4K 2732 ROM chip, the following is required:
- Set the 3 Memory selector 8K/2K jumpers to 2K
- Set the A11/SW jumper to use the Switch SW.
- Wire Pin 26 on the ROM socket to 5V.  This will ensure Pin 24 on the 2732 ROM has power.  Pin 26 isn't connected to a 28C64 EEPROM.
- Ensure the Clock speed is set to 4Mhz or XTAL.

If the HI/LOW switch is set to where BMON is stored on the ROM then the start address will be `0x0900`.  

## TEC-1D mods

To use BMON on a TEC-1D first burn the 2K ROM to either the upper or lower addresses of the 2732 EPROM.  Or use a 2K EEPROM like a 27C16 and set the `HI/LOW` switch to `HI`.

Then make the following hardware changes.
- Attach a 4kHz crystal oscillator.  This can be done with the Crystal Oscillator described in the TE Magazine issue 14 (pp 19).  This circuit halves the clock speed, therefore insert an 8Mhz Crystal to get the correct clock speed
<img align="right" src="img/jmon_mod_r.png" alt="arrows" width="150">
- The keyboard input detection scans `Port 3` and checks data line `D6` to be low.  This is historic for when using the JMON DAT board.  Since this board isn't being used.  The JMON MOD resistor is to be installed on the TEC-1D.  It is a `4K7` Resistor that is between `Pin 10` (D6) of the CPU and `Pin 15` of the 4049 Socket.  See the picture on the right.  **Note:** If the keyboard doesn't work with the `4K7` resistor, try `2K2` or even `1K`.  Some boards have different voltage levels on Pin 15.

- For Bit-Bang SIO routines to work, the following circuitry is required.

<img src="img/tec-to-serial.jpg" alt="arrows" width="600">

Credit to Craig Jones for this design.

### TEC-1D Serial mod installation
This is one way of connecting the Serial Mod to the TEC-1D.  In the PCB diagram, the 10K resistor can be placed on top of the 2K2 resistor.  See the actual picture.  The 5V line only goes up to the 10K resistor.  Don't connect it to the serial header.

<img src="img/tec1d-adaptor.png" alt="arrows" width="600">

<img src="img/tec_mod2.jpg" alt="arrows" width="600">
<img align="left" src="img/tec_mod1.jpg" alt="arrows" width="250">
<img align="left" src="img/tec_mod3.jpg" alt="arrows" width="250">

## BMON on the Southern Cross Z80 Computer

I have ported BMON to work on the [Southern Cross](https://github.com/crsjones/Southern-Cross-Computer-z80/) SBC.  It is a full 8K ROM with all the goodies that come with BMON but usable on a Southern Cross computer (SCC).  

For the keyboard to work similar to the TEC, some SCC keys have been remapped. The `Fn` key is now the `GO` key and for `Shift` to work, a button is to be placed between `DIN` or `DIN1` (next to the Serial port) and `GND`.  When the button is pressed, a circuit will be made and DIN will go to GND.

I believe the code is working, but since I don't have a SCC, I asked three people to test the code.  I only heard back from one of the testers, who mostly tested it.  Go on, try it out and let me know what you think?

