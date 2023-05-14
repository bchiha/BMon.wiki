# BMON - The Big (Brian's) Monitor
## The essential companion for the [TEC-1F](https://github.com/crsjones/TEC-1) Z80 Single Board Computer
---

BMON is a full 8k Monitor for the TEC-1F.  It is designed for the modern Z80 coding enthusiast.  Z80 Code is developed on a external computer and when ready, code is transmitted to the TEC-1F via the Serial Port.  

At the core of BMON, is all the good bits of [JMON](https://github.com/tec1group/Software/tree/master/monitors/JMon/) (Jim's Monitor), but without the TAPE transfer routines.  In place of this are Serial Bit-Bang routines to receive and send data via a USB to Serial Adaptor.  Serial I/O routines can be found in the [Main Menu](main_menu.md)

BMON Also contains an ASCII Scrolling Routine, a Music Routine, MINT, Tiny Basic and some Games.

More features are available if using the [BMON Expansion ROM](expansion_rom.md) and the Ultimate Expansion Board.

For more information look at the topics on the Side Bar **----->**

## Videos

Here is a quick 5 minute video showing an overview of all the  
[BMon Features](https://youtu.be/ZUoBOLNuBQQ).  A must watch!

Here is a video on the **Ultimate Expansion** Add-on and the BMON Expansion ROM that expands the features of BMON. [BMon Expansion](https://youtu.be/D7uKnVKR9Rc).

Also, a
[TEC-1F Build](https://www.youtube.com/embed/AK2FOw1ilg0) Video

## User Input

I'm hoping that users out there will use BMON and make it better.  If you have suggestions, please let me know.  More importantly, if you have created a Z80, Tiny Basic or MINT program, please share with me and I'll post it here for others to use...

## Acknowledgements

BMON is a collection of work from myself and others in the TEC Community.  I have tinkered with most of the code to either reduce its size or make more efficient.  Some of the code is a full rewrite or my original work.  I would like to acknowledge the following for their code/inspiration...

- **Jim Robertson**: For JMON (A really wonderful monitor),  and the game SIMON
- **John Hardy**: For the Music Routine, MINT, NIM and Lunar Lander Games
- **Craig Jones**: For Bit Bang Serial, Intel Hex Loading Routines and MINT.
- **Doug Gabbard**: For the Z80 Tiny Basic Port from 8080
- **Ken Boak**: For MINT
- **Mr S Clarke**: For the Segment Target Game
- **M Allison**: For Spiroid Aliens (Kill ET) Game

