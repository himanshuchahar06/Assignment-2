# Assignment-2
Key Modifications Made

1. Better Sound System

Removed old PlaySound(bg.wav) looping audio.

Added event-based Beep sounds:

Movement → soundMove()

Score increase → soundScore()

Crash → soundCrash()

Speed-up → soundSpeedUp()



2. High Score System Added

Added highscore.txt file handling.

New functions:

loadHighScore()

saveHighScore()


Game now permanently stores the best score.


3. Clean & Structured Main Game Loop

Code separated into:

playGame() for the gameplay

Main menu/loop for restart handling


Much cleaner & easier to extend.


4. Improved Drawing & Layout

Replaced messy ASCII with a cleaner grid:

|---|---|---|

Lane-by-lane printing instead of handwritten spacing.

Added a game title + score display on top.


5. Smoother Gameplay & Difficulty Scaling

Added speed variable (initial 150ms).

Every obstacle passed:

Score +1

Speed -= 5ms (until minimum 40ms)


Difficulty increases steadily.


6. Improved Input Handling

Proper arrow key reading using:

if(ch == 0 || ch == 224)

Added quit key: Press ‘Q’ anytime to exit the run.


7. Collision Handling Improved

Clear logic:

if(step == HEIGHT-1 && x == obstaclePos)

Fixed edge-case bugs from the old version.


8. Cleaner Screen Handling

Switched from flicker hack to simple:

system("cls");

Consistent redraw each frame.


9. Added Play Again Loop

After game over:

Play Again? (y/n)

Smooth restart without closing the program.


10. Removed Background Audio Dependency

No external sound files required.

Fully portable — works on any Windows machine.



---

Controls

Left Arrow → Move Left

Right Arrow → Move Right

Q → Quit run

Y / N → Restart after Game Over



---

Features Summary

Clean UI

Increasing difficulty

High score saving

Improved input

Beep-based sound effects

Replay menu

Portable, single-file C game
