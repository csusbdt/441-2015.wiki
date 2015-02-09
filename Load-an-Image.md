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
var http = require('http');
var st   = require('st');

var port = process.env.PORT;
if (port === undefined) port = 5000;

var static = st({ path: process.cwd() + '/', index: 'index.html', cache: false });

http.createServer(function(req, res) {
    static(req, res)
}).listen(port);
~~~

### Create a Central Index pointing to Your Experiments

Create an index file that points into your experiments.

~~~
<html>
<head>
  <meta charset="UTF-8">
  <title>Experiments</title>
</head>
<body>

<ul>
<li><a href="load-an-image/">Load an image</a></li>
</ul>

</body>
</html>
~~~

## Test Server

Start the experiments server.

    cd ~/441
    node server.js

Verify that you can load your Web page through the server by going to [[http://localhost:5000/]] in your browser.

## Experiment with the Load-an-Image Example

Copy a non-compressed version of Phaser into the root of your repository.
(The following shows how to do this in OS X and Linux.
Under Windows, use a different command or process.)

    cp ~/phaser/build/phaser.js ~/441/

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

You should start up the server for Phaser examples, which you created in the previous assignment,
and browse to the _Load an Image_ example.
You can find the example code at the bottom of the example Web page.
Paste the code for the _load an image_ Phaser example into a new file 
named `game.js` and place it under `~/441/load-an-image/`.

Add an image to ~/441/load-an-image/ and modify game.js so that it loads that image.

Test that your experimental code runs.

## Submitting Your Work

Add and commit your work into your local repository and then push to your remote repository.

    cd ~/441
    git add server.js
    git add index.html
    git add phaser.js
    git add load-an-image
    git commit -m "load-an-image"
    git push

Send me an email to notify me when you have completed the assignment.
