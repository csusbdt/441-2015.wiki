## Overview

This activity has you experiment with the click-on-an-image example.
In particular, you need to make the following changes to
the click-on-an-image example code.

* Display an image different from the example image.
* Display the image twice, once using `anchor.set(0.5)` and the other using `anchor.set(0)`.
* Instead of keeping track of the number of times an image is clicked, 
  have the text report the x/y position of the mouse click.
* Set `game.input.maxPointers` to 1 so that mouse clicks and touch events are merged into a single event handling mechanism.

## Instructions

Run [the Web server program that you created in the Phaser examples folder](Phaser Examples).
View the example in your browser and study the source code that appears under the game canvas.

Create folder ~/441/click-on-an-image to contain the files for this activity.

Edit ~/441/index.html to include a link to the new click-on-an-image folder.

Copy the index.html file from the load-an-image folder into the click-on-an-image folder.
We will reuse this HTML document over and over again in our experiments.

Copy the image from your load-an-image folder or some new image
into the click-on-an-image folder. 

Copy the click-on-an-image example code into file ~/441/click-on-an-image/game.js.

Modify game.js to achieve the functionality described in the above overview section.

Set `game.input.maxPointers` to 1 in your code and read 
[Phaser.Input.activePointer](http://docs.phaser.io/Phaser.Input.html#activePointer)
to understand why this is a good setting for most games.

Remove code related to counting mouse clicks because that is not needed in the program;
do not leave it commented out for future use.

Your code should be free of errors and adhere to the course readability criteria described in the syllabus.

## Hints

You need to call `game.add.sprite` twice with the same underlying image to get 2 different sprite objects.

The Phaser.Game class contains a property named `input`, which is an instance of 
[Phaser.Input](http://docs.phaser.io/Phaser.Input.html).

Notice that the `Phaser.Game.input.activePointer` is an instance of [Phaser.Pointer](http://docs.phaser.io/Phaser.Pointer.html); use this knowledge to figure out how to obtain the mouse position of the mouse click.

Use the Web developer tools of your browser to debug your code.

Use the `console.log` function to print information to the Javascript console window to help in debugging.

## Submitting Your Work

Add and commit your work into your local repository and then push to your remote repository.

    cd ~/441
    git add index.html
    git add phaser.js
    git add click-on-an-image
    git commit -m "click-on-an-image"
    git push

Send me an email to notify me when you have completed the assignment.