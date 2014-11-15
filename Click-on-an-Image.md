## Overview

This activity has you experiment with the click-on-an-image example.
In particular, you need to make the following changes to
the click-on-an-image example code.

* Have the text say "Click on an Image Example" rather than report
  the number of time the user clicks on the image.
* When the user clicks on the right half of the image, the image location will shift to the right by 50 pixels.
* When the user clicks on the left half of the image, the image location will shift to the left by 50 pixels.
* Display an image different from the example image.

## Instructions

Run the Web server program that you created in the Phaser examples folder.
View the example in your browser and study the source code that appears under the game canvas.

Create folder ~/441/click-on-an-image to contain the files for this activity.

Edit ~/441/index.html to include a link to the new click-on-an-image folder.

Copy the index.html file from the load-an-image folder into the click-on-an-image folder.
We will reuse this HTML document over and over again in our experiments.

Copy the image from your load-an-image experimentation folder or some new image
into the click-on-an-image folder. 

Copy the click-on-an-image example code into file ~/441/click-on-an-image/game.js.

Modify game.js to achieve the functionality described in the above overview section.

Commit changes to your 441 folder into your local and remote repositories.

## Hints

The game.add.sprite function returns an instance of [Phaser.Image](http://docs.phaser.io/Phaser.Image.html).

Use the [Phaser.Pointer](http://docs.phaser.io/Phaser.Pointer.html) class to obtain the mouse position.

Use the Web developer tools of your browser to debug your code.

Use the `console.log` function to print information to the Javascript console window to help in debugging.
