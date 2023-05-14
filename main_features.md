## Main Features from JMON used in BMON <!-- omit in toc -->

- [KeyPad](#keypad)
- [External Routine Jump Table](#external-routine-jump-table)
  - [Menu Routine](#menu-routine)
  - [Perimeter Handler Routine](#perimeter-handler-routine)
  - [Menu Routine \& Perimeter Handler (Soft entry)](#menu-routine--perimeter-handler-soft-entry)
  - [Bit Bang Serial Transmit / Receive / Delay](#bit-bang-serial-transmit--receive--delay)
  - [ASCII Scrolling Routine](#ascii-scrolling-routine)
  - [Music Routine](#music-routine)
- [External Utility Jump Table](#external-utility-jump-table)
- [RST xx](#rst-xx)
- [User Configuration](#user-configuration)
- [Soft / Hard Reset](#soft--hard-reset)
- [Special Keypad Shortcuts](#special-keypad-shortcuts)
  - [Shift Key](#shift-key)
  - [Address - '+' Function Mode 1](#address----function-mode-1)
  - [Address - '-' Function Mode 2](#address-----function-mode-2)
  - [Address - 'GO' Function Mode 3](#address---go-function-mode-3)
- [Single Stepper](#single-stepper)
  - [Line By Line Stepping](#line-by-line-stepping)
  - [Breakpoints](#breakpoints)
- [LCD Display](#lcd-display)
- [Patch Routines (advanced users)](#patch-routines-advanced-users)
  
There are some nice features that JMON has which have been incorporated into BMON. Some of these are not well known. The following features on JMON have been retained on BMON.

## KeyPad

All keys have an 'auto repeat' behavior. Simply, hold the key down for 1 second and the key press will repeat. This is useful when using the `+` and `-` keys for address moving. When data is being entered, the address will auto-increment to the next address when a byte has been entered. If a mistake is made, just press `AD` twice to re-key in the data.

## External Routine Jump Table

The following routines can be used in external software. To access them use `CALL xxxx`, where xxxx is the address of the routine in the jump block.
| Address | Routine |
| ------- | ------- |
| 0x0041 | Menu Routine |
| 0x0044 | Perimeter Handler Routine |
| 0x0047 | Menu Routine (Soft entry) |
| 0x004A | Bit Bang Serial Transmit Byte Routine |
| 0x004D | Bit Bang Serial Receive Byte Routine |
| 0x0050 | Perimeter Handler (Soft entry) |
| 0x0053 | Bit Bang Delay Routine |
| 0x0056 | Ascii Scrolling Routine |
| 0x0059 | Music Routine |

### Menu Routine

`CALL 0x0041`

The Menu Routine displays Menu items on the Seven Segments for the user to select.  To select an item use the `+` or `-` keys and press the `GO` button to execute the item.  Pressing `AD` will exit from the menu.

To configure the menu, an 11-byte string is required to be placed at `0x3F8D`.  The byte data contains:
- 0xFF,0xFF ; Blank
- First Menu Item, Total Menu Items
- 2-byte address of Menu Jump Table
- 2-byte address of Menu Segment Address Data Table
- 2-byte address of Menu SegmentData Table
- 0xC9

For more information, have a look at [games.z80](../blob/main/code/games.z80) file or [JMON_Notes.pdf](../blob/main/resources/JMON_Notes.pdf)

### Perimeter Handler Routine

`CALL 0x0044`

The Perimeter Handler (weirdly named), allows the user to key in 2-byte parameter data for use in a routine.  For example, the SIO Input routine requires a **From** and **To** address.  The configuration and use are similar to the menu.

To configure the perimeter handler, a 10-byte string is required to be placed at `0x3F80H`.  The byte data contains:
- 0xFF,0xFF ; Blank
- 2-byte address of Data Segment Table
- 2-byte address of Where the data is to be stored.
- First Parameter Item, Total Parameters
- 2-byte address of Jump address when `GO` is pressed

For more information, have a look at the [bmon_8K.z80](../blob/main/code/bmon_8K.z80) file or [JMON_Notes.pdf](../blob/main/resources/JMON_Notes.pdf).

### Menu Routine & Perimeter Handler (Soft entry)

`CALL 0x0047` and `CALL 0x0050`

These call the menu and perimeter handler without resetting the configuration.  For instance, if a program returns to the menu, then the current item of the menu, will be the item the user last selected.

### Bit Bang Serial Transmit / Receive / Delay

`CALL 0x004A` and `CALL 0x004D` and `CALL 0x0053`

To be used in your programs where a byte of data is to be sent or received.  Register `A` contains the byte to be sent, and Register `A` will contain the received byte.  The Delay routine can be called externally if a precise delay is needed for serial transmission.

### ASCII Scrolling Routine

`CALL 0x0056`

Use this function to display ASCII text across the seven segments.  The start address of the text is to be placed at `0x3F98`.  The text is to be terminated with a `CR` or `0x0D`.  The scrolling will repeat until a key is pressed.

<img align="right" src="img/notes.png" alt="arrows" width="100">

### Music Routine

`CALL 0x0059`

Use this function to play some notes to the TEC Speaker.  The start address of the notes is to be placed at `0x3F9A`.  Notes range from `0x00-0x18` where `0x00` is a pause.  To repeat use `0x1E` and to end use `0x1F`.  Thanks to John Hardy for bestowing the community with this wonderful routine!

## External Utility Jump Table

Some utilities that BMon uses are available for external applications.  See the source code for input/output registers.

| Name | Location | Description |
| ---- | :------: | ----------- |
| HL_2_DIS | 0x3F30 | Convert HL to a segment display code |
| A_2_DISP | 0x3F33 | Convert A to a segment display code |
| LED_SCAN | 0x3F36 | LED Segment Scan Routine |
| SET_DOTS | 0x3F39 | Set Segment Dots |
| BEEPBEEP | 0x3F3C | Sound two Beeps |
| BEEP     | 0x3F3F | Sound one Beep |
| SCAN_IO  | 0x3F42 | Scan / Key / LCD / Patch Loop |
| DO_DISP  | 0x3F45 | Display Current Editing Location |
| LCD_DISP | 0x3F48 | LCD Routine |

## RST xx

Z80 Restart jump blocks can be used to assist with keyboard/screen features in your code.

- `RST 08H` This simulates a `HALT` instruction by checking that a key is released, and looping until a key is pressed. Register `A` and `I` will store the key pressed.
- `RST 18H` This does a seven-segment "scan" and checks if a key has been pressed. It requires continual looping. If the `ZERO` flag is set, or Register `A` doesn't contain `0xFF`, a key has been pressed. The data is displayed on the seven segments at the location of the address in `V_DISPLAY` (see below).
- `RST 28H` This starts the Single Line Stepper from the current location in the code. An Interrupt Hardware Adaptor is needed for this feature to work (see [Single Stepper](#single-stepper)).
- `RST 30H` This checks the busy state of the LCD Add-on. The RST call will exit when the LCD is not busy. Useful to call before sending data to the LCD Add-on.
- `RST 38H` This calls the Stepper routine when a hardware Interrupt is triggered or an `0xFF` (Breakpoint) is placed in the code. A Hardware Adaptor is needed for automatic stepping as the TEC-1 doesn't have anything connected to the `INT` line (see [Single Stepper](#single-stepper)).

## User Configuration

When the TEC is turned on, some features are defaulted to work in a certain way.  These variables can also be changed by the user to suit their needs.  Here is the location of these variables and what they do.  A Hard Reset will reset these to their default value.

| Location | Default Value | Description |
| -------- | :-----------: | ----------- |
| 0x3F20 | 0x00 | Key Pressed Buffer, 0xFF if no key pressed |
| 0x3F21 | 0x00 | LCD On/Off Flag, Non 0x00 is Off |
| 0x3F22 | 0x00 | Key Press 'Beep' On/Off, Non 0x00 is Off |
| 0x3F23 | 0xFF | Alternate Start Address if set to 0xAA (See 0x3F28) |
| 0x3F24 | 0xFF | Stepper Key Control/Timer Delay |
| 0x3F25 | 0x00 | Key Pressed Flag, non 0xFF if key pressed |
| 0x3F26 | 0x55 | Alternate Keyboard Layout Flag |
| 0x3F27 | 0x00 | Auto Key Press Repeat On/Off, Non 0x00 is Off |
| 0x3F28 | 0x00, 0x20 | Alternate Start Address 0x2000 (See 0x3F23) |
| 0x3F2A | 0x70 | Auto Key Repeat timer |
| 0x3F2B | 0x00 | Monitor Control Byte |
| 0x3F2C | 0x00, 0x3F | Display Buffer Address Location for Segment Scan Routine |
| 0x3F2E | 0x00, 0x20 | Initial Start Address 0x2000 |

## Soft / Hard Reset

When the `RESET` button is pressed, all BMon configuration data (RAM locations `0x3F00 - 0x3FFF`) will be retained. This is to ensure all user-defined customisations will remain.  To start with the default configuration and do a **Hard Reset**, Press another button while the  `RESET` button is pressed.  This is equivalent to turning the TEC on and off from its power source.

## Special Keypad Shortcuts

### Shift Key

The Shift key has an important feature that when used in conjunction with other keys calls special routines. The most important one is `Shift-0`. This calls the Main Menu routine. Here is what each Shift-n key does.
| Key | Feature | Key | Feature | Key | Feature | Key | Feature |
| :---: | ------- | :---: | ------- | :---: | ------- | :---: | ------- |
| 0 | Main Menu | 1 | Address - 1 | 2 | Call Stepper | 3 | Expansion Menu |
| 4 | Address + 4 | 5 | Soft Reset | 6 | Address - 4 | 7 | Show Registers |
| 8 | Address + 8 | 9 | Address + 1 | A | Address - 8 | B | Tiny Basic |
| C | Games | D | Play Tune | E | ASCII Scrolling | F | Mint |


Using the Address jump routines allows quick access when moving through addresses.  They are placed in a Plus formation on the keypad.

<img src="img/shift_dir.png" alt="arrows" width="300">

**Note**: These Shift Key functions only work in DATA mode.

### Address - '+' Function Mode 1
Pressing `AD` and then `+` will enter Function Mode 1.  The first DOT of Address Segments will be lit. This mode is a 'Shift Lock' feature.  This will change the mode of the KeyPad so that The [Shift Key](#shift-key) routines are accessed without needing to press the `SHIFT` key.  Useful for one key press address navigation.

### Address - '-' Function Mode 2
Pressing `AD` and then `-` will enter Function Mode 2.  The second DOT of Address Segments will be lit.
This gives access to a User-defined jump block.  The addresses to the routines are to be placed at `0x3FE0`.  Up to 16 addresses can be placed here.  To quickly jump to these addresses, they are accessed sequentially from the numbers 0-F.  

IE: By placing `00 30 80 30` at `0x3FE0`.  Then pressing `AD` `-` and button `0` will jump to address `0x3000`, and pressing button `1` will jump to address `0x3080`.  Up to button `F` at address `0x3FFE`.

Let's say there is a program that is called often.  To run it, the start address of the program needs to be keyed and then the GO. button is pressed.  By placing the start address into the User Jump Table.  Now to run the program just press `AD - x` where `x` is its spot in the jump table.

### Address - 'GO' Function Mode 3
Pressing `AD` and then `GO` will enter Function Mode 3.  The third DOT of Address Segments will be lit.

This again is a Jump Table designed for BMON Expansion ROM.  If the BMON Expansion ROM is installed at address `0x4000`, routines on the ROM can be called quickly by pressing keys 0 to 8.  The following programs are associated with these keys:
| Key | Program | Key | Program |
| :---: | ------- | :---: | ------- |
| 0 | Expansion ROM Menu | 1 | TEC Magazine Code |
| 2 | TEC Invaders II | 3 | TEC Maze |
| 4 | TEC LCD Runner | 5 | Game of Life |
| 6 | Magic Square | 7 | Banger Music |
| 8 | Fast Forward utility |   |  |

Other buttons are not in use.  For more information look at the [Expansion ROM](expansion_rom.md) page.

## Single Stepper

The Single Stepper is useful for debugging code on the TEC.  It has two entry points.  As a [Line by Line](#line-by-line-stepping) or as a [Breakpoint](#breakpoints).  To start the Single Stepper press `Shift-2`

When the stepper is active, Register Contents will be displayed on the Seven Segments.  These are `AF`, `BC`, `DE`, `HL`, `IX`, `IY`, `PC` and `SP`.  Shadow registers are displayed with the decimal point set on the segment.  If an LCD display is installed and the **BMON Expansion ROM**, Registers will also be displayed on the LCD screen.  

For the Stepper to stop on every line, the `INT`  (Pin 16 CPU) line of the CPU must go low when the `M1` (Pin 27 CPU) goes from low to high **AND** `ROM CS` is high.  This is so, only RAM code is stepped.  External Hardware is needed for this to occur.   Using a D Flip-Flop will manage this logic.  There is no header pin for the `ROM CS` line (Pin 15 of the 74HC138 Memory Decoder or Pin 20 of the ROM).  This must be wired underneath the board.  **Note:** A VIA for the `ROM CS` line can be found just beneath the ROM socket.

Here is a diagram of how to connect these three pins.

<img src="img/stepper.png" alt="arrows" width="400">

### Line By Line Stepping

With the hardware in place, line-by-line stepping can be achieved.  To Navigate through the Registers, press `+` or `-`.  To Step to the next line press `GO`, To auto-step press any number/hex value and to exit press `AD`.

### Breakpoints

Utilising the Stepper Routine can also be done with a call to `RST 38H` or `0xFF` in the code.  When the code sees an `0xFF`, the stepper will be called and the registers will be displayed.  Pressing `GO` here will just continue the execution of the code.  Breakpoints are software triggered and work independently of the `INT` line being sent low.

## LCD Display
A 16x2 or 20x4 LCD Display can be connected to the TEC-1F.  When connected BMon will display the 8 bytes in the current 8-byte block.  The first line displays the current address rounded down to the nearest 8.  Then 4 bytes.  The second line displays the Mode the TEC is in, either DATA, Addr or Fn-1,2 or 3.  Then the next 4 bytes.  A Right Arrow is shown to indicate the current address you are viewing.

The LCD is detected automatically when connected.  To disable this feature and use the LCD for your programs.  Set address `0x3F21` to non 0x00.  See [User Configuration](#user-configuration).

Below is the connection diagram for an LCD.  Two extra components are needed.  A 10k Trimpot is connected to PIN 3 (VE) of the LCD, and an inverter is needed for the RD and PORT 4 Lines.

- `A7`, `D0` to `D7` can be taken from the Expansion Port
- `RD` from a CPU header
- `PORT 4` from the IO port header labelled 4
- `5V` and `GND` from the logic probe headers

An example of what is displayed on the LCD and its connections is  below.

<img src="img/lcd.png" alt="arrows" width="80%">

## Patch Routines (advanced users)

Jump blocks are provided by BMon to allow user routines to be executed at certain points of the SCAN/KEY loop.  Setting these addresses to `JP XX XX` will 'patch' into BMon to externally software control some functionality.  'XX XX' is the location of the user routine.  The patch routine is to end with a `RET`.  The default in these addresses is to just `RET` back.

One use will be for an external program to mimic a 'key press' instead of looking at the keypad.  Also, the Alternate Keyboard routine uses this patching.

| Address | Patch Type | 
| ------- | ---------- |
| 0x3F4B | Pre-Scan User Patch |
| 0x3F4E | During Loop Patch |
| 0x3F51 | After Key Patch |
| 0x3F54 | User Keyboard Mod Patch |

**Note:** The Pre-Scan User Patch is used with the BMON Expansion ROM.
