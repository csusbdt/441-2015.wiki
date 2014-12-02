## Overview

This activity has you experiment with the tween-an-image example.
In particular, you need to make the following changes to the example code.

* Display an image different from the example image.
* Have the image move to a random destination in the world.
* Each time the image arrives at its destination,
  have the image move to a new random point in the world.
* Each time you set a new destination for the image,
  generate a random number of milliseconds from _U[1000, 3000]_ for the move animation.

__Definition:__ _U[a, b]_ is the uniform random variable on the interval _[a, b]_,
which means that points generated from _U[a, b]_ are greater than or equal to _a_
and less than or equal to _b_ and are equally likely.

## Instructions

Setup your development environment similarly to the other Phaser experiments;
create folder ~/441/tween-an-image to contain the files for this activity and
edit ~/441/index.html to include a link to the new folder.

Your code should be free of errors and adhere to the course readability criteria described in the syllabus.

## Hints

Study the documentation for the [Phaser.Tween](http://docs.phaser.io/Phaser.Tween.html) class.

Study the documentation for [Math.random](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random).

## Submitting Your Work

Add and commit your work into your local repository and then push to your remote repository.

    cd ~/441
    git add index.html
    git add phaser.js
    git add tween-an-image
    git commit -m "tween-an-image"
    git push

Send me an email to notify me when you have completed the assignment.
