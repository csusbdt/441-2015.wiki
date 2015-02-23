## Overview

This activity has you experiment with the space-invaders example.
In particular, you need to make the following changes to the example code.

* The player ship should no longer be able to pass through alien ships.
  Instead, collision with an enemy ship destroys the enemy ship and reduces the player
  lives by one.
* When the game restarts, set the alien speeds back to their original values,
  so that the aliens ships to not move faster and faster with each restart.
* When you destroy the last ship and get a victory screen, if a remaining enemy bullet hits
  your ship and makes your lives go to zero, it triggers a game over screen. Change this
  so that the moment you kill the last invader, you clear the screen of enemy bullets.

## Instructions

Setup your development environment similarly to the other Phaser experiments;
create folder ~/441/space-invaders-1 to contain the files for this activity and
edit ~/441/index.html to include a link to the new folder.

Your code should be free of errors and adhere to the course readability criteria described in the syllabus.

## Hints

Refer to the [Phaser API Documentation](http://docs.phaser.io/).

## Submitting Your Work

Add and commit your work into your local repository and then push to your remote repository.

Send me an email to notify me when you have completed the assignment.
