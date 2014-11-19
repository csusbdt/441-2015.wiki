## Overview

The purpose of this activity is to set up your environment to run the Phaser examples.

## Clone Phaser and Phaser-Examples

We will work with the master branches of the Phaser and Phaser-examples repositories.
Clone these into a convenient location in your file system.
I will assume this to be ~/phaser and ~/phaser-examples, but you can use different locations.

Do the following from a terminal window.  (Use Git Bash Shell on Windows.)

    cd
    git clone https://github.com/photonstorm/phaser
    git clone https://github.com/photonstorm/phaser-examples

## Set Up a Webserver for Running Phaser Examples

To run Phaser games, you need to run a web server on your machine.
In this course, we will use Node.js to create a server.

Install Node.js and test that you have it installed correctly by running the following from a terminal window.
(Under windows, use a normal terminal window; not the Git Bash Shell.)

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
