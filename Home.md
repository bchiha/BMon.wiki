# BMON - The Big (Brian's) Monitor
## The essential companion for the [TEC-1F](https://github.com/crsjones/TEC-1) Z80 Single Board Computer
---

BMON is a full 8k Monitor for the TEC-1F.  It is designed for the modern Z80 coding enthusiast.  Z80 Code is developed on a computer and then when ready, code is sent to the TEC-1F via the Serial Port.  

At the core of BMON, is all the good bits of [JMON](https://github.com/tec1group/Software/tree/master/monitors/JMon/) (Jim's Monitor), but without the TAPE transfer routines.  In place of this are Serial Bit-Bang routines to receive and send data via a USB to Serial Adaptor.

BMON Also contains an ASCII Scrolling Routine, a Music Routine, MINT, Tiny Basic and some Games.

For more information look at the topics on the Side Bar **----->**

## Videos

<iframe width="560" height="315" src="https://www.youtube.com/embed/AK2FOw1ilg0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


## Acknowlegements

BMON is a collection of work from myself and others in the TEC Community.  I have tinkered with most of the code to either reduce its size or make more efficient.  Some of the code is a full rewrite or my original work.  I would like to acknowledge the following for their code/inspiration...

- **Jim Robertson**: For JMON (A really wonderful monitor),  and the game SIMON
- **John Hardy**: For the Music Routine, MINT, NIM and Lunar Lander Games
- **Craig Jones**: For Bit Bang Serial, Intel Hex Loading Routines and MINT.
- **Doug Gabbard**: For the Z80 Tiny Basic Port from 8080
- **Ken Boak**: For MINT
- **Mr S Clarke**: For the Segment Target Game
- **M Allison**: For Spiroid Aliens (Kill ET) Game

