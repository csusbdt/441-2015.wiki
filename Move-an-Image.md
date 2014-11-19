## Overview

This activity has you experiment with the move-an-image example.
In particular, you need to make the following changes to the move-an-image example code.

* Display an image different from the example image.
* Set `game.input.maxPointers` to 1 so that mouse clicks and touch events are merged into a single event handling mechanism.
* When the image moves beyond the edge of the canvas, reset its position back to the origin.

## Instructions

Setup your development environment similarly to the other Phaser experiments;
edit ~/441/index.html to include a link to the new move-an-image folder and
create folder ~/441/move-an-image to contain the files for this activity.

Your code should be free of errors and adhere to the course readability criteria described in the syllabus.

## Hints

Use what you learned in the click-an-image experiment to get the x-y coordinates of the mouse click.

Look for useful functions in the [Phaser.Physics.Arcade](http://docs.phaser.io/Phaser.Physics.Arcade.html) class.

The property `game.width` is the width of the game world.

## Submitting Your Work

Add and commit your work into your local repository and then push to your remote repository.

    cd ~/441
    git add index.html
    git add phaser.js
    git add move-an-image
    git commit -m "move-an-image"
    git push

Send me an email to notify me when you have completed the assignment.