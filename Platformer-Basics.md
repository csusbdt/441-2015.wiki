## Overview

This activity has you experiment with the platformer-basics example.
In particular, you need to make the following changes to the example code.

* Change the code so that the player character (PC) doesn't bounce when it hits the ground.
* Change the keys that control the character to A for left and D for right.
* Change the animation that is rendered during a jump.
  Instead of rendering a walk animation, the PC should be looking out of the screen towards the user.

The revised jump animation should work naturally with the move left and move right controls
in the following sense. If the user holds the A or D keys down and then jumps without releasing the held down
key, the when the player character hits the ground, it returns back to the left or right animations.

## Instructions

Setup your development environment similarly to the other Phaser experiments;
create folder ~/441/platformer-basics to contain the files for this activity and
edit ~/441/index.html to include a link to the new folder.

Your code should be free of errors and adhere to the course readability criteria described in the syllabus.

## Hints

Study the [Phaser.Keyboard](http://docs.phaser.io/Phaser.Keyboard.html) class.

## Submitting Your Work

Add and commit your work into your local repository and then push to your remote repository.

Send me an email to notify me when you have completed the assignment.
