## Overview

This activity has you set up your environment to run and experiment with the Phaser examples.

## Clone Phaser

We will work with the master branches the Phaser and Phaser-examples repositories.
Clone these into a convenient location in your file system.
I will assume this to be ~/phaser in these instructions but you can use a different location.

    cd ~
    git clone https://github.com/photonstorm/phaser.git
    git clone https://github.com/photonstorm/phaser-examples

## Set Up a Webserver for Running Phaser Examples

To run Phaser games, you need to run a web server on your machine.
I will show how to run a web server with Nodejs; however, you can use any web server you want.

Install Nodejs and test that you have it installed correctly by running the following from a console window.

    node --version

The following code is a Nodejs program that serves static content through port 4000.
Place this code into a file named `server.js` inside the `~/phaser-examples/examples/` folder.

~~~
var http = require('http');
var st   = require('st');

var port = process.env.PORT;
if (port === undefined) port = 4000;

var static = st({ path: process.cwd() + '/', index: 'index.html' });

http.createServer(function(req, res) {
    static(req, res)
}).listen(port);
~~~

Install the _st_ module to server static content.

    cd ~/phaser/phaser-examples/examples
    npm install st

Run the server.

    cd ~/phaser/phaser-examples/examples
    node server.js

Test that you can run the examples in a browser by going to [[http://localhost:4000]].

## Set Up a Webserver for Testing your Experiments

Create `~/441/server.js` with the same content as above except change the port number from 4000 to 5000.
Therefore, you will access the phaser examples through port 4000 and your experiments will through port 5000.

Install the st module.
    cd ~/441
    npm install st

Create an index file that points into your experiments.

~~~
<html>
<head>
  <meta charset="UTF-8">
  <title>Experiments</title>
</head>
<body>

<h2><a href="">Load an image</a></h2>

<ul>
<li>Loaded an alternative image.</li>
</ul>

</body>
</html>
~~~

Run the server.

    cd ~/441
    node server.js

Test in your browser by going to [[http://localhost:5000/]].

## Experiment with Loading an Image

Create folder `~/441/load-an-image`.
Within this folder, create `index.html` with the following contents.

~~~
<html>
<head>
  <meta charset="UTF-8">
  <title>Tiled</title>
  <script src="../phaser.js"></script>
  <script src="game.js"></script>
</head>
<body>
</body>
</html>
~~~

Copy a non-compressed version of phaser into the root of your repository.

    cp ~/phaser/build/phaser.js ~/441/

Copy the code for the _load an image_ Phaser example into `~/441/load-an-image/game.js`
Add an image to ~/441/load-an-image/ and modify game.js so that it loads that image.

Test that your experimental code runs.

