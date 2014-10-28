## Javascript

See [[Ph-Start]].

* [Phaser](https://github.com/photonstorm/phaser) is a library to develop HTML5 games.
   * [How to Learn the Phaser HTML5 Game Engine](http://gamedevelopment.tutsplus.com/articles/how-to-learn-the-phaser-html5-game-engine--gamedev-13643)
   * [Phaser Game Loop](http://www.html5gamedevs.com/topic/1372-phaser-function-order-reserved-names-and-special-uses/)
   * [tutorials](http://www.lessmilk.com/phaser-tutorial/)
* I'm also thinking about [Stencyl](http://www.stencyl.com/).
* See Roll20 for an example.

## SDL

* [State of the Art Game Objects](http://gbgames.com/blog/2010/10/state-of-the-art-game-objects/)
* [Phil Hassey](http://www.philhassey.com/blog/category/development/)
* [Data-Oriented Design (Or Why You Might Be Shooting Yourself in The Foot With OOP)](http://gamesfromwithin.com/data-oriented-design)

[[Research]]

I'll probably abandon the following progression, or include it in another format:

| Deadline |      Activity      | Points | Notes |
|----------|--------------------|--------|-------|
| Jan 14   | [[Dart]]           | 20     |       |
| Jan 16   | [[Canvas]]         | 20     |       |
| Jan 18   | [[Clip Space]]     | 20     |       |
| Jan 21   | [[Textures]]       | 20     |       |
| Jan 24   | [[Animation Loop]] | 20     |       |
| Jan 27   | [[Point Light]]    | 20     |       |
| Jan 30   | [[UI]]             | 20     |       |

Here is a possible version:

| Deadline |      Activity      | Points | Notes |
|----------|--------------------|--------|-------|
|          |  Hello SDL2        |        |  Build environment     |
|          |  Clip Space        |        |       |
|          |  Textures          |        |       |
|          |  Fonts             |        |       |
|          |  Animation Loop    |        |       |
|          |  Point Light       |        |       |
|          |  UI                |        |  Button primitive     |
|          |  Sound and Music   |        |  SDL_Mixer     |
|          |  Physics           |        |  Box2D     |
|          |  Scripting         |        |  Lua     |


<p>
<a href="http://www.twitch.tv/notch/b/487318324">Making a game from scratch in 48 hours</a>
</p>

<p>
<a href="http://www.octodadgame.com/tech-behind-octodad-dadliest-catch/">Tech 
    Behind Octodad: Dadliest Catch</a>.
</p>

<p>
Overview of <a href="http://caniuse.com/webgl">support for WebGL</a>.
</p>

<p>
<a href="http://open.gl/">OpenGL tutorial for standalone Desktop programs</a>
</p>

<h2>OpenGL Notes</h2>

<p>
Only one vertex buffer can be active at a time.
</p>

<p>
Only one shader program can be active at a time.
</p>

<h2>Graphics Pipeline</h2>

<p>
Graphics systems produce animations by rendering a series of frames.
The pixel information that goes to the screen comes from a block of memory
referred to as the frame buffer.
They use a double buffering approach to ensure that partially updated frame buffers are not rendered.
Without double buffering, unpleasant visual artifacts would appear.
The hardware refreshes the display from a front buffer while applications
write into a back buffer.
After writing to the back buffer completes,
the system swaps the front and back buffers.
</p>

<p>
When your render function is called,
you can affect the state of the back frame buffer before it is swapped with the front buffer.
This swapping will happen after you return from your render function
but before your render function is called again.
</p>

<p>
The OpenGL draw functions that you call in your code
result in a sequence of operations that occur within 
what is referred to as the <em>graphics pipeline<em>
or the <em>rendering pipeline</em>.
The following is my understanding of the process (minus the geometry shader step),
which may be issing something.
</p>

<ul>
<li>Multiple instances of the active vertex shader execute in parallel for the vertex data that you specified.</li>
<li>The vertex shader outputs a coordinate in clip space and possibly other varying data, such as UV coordinates.</li>
<li>Point, line and triangle primitives are assembled with vertices in clip space coordinates.</li>
<li>Primitives that completely lie outside of the box with corners (-1, -1, -1) and (1, 1, 1) are discarded.</li>
<li>The remaining primitives are rasterized into fragments and their corresponding varying variables are computed.</li>
<li>Multiple instances of the active fragment shader execute in parallel for the resulting fragments.</li>
<li>The fragment shader either discards the fragment or outputs an RGBA color value.</li>
<li>If enabled, fragments with the same position are blended.</li>
</ul>

## Node.js Notes

* See [description of Nagle Algorithm, starting at 17:00](http://youtu.be/jsiqvXi3qSA?t=17m1s).
