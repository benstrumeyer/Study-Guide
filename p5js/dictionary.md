# p5.js — Creative Coding Dictionary

> An exhaustive, alphabetically sorted glossary of p5.js terms of art. Each entry is defined plainly in 1–3 sentences with a brief example where it helps clarify usage. Verify precise API details against the [official p5.js reference](https://p5js.org/reference/) as the library evolves.

---

## A

**alpha / transparency**
The fourth component of a color value that controls opacity, ranging from 0 (fully transparent) to 255 in RGB mode (or 0–100 in HSB mode, depending on `colorMode()` settings). Pass it as a fourth argument to `fill()`, `stroke()`, or `background()`: `fill(255, 0, 0, 128)` gives a semi-transparent red.

**amplitude (p5.sound)**
A measure of the loudness of an audio signal at a given moment, typically a value between 0 and 1. The `p5.Amplitude` object (from the p5.sound library) continuously analyzes an audio source and exposes the current level via its `.getLevel()` method, making it easy to drive visuals with sound volume.

**angleMode()**
Sets whether p5.js interprets angle arguments as radians or degrees. Call `angleMode(DEGREES)` or `angleMode(RADIANS)` at the top of `setup()`; the default is radians. Affects functions like `rotate()`, `sin()`, `cos()`, and `atan2()`.

**atan2()**
Returns the angle (in the current `angleMode()`) from the origin to the point `(x, y)`, correctly handling all four quadrants. Commonly used to point one object toward another: `let angle = atan2(target.y - pos.y, target.x - pos.x);`.

---

## B

**background()**
Fills the entire canvas with a single color, effectively clearing whatever was drawn in the previous frame. Calling it at the start of `draw()` creates the classic animation loop; omitting it lets drawing accumulate over time, which is a valid creative technique.

**beginShape() / endShape()**
Mark the start and end of a custom polygon or polyline defined by a series of `vertex()` calls. Pass `CLOSE` to `endShape(CLOSE)` to automatically connect the last vertex back to the first, forming a closed shape. Between the two calls you can also use `curveVertex()` or `bezierVertex()` for curved paths.

**blendMode()**
Controls how new pixels are composited onto existing canvas pixels. Modes such as `ADD`, `MULTIPLY`, `SCREEN`, `DIFFERENCE`, and `OVERLAY` produce different optical effects; `BLEND` is the default (standard alpha compositing). Particularly powerful in generative art for building up luminous or dark textures.

---

## C

**canvas coordinate system**
p5.js uses a 2-D Cartesian system where the **x-axis** runs left to right and the **y-axis** runs top to bottom. The origin `(0, 0)` is at the top-left corner of the canvas; increasing y moves downward, which is the opposite of standard mathematical convention.

**colorMode()**
Switches p5.js between `RGB` (red, green, blue) and `HSB` (hue, saturation, brightness) color interpretation, and optionally rescales the numeric ranges. Example: `colorMode(HSB, 360, 100, 100)` lets you write `fill(120, 80, 90)` for a vivid green using typical HSB values.

**constrain()**
Clamps a number to stay within a given range: `constrain(value, low, high)`. Returns `low` if `value` is below it, `high` if above, otherwise the value itself. Useful for keeping objects within canvas bounds or capping user-driven parameters.

**createCanvas()**
Creates the HTML `<canvas>` element and sets its width and height in pixels. Called once inside `setup()`; the returned `p5.Renderer` object can be used to style or position the canvas. Pass the optional third argument `WEBGL` to switch to 3-D rendering mode.

**createCapture()**
Accesses the device's camera (or microphone) and returns a `p5.Element` wrapping a `<video>` element. The stream can be drawn onto the canvas with `image()` or fed into pixel-manipulation routines for real-time video effects. Requires browser permission and an HTTPS context (or localhost) in most browsers.

**createGraphics()**
Creates an off-screen graphics buffer — essentially a second, invisible canvas — that you can draw onto independently and then render onto the main canvas with `image()`. Useful for caching complex drawings, applying different `blendMode()` layers, or building reusable textures.

**createVector()**
Factory function that returns a new `p5.Vector` object: `let v = createVector(3, -1);`. Equivalent to `new p5.Vector(3, -1)` but more idiomatic inside a p5.js sketch.

---

## D

**deltaTime**
A built-in variable holding the number of milliseconds elapsed since the last call to `draw()`. Multiplying movement values by `deltaTime` (and a speed constant) makes animations frame-rate independent, so they look the same on both a 30 fps and 120 fps display.

**degrees()**
Converts a radian value to degrees: `degrees(PI)` returns `180`. The companion to `radians()`. Useful when you need a human-readable angle for display or math but your sketch is in `RADIANS` mode.

**draw()**
The heart of the animation loop. p5.js calls `draw()` repeatedly, by default targeting 60 frames per second (subject to hardware limits). All dynamic visuals — moving shapes, responding to input — are updated here. Stopping the loop with `noLoop()` freezes the sketch on the last rendered frame.

---

## E

**easing / interpolation**
A technique for smoothing motion by moving a value only a fraction of the remaining distance each frame: `x += (targetX - x) * 0.1`. The result decelerates as it approaches the target, producing a natural "ease-out" feel without any easing library. `lerp()` provides the same idea with an explicit formula.

**ellipse()**
Draws an oval (or circle when width equals height): `ellipse(x, y, w, h)`. The x and y arguments refer to the center by default; change this with `ellipseMode()`. Passing only three arguments uses the third value for both width and height.

**ellipseMode()**
Controls how `ellipse()` (and `arc()`) interprets its positional arguments. `CENTER` (default) treats x/y as the center; `RADIUS` treats w/h as radii rather than diameters; `CORNER` and `CORNERS` mirror the behavior of the same `rectMode()` options.

---

## F

**FFT (Fast Fourier Transform, p5.sound)**
A frequency analysis object from the p5.sound library (`p5.FFT`) that decomposes an audio signal into its constituent frequencies in real time. Calling `.analyze()` returns an array of amplitude values for each frequency bin, enabling visualizations like spectrum bars or waveform displays.

**fill()**
Sets the color used to paint the interior of all subsequently drawn shapes. Accepts RGB values `fill(r, g, b)`, grayscale `fill(v)`, or a CSS color string. Calling `noFill()` makes interiors transparent.

**flow field**
A grid of vectors (or angles) that guide the movement of particles. Each particle samples the vector at its current grid cell to determine where to move next, producing organic, fluid paths. Flow fields are often driven by `noise()` to give smooth, coherent directionality.

**frameCount**
A built-in variable that increments by 1 every time `draw()` is called, starting at 0. Useful as a time variable: `sin(frameCount * 0.05)` produces a smoothly oscillating value. It continues incrementing even while `noLoop()` is active if `redraw()` is called manually.

**frameRate()**
When called with an argument, sets the target frames-per-second: `frameRate(30)`. When called without an argument, returns the current actual frame rate as a float. The browser does not guarantee the exact rate; it is a ceiling, not a contract.

---

## G

**get()**
Reads one or more pixels from the canvas. `get(x, y)` returns a `[r, g, b, a]` array for the pixel at `(x, y)`; `get(x, y, w, h)` returns a `p5.Image` cropped to that region. Relatively slow for pixel-by-pixel access — use `loadPixels()` / `pixels[]` for bulk work.

**global mode**
The default way to write a p5.js sketch: all p5.js functions (`setup`, `draw`, `fill`, etc.) are injected into the global JavaScript scope, so you call them without a namespace prefix. Simple and beginner-friendly but can conflict with other libraries that share the same global names.

---

## H

**HSB color mode**
Hue–Saturation–Brightness, an alternative color model activated with `colorMode(HSB)`. Hue is an angle around the color wheel (0–360 by default), saturation controls vividness (0 = gray, 100 = pure), and brightness controls lightness (0 = black, 100 = full color). Often more intuitive than RGB for cycling through colors or controlling vibrancy independently.

---

## I

**image()**
Draws a `p5.Image`, `p5.Graphics`, or video element onto the canvas: `image(img, x, y)` or `image(img, x, y, w, h)` to resize. The coordinate is the top-left corner by default; use `imageMode(CENTER)` to change that. Must be called after the asset is loaded (use `preload()` for synchronous loading).

**instance mode**
A way to write a p5.js sketch where all p5.js methods belong to a specific object rather than the global scope: `new p5(function(p) { p.setup = function() { … }; });`. Enables multiple independent sketches on one page and avoids global namespace pollution. Slightly more verbose than global mode.

---

## K

**key**
A built-in string variable holding the character of the most recently pressed key, e.g. `'a'`, `'A'`, or `' '` for space. For non-printable keys (arrows, Shift, etc.) check `keyCode` instead.

**keyCode**
A built-in integer variable holding the numeric key code of the most recently pressed key. p5.js provides named constants like `UP_ARROW`, `DOWN_ARROW`, `LEFT_ARROW`, `RIGHT_ARROW`, `ENTER`, `BACKSPACE`, `ESCAPE`, `TAB`, and `SHIFT` for readable comparisons.

**keyPressed()**
A callback function you define that p5.js calls once each time any keyboard key is pressed. Use it alongside `key` and `keyCode` to trigger discrete actions (toggle a mode, spawn an object) rather than continuous input, which is better handled by checking key state in `draw()`.

---

## L

**lerp()**
Linear interpolation between two values: `lerp(start, stop, amount)`. `amount` of 0 returns `start`, 1 returns `stop`, and 0.5 returns the midpoint. Calling `lerp(current, target, 0.1)` each frame produces a classic smooth-follow / easing effect.

**line()**
Draws a straight line segment between two points: `line(x1, y1, x2, y2)`. Its appearance is controlled by `stroke()`, `strokeWeight()`, and `strokeCap()`. `noStroke()` makes lines invisible; `noFill()` has no effect since lines have no interior.

**loadImage()**
Initiates an asynchronous request to load an image file and returns a `p5.Image` object. Because loading is async, you should call it inside `preload()` so p5.js waits for it to finish before running `setup()`. After loading, draw the image with `image()`.

**loadPixels()**
Copies the current canvas pixel data into the `pixels[]` array so you can read or modify it directly. You must call this before accessing `pixels[]`; after making changes, call `updatePixels()` to push them back to the canvas.

**loadSound() (p5.sound)**
Loads an audio file and returns a `p5.SoundFile` object. Like `loadImage()`, it should be called inside `preload()` to ensure the file is ready before `setup()` runs. The returned object exposes methods like `.play()`, `.stop()`, `.loop()`, and `.setVolume()`.

**loop() / noLoop() / redraw()**
`noLoop()` halts the automatic repeated calling of `draw()`, freezing the sketch. `loop()` resumes it. `redraw()` triggers exactly one additional call to `draw()` while the loop is stopped — useful for rendering on demand (e.g., redraw only when the user clicks).

**L-systems (Lindenmayer systems)**
A formal grammar that describes branching, recursive structures by iteratively applying string-rewriting rules. In creative coding, the resulting string is interpreted as turtle-graphics commands (e.g., `F` = draw forward, `+` = turn right) to generate plant-like or fractal shapes. p5.js has no built-in L-system support, but they are straightforward to implement from scratch.

---

## M

**map()**
Re-maps a number from one numeric range to another: `map(value, inMin, inMax, outMin, outMax)`. Example: `map(mouseX, 0, width, 0, 255)` converts the mouse's horizontal position into a color value. An optional fifth argument clamps the result to the output range.

**mousePressed()**
A callback function you define that p5.js calls once each time a mouse button is pressed. Useful for discrete actions. For detecting continuous held-down state inside `draw()`, check the built-in boolean `mouseIsPressed`.

**mouseDragged()**
A callback that fires repeatedly as the mouse moves while a button is held down. Commonly used for freehand drawing tools or dragging objects.

**mouseX / mouseY**
Built-in variables that always hold the current horizontal and vertical position of the mouse cursor relative to the canvas, in pixels. Updated every frame. `pmouseX` and `pmouseY` hold the values from the previous frame, enabling velocity-based effects.

---

## N

**noise() (Perlin noise)**
Returns a smoothly varying pseudo-random value based on Ken Perlin's noise algorithm. Unlike `random()`, nearby inputs produce similar outputs, giving a natural, organic quality. `noise(x)` is 1-D; `noise(x, y)` is 2-D (good for terrain); `noise(x, y, z)` is 3-D. Values always fall between 0 and 1.

**noiseSeed()**
Sets the seed for the Perlin noise function so that `noise()` produces the same sequence of values on every run. Like `randomSeed()` for `random()`, this is essential for reproducible generative art.

**noFill()**
Disables the interior fill of subsequently drawn shapes, making them transparent inside. Shapes will still show their stroke (outline) unless `noStroke()` is also called.

**noLoop()**
See **loop() / noLoop() / redraw()**.

**noStroke()**
Disables the outline drawn around subsequently drawn shapes and lines. Often paired with `fill()` for solid, borderless shapes.

---

## O

**object-oriented sketch structure**
Organizing a sketch so that entities (particles, agents, buttons) are encapsulated in JavaScript classes with their own `update()` and `display()` methods. `draw()` then iterates over an array of instances, keeping each entity's logic self-contained and the main loop clean.

**origin (top-left)**
The default `(0, 0)` point of the canvas coordinate system, located at the top-left corner of the canvas. All drawing coordinates are measured from this point rightward (x) and downward (y), unless shifted by `translate()`.

---

## P

**particle system**
A pattern where many small, independent objects (particles) each maintain their own position, velocity, acceleration, and lifespan, and are updated and drawn every frame. Particles are typically spawned, aged, and removed from an array, producing effects like fire, smoke, sparks, or rain.

**PI / TWO_PI**
Built-in numeric constants. `PI` is π ≈ 3.14159; `TWO_PI` is 2π ≈ 6.28318, representing a full rotation in radians. Also available: `HALF_PI` (π/2) and `QUARTER_PI` (π/4).

**pixel density / pixelDensity()**
On high-DPI ("retina") screens, one CSS pixel maps to multiple physical pixels. `pixelDensity()` returns this ratio; calling `pixelDensity(1)` forces a 1:1 mapping for consistent, non-upscaled output. When using `loadPixels()`, the `pixels[]` array is sized by `width * height * pixelDensity() * pixelDensity() * 4`.

**pixels[]**
A flat `Uint8ClampedArray` of raw RGBA pixel data for the entire canvas, exposed after calling `loadPixels()`. Each pixel occupies four consecutive values: `[r, g, b, a]`. The index for pixel `(x, y)` is `(y * width + x) * 4 * pixelDensity()^2` (accounting for pixel density). Write changes then call `updatePixels()`.

**p5.sound**
An official add-on library (loaded separately from p5.js) that provides audio loading, playback, synthesis, and analysis. Key classes include `p5.SoundFile`, `p5.Oscillator`, `p5.Amplitude`, and `p5.FFT`. Check the p5.sound reference for the current API, as it evolves independently from core p5.js.

**p5.Vector**
A class representing a 2-D or 3-D vector, with properties `x`, `y`, and optionally `z`. Provides methods for common vector math (add, subtract, multiply, divide, normalize, magnitude, dot product, cross product, distance, linear interpolation, and more). Vectors are the foundation of physics-based and agent-based sketches.

**pop() / push()**
`push()` saves the current drawing state (transform matrix, fill, stroke, colorMode, etc.) onto a stack. `pop()` restores the most recently saved state. They must be called in matched pairs. Used to apply temporary transformations to one object without affecting the rest of the scene.

**preload()**
A lifecycle function called once before `setup()`. p5.js pauses execution of `setup()` until all asset-loading calls made inside `preload()` (`loadImage()`, `loadSound()`, `loadJSON()`, etc.) have completed. This avoids drawing with undefined assets.

---

## R

**radians()**
Converts a degree value to radians: `radians(180)` returns `PI`. The companion to `degrees()`. Most p5.js trigonometric and rotation functions expect radians by default.

**random()**
Returns a pseudo-random floating-point number. `random()` gives a value in [0, 1); `random(max)` gives [0, max); `random(min, max)` gives [min, max). You can also pass an array and `random()` will return a random element. Results are not reproducible across runs unless `randomSeed()` is called first.

**randomGaussian()**
Returns a random number drawn from a Gaussian (normal) distribution. The optional arguments set the mean and standard deviation; defaults are mean 0, SD 1. Produces clustering around the mean rather than uniform spread, useful for natural-looking variation.

**randomSeed()**
Sets the seed for the `random()` and `randomGaussian()` functions, ensuring the same sequence of values is produced on every run. Invaluable for debugging generative work or making reproducible art.

**recursion / fractals**
Recursion is a programming pattern where a function calls itself with a simpler or smaller input. In creative coding, recursive functions naturally produce fractal patterns (Koch snowflake, Sierpinski triangle, recursive trees) because each branch repeats the same structure at a smaller scale. Always include a base case to stop the recursion.

**rect()**
Draws a rectangle: `rect(x, y, w, h)`. By default x/y is the top-left corner (change with `rectMode()`). Optionally pass corner radii as additional arguments to draw rounded rectangles.

**rectMode()**
Controls how `rect()` interprets its arguments. `CORNER` (default) treats x/y as the top-left; `CENTER` treats x/y as the center; `CORNERS` treats the four arguments as two opposing corners; `RADIUS` treats w/h as half-widths/heights from the center.

**redraw()**
See **loop() / noLoop() / redraw()**.

**RGB color mode**
The default color model in p5.js, representing colors as mixtures of red, green, and blue channels, each ranging from 0 to 255. A fourth alpha channel (also 0–255 by default) controls transparency. Switch to HSB with `colorMode(HSB)`.

**rotate()**
Rotates the coordinate system by the given angle around the current origin. In `RADIANS` mode, `rotate(PI/4)` tilts 45°. Because it rotates the whole coordinate system, combine it with `translate()` and `push()`/`pop()` to rotate an individual object around its own center.

---

## S

**saveCanvas()**
Downloads the current canvas as an image file (PNG by default, or JPEG). `saveCanvas('myArt', 'png')` saves a file named `myArt.png`. Calling it inside `keyPressed()` is a common pattern for on-demand export.

**saveGif()**
Captures a specified number of frames from the sketch and assembles them into an animated GIF file. The function signature and options may vary across versions; check current docs. Encoding can be slow for large canvases or long durations.

**scale()**
Scales the coordinate system by a factor: `scale(2)` doubles all sizes; `scale(0.5)` halves them. You can pass separate x and y factors: `scale(2, 1)` stretches horizontally without affecting vertical size. Like all transforms, it affects everything drawn afterward until `pop()` restores the previous state.

**set()**
Sets the color of a single pixel at `(x, y)` without needing the full `loadPixels()` / `pixels[]` / `updatePixels()` workflow. Convenient for occasional single-pixel writes but noticeably slower than bulk pixel access for large operations.

**setup()**
A lifecycle function called exactly once when the sketch starts. Used to configure the canvas (`createCanvas()`), set global drawing parameters, and initialize variables. p5.js calls `setup()` before the first call to `draw()`.

**sin() / cos()**
Standard trigonometric functions that operate in the current `angleMode()`. Return values range from -1 to 1. Commonly combined to produce circular motion: `x = cx + r * cos(angle); y = cy + r * sin(angle);`.

**state machine**
A design pattern where a sketch (or object) can be in one of a finite set of named states (e.g., `'idle'`, `'running'`, `'dead'`), with defined rules for transitioning between them. Implemented in p5.js via a variable holding the current state and `if`/`switch` logic in `draw()`.

**stroke()**
Sets the color of lines, points, and shape outlines drawn afterward. Accepts the same arguments as `fill()`. Call `noStroke()` to remove outlines entirely.

---

## T

**tint()**
Applies a color tint to images drawn with `image()`. `tint(255, 0, 0)` gives images a red cast; `tint(255, 150)` makes them semi-transparent without changing hue. Call `noTint()` to remove the tint.

**touches[]**
An array of active touch points on a touch-screen device, each with `.x`, `.y`, `.winX`, `.winY`, and `.id` properties. Updated every frame; you can iterate over it to handle multi-touch input. On non-touch devices the array is empty.

**transform matrix stack**
The internal data structure that stores the cumulative sequence of `translate()`, `rotate()`, and `scale()` operations. `push()` pushes a copy of the current matrix onto the stack; `pop()` restores the previous one. This allows hierarchical, nested coordinate transforms (e.g., a planet orbiting a sun, with a moon orbiting the planet).

**translate()**
Moves the origin of the coordinate system to a new point: `translate(x, y)`. All subsequent drawing is offset by that amount. Combine with `rotate()` inside a `push()`/`pop()` pair to draw shapes that rotate around their own center rather than the canvas origin.

**TWO_PI**
See **PI / TWO_PI**.

---

## U

**updatePixels()**
Writes the modified `pixels[]` array back to the canvas after you have made changes via direct pixel manipulation. Must be called after `loadPixels()` and any edits to `pixels[]`, or your changes will not appear.

---

## V

**vector add / mult / normalize / mag**
Core `p5.Vector` operations. `.add(v)` adds another vector component-wise. `.mult(scalar)` scales all components. `.normalize()` scales the vector to unit length (magnitude 1) while preserving direction. `.mag()` returns the vector's current magnitude (length). Static versions (`p5.Vector.add(a, b)`) return new vectors without mutating the originals.

**vertex()**
Specifies a single point in a custom shape being defined between `beginShape()` and `endShape()`. Each `vertex(x, y)` call adds one corner or waypoint. Use `curveVertex()` for Catmull-Rom curves or `bezierVertex()` for cubic Bézier curves within the same shape.

---

## W

**WEBGL mode**
Activated by passing `WEBGL` as the third argument to `createCanvas()`. Switches the renderer from 2-D Canvas API to WebGL, enabling 3-D geometry, lighting, shaders, and `p5.Geometry`. In WEBGL mode the coordinate origin moves to the center of the canvas and the z-axis points toward the viewer.

---

## Z

**z-axis (WEBGL)**
The depth axis in 3-D space, perpendicular to the screen. In p5.js WEBGL mode, positive z values move objects toward the viewer; negative z values move them away. Functions like `translate(x, y, z)`, `box()`, `sphere()`, and `camera()` become available in this mode.

---

*Last updated: 2026-06-13. Always cross-reference with the [p5.js official reference](https://p5js.org/reference/) for the most current signatures and behavior.*
