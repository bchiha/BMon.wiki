## Main Features from JMON used in BMON 
There are some really nice features that JMON has which have been incorporated into BMON.  Some of these are not well known.  The following features on JMON have been retained on BMON.
- **KeyPad:** All keys have an 'auto repeat' behaviour.  Simply, hold the key down for 1 second and the key press will repeat.  This is useful when using the `+` and `-` keys for address moving.  When data is being entered, the address will auto-increment to the next address when a byte has been entered.  If a mistake is made, just press `AD` twice to re-key in the data.
- **RST xx:** Z80 Restart jump blocks can be used to assist with keyboard/screen features
    - `RST 08H` This simulates a `HALT` instruction by checking that a key is released, and looping until a key is pressed.  Register `A` and `I` will store the key pressed.
    - `RST 18H` This does a seven-segment "scan" and checks if a key has been pressed.  It requires continual looping.  If the `ZERO` flag is set, or Register `A` doesn't contain `0xFF`, a key has been pressed.  The data is displayed on the seven segments at the location of the address in `V_DISPLAY` (see below).
    - `RST 28H` This starts the Single Line Stepper from the current location in the code.  An Interrupt Adaptor is needed for this feature to work (see below).
    - `RST 30H` This checks the busy state of the LCD Add-on.  The RST call will exit when the LCD is not busy.  Useful when sending data to the LCD Add-on.
    - `RST 38H` This calls the Stepper routine when a hardware Interrupt is triggered.  A Hardware Adaptor is needed as the TEC-1 doesn't have anything connected to the `INT` line (see below).

## External Jump Table
The following routines can be used in external software.  To access them use `CALL xxxx`, where xxxx is the address of the routine in the jump block.
| Address | Routine |
| ------- | ------- |
| 0x0041 | Menu Routine |
| 0x0044 | Perimeter Handler Routine |
| 0x0047 | Menu Routine (Soft entry) |
| 0x004A | Bit Bang Serial Transit Byte Routine |
| 0x004D | Bit Bang Serial Receive Byte Routine |
| 0x0050 | Perimeter Handler (Soft entry) |
| 0x0053 | Bit Bang Delay Routine |
| 0x0056 | Ascii Scroller Routine |
| 0x0059 | Music Routine |
### Menu Routine
`CALL 0x0041`

## Single Stepper

## Soft / Hard Reset

## Shift Key 
The Shift key has an important feature that when used in conjunction with other keys calls special routines.  The most important one is `Shift-0`.  This calls the Main Menu routine.  Here is what each Shift-n key does.
| Key | Feature | Key | Feature | Key | Feature |
| :---: | ------- | :---: | ------- | :---: | ------- |
| 0 | Main Menu | 1 | Address - 1 | 2 | Call Stepper |
| 4 | Address + 4 | 5 | Soft Reset | 6 | Address - 4 |
| 7 | Show Registers | 8 | Address + 8 | 9 | Address + 1 |
| A | Address - 8 | | | |

Using the Address jump routines can quickly get you to the address that you need.  They are placed in a Plus formation on the keypad   
