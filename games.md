# Games <!-- omit in toc -->
- [Segment Target Game](#segment-target-game)
- [Simon](#simon)
- [Dodgy](#dodgy)
- [Spiriod Aliens](#spiriod-aliens)
- [NIM](#nim)
- [Lunar Lander](#lunar-lander)
- [Master Mind](#master-mind)

A whopping seven games have been provided on BMon that will keep you entertained for hours!!  (Well Maybe...)

The Seven Segments displays show the list of games.  To select a game use `+` or `-` and press `GO`.  The games are

| Games | Display | Description |
| ----- | ------- | ----------- |
| Segment Target | SEGHIT | Fire at the target at the right time |
| Simon | SIMON | Match buttons and sounds and follow the correct sequence |
| Dodgy | DODGY | Dodge the Segments to survive |
| Spiriod Aliens | KILL ET | Shoot a wave of Aliens that are attacking Earth |
| NIM (Matches) | NIM | John Hardy's favourite Match Pickup game |
| Lunar Lander | LANDER | Classic Lunar Lander physics game |
| Mastermind | MASTER | Work out the correct sequence of numbers to win |

## Segment Target Game

A Moving segment winds around the display.  When it is at the fourth display segment from the left and the bottom segment is lit, Press any key.  If successful, a number will briefly be displayed showing the number of rounds passed...  Try to get to 50 rounds!  

<img src="img/game_sh.png" width="500">

Press any key when the segment is here ^^^^

It sounds easy hey...but every round gets faster and faster...How are your reflexes?

## Simon 

This is a game of Simon Says.  The bottom of four segments will light up and make a tone.  The segments correspond to the keys 0,4,8 and C on the keypad.  

Initially, only one segment will illuminate.  But for every round, one more segment will be added to the sequence.   The sequence is to be followed for every round.  If the sequence is mucked up, it's game over and a score will be displayed on how many rounds were played.  Try to make 7 rounds... Press `GO` to play another game.

## Dodgy

This game's mission is to avoid objects that are being fired at the player.  The player is on the left-most display segment as a single dash.  Use the `4` key to move down and the `7` key to move up.  If an object is struck, its game over and the distance travelled is displayed.  

<img src="img/game_dg.png" width="500">

The player is the dash on the left, dodge the obstacles flying at you from the right.

Be warned, the speed at which the player travels gets faster for every segment passed...

## Spiriod Aliens

This is a full re-write of the Spiriod Aliens game published in TE Magazine issue 12.  

Four types of Evil Aliens start flying toward Earth.  To shoot an Alien, a key matching that Alien is to be pressed.  The keys are 0,1,2 and 3.  But which keys represent which Alien?  This is something that needs to be worked out!

If an Alien has been hit successfully, a Circular animation is displayed.  It lands on Earth, and then a rising explosion is seen.  A total of 16 Aliens try to make it to Earth.  A total of at least 11 must be killed to save Earth.

## NIM

This is a Classic NIM pick-up matches game.  Start with 23 Matches.  Press either 1, 2 or 3 to pick the required number of matches.  The game alternates between the Player and the Computer.

<img src="img/game_nim.png" width="500">

'P'layer or 'C'omputer turn on the left, matches left on the right

The aim is not to pick up the last match.  The computer's first pick is random, but if it gets the correct pick, then the player will ALWAYS lose...

## Lunar Lander

Descending toward the Moon in a Lunar Lander is difficult.  Only limited fuel is available and gravity is literally a killer.  

The Segments display the Amount of Fuel remaining on the Left and the Landers Altitude on the Right.  To burn fuel and slow the descent, press the `+` key.  The middle segments indicate how close the lunar surface is.

<img src="img/game_ll.png"  width="500">

Fuel left is 15 and Altitude is 35, getting closer now...

Run out of fuel and it's a free fall, don't use enough to make a soft landing it's a crash.  Commander John is counting on you!

## Master Mind

This is a classic game of Mastermind.  Except, instead of using colours, a series of four numbers is to be worked out.

At the start of the game, the random number to guess is calculated.  This is shown by some segments flashing like crazy.  Press any key to set the answer.

Next, enter 4 numbers between `0-9`.  Numbers can be repeated.  When all four numbers have been entered, the computer will check these numbers against the correct sequence.  The right two segments will display the result.  The left-most digit is the number of correct numbers in the correct spot.  The right-most digit is the number of correct numbers but in the incorrect spot.  

<img src="img/game_mm.png" width="500">

Here, the guess is `4567` and the `12` on the right is saying only 1 number is in the correct spot and 2 numbers are correct but in the wrong spot.  The actual answer is `4635`

To win, all numbers are to be placed in the correct spot, resulting in a number `4` in the left-most segment.  If the same number appears more than once in the answer, the right-most digit will have a value higher than expected.  (This is a bug!)
