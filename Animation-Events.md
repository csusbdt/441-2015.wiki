## Overview

This activity has you experiment with the animation-events example.
In particular, you need to make the following changes to the example code.

* Change the code so that it doesn't draw any text to the screen.
* Have the mummy walk for 3 loops of the walk animation,
  then have the mummy turn around and walk in the other direction for 3 loops.
* Synchronize movement of the background so that it looks like the mummy is walking through the scene.

## Instructions

Setup your development environment similarly to the other Phaser experiments;
create folder ~/441/animation-events to contain the files for this activity and
edit ~/441/index.html to include a link to the new folder.

Your code should be free of errors and adhere to the course readability criteria described in the syllabus.

## Hints

You can flip a sprite named mummy relative to the x-axis with the following code:

    mummy.scale.x *= -1;

To avoid a sudden jump in the image position when flipping, set the sprite anchor to the center of the image.

    mummy.anchor.set(0.5);

Study the documentation for the [Phaser.Tween](http://docs.phaser.io/Phaser.Tween.html) class.

## Submitting Your Work

Add and commit your work into your local repository and then push to your remote repository.

Send me an email to notify me when you have completed the assignment.
