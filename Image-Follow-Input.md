## Overview

This activity has you experiment with the image-follow-input example.
In particular, you need to make the following changes to the image-follow-input example code.

* Display an image different from the example image.
* Set `game.input.maxPointers` to 1 so that mouse clicks and touch events are merged into a single event handling mechanism.
* Have the image move in the direction of the mouse when the mouse is clicked.
* Halt the image when it arrives at the clicked point.

## Instructions

Setup your development environment similarly to the other Phaser experiments;
edit ~/441/index.html to include a link to the new image-follow-input folder and
create folder ~/441/image-follow-input to contain the files for this activity.

Your code should be free of errors and adhere to the course readability criteria described in the syllabus.

## Hints

Use what you learned in the click-an-image experiment to get the x-y coordinates of the mouse click.

Look for useful functions in the [Phaser.Physics.Arcade](http://docs.phaser.io/Phaser.Physics.Arcade.html) class.

## Submitting Your Work

Add and commit your work into your local repository and then push to your remote repository.

    cd ~/441
    git add index.html
    git add phaser.js
    git add image-follow-input
    git commit -m "image-follow-input"
    git push

Send me an email to notify me when you have completed the assignment.