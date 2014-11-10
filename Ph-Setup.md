## Overview

This activity has you set up your environment to run and experiment with the Phaser examples.

## Clone Phaser

We will work with the master branches the Phaser and Phaser-examples repositories.
Clone these into a convenient location in your file system.
I will assume this to be ~/phaser in these instructions but you can use a different location.

    cd ~
    git clone https://github.com/photonstorm/phaser.git
    git clone https://github.com/photonstorm/phaser-examples

## Install Webserver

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

* Install Node.  Test static Web server.
