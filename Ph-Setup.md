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
I will show how to run a web server with Node.js; however, you can use any web server you want.

Install Node.js and test that you have it installed correctly by running the following from a console window.

    node --version

Install the `st` module relative to your home directory.
The following command will create a folder named node-modules and add
the st module to it.  This will be visible to all Node.js programs launched from under
your home directory.

    cd
    npm install st

Create a file named `server.js` inside the `~/phaser-examples/examples/` folder with the following contents.

~~~
var http = require('http');
var st   = require('st');

var port = process.env.PORT;
if (port === undefined) port = 4000;

var static = st({ path: process.cwd() + '/', index: 'index.html', cache: false });

http.createServer(function(req, res) {
    static(req, res)
}).listen(port);
~~~

The above code is a Node.js program that serves static content through port 4000.

Run the server.

    cd ~/phaser/phaser-examples/examples
    node server.js

Test that you can run the examples in a browser by going to [[http://localhost:4000]].

## Set Up a Webserver for Testing your Experiments

Create `~/441/server.js` with the same content as above except change the port number from 4000 to 5000.
Therefore, you will access the phaser examples through port 4000 and your experiments in the 441 folder through port 5000.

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
