## Overview

This activity has you experiment with the load-an-image example.
In particular, you need to make the following changes to
the load-an-image example code.

* Display an image different from the example image.

## Set Up a Webserver for Testing your Experiments

Create `~/441/server.js` with the following contents. 
This is the same code that we used for serving the Phaser examples 
except that we have changed the port number from 4000 to 5000.
Therefore, you will access the phaser examples through port 4000 
and your experiments in the 441 folder through port 5000.

~~~
~~~


Create an index file that points into your experiments and summarizes your experiments.

~~~
<html>
<head>
  <meta charset="UTF-8">
  <title>Experiments</title>
</head>
<body>

<h2><a href="load-an-image/">Load an image</a></h2>

<ul>
<li>Loaded an alternative image.</li>
</ul>

</body>
</html>
~~~

Run the server for the experiments.

    cd ~/441
    node server.js

Test that you can load and render your Web page in your browser by going to [[http://localhost:5000/]].

## Experiment with Loading an Image

Create folder `~/441/load-an-image`.
Within this folder, create `index.html` with the following contents.

~~~
<html>
<head>
  <meta charset="UTF-8">
  <title>Experiments</title>
  <script src="../phaser.js"></script>
  <script src="game.js"></script>
</head>
<body>
</body>
</html>
~~~

Copy a non-compressed version of phaser into the root of your repository.

    cp ~/phaser/build/phaser.js ~/441/

Place the code for the _load an image_ Phaser example into a new file 
named `~/441/load-an-image/game.js`.
Add an image to ~/441/load-an-image/ and modify game.js so that it loads that image.

Test that your experimental code runs.

Add and commit your work into your local repository and then push to your remote repository.

    cd ~/441
    git add .
    git commit -m "load-an-image"
    git push
