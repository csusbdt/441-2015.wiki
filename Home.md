## Activities

1. [[Course Overview]]
2. [[Setup Git]]
3. [[Git Tutorial]]
4. [[Clone Remote Repo]]
5. April 23 [[Javascript Tutorials]]
6. April 23 [[Readability]]
7. April 30 [[Phaser Examples]]
8. April 30 [[Load an Image]]
9. April 30 [[Click on an Image]]
10. April 30 [[Move an Image]]
11. May 7 [[Image Follow Input]]
12. May 7 [[Tween an Image]]
13. May 7 [[Animation Events]]
14. May 14 [[Space Invaders 1]] Fix minor bug.
15. May 14 [[Space Invaders 2]] Collide with enemies.
16. May 14 [[Space Invaders 3]] Fullscreen and state-based code.
17. May 21 [[Space Invaders 4]] Add mobile support.
18. May 21 [[Space Invaders 5]] Add sound.
19. May 21 [[Space Invaders 6]] Improve playability.
20. June 16 [[Space Invaders 7]] Open-ended project.

## Links

* [Javascript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
* [Phaser Documentation](http://docs.phaser.io/)
* [Pixi Documentation](http://www.goodboydigital.com/pixijs/docs)  [pixi.js](http://www.pixijs.com/)
* [Phaser Examples](http://phaser.io/examples)
* [Phaser Examples on localhost:4000](http://localhost:4000/)
* [Your Experiments on localhost:5000](http://localhost:5000/)
* [Open Game Art](http://opengameart.org/)
* [Bitmap Font Generator](http://kvazars.com/littera/).  See [Using Littera with Phaser.io](http://www.paolodistefano.com/2015/03/16/using-littera-with-phaser/).
* [Simple Sound Effects Generator](http://www.superflashbros.net/as3sfxr/), [Complex Sound Effects Generator](http://www.bfxr.net/)
* [Phaser Cheatsheet](http://invrse.co/phaser-cheatsheet/)

## Lecture Videos

* [April 16: Javascript, Phaser](http://youtu.be/iDqp9QLrTXY)
* [April 23: Phaser Cheatsheet](http://youtu.be/570HwwDcjTc)
* [April 30: Phaser](http://youtu.be/aLTCbnNh7TI)

## Miscellaneous

<p>How to load Phaser through a CDN?</p>
<pre>
&lt;script src="http://cdn.jsdelivr.net/phaser/2.3.0/phaser.min.js">&lt;/script>
</pre>

<p>Setting collision boundaries</p>
<pre>
// Assume that c is a sprite
c.body.setSize(w, h, offset_x, offset_y);

// To see the collision box, do the following:
function render() {
   game.debug.body(c);
}
</pre>
