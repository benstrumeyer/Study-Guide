P5js. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/high-level-lesson.md)
5. [Setup Draw Loop And Canvas](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/lessons/L01-setup-draw-loop-and-canvas.md)
6. [Coordinates Shapes And Color](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/lessons/L02-coordinates-shapes-and-color.md)
7. [Variables Motion And Frame State](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/lessons/L03-variables-motion-and-frame-state.md)
8. [Interaction Mouse Keyboard Touch](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/lessons/L04-interaction-mouse-keyboard-touch.md)
9. [Transforms Push Pop Matrix](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/lessons/L05-transforms-push-pop-matrix.md)
10. [Vectors And Particle Systems](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/lessons/L06-vectors-and-particle-systems.md)
11. [Math For Motion Trig Noise Easing](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/lessons/L07-math-for-motion-trig-noise-easing.md)
12. [Images Pixels And Offscreen Buffers](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/lessons/L08-images-pixels-and-offscreen-buffers.md)
13. [Generative Systems Media And Export](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/lessons/L09-generative-systems-media-and-export.md)
14. [Performance Architecture And Scaling A Sketch](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/lessons/L10-performance-architecture-and-scaling-a-sketch.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/p5js/dictionary.md)


Part 1. Index.

p5.js, Creative Coding.
From "I drew a circle" to "I build interactive generative art and creative tools."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: setup draw loop and canvas
L02: coordinates shapes and color
L03: variables motion and frame state
L04: interaction mouse keyboard touch
L05: transforms push pop matrix
L06: vectors and particle systems
L07: math for motion trig noise easing
L08: images pixels and offscreen buffers
L09: generative systems media and export
L10: performance architecture and scaling a sketch


Part 2. Rubric.

p5.js, Creative Coding: 1, 10 Self Assessment Rubric.

p5.js is a JavaScript library that treats the browser canvas as a sketchbook. It has a gentle on ramp, you can draw a circle in five lines, but a long tail that reaches generative art, audio reactivity, image processing, and real time 3D. Use this rubric honestly. Each level describes a concrete thing you can do, not just a concept you recognize. If you can do most of the things listed at a level, that is roughly where you are.
Accuracy note: p5.js evolves; check the official docs at p5js.org/reference for current API details, version numbers, and any breaking changes not reflected here.


Part 3. Concepts.

p5.js, Creative Coding: CONCEPTS Ladder.

p5.js is a JavaScript library that makes the canvas feel like a sketchbook: you describe what to draw, and the library handles the browser plumbing. It grew out of Processing and shares the same core philosophy, lower the floor so artists, designers, and beginners can write visual code without fighting the DOM. These ten rungs trace a deliberate path from "what even is a sketch" to "how do I ship a performant, architecturally sound generative piece." Work each rung until the handle feels automatic before climbing; the concepts compound.
Beginner The Canvas and the Two Functions That Run It.

Cluster: What a sketch is, createCanvas, the one time setup function, the per frame draw loop, background as a clear, and the mental model that draw repaints roughly 60 times a second. How to run a sketch in the p5 web editor or locally via a minimal index.html that loads p5.min.js.

Handle: Ship a sketch where setup creates an 800 no 600 canvas with a chosen background color and draw redraws a single shape every frame. Prove you understand the loop by toggling background between setup and draw and observing the difference between a clean repaint and an accumulating trail.
Beginner Coordinates, Shapes, and Color.

Cluster: The top left origin and y grows down coordinate system; primitive shapes, rect, ellipse, line, triangle, point, arc; rectMode and ellipseMode; fill, stroke, noFill, noStroke, strokeWeight; RGB color and alpha channels. Drawing order as the painter's algorithm: later calls paint over earlier ones.

Handle: Compose a static scene (a house, a face, a flag, your choice) from at least six primitives with deliberate fill, stroke, and alpha values, placing every shape by hand computed coordinates, no randomness, no variables yet. The goal is fluency with the coordinate system and color model.
Novice Variables, Motion, and Frame to Frame State.

Cluster: Global variables that persist across frames, frameCount, incrementing a position each frame, wrapping and bouncing at canvas edges, map and constrain to rescale value ranges, and the difference between a value computed once (in setup) versus recomputed every frame (in draw). Introduction to frameRate and deltaTime for frame rate independent motion.

Handle: Animate a shape that moves across the canvas and bounces off all four walls, with speed controlled by a variable. Then make the motion frame rate independent using deltaTime so the behavior looks identical at 30 fps and 60 fps, the essential discipline before any real animation work.
Novice Interaction: Mouse, Keyboard, and Touch.

Cluster: System variables mouseX, mouseY, pmouseX, pmouseY; event functions mousePressed, mouseDragged, mouseReleased; keyPressed and keyReleased with the key and keyCode globals; the array for mobile; using interaction state to drive drawing and toggle boolean flags.

Handle: Build a small drawing tool, drag to paint a continuous line using pmouseX/pmouseY for smooth strokes, press number keys to switch brush color, press a dedicated key to clear the canvas, and confirm it responds to touch on a mobile device. This rung is complete when interaction feels reactive, not laggy or glitchy.
Intermediate Transforms and the Matrix Stack.

Cluster: translate, rotate, and scale operating on the coordinate system rather than on individual shapes; the order matters nature of chained transforms; push and pop to save and restore the matrix state; angleMode and the radians/degrees distinction; building reusable shape drawing functions that draw at the origin and are positioned entirely by transforms rather than manual coordinate math.

Handle: Draw a clock or a rotating solar system where each hand or planet is a dedicated function that draws at. Position and orient it entirely with translate and rotate inside matched push/pop pairs, no manual trig coordinate math allowed. This forces the transform mental model to click.
Intermediate Vectors and Particle Systems.

Cluster: p5.Vector and createVector; position, velocity, and acceleration as vectors; vector methods, add, mult, normalize, setMag, limit; modeling forces like gravity, wind, and friction by accumulating acceleration; arrays of objects; building a Particle class with update and display methods; spawning new particles and culling dead ones each frame.

Handle: Build a particle system where an emitter continuously spawns particles with randomized velocity vectors, gravity pulls them downward, alpha fades as they age, and dead particles are removed from the array. Sustain hundreds of live particles smoothly, this rung is complete when the array management and force model feel mechanical and reliable.
Advanced The Motion Toolkit: Trig, Noise, and Easing.

Cluster: sin and cos for oscillation and circular motion; atan2 for pointing a shape toward a target; Perlin noise for smooth organic randomness versus the jitter of random; noiseSeed and randomSeed for reproducibility; lerp and custom easing functions for smooth interpolation; mapping noise values to position, color, size, and angle fields.

Handle: Create a flow field, sample 2D Perlin noise across a grid to produce an angle at each cell, then push particles along those angles to render flowing organic line art. The sketch must re seed reproducibly (same seed becomes same output), cementing the noise and seed mental model.
Advanced Images, Pixels, and Offscreen Buffers.

Cluster: preload / loadImage / image; tint and blendMode; direct pixel access via loadPixels, the array, and updatePixels, understanding the RGBA per pixel flat layout; get and set; sampling an image to drive generative drawing (mosaic, ASCII art, pointillism); createGraphics offscreen buffers for compositing and caching expensive renders.

Handle: Build an image reinterpreter, load a photo, read its pixels, and re render it as a grid of shapes whose size and color are sampled from the source pixels, compositing the result onto a createGraphics buffer before drawing it to screen. Verify the approach docs say is current before relying on any specific pixel access API.
Expert Generative Systems, Sound, Video, and Export.

Cluster: Procedural techniques, recursion and fractals, L systems, grids and tiling, randomized rule sets, for whole composition generation; p5.sound for amplitude/FFT driven audio reactivity; createCapture for webcam and video input; WEBGL mode basics for 3D rendering; exporting work via saveCanvas / saveGif and seedable reproducibility for iteration. Check current p5.sound docs for the correct CDN or npm import path, as the add on has its own release cycle.

Handle: Build one audio or webcam reactive generative piece using a procedural system (for example, a recursive tree or L system whose growth responds to FFT frequency bands or video brightness), then export a reproducible still and a short clip. The handle is complete when the generative rule set and the reactive input are genuinely coupled, not just cosmetically linked.
Master Performance and Architecting a Large Sketch.

Cluster: Profiling and frame budget; minimizing per frame allocation and pixel array churn; caching expensive draws to createGraphics; instance mode versus global mode for embedding multiple independent sketches on one page; structuring large sketches with classes, modules, and a state machine; managing assets, scenes, and a tunable parameter panel; knowing when WEBGL/shaders or a different tool is the right answer.

Handle: Refactor a sprawling single file sketch into instance mode with a scene/state machine architecture and an on screen parameter panel, then profile it (browser DevTools Performance tab) and optimize until it holds target frame rate under heavy load. Document the before and after frame budget, the measurement discipline is the point, not the specific numbers.


Part 4. High Level Lesson.

p5.js, Creative Coding: The Complete Ladder in One Lesson.

p5.js is a JavaScript library that turns the browser canvas into a sketchbook: you describe what to draw, and the library handles the browser plumbing. It grew out of Processing and shares the same philosophy, lower the floor so artists, designers, and beginners can write visual code without fighting the DOM. This lesson walks the full ten level arc: from "what even is a sketch" to shipping a performant, architecturally sound generative piece with audio/video reactivity, image processing, and real time export. By the end you will be able to build an animated, interactive, physically simulated, organically textured, media reactive generative artwork, and know how to keep it fast and well organized as it grows.

How to use this lesson: Read it top to bottom once for the map, then treat it as a reference to revisit per level. Each level builds on the vocabulary and idioms of the ones before it, level 5's transforms are used constantly from level 6 onward, level 6's vectors reappear in levels 7, 10, and so on. Ask me questions aloud as we go; I can go deeper on any mechanism, work through a pitfall, or quiz you on a level before you move to the next.

The 10 Level Map.

Level 1, The Canvas and the Two Functions That Run It.

Capability: Create a sketch from scratch: call createCanvas in setup to size the canvas, call background at the top of draw to clear it each frame, and explain why draw runs 60 times per second while setup runs once. Open the p5 web editor or wire up a local index.html loading p5.min.js.

Cluster: createCanvas; the one time setup function; the per frame draw loop; background as a clear; the mental model that draw repaints 60 times/sec; running a sketch via the p5 web editor or a minimal local index.html.

Teaching.

The whole mental model fits in three sentences. setup runs exactly once, at the start, use it to initialize things. draw runs over and over, targeting the display's refresh rate (commonly 60 fps), use it to update and repaint. background called inside draw wipes the previous frame clean before you draw the new one; called only in setup (or omitted), it clears just once and every subsequent frame's drawing layers on top of the last, producing an accumulating trail.

Under the hood, when your sketch loads, p5 registers a requestAnimationFrame callback with the browser. The browser invokes this callback before each screen repaint, and p5 calls your draw function inside it. Your canvas, created by, is a literal pixel buffer with no concept of layers or objects; when you draw a shape you are just writing pixel values, and those values persist until something overwrites them. That is precisely why background matters: it is a bulk overwrite of every pixel. Two built in globals ride along with the loop: frameCount, an integer that increments by 1 every time draw runs (frame 1 is the first execution), and frameRate, which with no argument returns the currently measured fps and with a numeric argument requests, but does not guarantee, a target fps.

The coordinate space is worth planting early even though Level 2 goes deep on it: origin is the top left corner, x increases rightward, y increases downward, the opposite of the math class Cartesian plane, a convention canvas systems inherited from how CRTs painted a screen.

You can also stop the loop entirely: noLoop halts repeated calls to draw, freezing the sketch on its last frame; loop resumes it; redraw triggers exactly one additional draw call while stopped, useful for "draw on demand" sketches.

Running a sketch takes one of two paths. The p5 web editor (editor.p5js.org) opens with a working skeleton, runs on Play, and auto saves with Ctrl/Cmd+S. Locally, you write an index.html that loads p5.min.js via tag and a sibling sketch.js with your code, then serve the folder (not open the file directly, access breaks some browser features) with something like or VS Code's Live Server.

Prove it: Ship a sketch where setup creates an 800 no 600 canvas with a chosen background color and draw redraws a single shape every frame. Prove you understand the loop by toggling background between setup and draw and observing the difference between a clean repaint and an accumulating trail.

Level 2, Coordinates, Shapes, and Color.

Capability: Place shapes precisely using the top left origin, y grows down coordinate system; draw with rect, ellipse, line, triangle, point, arc; switch anchor conventions with rectMode/ellipseMode; control appearance with fill/stroke/noFill/noStroke/strokeWeight; specify RGB(A) color; and understand that later drawn shapes paint over earlier ones.

Cluster: Top left origin, y grows down; primitive shapes (rect, ellipse, line, triangle, point, arc); rectMode/ellipseMode; fill/stroke/noFill/noStroke/strokeWeight; RGB color and alpha; painter's algorithm.

Teaching.

Lock in the axis convention once and for all: origin is top left, x grows right, y grows down. On a 400 no 400 canvas, the center is and the bottom left corner is, not.

Every primitive has its own anchor convention, and the mismatch between them is the single most common early confusion. anchors its top left corner at by default. anchors its center at by default. is ellipse's center anchored, single diameter cousin., and take raw vertex coordinates with no single anchor. draws a single pixel scale dot. draws a slice of an ellipse's boundary, sweeping clockwise (because y grows down) from start to stop in radians (or degrees under ); an optional mode argument (CHORD, PIE) controls how the endpoints close.

You can override anchor defaults with and, sticky state that persists until changed, so a common bug is leaving a mode switched after you meant it to be temporary.

Two independent visual attributes govern every shape: fill (interior color, set with fill, disabled with noFill) and stroke (outline color, set with stroke, disabled with noStroke, thickness via strokeWeight). Colors take RGB with each channel 0, 255, grayscale, RGBA where alpha 0 is fully transparent and 255 fully opaque, hex strings, or CSS strings. switches to hue saturation brightness, often more intuitive for "a warm orange" than computing exact RGB. Crucially, fill/stroke/strokeWeight are global state, once set, every subsequent shape uses that state until you change it again, which is both a convenience (draw ten shapes the same color without repeating the call) and a bug source (a shape you expected to be red inherits an earlier color because you forgot to reset it).

The painter's algorithm is the entire layering model: there is no z index, no scene graph, no deferred rendering. Whatever you draw first in code is on the bottom; whatever you draw last is on top. A door drawn after the wall appears in front of it; there is no other mechanism. This means you should mentally list your scene back to front before writing a line, background, then large shapes, then details, and the order of your draw calls literally is the visual depth order.

Alpha stacks with the painter's algorithm the way watercolor washes do: a semi transparent shape painted over another lets the lower shape bleed through. One asymmetry to remember: background ignores alpha for full canvas overlay effects, clears to opaque black, not a translucent veil. To get a translucent overlay you draw a full canvas rect with an alpha fill instead.

Prove it: Compose a static scene (a house, a face, a flag, your choice) from at least six primitives with deliberate fill, stroke, and alpha values, placing every shape by hand computed coordinates, no randomness, no variables yet.

Level 3, Variables, Motion, and Frame to Frame State.

Capability: Maintain global variables that survive across frames to produce motion; use frameCount for time based behavior; use map to rescale ranges and constrain to clamp; understand the difference between a value computed once versus recomputed every frame; use frameRate/deltaTime for frame rate independent motion.

Cluster: Global variables persisting across frames; frameCount; incrementing position each frame; wrapping/bouncing at edges; map and constrain; value computed once (setup) vs. recomputed every frame (draw); frameRate; deltaTime.

Teaching.

Animation is memory. A JavaScript variable declared with let inside draw is born and destroyed every single call, it has no memory of the previous frame, so inside draw always draws at x=2, never accumulating. A variable declared at the sketch's global scope (outside every function) persists for the program's whole life; setup and draw can both read and mutate it, and because nothing destroys it between calls, it threads state across frames. That persistence is the entire mechanism of animation: globally, then inside draw, produces a value that grows frame over frame, and drawing a shape at that x produces visible motion.

A thing that bounces needs to remember not just position but direction, hence velocity as a second variable (vx, vy), applied to position each frame  and negated on collision. The idiom to memorize is update then draw: mutate state first, then render using the updated values, reversing the order introduces a one frame visual lag. For a wall bounce, check after updating position, and clamp position to the boundary at the same time you flip velocity, without the clamp, a fast moving object can overshoot the wall in a single frame and oscillate or tunnel through (tunneling).

frameCount increments by 1 every draw call and is useful for triggering periodic events ( fires once per second at 60fps) or driving expressions like. But frameCount counts frames, not time, at 30fps, frame 60 arrives after 2 real seconds; at 60fps, after 1. For real elapsed time, use an accumulator.

frameRate has two meanings: called with no argument it returns the current measured fps (useful for on screen debug display); called with a number  it sets a target the browser makes a best effort toward but cannot guarantee.

deltaTime is p5's built in, in milliseconds, holding the elapsed time since the previous frame started, roughly 16.67ms at steady 60fps, 33.33ms at 30fps. The core motion problem it solves: if you move an object a fixed pixels per frame, it covers different real world distance per second depending on the actual frame rate the browser achieves, a slow machine's animation crawls. The fix is to express speed in pixels per millisecond and multiply by deltaTime each frame. At 60fps this yields 3px/frame; at 30fps, 6px/frame, different per frame steps, identical per second distance. This is frame rate independence, and the mental shift required is thinking in px/ms rather than px/frame (typical comfortable values run roughly 0.1, 0.5 for a few hundred pixel canvas).

linearly rescales a number from one range to another, turns cursor position into a color value. A sixth boolean argument clamps the output to the destination range; without it, out of domain inputs produce out of range outputs (p5 does not clamp by default). clamps a number to, returning the boundary if exceeded, commonly used to keep a computed position on canvas or a speed non negative.

Prove it: Animate a shape that moves across the canvas and bounces off all four walls, with speed controlled by a variable. Then make the motion frame rate independent using deltaTime so the behavior looks identical at 30 fps and 60 fps.

Level 4, Interaction: Mouse, Keyboard, and Touch.

Capability: Read mouseX/mouseY/pmouseX/pmouseY for cursor tracking and drag direction; wire up mousePressed/mouseDragged/mouseReleased/keyPressed/keyReleased; branch on key/keyCode; build a persistent drawing tool; toggle sketch state from keyboard; be aware of for mobile.

Cluster: System variables mouseX, mouseY, pmouseX, pmouseY; event functions mousePressed, mouseDragged, mouseReleased; keyPressed/keyReleased with key/keyCode; using interaction state to drive drawing and toggle flags.

Teaching.

The whole lesson hinges on one distinction: continuous polling versus discrete events. Continuous values vary smoothly frame to frame, you just read a system variable inside draw whenever you need it; there's no event, just current data p5 keeps updated. Mouse position is the canonical example. Discrete events happen once, a click, a key going down, and p5 calls a specific callback function you define at the moment it occurs; you never poll for these, you just define the function and let p5 invoke it.

The continuous system variables: mouseX/mouseY (current cursor position in canvas pixels, updated every frame), pmouseX/pmouseY (position from the previous frame, essential for drawing a line between last and current position to produce a smooth stroke rather than gapped dots at fast mouse speed), mouseIsPressed (boolean, true while any button is held, for polling continuous press state inside draw), mouseButton (LEFT/RIGHT/CENTER), keyIsPressed, key (string of the most recent character, shift/locale sensitive, unreliable for non printables), keyCode (numeric code, with named constants like UP ARROW, ENTER, ESCAPE, SHIFT, always prefer this for special keys).

The discrete event functions p5 looks for and calls automatically, if defined: mousePressed, mouseReleased, mouseDragged (fires repeatedly while a button is held and the mouse moves), mouseMoved (fires on move with no button held), mouseClicked (full press release cycle), keyPressed, keyReleased, keyTyped, and the touch trio touchStarted/touchMoved/touchEnded.

is an array of active touch points on mobile, each with, empty on desktop. p5 often maps the first touch onto mouseX/mouseY on mobile browsers, but this mapping isn't guaranteed everywhere, so production grade touch handling should read directly. Returning false from a touch handler makes p5 call, suppressing the browser's default scroll/zoom gesture, essential whenever your sketch owns the full viewport, or the page will lurch around under the user's finger.

The architectural discipline that makes all of this maintainable: event functions update state; draw draws. Putting drawing code inside an event handler means you get one mark per discrete event instead of a smooth per frame stroke, and you lose control over draw ordering relative to draw's own execution. The correct pattern declares a state variable (isDrawing, brushColor) at global scope, mutates it inside the event callback, and reads it inside draw to decide what to render. This is also why the standard drawing tool skeleton omits background from draw entirely, calling it every frame would erase all painted marks; instead the canvas is a persistent accumulating surface, cleared only by an explicit action (pressing 'c').

One subtlety: at the very start of a stroke, pmouseX/pmouseY may hold a stale position from before the click (e.g., where the cursor was hovering), producing a spurious long line to the first painted point. The fix is to capture your own "last position" inside mousePressed rather than relying on pmouseX for the very first segment.

Because resizeCanvas blanks pixel content (a browser constraint, not a p5 quirk), a windowResized handler that needs to preserve drawing should call get to snapshot the canvas as a p5.Image before resizing, then image it back afterward.

Prove it: Build a small drawing tool, drag to paint a continuous line using pmouseX/pmouseY, press number keys to switch brush color, press a dedicated key to clear the canvas, and confirm it responds to touch on a mobile device.

Level 5, Transforms and the Matrix Stack.

Capability: Think of translate/rotate/scale as operating on the coordinate system, not individual shapes, with order mattering; use push/pop to scope transforms; write origin drawing, transform positioned shape functions for clean reuse; switch angle units with angleMode.

Cluster: translate, rotate, scale on the coordinate system; order matters chaining; push/pop; angleMode and radians/degrees; reusable origin drawing shape functions positioned entirely by transforms.

Teaching.

The reframe that makes everything downstream click: translate, rotate, and scale do not move your shapes, they move the coordinate system itself. Every shape you draw is placed at whatever currently is; the transforms determine where that happens to land on screen. Concretely, computing a clock hand's tip position by hand requires simultaneously juggling center coordinates, hand length, and an angle in trig formulas every frame. With transforms, you translate the origin to the clock's center, rotate by the hand's angle, and then draw a simple vertical line from, position, orientation, and shape become independent, composable lines of code.

Underneath this is the current transformation matrix (CTM), a hidden 3 no 3 matrix p5 multiplies every drawn coordinate by before placing it on screen. At the start of draw the CTM is identity: origin at top left, one unit = one pixel. multiplies in a shift; multiplies in a rotation; multiplies in a scale. These multiplications accumulate relative to whatever the CTM currently is, which is exactly why order matters: and produce completely different results, because the second transform in each pair operates in the coordinate system the first transform already produced. The rule of thumb for placing an object at a fixed world position and then spinning it in place: translate first, then rotate, then scale. Rotating first and translating second moves along the rotated axes, which is sometimes desirable (sliding along a local axis) but usually surprising.

A single global CTM would corrupt everything drawn after any transforming function ran, so p5 gives you the matrix stack. push snapshots the current CTM and current style state (fill, stroke, strokeWeight, etc.) onto a stack; pop discards the current state and restores the most recent snapshot. Think of it as "bookmark here, do stuff, jump back to the bookmark", everything you drew stays visible, only the CTM and style rewind. The stack nests arbitrarily: a push/pop inside another push/pop lets an inner object's position be defined relative to an outer object's already transformed local space, this is how hierarchical motion works (a moon orbiting a planet that orbits a sun; a wheel spinning inside a car body that drives along a road).

The workflow: identify the object's natural origin (a clock hand pivots at the clock center; draw as if is the pivot); write a drawing function that assumes is that origin and takes no absolute world coordinates; wrap every call site in a matched push/pop; inside, apply translate then rotate then scale; verify every push has exactly one pop.

(called once in setup, default is RADIANS) switches how rotate, sin, cos, and atan2 interpret angle arguments. Mixing modes mid sketch without resetting is a classic bug source; prefer picking one mode for the whole sketch, or converting explicitly with radians/degrees rather than switching modes back and forth.

Common pitfalls: forgetting pop causes a transform leak where subsequent frames' shapes drift, spin, or shrink because the CTM never rewound; calling rotate inside draw without a surrounding push/pop causes rotation to compound every frame (p5 does not reset the CTM automatically between frames) rather than rotating by the intended fixed amount; doubles stroke weight along with everything else, so a set before a renders 4px wide, set/adjust strokeWeight with the scale factor in mind.

Prove it: Draw a clock or a rotating solar system where each hand or planet is a dedicated function that draws at, positioned and oriented entirely with translate and rotate inside matched push/pop pairs, no manual trig coordinate math allowed.

Level 6, Vectors and Particle Systems.

Capability: Use p5.Vector/createVector for position, velocity, acceleration; apply add/mult/normalize/setMag/limit to simulate forces (gravity, wind, friction); maintain an array of particle objects each with update/display; spawn and cull to control memory and density.

Cluster: p5.Vector, createVector; position/velocity/acceleration as vectors; vector methods (add, mult, normalize, setMag, limit); modeling forces by accumulating acceleration; arrays of objects; a Particle class with update/display; spawning and culling each frame.

Teaching.

A vector bundles direction and magnitude into one value, think of it as an arrow, not a coordinate pair. Adding two vectors places the second arrow's tail at the first's tip; multiplying by a scalar stretches or shrinks without changing direction. is the idiomatic sketch level constructor for p5.Vector. The payoff over separate x/y/vx/vy variables becomes obvious the moment you have more than a couple of moving things: is the entire per frame movement update, for one particle or a thousand, because you just loop the array.

The kinematic update loop mirrors classical point mechanics: acceleration becomes velocity becomes position. Each frame: apply forces to acceleration, add acceleration to velocity, add velocity to position, then reset acceleration to zero so forces don't snowball across frames. This is Euler integration, not perfectly physically accurate for long simulations, but visually indistinguishable from correct at 30, 60fps. A force is simply any vector added to acceleration: gravity is a small constant positive y vector (positive because p5's y axis points down), wind a small x vector, friction a vector opposing velocity (normalize velocity, reverse it, scale by a friction coefficient). Forces compose linearly, apply ten forces in a frame by adding ten vectors; the particle doesn't need to know how many exist.

Key p5.Vector methods: / (mutate in place; static forms return a new vector, leaving inputs untouched), / (scale magnitude), (return length), (set magnitude to 1, preserving direction, a unit vector), (normalize then multiply, set magnitude to exactly n), (cap magnitude without changing direction, a terminal velocity clamp), (return an independent new vector, critical, because assignment  copies the reference, not the value, so mutating b silently mutates a too), and (a uniformly random unit length direction vector, the correct way to scatter initial particle velocities; naively using biases toward diagonal directions).

The Particle class pattern: encapsulate one particle's state (position, velocity, acceleration, lifespan) and behavior (applyForce accumulates a force vector into acceleration; update runs one physics step and ages the particle; display draws it, typically mapping lifespan to alpha and size so it visibly fades and shrinks; isDead returns true once lifespan hits zero or the particle has drifted well outside the canvas). The sketch holds and each frame's emitter pushes new instances while a loop processes the existing population.

The array of objects pattern is the workhorse: iterate the array, call update/display on each, and cull the dead. Critically, iterate backwards when splicing by index, iterating forward while splicing shifts subsequent elements into the just vacated index, silently skipping the element that slides into place. (An alternative, is cleaner but allocates a new array every frame, fine at hundreds of particles, worth watching at tens of thousands.) Spawn rate and lifespan together determine population equilibrium, a steady live count where birth rate equals death rate, keeping the array bounded without an explicit cap (though a hard cap like is cheap insurance).

Prove it: Build a particle system where an emitter continuously spawns particles with randomized velocity vectors, gravity pulls them downward, alpha fades as they age, and dead particles are removed from the array. Sustain hundreds of live particles smoothly.

Level 7, The Motion Toolkit: Trig, Noise, and Easing.

Capability: Use sin/cos for oscillation and circular motion and atan2 to aim at a target; choose Perlin noise over random for organic variation; seed with noiseSeed/randomSeed for reproducibility; write lerp based easing; map noise to position/color/size/angle.

Cluster: sin/cos for oscillation and circular motion; atan2 for pointing at a target; Perlin noise vs. jittery random; noiseSeed/randomSeed; lerp and custom easing; mapping noise to visual fields.

Teaching.

Three fundamentally different motion generators, each with a distinct feel. Trigonometry (sin/cos) is perfectly smooth and rhythmic and completely deterministic, you know exactly where a point sits at any time t. The identity to internalize: if you point in direction angle from the origin, is the x component and is the y component of a unit vector in that direction, so is always a length 1 arrow, is the fundamental motion formula behind flow fields, orbits, and spirals alike. alone also works as an oscillator, swinging between 1 and 1 as t grows; feeding it gives smooth periodic motion whose amplitude controls wave height and frequency controls cycle speed. runs the relationship in reverse: given a direction vector, it returns the angle, used to aim a shape at a target. The classic trap: the argument order is, y first, easy to transpose.

random is the opposite extreme, each call is independent of every other, producing jitter rather than flow; it's right for sudden events or one time scattering, wrong as a per frame motion driver. Perlin noise, noise, sits between rigid trig and jittery random: it looks random on any single call but is secretly correlated with its neighbors, so nearby inputs produce nearby outputs, glide, not jump., always return a value in 0,1. Two knobs control its character: the scale of your input (passing raw integers like steps too fast and looks like static; multiplying by a small factor like 0.004, 0.007, the "zoom", produces smooth glide) and for octave count and roughness (rarely needed).

Both noise and random are deterministic given a seed. and freeze the sequence so the same seed always produces the same output, the mechanism behind sharable, reproducible generative art. A subtlety: calling noiseSeed again does not retroactively change values you already computed and cached, if you rebuild a noise derived grid only once, reseeding has no visible effect until you explicitly rebuild that grid.

returns, 0 gives start, 1 gives end, 0.5 the midpoint. The trick that produces smooth chasing/following behavior is calling it every frame with a small fixed t, feeding the current value back in as start. Each frame closes 10% of the remaining gap, so the motion naturally decelerates as it nears the target, exponential/asymptotic easing, without any dedicated easing library. does the same for color blending. Calling lerp with produces no easing at all, it teleports to the target every frame, so small t values (0.05, 0.15) are what give the satisfying glide.

The flow field is where all three tools combine: a 2D grid, coarser than the canvas (cells maybe 20 no 20px), where each cell stores an angle derived from 2D Perlin noise, and particles sample the cell they occupy each frame and step in that direction. Because noise is spatially smooth, neighboring cells have similar angles, so particles trace organically curving paths rather than jittering, the field's underlying "topology" reveals itself as flowing line art when you don't clear the canvas between frames (lines accumulate; the sketch itself is the paper). Staggering particles' initial ages (rather than all being born at frame 0) avoids a visible synchronized flash and respawn artifact. Regions where many angles converge become attractors, where particles visibly cluster, sometimes desirable structure, sometimes something to dilute with a larger noise scale or a touch of random jitter.

Prove it: Create a flow field, sample 2D Perlin noise across a grid to produce an angle at each cell, then push particles along those angles to render flowing organic line art. The sketch must re seed reproducibly (same seed becomes same output).

Level 8, Images, Pixels, and Offscreen Buffers.

Capability: Load images with preload/loadImage/image; adjust with tint/blendMode; access raw RGBA via loadPixels//updatePixels including correct index math; sample source pixels to drive generative drawing; use createGraphics for compositing and caching.

Cluster: preload/loadImage/image; tint/blendMode; loadPixels, updatePixels and RGBA per pixel layout; get/set; sampling to drive generative drawing (mosaic, ASCII art, pointillism); createGraphics offscreen buffers.

Teaching.

An image is not decoration, it's a rectangular grid of numbers, four per pixel (red, green, blue, alpha), that you can read and repurpose for anything: fill color, line length, brightness of a rectangle. Loading it is asynchronous (a network fetch), which collides with p5's synchronous setup/draw unless you use the dedicated lifecycle hook preload: any loadImage (or loadFont, loadJSON, etc.) called inside preload makes p5 pause and wait for it to finish before setup runs at all, no callbacks or promises needed. loadImage must never be called inside setup or draw. It returns a p5.Image with, and its own /loadPixels/updatePixels/get/set.

draws at natural size with top left at; scales; the nine argument form  lets you crop/zoom a source sub region without a second file. colorizes or fades subsequent image calls (reset with noTint); changes how new pixels combine with existing canvas content, BLEND is default alpha compositing, ADD blows out overlaps to white (good for glow), MULTIPLY darkens, SCREEN lightens, DIFFERENCE/OVERLAY and others mirror Photoshop, and like fill/stroke, blend mode is persistent state you must remember to reset to BLEND when you're done, or everything drawn afterward looks wrong.

Direct pixel access is the mechanism that treats images as data. is a flat Uint8ClampedArray where every four consecutive entries are one pixel. The index formula for column x, row y in something of width w is, with R/G/B/A at that index and the next three. You must call loadPixels first, this copies the current pixel data from the GPU framebuffer into the JS array; skipping it leaves the array stale or empty (a common bug: sampling a photo you never called on returns all zeros, solid black). If you write into, you must call updatePixels afterward to push the changes back to the canvas. Both the main canvas and any p5.Image/p5.Graphics have their own independent and their own loadPixels/updatePixels, calling the global one does not populate an image's array, and vice versa.

and are convenient single pixel wrappers, but get allocates a new array on every call, fine for one off reads or debugging, ruinous inside a loop that visits every pixel of even a modest image (direct index math costs essentially nothing per call by comparison).

On HiDPI/retina displays, pixelDensity returns the ratio of physical to CSS pixels (commonly 2), which inflates the main canvas's internal array size, manual index math on the canvas must account for this, or you can sidestep entirely with in setup. Loaded image files, by contrast, always have density 1, no adjustment needed there.

Sampling an image to drive drawing is the pointillist painter pattern: divide the canvas/image into a grid, for each cell read the source pixel color (often reduced to a single brightness scalar via or the HSB brightness function), and draw something whose size/color/character reflects that value, variable diameter circles (pointillism), solid tiles (mosaic), or a density ordered character from a string like (ASCII art, dense chars for dark pixels, sparse for bright).

returns a p5.Graphics, a second, invisible canvas with almost the full p5 drawing API, addressed by prefixing calls with the buffer variable. It persists between frames, accumulating drawing until you explicitly or it, which is exactly the caching superpower: render something expensive once onto a buffer, then every frame just, a single cheap texture blit, instead of re issuing dozens of draw calls. Buffers also have their own independent colorMode state, so a mismatch between a buffer's color mode and the main canvas's is a real (and confusing) pitfall to watch for.

Prove it: Build an image reinterpreter, load a photo, read its pixels, and re render it as a grid of shapes whose size and color are sampled from the source pixels, compositing the result onto a createGraphics buffer before drawing it to screen. Verify current pixel access API details against the docs before relying on specifics, the API has evolved across versions.

Level 9, Generative Systems, Sound, Video, and Export.

Capability: Compose whole pieces procedurally (recursion/fractals, L systems, grids, rule sets) with a single seed determining the entire output; drive visuals from p5.sound amplitude/FFT or live createCapture webcam input; work in WEBGL for basic 3D; export with saveCanvas/saveGif with seedable reproducibility.

Cluster: Recursion/fractals, L systems, grids/tiling, randomized rule sets for whole composition generation; p5.sound amplitude/FFT reactivity; createCapture; WEBGL mode basics; saveCanvas/saveGif and seedable reproducibility.

Teaching.

A generative system replaces hand placed art with a description of how to place art, a small rule set that produces large scale complexity. Two families matter most. Recursive/fractal systems: a function draws one segment (a tree branch), then calls itself at the tip, once angled left, once right, at slightly shorter length, terminating via a base case once length drops below a threshold (skip or weaken this base case and you get a stack overflow: "Maximum call stack size exceeded," or, worse, a that never shrinks branches at all). Because the transform stack from Level 5 keeps each recursive call in its own local coordinate frame (push before each branch call, pop after), the code never tracks absolute positions, ten lines of recursive logic yields hundreds of visually distinct branches. L systems (Lindenmayer systems) encode the same idea as string rewriting: start with an axiom (e.g., ), apply a production rule (e.g., ) repeatedly to every matching symbol, and interpret the resulting string as turtle graphics commands (F = draw forward and advance, / = rotate, / = push/pop the transform stack). L systems are easy to version and mutate, flip one rule character, get a different plant, but the string length multiplies by the rule's expansion ratio each generation (a 7 character replacement makes generation 6 roughly 117,649 characters), so expand once and cache, never every frame.

Both families share the property that identical parameters always produce identical output, which is why seeding matters. p5 wraps a seedable PRNG: fixes the entire subsequent random sequence to be determined by n. Print or embed the seed (in the filename, on screen) and the piece is exactly reproducible later. A subtlety worth internalizing: if you want a shape's structure to stay fixed while some cosmetic parameter (e.g., color driven by live audio) varies, call as the very first line of draw, every frame, otherwise the random sequence keeps advancing across frames and the structure visibly drifts even though you "seeded" it once in setup.

p5.sound is a separate add on library (its own release cycle, check current docs for the correct import path) wrapping the Web Audio API. p5.AudioIn opens the microphone (, then each frame for normalized 0, 1 amplitude). p5.Amplitude analyzes any source's RMS loudness. p5.FFT decomposes a signal into frequency bins; must be called each frame before, which returns 0, 255 energy in a named band (normalize by dividing by 255). The mental model: amplitude tells you how loud, FFT tells you which frequencies, a kick drum lights up bass, a hi hat lights up treble. Map these to visual parameters (branch angle, hue, growth rate) so the piece audibly hears the music, and smooth the mapping with each frame so a single loud transient doesn't jerk the visual, spikes should ease in and out. Browser autoplay policy blocks audio capture until a user gesture occurs in the tab, so always gate behind mousePressed or a click handler, and tell the user a click is required, or every audio value silently stays zero and nothing seems to respond.

returns a p5.Element wrapping a live stream from the webcam. Draw it directly  as a background layer, or read it as data: (every frame, it doesn't stay current from a single earlier call) then average luminance across (sampling a subset, e.g. every 16th byte, keeps this fast) to get a 0, 255 becomes 0, 1 brightness scalar usable exactly like an FFT band.

WEBGL mode, passed as the third argument to createCanvas, switches the renderer from Canvas 2D to WebGL: the origin moves to the center of the canvas, box/sphere/cylinder/cone/torus become available, along with lighting (ambientLight, directionalLight, pointLight) and materials. Text rendering in WEBGL requires an explicitly loaded font (loadFont in preload), without it, text calls silently do nothing.

For export: immediately downloads the current canvas as PNG/JPG, call it from a keypress handler, and embed the seed in the filename  so the file self documents its provenance. records the next N seconds of draw calls into an animated GIF, running synchronously (the sketch may appear to freeze during capture, that's normal), limited to 256 colors (fine for flat generative graphics, poor for photographic content). For higher quality video, save individual PNG frames during a recording window and stitch them externally (e.g., FFmpeg), full color, more file management overhead. The reproducibility checklist: pick the seed before any random call, print/embed it, note which sketch version produced the file, and verify by reproducing it in a fresh tab.

Prove it: Build one audio or webcam reactive generative piece using a procedural system (a recursive tree or L system whose growth responds to FFT frequency bands or video brightness), then export a reproducible still and a short clip, the rule set and the reactive input must be genuinely coupled, not cosmetically linked.

Level 10, Performance and Architecting a Large Sketch.

Capability: Profile and identify frame budget bottlenecks; minimize per frame allocation and pixel array churn; cache expensive draws to createGraphics; choose instance mode over global mode deliberately; structure large sketches with classes, modules, and a state machine; manage assets/scenes/tunable parameters; know when to reach for WEBGL/shaders or a different tool.

Cluster: Profiling and frame budget; minimizing per frame allocation and pixel array churn; caching to createGraphics; instance mode vs. global mode; classes/modules/state machine for large sketches; managing assets, scenes, and a parameter panel; knowing the ceiling of Canvas 2D.

Teaching.

At 60fps you have roughly 16.67ms per frame, but the browser's own rendering pipeline (style recalc, layout, paint, composite) eats into that after your JavaScript runs, so treat 12, 14ms as your practical ceiling, not 16.67. Per frame cost comes from three sources: raw computation (loops, math, allocation, garbage collection), canvas API call overhead (every fill/ellipse/etc. is a real cost even drawing nothing visible), and pixel level operations (loadPixels/updatePixels/get are the slowest, they stall the GPU pipeline copying memory between CPU and GPU).

Profile before optimizing, always. Chrome DevTools' Performance tab, recorded over a few seconds under realistic load, shows a flame chart (which functions eat time), an FPS counter (where drops occur), and GC events (gray wedges, frequent ones signal allocation churn). A lighter weight in sketch technique: wrap draw in timestamps and log or display the delta. Isolate expensive subsystems by temporarily commenting them out, if disabling the particle system drops frame time from 22ms to 8ms, that's your actual target, not a guess.

Per frame allocation is a classic invisible cost: every, or literal inside draw allocates heap memory, and doing this hundreds of times a frame triggers frequent garbage collection, GC stutter, visible as periodic animation hitches. The fix is to allocate once outside draw and mutate in place thereafter ( rather than reassigning a freshly created vector). For entities that are frequently created and destroyed, bullets, sparks, an object pool avoids allocation entirely: pre allocate a fixed array of reusable instances, acquire one when needed (returning an existing idle instance, or falling back to new only if the pool is empty), release it back (calling and returning it to the pool) instead of letting it be garbage collected. As always when removing from an active array by index, iterate backwards, the same off by one skip bug from Level 6 reappears here at scale.

Caching to createGraphics is the single highest leverage optimization for content that doesn't change every frame: draw expensive, mostly static content (background gradients, grid lines, precomputed noise textures) onto an offscreen buffer once, then stamp it with each frame, a cheap GPU texture copy versus dozens of re issued draw calls. A dirty flag (a boolean set true when an input changes, checked and cleared by the render loop) lets you redraw the cache only when something actually invalidated it.

Instance mode wraps an entire sketch in a constructor function, then, everything (p.createCanvas, p.mouseX, p.noise, etc.) lives on the closure scoped p object rather than the global window. This matters the moment you need multiple independent sketches on one page, integrate with a bundler/other library that also defines names like random or width, or want to import p5 as a module. Global mode remains simpler and fine for a single sketch on a blank page. A real migration pitfall: after converting, stray unbound references (bare mouseX instead of p.mouseX) still silently work if a global p5 instance happens to exist elsewhere, producing bizarre bugs only once a second sketch is mounted, the fix is a thorough audit, prefixing every p5 call with p.

Large sketches with multiple phases (loading screen, menu, gameplay, pause, results) devolve into sprawling chains without structure. A finite state machine (FSM), a fixed set of named states with explicit transition rules, solves this: each scene implements a consistent interface (enter once on transition in, exit once on transition out, update/draw every frame), and a minimal SceneManager ( calls exit on the old scene then enter on the new one; update/draw simply delegate to this.current) shrinks the main draw to a few lines. Critically, state transitions belong in event callbacks (mousePressed, keyPressed) or a single fire flag inside a scene's own update, never an unconditioned check inside draw itself, which re triggers go (and thus enter, re allocating buffers) 60 times a second until the triggering condition clears.

A CONFIG object, one plain object holding every tunable parameter (particle count, speed, noise scale, colors), centralizes what would otherwise be scattered magic numbers, makes configurations serializable (JSON.stringify) for sharing, and is the natural binding target for a slider/parameter panel, hand rolled, or via a small library like (check current docs for exact API; the pattern is stable, details shift across versions).

Finally, know p5's ceiling: it's a teaching friendly wrapper around Canvas 2D (optionally WebGL) with real abstraction cost. If profiling shows most time is spent inside p5 internals rather than your own code, the escape hatches, roughly in order of investment, are switching to WEBGL mode and GLSL shaders for per pixel effects at full hardware speed, dropping to raw calls on hot paths, offloading heavy computation to a Web Worker (communicating via postMessage, avoiding data copies with transferable objects), or reaching for a dedicated library (PixiJS for GPU accelerated 2D, Three.js for full 3D) when p5's overhead itself is the bottleneck. These are last resorts, applied only after profiling identifies a genuine ceiling, not first instincts, and not warranted on a 50 line sketch that draws a spiral.

Prove it: Refactor a sprawling single file sketch into instance mode with a scene/state machine architecture and an on screen parameter panel, then profile it (browser DevTools Performance tab) and optimize until it holds target frame rate under heavy load. Document the before and after frame budget, the measurement discipline is the point, not the specific numbers.

Glossary.

alpha / transparency, The fourth color component controlling opacity, 0 (transparent) to 255 in RGB mode. is semi transparent red.

amplitude (p5.sound), Loudness of an audio signal, 0, 1, read via.

angleMode, Sets whether angle arguments are RADIANS (default) or DEGREES; affects rotate, sin, cos, atan2.

atan2(y, x), Returns the angle from origin to, correctly handling all quadrants; note y comes first.

background, Fills the whole canvas with one color, clearing the previous frame; called outside draw, drawing accumulates instead.

beginShape/endShape, Mark a custom polygon/polyline defined by vertex calls; connects last vertex to first.

blendMode, Controls how new pixels composite onto existing ones (ADD, MULTIPLY, SCREEN, DIFFERENCE, OVERLAY; default BLEND).

canvas coordinate system, Origin top left, x rightward, y downward, opposite of standard math convention.

colorMode, Switches between RGB and HSB color interpretation and rescales ranges.

constrain(value, low, high), Clamps a number to.

createCanvas, Creates the canvas element and sets pixel dimensions; pass WEBGL as a third arg for 3D mode.

createCapture, Accesses camera/mic, returns a p5.Element wrapping a; requires HTTPS or localhost.

createGraphics, Creates an offscreen p5.Graphics buffer for caching or layered compositing.

createVector, Factory for a p5.Vector.

CTM (current transformation matrix), The hidden matrix every drawn coordinate is multiplied by; translate/rotate/scale each modify it, accumulating relative to its current state.

deltaTime, Milliseconds elapsed since the last draw call; multiply speed by this for frame rate independent motion.

degrees/radians, Convert between angle units without switching angleMode.

draw, Runs repeatedly ( 60fps target); all dynamic visuals live here. noLoop freezes it.

easing/interpolation, Smoothing motion by moving a fraction of the remaining distance each frame; decelerates naturally as it nears target.

ellipse/ellipseMode, Draws an oval, center anchored by default; mode changes the anchor interpretation.

FFT (p5.sound), Frequency analysis; then reads named band energy.

fill/noFill, Sets/disables a shape's interior color.

flow field, A grid of angles (often noise derived) guiding particle movement into organic paths.

frameCount, Increments by 1 each draw call; a time ish variable, but counts frames, not real time.

frameRate, No arg: returns measured fps. With a number: sets a (best effort) target.

get/set, Read/write a single canvas or image pixel; convenient but slow in loops, prefer direct indexing.

global mode, Default p5 mode; all functions live on window. Contrast: instance mode.

HSB color mode, Hue (0, 360)/Saturation/Brightness (0, 100) color model, activated via.

image, Draws a p5.Image/p5.Graphics/video onto the canvas, optionally cropped/scaled.

instance mode, Wraps a sketch as so all p5 methods belong to p, enabling multiple sketches per page and avoiding global pollution.

key/keyCode, Most recent key as string / numeric code; use keyCode with named constants for special keys.

keyPressed, Callback fired once per key down event.

lerp(start, stop, amount), Linear interpolation; repeated calls with a small fixed amount produce exponential easing.

line, Draws a segment between two points; styled by stroke/strokeWeight.

loadImage, Async image fetch, must be called inside preload.

loadPixels, Copies canvas/image pixel data into the array; required before reading/writing it.

loadSound (p5.sound), Loads audio; call inside preload.

loop/noLoop/redraw, Resume/halt/single step the draw loop.

L systems, String rewriting grammar for branching/fractal structures, interpreted as turtle graphics commands.

map(value, inMin, inMax, outMin, outMax), Rescales a number between ranges; optional 5th arg clamps output.

mousePressed/mouseDragged/mouseX/mouseY/pmouseX/pmouseY, Discrete click callback; continuous drag callback; current and previous frame cursor position.

noise (Perlin noise), Smooth pseudo random function; nearby inputs give nearby outputs, unlike random.

noiseSeed/randomSeed, Freeze the respective PRNG sequence for reproducibility.

noFill/noStroke, Disable interior/outline color for subsequent shapes.

object oriented sketch structure, Entities encapsulated as classes with update/display, iterated in draw.

origin (top left), The default point; shifted by translate.

particle system, Many independent objects with position/velocity/acceleration/lifespan, spawned, aged, and culled each frame.

PI/TWO PI/HALF PI/QUARTER PI, Built in radian constants for a half, full, quarter, and eighth rotation respectively (note: PI is half, TWO PI is full).

pixel density/pixelDensity, Ratio of physical to CSS pixels on HiDPI screens; affects canvas (not image) sizing and index math.

pixels, Flat RGBA Uint8ClampedArray; index for at width w is.

p5.sound, Official audio add on (own release cycle) providing p5.SoundFile, p5.Oscillator, p5.Amplitude, p5.FFT.

p5.Vector, 2D/3D vector class with add/sub/mult/normalize/magnitude/etc.

pop/push, Restore/save the CTM and style state stack; must be matched pairs.

preload, Runs before setup; p5 waits for all asset loading calls inside it to finish.

random/randomGaussian/randomSeed, Uniform pseudo random value; normal distribution variant; seed for reproducibility.

recursion/fractals, A function calling itself with smaller input, naturally producing branching/self similar patterns; needs a base case.

rect/rectMode, Draws a rectangle, top left anchored by default; mode changes anchor interpretation.

redraw, Triggers one extra draw call while looping is stopped.

RGB color mode, Default color model, each of R/G/B/A 0, 255.

rotate, Rotates the coordinate system around the current origin.

saveCanvas/saveGif, Export the canvas as an image file / a captured animated GIF.

scale, Scales the coordinate system; affects stroke weight too.

set, See get/set.

setup, Runs exactly once at sketch start, before the first draw.

sin/cos, Trig functions operating in the current angleMode; is a unit vector in direction a.

state machine, A design pattern with a finite set of named states and rules for transitioning between them.

stroke/strokeWeight, Sets outline color / thickness.

tint/noTint, Colorize/fade subsequently drawn images.

touches, Array of active touch points on mobile, each with //.

transform matrix stack, The stack of saved CTM snapshots managed by push/pop, enabling nested hierarchical transforms.

translate, Shifts the coordinate system's origin.

updatePixels, Writes a modified array back to the canvas; required after editing pixels directly.

vector add/mult/normalize/mag, Core p5.Vector operations for combining, scaling, unit length normalizing, and measuring vectors.

vertex, Adds one point to a custom shape between beginShape/endShape.

WEBGL mode, 3D rendering backend activated via; origin moves to canvas center, z axis points toward viewer.

z axis (WEBGL), The depth axis in WEBGL mode; positive values move toward the viewer.


Part 5. Setup Draw Loop And Canvas.

The Canvas and the Two Functions That Run It.
p5 is a loop, not a painting: setup fires once to build your stage; draw fires 60 times a second to repaint it.

Tier: Beginner Lesson handle: Ship a sketch where setup makes an 800 no 600 canvas with a chosen background, and draw redraws a single shape every frame; prove you understand the loop by making the background flicker vs. persist depending on where you call it.

Intuition.

Imagine you are a flip book animator. You have a stack of blank pages. On the very first page you write your name and the title of the animation, that is your setup. Then you draw a slightly different image on every subsequent page, that is your draw. When you flip through the book, motion appears.

Now change the analogy slightly: instead of blank pages, each page already has the previous frame printed on it in light grey. If you trace your new drawing directly on top, old marks bleed through and you get a ghostly trail. But if you slap a coat of white paint over the whole page before you draw, every frame starts fresh and the animation looks clean.

That coat of white paint is background.

This is the entire mental model of p5.js in three sentences:
setup runs exactly once. Use it to initialize things.
draw runs over and over, roughly 60 times per second. Use it to update and repaint.
background inside draw wipes the previous frame clean. Outside draw it only wipes once, at the start, and every subsequent frame layers on top.

Everything else in p5 is detail built on top of that loop.

What's actually happening.

The browser's rendering engine and JavaScript's event loop.

When your sketch loads in a browser, p5.js registers a requestAnimationFrame callback. The browser fires this callback before each screen repaint, typically aiming for 60 frames per second on a 60 Hz display, though it will sync to whatever the display's refresh rate is. p5 calls your draw function inside that callback. Your draw code runs, the browser composites the canvas pixels to the screen, and then the cycle repeats.

setup is called once before the first requestAnimationFrame tick. It is the right place to do anything that should happen exactly once: sizing the canvas, loading assets, initializing data structures.

The HTML5 Canvas element.

creates an DOM element and appends it to your page. It also sets up a 2D drawing context internally, a stateful graphics API that p5 wraps. Every drawing call (ellipse, rect, line, and so on) is a command to that context.

Critically, the canvas is a pixel buffer. It has no concept of "objects" or "layers" in memory. When you call you are simply setting certain pixel values. Those pixels stay set until something overwrites them. This is why background is a clear operation: it writes a solid color over every single pixel in the buffer.

Coordinate space.

p5's canvas uses screen coordinates: the origin is the top left corner. x increases to the right; y increases downward. This is the opposite of the Cartesian y axis you probably learned in school, and it trips up every beginner at least once. An ellipse drawn at on an 800 no 600 canvas is dead center.

The frame rate and frameCount.

p5 exposes two useful globals tied to the loop:
frameRate, called with no argument, returns the current measured frame rate. Called with a number, sets a target (the browser may not honor it precisely).
frameCount, an integer that increments by 1 every time draw runs. Frame 0 is before draw first runs; frame 1 is the first execution of draw.

You will use frameCount constantly for animation: "move the circle 2 pixels per frame" becomes.

Why background placement matters.

The canvas pixel buffer persists between frames. If draw runs without clearing the buffer first, each frame's drawing accumulates on top of the last. This is not always wrong, some effects deliberately exploit accumulation, but for most animations it produces unwanted smearing.

Placing background at the very top of draw is the standard idiom:

Placing background only in setup, or not at all, means the buffer is cleared once and then accumulates every frame. The circle traces every position it has ever been in, like a long exposure photograph.

The workflow (copy this).

Follow these steps every time you start a new p5 sketch. They apply whether you use the online editor or a local file.

Option A, p5 Web Editor (fastest to start)
Go to editor.p5js.org and sign in (or use it without an account for quick experiments).
The editor opens with a default sketch already containing setup and draw. You can edit it directly.
Press the Play button (triangle) to run. Press Stop (square) to halt.
The editor auto reloads on save ( / ). Get in the habit of saving constantly.

Option B, Local file (for real projects)
Create a folder for your project, e.g.
Inside it, create index.html:
Create sketch.js next to index.html. All your p5 code goes here.
Open index.html in a browser. Because of browser security restrictions, you may need a local server for some features. A quick one: if you have Node, run in the project folder, then open (or whichever port it reports). VS Code's "Live Server" extension also works perfectly.
Edit sketch.js, save, refresh the browser tab to see changes.

Both options, the writing ritual
Start every sketch by asking: "What should exist at the beginning?", those things go in setup.
Ask: "What should change or be drawn every frame?", that logic goes in draw.
Always call background as the first line of draw until you have a deliberate reason not to.
Run the sketch. Open the browser console (F12) and check for errors before asking why something looks wrong.

Produce the artifact.

Below is the complete lesson deliverable. Read it line by line, then type it yourself rather than copy pasting, your hands will remember it better.

Extend the artifact, two experiments you must run:

Experiment 1, Clean loop (background inside draw):
Run the sketch as written. The circle sits motionless at center. Replace both arguments with mouseX and mouseY:

Move your mouse. The circle follows, leaving no trail. This is the standard clear and redraw loop.

Experiment 2, Trail mode (background outside draw):
Comment out inside draw. Add it only in setup if it is not already there. Run again and move your mouse. Every frame paints a new circle without erasing the old one. You get a paint brush effect. This is not wrong, it is a deliberate choice.

Before moving on, make sure you can answer this question without looking: "If I put background in setup and nowhere else, what happens on frame 50?" (Every circle drawn from frame 1 to frame 50 is still visible, permanently layered on the canvas.)

The flicker variant, bonus experiment:

Add this inside draw, before your ellipse:

The canvas background flickers between dark grey and slightly lighter grey at 30 times a second (every other frame). This proves that background runs every frame and that frameCount increments each time draw fires. At 60 fps the alternation is fast enough to look like a blend, turn on your browser's frame throttle (DevTools Performance CPU 4x slowdown) to see the flicker clearly.

Pitfalls.
"My sketch is blank / I see nothing".

Cause: The most common culprit is a JavaScript error that stops execution before your drawing calls. Open the browser console (F12 becomes Console tab). A red error message will be there.

Fix: Read the error. It almost always says exactly which line failed. Common first timer errors: misspelling, calling background before createCanvas, or forgetting a closing parenthesis.
"My circle leaves a trail even though I called background".

Cause: background is inside setup, not draw.

Fix: Move background to be the first statement inside draw. Every frame must clear before it draws.
"The canvas appears but it is tiny / the wrong size".

Cause: createCanvas was not called, or was called with wrong argument order. The default canvas is 100 no 100 pixels if createCanvas is skipped.

Fix: Make sure is the first thing in setup. Width comes before height.
"My shape appears in the wrong place".

Cause: Forgetting that y increases downward. A shape at is at the top left, not the bottom left like a math graph.

Fix: Sketch the canvas mentally as a grid with (0,0) at the top left corner. To center something on an 800 no 600 canvas, use x = 400 and y = 300.
"draw seems to run before setup finishes".

Cause: You put an asynchronous call (like loadImage) inside setup and expected the result to be ready in draw immediately.

Fix: This is an L08 topic (images and async loading), but the short answer is: use p5's preload function for assets you need to be ready before the sketch starts. For now, keep setup synchronous.
"I called noLoop and now nothing animates".

Cause: noLoop tells p5 to stop calling draw after the current frame. This is intentional when you want a static sketch, but it also stops any time based animation cold.

Fix: If you accidentally called noLoop, remove it. If you called it intentionally but want to trigger a single redraw, call redraw once. To restart continuous drawing, call loop.
"The sketch runs fine in the p5 editor but breaks in my local file".

Cause: Usually a missing or wrong tag path, or a browser security restriction when opening an HTML file directly ( protocol) rather than through a server.

Fix: Double check that your index.html script tag points to p5.min.js correctly. For local files, run a simple local server (see workflow section above) rather than double clicking index.html.

Terms used.

setup
A special function p5 calls exactly once when the sketch starts. Use it to initialize the canvas size, load assets, and set default drawing modes that should not change per frame.

draw
A special function p5 calls repeatedly, targeting the display's refresh rate (commonly 60 fps). Every call to draw is one "frame." All per frame logic, updating state, drawing shapes, lives here.

Creates the HTML5 canvas element and inserts it into the page. Call this first inside setup. Returns a reference to the canvas object (you rarely need to store it at this stage).

/
Fills the entire canvas with a solid color, effectively erasing everything previously drawn. Called with one argument, it sets a greyscale value (0, 255). Called with three arguments, it sets an RGB color.

Canvas coordinate space
The 2D grid on which p5 draws. The origin is the top left corner. x increases to the right; y increases downward.

frameCount
A global integer variable p5 maintains. It starts at 0 and increments by 1 every time draw executes. Useful for creating animations tied to time rather than user input.

frameRate
Called with no argument: returns the current measured frames per second. Called with a number: requests that p5 target that frame rate. The browser makes a best effort; actual frame rates vary.

noLoop
Tells p5 to stop calling draw. The sketch freezes on the current frame. Useful for purely static output, performance testing, or pausing.

loop
Resumes calling draw after noLoop was called.

redraw
Triggers exactly one more call to draw when looping is stopped. Useful for "draw on demand" sketches.

Pixel buffer
The underlying memory that stores the color of every pixel on the canvas. Drawing calls write to this buffer; background overwrites it entirely; the browser reads it to display the canvas on screen.

requestAnimationFrame
The browser API p5 uses internally to schedule draw calls. It syncs to the display refresh rate and pauses when the tab is hidden, saving CPU.

Going deeper.

You have internalized the core loop. The next natural question is: "What can I actually draw?" Lesson 2 covers p5's full primitive vocabulary, rectangles, ellipses, lines, arcs, triangles, and quads, along with the coordinate system in depth, color modes (RGB vs. HSB), and alpha transparency. You will learn to predict exactly which shape appears on top of which, and why, from draw order alone.

Before moving on, do one more experiment on your own: replace the static ellipse position with an expression involving frameCount, for example, and watch the circle march across the screen and wrap around. That is your first real animation, and it sets up everything in Lesson 3.

One line bridge to Lesson 2: Once you can create a canvas and loop, the next skill is filling that canvas with precisely placed, precisely colored shapes, which requires understanding p5's flipped coordinate space and its color system from the ground up.


Part 6. Coordinates Shapes And Color.

Coordinates, Shapes, and Color.
Paint with intention: Place and style every primitive precisely, know exactly where it lands and why it appears in front of or behind everything else.

Tier: Beginner Lesson handle: Compose a static scene (a house, a face, or a flag) from at least six primitives with deliberate fill, stroke, and alpha, placing every shape by hand computed coordinates, no randomness yet.

Intuition.

Imagine you're painting on a large sheet of graph paper pinned to a wall. The top left corner of the paper is where you start counting. Moving right increases your column number; moving down increases your row number. That's p5's coordinate system in a nutshell, and the "down increases" part is the one that trips nearly everyone up on their first day.

In the math you learned in school, y grows upward. On a computer screen it grows downward. This is not a mistake or a quirk of p5, every 2D graphics system you'll ever encounter (browser DOM, Canvas API, SVG, game engines, video) uses this convention because cathode ray tubes swept electrons top to bottom and the convention stuck. Internalize it now: origin is top left, y grows down.

The second mental model to lock in is the painter's algorithm: p5 draws your shapes in the exact order you call them, and later shapes paint over earlier shapes. There is no z index, no layering panel, no "bring to front" button. You control depth entirely through the order of your code. If you want a door in front of a house wall, draw the wall first, then the door. This is both a constraint and a superpower, your program's visual structure is perfectly legible from top to bottom in your draw call.

Color, fill, and stroke work like the painter's tape and paint you apply before making each brush stroke. You set a color state, then draw; the shape picks up whatever color state is currently active. This matters: if you set and then draw ten shapes without changing the fill, all ten are red. State persists until you change it.

What's Actually Happening.

The coordinate system.

A p5 canvas is a grid of pixels. When you call, you create a 400 pixel wide by 300 pixel tall grid. Pixel addresses are zero indexed:
Top left corner:
Top right corner:
Bottom left corner:
Bottom right corner:
Center:

When you call, p5 interprets this as: "draw a rectangle whose top left corner is at x=50, y=80, with a width of 100 pixels and a height of 60 pixels." The top left corner of the rectangle is your anchor point, not its center, by default.

For, the anchor is the center of the ellipse: x=200, y=150, width=80, height=50. This asymmetry between rect (corner anchored) and ellipse (center anchored) is one of the most common sources of confusion, and it's why p5 gives you rectMode and ellipseMode, described below.

Primitive shapes.

p5 ships with these core drawing functions:

arc draws a portion of an ellipse. The angles are in radians (or degrees if you call first). The arc sweeps from start to stop clockwise. An optional seventh argument controls whether it's drawn as an open arc, a chord, or a filled pie slice.

rectMode and ellipseMode.

By default, rect anchors at the top left corner and ellipse anchors at the center. You can change either with a mode function:

Modes are sticky state, they remain in effect until you change them. A common pattern is to switch mode, draw the shape, then switch back so you don't accidentally leave everything in an unexpected mode.

Fill and stroke.

Every shape in p5 is drawn with two independently controlled visual attributes:
Fill: the interior color of the shape
Stroke: the outline (border) color of the shape

You set them with:

Alpha (the fourth argument, 0, 255) controls transparency. is a half transparent red. Alpha stacks with the painter's algorithm, a semi transparent shape painted over another shape lets the lower shape bleed through, exactly like watercolor washes.

Color model.

p5 defaults to RGB mode, where each channel runs 0, 255, black, white, pure red, pure blue, mid gray

You can also use to switch to hue saturation brightness, which is often more intuitive for choosing "a warm orange" vs. calculating the exact RGB values. But RGB is the lingua franca, stick with it until you have a specific reason to switch.

The painter's algorithm in detail.

Every call to a drawing function in p5 issues pixel write commands to the canvas in that exact moment. There is no scene graph, no deferred rendering, no implicit sorting. Whatever you draw first is on the bottom; whatever you draw last is on top. If you draw a white circle after a red rectangle and the circle overlaps the rectangle, you will see white over red, the rectangle is not "in front of" the circle, it is simply painted first.

This means you must mentally visualize your scene from back to front before you write a single line of drawing code. Start with the background, then large background shapes, then medium shapes, then foreground details.

The Workflow (copy this).

This is the procedure for building any static composed scene. Follow it in order every time.

1. Sketch on paper first.
Draw a rough thumbnail of your scene. Mark approximate x, y coordinates for the anchor point of each shape. Knowing your canvas size (say 400 no 400), you can estimate: center is (200, 200), halfway up is y=100, the right quarter starts at x=300, and so on. This step saves enormous debugging time.

2. List your shapes back to front.
Write them in a simple list: sky, ground, house wall, roof, door, window, sun. The order in your list is the order in your code. Anything that should appear "behind" other things goes at the top.

3. Open a fresh sketch (setup + draw).

noLoop in setup tells p5 to run draw exactly once and stop. For a static scene this is correct behavior and also makes debugging easier because nothing is animating while you work.

4. Place one shape at a time, verify, then add the next.
Don't code the entire scene blind. Add the sky rect, run it, confirm it lands where you expect. Add the ground, run it. Doing this incrementally catches coordinate errors immediately rather than leaving you guessing which of twelve shapes is wrong.

5. Set fill and stroke before each shape.
Make it a habit: every shape you draw is preceded by its fill/stroke state. Even if the fill didn't change from the last shape, explicit color calls make the code readable.

6. Check layering.
Run the sketch. If a shape is invisible, it's either off canvas or painted over by a later shape. Move it to after the thing covering it, or check your coordinates.

7. Refine coordinates by arithmetic, not trial and error.
If your canvas is 400 wide and you want a centered door that is 40px wide, its left edge is. Write the math as a comment or inline expression, so the intent is readable.

Produce the Artifact.

Build this exact scene: a simple house with a sky, ground, house body, roof (triangle), door, window, and a sun with a transparent glow ring. That is seven distinct primitives across multiple layers. Here is a fully worked example you should type by hand (not copy paste) so the coordinates sink in:

Run this and you should see:
A blue sky occupying the top three quarters of the canvas
A green ground strip at the bottom
A sandstone rectangle for the house body
A red triangle roof sitting above it
A brown door centered at the bottom of the house
A blue window with cross dividers on the left of the house
A golden sun with a faint yellow glow ring in the top left sky

Now make it yours. After the scene runs correctly, make three deliberate changes:
Move the sun to a different position by changing its ellipse x and y. Notice you must also move the glow ring, they are two separate shapes that happen to share coordinates.
Change the roof color to something unexpected. Confirm only the roof changes.
Add an eighth primitive, a chimney (rect) or a path (two line calls), and think about where in your code it belongs so it layers correctly.

Pitfalls.

Pitfall 1: Forgetting that y grows down.

Symptom: You set expecting something near the bottom of a 400px canvas, but it appears near the top.

Fix: Internalize the axis once and for all. Draw a quick mental diagram: (0,0) top left, (0,400) bottom left. When you want something 50 pixels from the bottom of a 400px canvas, the y coordinate is, not.

Pitfall 2: rect and ellipse have different anchor conventions.

Symptom: You try to center a rectangle at (200, 200) with and it appears with its top left at center instead of centered.

Fix: Either switch to before that rect call (and switch back after), or compute the corner manually. For ellipse, the default IS center anchored, so is already centered.

Pitfall 3: Color state bleeds between shapes.

Symptom: A shape you expected to be red appears in the color of a previously drawn shape.

Fix: p5 tracks fill and stroke as global state. Always set fill/stroke before each shape, or at least before each group of shapes that share a color. Never assume the state is what you want without setting it.

Pitfall 4: noFill / noStroke forgotten after use.

Symptom: A shape you want to have a fill appears as an outline only, or vice versa, because an earlier noFill or noStroke call is still active.

Fix: Treat noFill and noStroke as temporary states. After the shape that needs them, restore: call or to re enable. A reliable pattern:

Pitfall 5: Shape is invisible because it's off canvas.

Symptom: You draw a shape but see nothing.

Fix: Check if the coordinates are outside to. Negative coordinates, or coordinates larger than the canvas, are valid JavaScript but produce nothing visible. Common mistake: on a 400 wide canvas, its left edge is exactly at the right boundary, so the entire shape is off to the right.

Pitfall 6: Layering is wrong, a shape appears behind when it should be in front.

Symptom: You draw a door but it appears behind the house wall.

Fix: The door call must come after the house wall call in your code. There is no other mechanism. Move the draw call later in draw and the shape will appear in front.

Pitfall 7: strokeWeight persists and makes later shapes look thick.

Symptom: You set for one shape and then all subsequent shapes also have thick outlines.

Fix: Reset (or whatever your default is) after the thick stroked shape. Like fill and stroke color, strokeWeight is persistent state.

Pitfall 8: Alpha doesn't work on background.

Symptom: You try expecting a semi transparent black overlay and instead get a fully opaque black screen.

Fix: background clears the entire canvas, it ignores alpha in most contexts. To create a transparent overlay effect, use a rect that covers the full canvas. This is one of the most surprising behavioral differences between background and shapes.

Pitfall 9: arc angles behave unexpectedly.

Symptom: You call expecting the top half of a circle but get the bottom half.

Fix: Remember y grows down, which means the arc sweeps clockwise from the positive x axis. sweeps from 3 o'clock to 9 o'clock going through 6 o'clock, that's the bottom half. For the top half: or equivalently (p5 handles wrap around). Alternatively, use and think in 0, 360 degrees clockwise from the right.

Terms Used.

Coordinate system
The two axis grid that defines where every point on the canvas lives. In p5, the origin (0, 0) is the top left corner, x increases rightward, and y increases downward.

Origin
The point (0, 0), the top left corner of the canvas in p5's default coordinate system.

Primitive / shape primitive
A basic geometric shape provided directly by the graphics library: point, line, rect, ellipse, triangle, arc, quad. Contrasted with complex shapes you build yourself from vertices.

Anchor point
The reference coordinate for placing a shape. For rect the anchor is the top left corner by default; for ellipse it's the center.

rectMode / ellipseMode
Functions that change how a shape's x, y arguments are interpreted, as corner, center, or two opposite corners.

Fill
The color of a shape's interior, set with fill. Disabled with noFill.

Stroke
The color of a shape's outline, set with stroke. Disabled with noStroke.

strokeWeight
The thickness of strokes (lines and outlines), in pixels, set with strokeWeight.

RGB
Red Green Blue color model, the default in p5. Each channel ranges 0, 255.

Alpha
The fourth color channel, controlling opacity. 0 is fully transparent, 255 is fully opaque. Passed as the fourth argument to fill and stroke.

Painter's algorithm
The rendering rule: shapes drawn later in the code appear in front of shapes drawn earlier, exactly as if you were layering paint on a canvas.

Color state
p5 maintains a current fill, stroke, strokeWeight, and other visual properties as global state. Each draw call uses whatever state is currently set. State persists until explicitly changed.

noLoop
A p5 function that prevents draw from repeating. Useful for static scenes.

arc
A shape function that draws a portion of an ellipse, from a start angle to a stop angle, measured in radians clockwise from the positive x axis.

CHORD / PIE
Optional mode arguments to arc that control whether the arc's endpoints are connected by a straight line (CHORD), filled as a pie slice (PIE), or left open.

colorMode
Switches p5's color interpretation between RGB and HSB (hue, saturation, brightness).

width / height
Built in p5 variables that hold the canvas dimensions set by createCanvas. Use these instead of hard coded numbers for portability: always covers the full canvas.

Going Deeper.

You now have a static scene with deliberate coordinates, layering, fill, stroke, and alpha. Everything is hand placed and unchanging. The obvious next step is: what if the shapes move?

That requires storing state, numbers that persist between frames, change each frame, and get drawn at their current value. In rung 3 (Variables, Motion, and Frame to Frame State), you will declare variables outside draw, mutate them inside draw, and watch your shapes animate. The house you built today becomes the backdrop; a bouncing ball or a drifting cloud becomes the subject. The concepts from this lesson, coordinates, layering, color state, remain in force; you just stop hard coding the numbers and start computing them from variables.

Before moving on, make sure you can answer these without looking at code:
If a canvas is 600px wide, what is the x coordinate of its center?
If you want a shape drawn in front of another, which draw call comes first in code?
What is the difference between and?
Why does appear in the top left and not the bottom left?

If any of those are shaky, re read the relevant section and run a quick one shape sketch to confirm your mental model before advancing.


Part 7. Variables Motion And Frame State.

Variables, Motion, and Frame to Frame State.
Animation is memory: a shape moves because a variable remembers where it was last frame and you update it before drawing.

Tier: Novice Lesson handle: Animate a shape that bounces off all four walls, with speed driven by a variable; then make it frame rate independent using deltaTime.

Intuition.

Imagine you are flipping through a paper flip book. Each page is a still drawing. Motion appears because each page is slightly different from the one before it, the ball is a little further to the right, then a little further still. The book itself does not move. You, the animator, redrew the ball in a new position on every page.

p5's draw loop is your flip book. Every time draw fires, p5 hands you a fresh blank page (after background clears it) and you draw the ball. If you always draw it at the same x coordinate, it never moves. But if you store x in a variable, add a small number to it, and then draw, the ball inches rightward one page at a time, and at 60 frames per second that looks like smooth motion.

The leap from the last lesson is this: variables must live outside draw so they survive between frames. A variable declared inside draw is born and dies every single frame, it has no memory. A variable declared at the top of the sketch, in global scope, persists for the entire life of the program. That persistence is what makes animation possible.

A second insight follows quickly: a thing that bounces also needs to remember which direction it is going. So you need at least two variables: position and velocity. Position changes by velocity each frame. When position hits a wall, velocity flips sign. That four line pattern, the core bounce loop, is one of the most reused idioms in creative coding.

What's Actually Happening.

The p5 execution model (recap from L01).

p5 calls setup exactly once, then calls draw in an endless loop. Each call to draw is one frame. The default target is 60 frames per second, meaning draw runs roughly 60 times every second. Each call completes and returns before the next one begins, draw is synchronous.

Global scope vs. function scope.

JavaScript variables obey lexical scope: a variable is accessible only inside the block it was declared in (and any nested blocks). A variable declared with let inside draw is scoped to that one invocation of draw. When draw returns, that variable is garbage collected. Next frame, draw runs again and starts over from zero.

Variables declared at the top level of the sketch, outside every function, live in the sketch's global scope. setup can read and write them. draw can read and write them. They hold their value between frames because no one ever destroys them.

On frame 1, x is 0. draw adds 2, so x becomes 2, and the circle draws at x=2. On frame 2, draw starts with x=2, adds 2 again, x becomes 4. And so on. The variable is the "memory" that threads frames together into motion.

Velocity as a second variable.

Velocity is just "how much position changes per frame." Storing it in a variable lets you change it programmatically, you can reverse it when you hit a wall, or scale it with map, or add to it to simulate acceleration.

Notice the idiom: update first, then draw. If you draw first and update second, the position you render is always one frame behind, which introduces subtle visual lag.

frameCount.

p5 provides a built in global variable frameCount that increments by 1 every time draw runs. Frame 1 becomes frameCount is 1. Frame 60 becomes frameCount is 60. You can use it to trigger timed events ( fires once per second at 60 fps), or to index into an animation cycle, or just to display a frame counter for debugging.

frameRate, two meanings.

frameRate with no arguments returns the current frame rate, how many times per second draw actually ran, averaged over recent frames. This is useful for debugging: if you print it to the canvas you can see when your sketch is struggling.

with a number sets the target frame rate. tells p5 to aim for 30 fps. The browser will try to honor this but cannot guarantee it, if a frame takes longer than the budget, that frame just runs slow.

deltaTime, frame rate independence.

Here is the core problem: at 60 fps, your ball moves 3 pixels per frame no 60 frames = 180 pixels per second. At 30 fps, it moves 3 no 30 = 90 pixels per second. The ball runs at half speed on a slow machine. Users on different hardware see different motion.

The fix is to measure how much real time elapsed since the last frame and scale your movement by that time. p5 provides deltaTime, a built in variable measured in milliseconds. At a steady 60 fps, deltaTime is about 16.67 ms. At 30 fps it's about 33.33 ms. At an unlucky frame that took 50 ms, it's 50.

To make speed frame rate independent:

At 60 fps: 0.18 no 16.67 ≈ 3 pixels/frame, 180 px/sec
At 30 fps: 0.18 no 33.33 ≈ 6 pixels/frame, 180 px/sec

The per frame step is different, but the per second distance is the same. Motion is now tied to the clock, not the frame count.

The mental shift: express speed in pixels per millisecond, not pixels per frame. A typical comfortable speed is somewhere in the range of 0.1, 0.5 pixels/ms for a canvas of a few hundred pixels, experiment.

map and constrain.

Two utility functions you will use constantly:

re scales a number from one range to another. If value is 0.5 and your source range is 0, 1, mapping to 0, 400 gives 200. This is pure linear interpolation, nothing magic.

clamps a number so it never exits a range. Use it to keep a variable from escaping the canvas, or to prevent a speed from going negative.

map and constrain together are your main tools for translating between coordinate systems and keeping values in sensible bounds.

The Workflow (copy this).
Sketch the state you need. Before writing code, ask: what does this animation need to remember between frames? Write it down. A bouncing ball needs: position (x, y), velocity (vx, vy). That's it.
Declare all state variables at global scope before setup. Give them sensible starting values.
In setup: create the canvas, optionally set frameRate, do any one time initialization.
In draw: follow the three part structure every frame:
Clear, call background to wipe the previous frame.
Update, mutate state variables (position += velocity, check collisions, flip velocity).
Draw, render everything using the updated state.
Add edge checks after the update. For a bounce: (where r is radius). Do this for all four edges.
Convert to deltaTime once the logic works frame by frame. Change speed from pixels/frame to pixels/ms, then multiply all velocity applications by deltaTime. Verify by calling, the visual speed should be unchanged.
Use map and constrain whenever you translate values. Never hardcode magic numbers; map input ranges to output ranges so the sketch stays flexible.

Produce the Artifact.

Below is the full bouncing ball sketch, built in stages so each piece is visible.

Stage 1, Ball moves in one direction, no bounce.

Run this. The ball slides right and disappears off screen. Good, the update then draw idiom is working. Now add the bounce.

Stage 2, Bounce on left and right walls.

Note the clamping lines ( etc.), without these, at high speeds the ball can overshoot the wall on one frame, find itself outside on the next check, and bounce back and forth in an infinite loop (tunneling). Clamping snaps it to the boundary before reversing direction.

Stage 3, Full four wall bounce.

This is the complete bounce. Four independent checks, each clamping and flipping the appropriate velocity component.

Stage 4, Frame rate independent with deltaTime.

Test: uncomment. The ball should travel at the same apparent speed as at 60 fps. If it does, your motion is frame rate independent. Comment it back out.

Stage 5, Speed driven by a variable, user controlled.

Add a speed multiplier that can be changed by pressing keys:

Now the ball's speed is driven by a variable that the user can modify at runtime. This is the shape of most real sketches: a set of global parameters, updated by input, used each frame to drive drawing.

Bonus, map to color the ball by speed.

Inside draw, after the bounce checks, try:

Now the ball shifts from cool blue at slow speed to hot red at full speed, map doing exactly what it was designed for.

Pitfalls.
Declaring state inside draw, the variable that forgets.

Symptom: The animation doesn't move; the shape is always in the same place.

Cause:

Fix: Move the declaration outside draw.
Drawing before updating, one frame visual lag.

Symptom: Hard to notice in simple sketches, but trails and collision effects are subtly wrong. The shape appears to start at its initial position for one extra frame.

Cause:

Fix: Update, then draw. Always.
Tunneling, ball escapes through walls at high speed.

Symptom: The ball occasionally passes through a wall and disappears, especially after you increase speed.

Cause: If is large enough that the ball moves past the wall in a single frame, the bounce check fires but the ball is already outside. On the next frame it's still outside, bounces again, moves outside in the other direction, and oscillates stuck in the wall or escapes entirely.

Fix: Clamp position to the boundary before (or simultaneously with) reversing velocity:

If tunneling still occurs at very high speeds, you need sub step collision, beyond this lesson's scope.
Forgetting deltaTime units, speed feels different than expected.

Symptom: After switching to deltaTime, the ball moves at an unexpected speed, or the speed feels wildly different when you lower frameRate.

Cause: Still thinking in pixels/frame instead of pixels/millisecond.

Fix: At 60 fps each frame is 16.67 ms. A speed of 3 px/frame becomes 3 / 16.67 ≈ 0.18 px/ms. Convert old per frame speeds by dividing by your target frame interval in ms.
map without understanding the domain.

Symptom: map produces values outside the expected range, or goes in the wrong direction.

Cause:

This is valid, p5's map allows inverted ranges and does not clamp output by default. If mouseX goes outside 0, 400, the output goes outside 80, 10.

Fix: Pass a fifth and sixth argument to map to clamp. The last boolean true clamps the output to out1, out2 regardless of input. Or follow map with constrain explicitly.
Using frameCount for timing instead of deltaTime.

Symptom: Timed events  fire at different real world intervals depending on frame rate.

Cause: frameCount counts frames, not time. At 30 fps, frameCount 60 arrives after 2 seconds. At 60 fps, after 1 second.

Fix: Track elapsed time with a custom accumulator:

This fires every real second regardless of frame rate.

Terms Used.

Global scope, The scope outside all functions in a sketch. Variables declared here persist for the lifetime of the program and are accessible from setup, draw, and any event handlers.

Frame, One execution of draw. Each frame produces one rendered image. The sequence of frames at speed creates the illusion of motion.

frameCount, A p5 built in integer that increments by 1 each time draw runs. Starts at 1 on the first frame.

frameRate, Called with no arguments, returns the measured current frame rate. Called with a number, sets the target frame rate. The browser may not honor the target precisely.

deltaTime, A p5 built in number (in milliseconds) representing the elapsed time between the start of the previous frame and the start of the current frame. Use it to make motion frame rate independent.

Velocity, The rate of change of position. Stored as a variable (vx, vy), applied to position each frame. Flipping its sign reverses direction.

Frame rate independence, Motion that covers the same real world distance per second regardless of how many frames per second the sketch achieves. Achieved by multiplying speed by deltaTime.

Tunneling, A collision failure mode where a fast moving object skips past a boundary entirely in a single frame because it moved further than the boundary thickness. Fixed by clamping position after the boundary check.

map(value, start1, stop1, start2, stop2), Linearly re scales a value from one numeric range to another. The sixth argument true enables output clamping.

constrain(value, low, high), Clamps a value so it never falls below low or above high. Returns low if value high, otherwise returns value unchanged.

Update then draw, The canonical animation idiom: mutate state variables first, then render using the updated values. Reversing the order causes the drawing to lag one frame behind.

Going Deeper.

You now have the essential animation vocabulary: global state, the update then draw idiom, velocity, bouncing, and frame rate independence. Several natural next directions:

Multiple bouncing objects, Instead of one x/y/vx/vy set, you want an array of objects, each with its own state. That is the entry point to classes and particle systems, which is exactly where rung 6 (Vectors and Particle Systems) lives.

Input driven state, Right now the ball moves on its own. What if mouseX controlled speed? What if a click spawned a new ball? That is rung 4 (Interaction: Mouse, Keyboard, and Touch), and it builds directly on the global state idiom you practiced here.

Organic motion, map and linear velocity produce mechanical, predictable paths. Rung 7 (The Motion Toolkit) introduces trig, Perlin noise, and easing, the tools that make motion feel alive rather than robotic.

The bridge to rung 4: Now that you understand how variables thread state across frames, rung 4 shows you how to change that state in response to discrete events, a click, a keypress, a touch, rather than letting it evolve automatically. The pattern is the same; only the source of change differs.


Part 8. Interaction Mouse Keyboard Touch.

Interaction: Mouse, Keyboard, and Touch.
Listening to the human: Make your sketch respond to the user by distinguishing continuous polling from discrete events, and turning raw input into persistent program state.

Tier: Novice Lesson handle: Build a small drawing tool: drag to paint a continuous line, press number keys to switch brush color, press a key to clear the canvas, and have it respond to touch on mobile.

Intuition.

Imagine you are drawing on paper with a marker. Two very different things can happen: you can drag the marker across the page continuously, leaving a trail wherever the tip touches, and you can also click the cap on and off, a discrete action that switches something on or off but does not leave a mark on its own.

p5.js exposes input in exactly these two ways, and conflating them is the most common beginner mistake.

Continuous polling is for anything that varies smoothly from frame to frame. Every time draw fires, you simply read the current value of a system variable like mouseX. There is no event, you just look at the number whenever you need it. The mouse cursor's position is the canonical example. It exists whether the mouse is moving or not, and its value at any given frame is all you care about.

Discrete events are for things that happen once, a click, a key press, a finger lifting off the screen. p5 calls a specific function at the moment the event occurs, and never again until the next occurrence. You do not poll for these; you define a callback and p5 calls it for you. The canonical examples are mousePressed and keyPressed.

The mental model that makes all of this click: your sketch is a loop running 60 times per second. Each iteration of draw is one frame. Continuous variables live in that loop, they are just data p5 keeps updated for you. Events are interrupts that fire once, outside the loop, and your job is to use them to update state variables that the loop then reads.

Once you grasp that distinction, the whole input system falls into place.

What's Actually Happening.

The p5.js Input Model.

When p5 runs in a browser, it registers native browser event listeners (for mousemove, mousedown, mouseup, keydown, keyup, touchstart, touchmove, touchend) on the canvas element. On every frame, it also updates a set of system variables that shadow the most recent event data. When an event fires, p5 calls the corresponding function you define, if you define one. If you do not define mousePressed, nothing breaks; the event is silently ignored.

This design means you never interact with the DOM event system directly in ordinary p5 sketches. p5 is the adapter layer.

Discrete events update state once; the continuous draw loop reads that state every frame.

System Variables (Continuous).

These are updated by p5 before each call to draw. Reading them inside draw gives you the current frame's value. Reading pmouseX gives you last frame's value, which is enormously useful for drawing lines between where the mouse was and where it is now, producing smooth strokes rather than scattered dots.

Event Functions (Discrete).

p5 looks for these functions in your sketch and calls them when the corresponding event fires. You do not call them yourself.

The Array.

On mobile, is an array of objects, one per active finger. Each object has. On desktop it is empty. This lets you handle multi touch if you want, or simply use as the primary touch point. p5 also maps single touch events onto mouseX/mouseY on most mobile browsers, so simple sketches often work on touch without any special casing, but you cannot rely on that mapping for every browser and every gesture.

Returning false from Event Functions.

If you return false from a touch event function (touchStarted, touchMoved, touchEnded), p5 calls for you. This is important on mobile: it stops the browser from interpreting the touch as a scroll or zoom gesture, which would cause the page to move around while the user is trying to draw. Always return false from touch handlers when your sketch owns the full viewport.

How keyCode Works.

keyCode is an integer. For letter keys it matches the ASCII uppercase value of the letter (A = 65, B = 66.). For special keys, p5 provides named constants: ENTER, RETURN, TAB, ESCAPE, BACKSPACE, DELETE, SHIFT, CONTROL, ALT, OPTION, UP ARROW, DOWN ARROW, LEFT ARROW, RIGHT ARROW. For number keys across the top of the keyboard, the codes are 49, 57 for, and 48 for. You can also compare against the string in key directly for letters and digits, but key is case sensitive and affected by Shift, so for special keys always use keyCode.

The Workflow (Copy This).

This is the procedure for adding any new kind of input to a p5 sketch.
Identify the input type. Is it something that varies continuously frame to frame (mouse position, whether a key is currently held)? Or is it something that happens once (a click, a key press)?
Choose the access pattern.
Continuous: read a system variable inside draw.
Discrete: define the corresponding event function.
Decide what state the input should change. Input almost never acts directly on the visuals. Instead it updates a state variable (brushColor, isDrawing, canvasNeedsClearing), and draw reads that state and acts on it. This separation keeps your code predictable.
Declare that state variable at the top of the sketch (outside both setup and draw), with a sensible default value.
Write the event function to update the state variable. Keep it short. Do not put drawing code in event functions, let draw do the drawing.
Read the state variable inside draw to drive the visual output.
Test the edge cases: What happens if the mouse leaves the canvas? What if two keys are pressed at once? What happens on mobile?

Produce the Artifact.

You are going to build a small but complete drawing tool. It supports:
Dragging to paint a continuous brush stroke
Pressing, to switch brush color
Pressing c to clear the canvas
Touch support for mobile

Work through it section by section. Each block is complete and correct; read every comment.

Skeleton, Paste and Run.

What Each Section Does.

The palette array. You build it inside setup because color needs p5 to be initialized first. Once built, it never changes, it is configuration data, not mutable state. brushColor is the mutable piece; it points at one element of the palette.

No background in draw. This is the key technique for accumulating marks. Every lesson up to this point has called background at the top of draw to wipe the slate. Here you deliberately omit it. The canvas becomes a persistent surface. The only way to wipe it is the explicit inside the handler.

pmouseX / pmouseY for smooth strokes. If you draw a point at each frame, fast mouse movement leaves gaps between dots, the mouse moved farther in one frame than the dot size. Drawing a line from the previous position to the current position fills those gaps automatically. This is the standard technique for brush strokes in p5.

isDrawing flag. Rather than checking mouseIsPressed directly inside draw, this sketch stores the drawing state in a boolean. Either approach works, but the explicit flag makes the intent clearer and gives you a single place to change when you add more input sources (like touch). Notice how mousePressed and touchStarted both set, and mouseReleased and touchEnded both set it false. The drawing code in draw does not care which device triggered it, it just reads the flag.

works because JavaScript string comparison is character code based, and the digit characters happen to be ordered correctly. converts the string to the integer, and subtracting 1 gives the array index.

Touch. On a phone or tablet, a touch that is not intercepted becomes a scroll or zoom gesture. Returning false from touchStarted, touchMoved, and touchEnded tells p5 to call preventDefault, which suppresses those default behaviors. Without this, the page lurches around every time the user tries to draw.

windowResized. The get function captures the entire canvas as a p5.Image object. After resizeCanvas, the canvas pixels are reset (browsers erase canvas pixels on resize by design), so you call to restore the saved pixels. This is imperfect, if the window grew, the new area will be empty, but for most drawing tools it is the right trade off.

Extending the Sketch.

Once the base is running, try these additions to deepen your understanding:

HUD overlay: Show the current color and brush size without letting the HUD bake into the drawing layer. The technique is to draw the HUD shapes and text after the drawing code, every frame. They will not persist because you never call background, but text drawn fresh every frame over the same spot effectively "stays" there.

Wait, this will leave ghosting because there is no background wipe. To solve it cleanly, draw the HUD to an offscreen buffer (covered in L08) or draw a small opaque rectangle behind it each frame:

Speed sensitive opacity: The faster the mouse moves, the lighter the stroke. This simulates a real brush lifting slightly as it accelerates.

dist gives the Euclidean distance between the two points. map remaps it from the speed range to the alpha range. The fifth argument true clamps the output so alpha never goes below 60.

Right click to erase: The mouseButton system variable tells you which button is pressed.

Note: right click also triggers a browser context menu by default. Suppress it by adding to your HTML:

Or in setup:

Pitfalls.

Pitfall 1: Drawing code inside event functions.

Event functions fire once per event, not once per frame. If you put drawing code there, you get one mark per click, not a smooth stroke. More importantly, you lose control of draw order, event functions fire asynchronously relative to draw, so you can get visual glitches where event triggered drawing happens out of sequence with frame triggered drawing.

Fix: Event functions update state. draw draws.

Pitfall 2: Calling background in draw when you want persistence.

Every frame erases the previous frame's marks. You will see single isolated dots, not a continuous trail.

Fix: Move background to setup and only call it again when you explicitly want to clear (e.g., when the user presses ).

Pitfall 3: Forgetting in touch handlers.

Without, touching the canvas on a phone causes the page to scroll or pinch zoom simultaneously with your sketch's response. The drawing will work, but the page will thrash around it.

Fix: Every touch event function that handles drawing should end with.

Pitfall 4: Using key for special keys.

key for non printable keys is unreliable across browsers. For special keys, always use keyCode with p5's named constants.

Fix:

Pitfall 5: pmouseX/pmouseY at stroke start.

When the user first presses the mouse, pmouseX and pmouseY hold the position from the previous frame, which might be far away from the click point if the mouse moved quickly just before clicking. This causes a long spurious line from the previous hover position to the first painted point.

Fix: Inside mousePressed, set your own "last position" variable to the current position, and use that instead of pmouseX in the drawing line. Alternatively, only draw the line when the mouse has actually moved:

This is strictly more correct than relying on pmouseX, at the cost of two extra variables.

Pitfall 6: Canvas resize wipes pixels.

You learned in L01 that createCanvas initializes a blank canvas. What is less obvious is that resizeCanvas also blanks the canvas, it is a browser level constraint, not a p5 quirk. If you resize the window without saving and restoring the canvas content, the user's drawing disappears.

Fix: Use get before resizeCanvas and image after, as shown in the windowResized function in the main artifact.

Pitfall 7: mouseX/mouseY on mobile.

On most mobile browsers, p5 maps the first touch's position onto mouseX/mouseY. But this mapping is not guaranteed for every browser, every version, or every gesture type. For simple single touch sketches it usually works. For anything you intend to ship as a polished mobile experience, use and directly, and test on a real device.

Terms Used.

System variable, A variable p5 maintains automatically and updates before each call to draw. You read it; p5 writes it. Examples: mouseX, mouseY, key, mouseIsPressed.

Event function, A function p5 calls once when a specific event occurs. You define the function body; p5 calls it. Examples: mousePressed, keyPressed, touchStarted.

Continuous polling, The pattern of reading a system variable on every frame to track something that changes smoothly over time. The opposite of waiting for a discrete event.

Discrete event, An input action that happens once at a specific moment, not continuously. A key press is discrete; holding a key down is continuous (tracked by keyIsPressed).

pmouseX / pmouseY, The position of the mouse at the previous frame, useful for drawing lines between consecutive positions to produce smooth strokes.

mouseIsPressed, Boolean system variable, true on any frame where a mouse button is held down. Useful for continuous polling inside draw.

mouseButton, System variable holding which mouse button triggered the most recent event: LEFT, RIGHT, or CENTER.

key, String system variable holding the character of the most recently pressed key. Affected by Shift and locale; not reliable for non printable keys.

keyCode, Integer system variable holding the numeric code of the most recently pressed key. Use p5's named constants (ENTER, ESCAPE, UP ARROW, etc.) for special keys., Array of active touch points, one per finger. Each element has, and. Empty on desktop.

from touch handlers, Causes p5 to call, suppressing default browser touch behaviors like scroll and pinch zoom. Essential for touch driven canvases.

get, p5 function that captures the current canvas (or a region of it) as a p5.Image object. Used here to preserve drawing content across canvas resizes., Remaps a number from one range to another. The optional sixth argument true clamps the result to the output range., Returns the Euclidean distance between two points. Used here to compute mouse speed from frame to frame.

Going Deeper.

Where to go from here with interaction.

Drag handles. The drawing tool always responds to the mouse wherever it is. More complex sketches need hit testing, checking whether is inside a particular shape before responding. The pattern is straightforward: in mousePressed, check and set a flag like. In draw, if shape.isDragging, update. This pattern appears in almost every interactive sketch with selectable objects.

Debouncing and rate limiting. Some actions should not fire on every keyPressed call. If the user holds down a key, keyPressed fires repeatedly due to key repeat. If that action is expensive (clearing the canvas, triggering a network call), you may want to check a cooldown timer. Store and in the handler.

GUI libraries. Once your sketch has more than a handful of controls, hand rolled key bindings get unwieldy. Look at p5.gui or QuickSettings for drop in slider/color picker panels that wire directly into p5 variables. These free you to focus on the sketch rather than the control surface.

DOM integration. p5 has a DOM library (p5.dom, bundled by default) that lets you create HTML elements, buttons, sliders, input fields, that live alongside your canvas and trigger callbacks. The function is and you chain onto it. This is the right approach when you want proper accessible controls rather than keyboard shortcuts.

Gamepad input. The p5.gamepad addon wraps the browser Gamepad API for sketch control. Useful if your drawing tool doubles as a game or installation.

Bridge to L05: Transforms and the Matrix Stack.

The drawing tool you just built responds to input, but everything you draw is still placed in absolute canvas coordinates, you think in terms of pixels from the top left corner. The next lesson removes that constraint entirely. Instead of computing where a rotated or orbiting shape should be, you move and rotate the coordinate system itself, then draw as if everything is at the origin. This is the foundation for all hierarchical motion, wheels that spin inside car bodies that drive along a road, and it begins with translate, rotate, and the push/pop stack that keeps transforms from leaking between shapes.


Part 9. Transforms Push Pop Matrix.

Transforms and the Matrix Stack.
Stop doing the math yourself: move the coordinate system to where you need it, draw at the origin, and let p5 handle the geometry.

Tier: Intermediate Lesson handle: Draw a clock or a rotating solar system, each hand/planet is a function that draws at, positioned and oriented entirely with translate/rotate inside matched push/pop pairs, no manual coordinate math.

Intuition.

Imagine you are a painter standing in front of a wall sized canvas. The canvas is fixed; you have to walk to wherever you want to paint. Now imagine a different studio: instead of you walking to the canvas, the entire canvas slides, rotates, and scales under your brush. You always paint in the same spot, right in front of you, and the canvas does the moving.

That second studio is what translate, rotate, and scale do in p5. They do not move your shapes. They move the coordinate system, the invisible grid that tells p5 where is, which direction is "right", and how big a unit is. Your shapes always get drawn at whatever currently is; the transforms determine where that happens to be on screen.

This sounds like a minor reframing, but it is a profound shift in how you think about placement. Consider a clock hand. Without transforms, you have to compute the tip position by hand:

You need to know cx, cy, handLength, angle simultaneously every time you want to place anything. With transforms:

Each concern is isolated: position, orientation, and shape are independent lines of code. Add a second hand? Copy the block, change the angle. Add a minute marker at the tip of the second hand? Nest another inside. The math composes automatically.

What's Actually Happening.

The current transformation matrix (CTM).

Underneath every p5 sketch is a hidden 3 no 3 matrix called the current transformation matrix (CTM). Every time p5 draws a point at, it first multiplies that point by the CTM to get the actual pixel position on screen. At the start of draw, the CTM is the identity, is the top left corner, x increases right, y increases down, one unit equals one pixel.

When you call, the CTM is multiplied by a translation matrix; the origin shifts by., the CTM is multiplied by a rotation matrix; the axes tilt., the CTM is multiplied by a scale matrix; units grow or shrink.

These multiplications accumulate. Each call modifies the CTM in place, relative to wherever it currently is. This is the key insight behind "order matters":

Both move and rotate, but they produce completely different results because the second transform is applied in the coordinate system produced by the first.

Mental model: think of transforms as stacking instructions on a to do list. p5 executes them top to bottom before placing your shape. Reversing the order changes what each instruction acts upon.

The matrix stack.

A single CTM per sketch would be catastrophic for modular drawing, every function that transforms would corrupt the global state for everything drawn after it. The matrix stack is the solution.

The stack is a pile of saved CTM snapshots:
push, takes a snapshot of the current CTM (and current style settings, fill, stroke, strokeWeight, etc.) and pushes it onto the stack.
pop, discards the current CTM and restores the most recently pushed snapshot.

Think of it as a bookmark. You say "remember where we are now", do some transforms and drawing, then say "go back to the bookmark". Everything you drew stays on screen; only the CTM (and style settings) rewinds.

The stack can be nested arbitrarily. Each push saves whatever CTM is currently active, even if that CTM is already the product of several previous transforms. This is how hierarchical objects work.

Angles: radians and degrees.

By default, p5 measures angles in radians. A full circle is TWO PI ( 6.283). If you prefer degrees, call in setup and p5 will interpret every angle argument as degrees from that point on.

Both are equally correct; pick one and stay consistent. Mixing them in the same sketch without careful tracking is a classic source of bugs (covered in Pitfalls below).

The Workflow (copy this).

Follow this sequence every time you add a transformed object to a sketch.

1. Identify the natural origin of your object.
Where does it make sense for the object to be drawn if the world were centered exactly on it? A clock hand pivots at the clock center, so draw it as if is the pivot. A planet orbits the sun, so draw it as if is the sun. A robot arm joint pivots at its own base.

2. Write a drawing function that assumes is that origin.

No coordinates from the outside world live inside this function.

3. Wrap every call site in a matched push/pop pair.

4. Inside the pair, apply transforms in this order: translate first, then rotate, then scale.
This order is almost always what you want, it moves the origin to the right place, then spins/scales in place.

5. For nested objects, add an inner push/pop inside the outer one.

6. Verify the stack is balanced: every push has exactly one matching pop.
Unbalanced pairs are silent bugs, the sketch will keep running but transforms will accumulate or be lost.

Produce the Artifact.

Build a complete analog clock. It demonstrates every concept: translate to the center, rotate by a time derived angle, draw each hand as a vertical line at the origin, nest transforms for tick marks.

How to read this sketch:
in draw shifts the origin to the center once, so every subsequent call, face, hands, ticks, works in clock centered coordinates.
drawHand receives an angle in degrees, rotates by it, and draws a horizontal line from the origin. The corrects for p5's 0° pointing right; subtracting 90 makes 0° point up.
Each tick mark in drawFace gets its own pair. The loop rotates degrees, translates outward to the rim, and draws a short vertical line. After pop, the next iteration starts fresh.
The hour hand angle adds a fraction of the minute so the hand moves smoothly between hour marks rather than jumping.

Extension: add a solar system

The Moon's position relative to Earth is entirely computed by nested transforms. You did not calculate a single absolute pixel coordinate.

Pitfalls.
Forgetting pop, the transform leak.

If you call push without a matching pop, every subsequent frame accumulates the transforms from that call. Shapes drift, spin, or shrink over time for no apparent reason.

Fix: always write push and pop as a pair immediately, before adding anything in between. Some developers use indentation (as in the examples above) to make nesting visually obvious.
Mixing angleMode mid sketch.

Calling in setup and then calling inside a drawing function (or vice versa) leaves the mode changed globally for everything after it, unless you reset it.

Fix: pick one angle mode for the whole sketch. If you must mix (e.g., a library function expects radians), convert explicitly with the radians and degrees helper functions rather than switching the mode:
Wrong transform order (translate after rotate).

If you rotate first and then translate, the translation moves along the rotated axes, not the original ones. This is correct for some effects (sliding along a local axis) but is almost always surprising when you wanted to move to a fixed world position and then rotate there.

Rule of thumb for placing an object: translate to the position, then rotate and scale in place.
scale stretching stroke weight.

doubles everything, including stroke weight. A inside a block renders as 4 pixels wide.

Fix: divide your strokeWeight by the scale factor, or apply strokeWeight before scale:

Alternatively, set stroke weight inside your drawing function after all scales are applied, knowing the visual size will be scaled.
push/pop inside setup or one time drawing, unnecessary but harmless.

push/pop is needed when you want to isolate transforms that happen inside draw. In setup, since the canvas is only drawn once and transforms reset each frame, forgetting pop in setup rarely causes observable problems, but it is still bad habit. Stay disciplined.
Using global variables for position instead of transforms.

A common beginner pattern is to pass cx and cy into every drawing function and compute positions internally. This couples the drawing function to the coordinate system and makes nesting painful.

The robust version is easier to reuse, easier to nest, and easier to read.
rotate accumulating in draw without push/pop.

Each frame's rotate adds to whatever the canvas matrix already had. The result is a spinning rectangle that accelerates rather than rotating by the explicit amount. The fix is either wrapping in push/pop, or passing the absolute angle (not an increment) to rotate, since p5 resets the CTM at the start of each frame when you use push/pop.

Actually: p5 does not automatically reset the CTM each frame. If you call rotate in draw without push/pop, the rotation accumulates. Always wrap.

Terms Used.

Current Transformation Matrix (CTM)
The hidden 3 no 3 matrix that p5 multiplies every drawn coordinate by before placing it on screen. translate, rotate, and scale each modify the CTM.

translate(tx, ty)
Shifts the origin of the coordinate system by. All subsequent drawing is offset by that amount.

rotate(angle)
Rotates the coordinate system by angle around the current origin. In RADIANS mode (default), a full circle is TWO PI. In DEGREES mode, a full circle is 360.

scale(sx, sy )
Scales the coordinate system. makes everything twice as large. stretches independently on each axis.

push
Saves a snapshot of the current CTM and style settings (fill, stroke, strokeWeight, etc.) onto the matrix stack.

pop
Restores the most recently saved snapshot from the matrix stack, discarding all transforms and style changes made since the matching push.

Matrix stack
The ordered list of saved CTM snapshots. push adds to the top; pop removes from the top (last in, first out). Nesting push/pop pairs corresponds to nesting on this stack.

angleMode(mode)
Sets whether p5 interprets angle arguments as RADIANS (default) or DEGREES. Applies globally until changed.

radians(deg) / degrees(rad)
Utility functions to convert between angle systems without switching angleMode.

Local coordinate space
The coordinate system as seen from inside a push/pop block, after transforms have been applied. A drawing function that uses operates in local space; the caller's transforms define where that space lives in the world.

Hierarchical transforms
Nested push/pop blocks where an inner object's position is defined relative to an outer object's local space. The Moon around Earth example above is hierarchical.

Origin
The point in the current coordinate system. After, the origin is at screen pixel (200, 300).

Going Deeper.

Practice variations on the clock.
Add a smooth sweep to the second hand by using millis for sub second precision instead of second.
Replace line with a rounded rectangle for a more realistic hand shape. Notice how the drawing function does not change, only the shape inside it does.
Add a date ring: a second clock face with 31 positions instead of 60.

Explore non uniform scale.

Try to squash a circle into an ellipse. Notice that scale affects stroke weight independently on each axis, strokes become oval in non uniform scale. This is sometimes useful for stylized effects.

Study applyMatrix and resetMatrix.

p5 exposes for direct 2D affine matrix control, and resetMatrix to slam the CTM back to identity. These are advanced escape hatches; understand the higher level functions first.

Connect to the next rung: vectors and forces.

In Lesson 6 you will replace individual x/y variables with p5.Vector objects. Notice that transforms and vectors are complementary: transforms move the coordinate system, vectors describe motion and direction in that system. A particle system uses vectors to compute positions frame to frame; when you want to draw a particle with a rotated sprite or a trail oriented along its velocity, transforms handle the rotation cleanly, and you will nest a push/pop around each particle exactly the way you nested one around each clock hand here.
Bridge to L06: once you have dozens of particles, each with its own position and velocity, you need p5.Vector to keep the math clean. The push/pop discipline you built in this lesson carries forward unchanged, each particle still draws at after a translate to its position.


Part 10. Vectors And Particle Systems.

Vectors and Particle Systems.
Vector math as the language of motion: Replace scattered x/y variables with p5.Vector, then multiply that pattern across hundreds of independent objects.

Tier: Intermediate Lesson handle: Build a particle system: an emitter spawns particles with velocity vectors, gravity pulls them down, they fade via alpha and are removed when dead, sustaining hundreds of live particles via an array of Particle objects.

Intuition.

Imagine a fireworks shell bursting in the sky. Hundreds of sparks shoot outward in every direction, each one moving independently. Every spark has a position (where it is right now), a velocity (which direction it is heading and how fast), and the invisible hand of gravity pulling it relentlessly downward. As the seconds pass each spark slows, curves into an arc, dims, and winks out.

You could try to track all of this with separate variables, spark1X, spark1Y, spark1SpeedX, spark1SpeedY, spark2X, spark2Y., and you would be defeated before you had ten sparks, never mind two hundred.

The upgrade is vector math. A vector bundles both components of a direction plus magnitude into one value: position is one vector, velocity is one vector, acceleration is one vector. Advancing a particle by one frame then becomes one line. Adding gravity is one more line. The math is the same for one particle or a thousand; you just loop over an array.

That is the whole lesson. Two ideas, combined:
p5.Vector, a pair of numbers that behaves like a mathematical arrow, with operations like add, scale, normalize, and limit built in.
Array of objects, a class describes what one particle knows and can do; a plain JavaScript array holds as many instances as you need; a for loop runs them all.

Put these together and you have the workhorse pattern behind every generative motion sketch you will ever write: fountains, smoke, flocking birds, starfields, explosions, magic spells.

What's actually happening.

Vectors as arrows.

A 2 D vector is just two numbers, an x component and a y component, but thinking of it as an arrow rather than a coordinate gives you the right mental model. The arrow has a direction and a length (called its magnitude). Adding two arrows means placing the tail of the second at the tip of the first and drawing the resultant from origin to tip. Multiplying an arrow by a scalar stretches or shrinks it without changing direction.

p5 wraps this in p5.Vector. The canonical constructor is:

createVector is a p5 sketch level function. You can also write in instance mode; inside a normal sketch createVector is the idiomatic form.

The kinematic update loop.

Classical point mechanics says:

Each frame:
Apply any forces to acceleration (or add them directly to velocity for simpler sketches).
Add acceleration to velocity.
Add velocity to position.
Reset per frame acceleration to zero (so forces don't accumulate incorrectly between frames).

This is Euler integration, not perfectly accurate for long simulations, but plenty good for interactive art. The slight inaccuracy is invisible to the eye when your frame rate is 30 or 60 fps.

Force as a vector.

A force is just a vector you add to acceleration. Gravity is always (small positive y because p5's y axis points down). Wind might be. Friction is a force opposing velocity: take the velocity, normalize it, reverse it, scale by a friction coefficient, add.

The power of modeling forces as vectors is that they compose linearly: apply ten different forces in a single frame by adding ten vectors. Your particle does not need to know how many forces exist; it just accumulates them.

Key p5.Vector methods.

The Particle class pattern.

JavaScript classes let you describe one particle completely:

The sketch holds an array of these and processes them each frame:

Iterating backwards and splicing by index is the standard idiom. Iterating forwards and splicing shifts indices, causing elements to be skipped.

Spawning and culling.

Each frame the emitter pushes one or more new Particle objects onto the array. Each particle has a lifespan, typically a number that starts at 255 and decrements each frame. When lifespan reaches zero (or a particle flies off screen), isDead returns true and the sketch removes it. Population equilibrates: birth rate equals death rate, sustaining a steady cloud of live particles without the array growing forever.

Each particle is in exactly one state at a time; culling removes it from the array once it goes Dead.

The workflow (copy this).
Create p5.Vector values for position and velocity instead of separate x/y variables. Run a tiny sketch: draw a circle at a position vector, add a velocity vector each frame, watch it drift.
Add acceleration and a force. Create a gravity vector. Each frame, then. Observe the parabolic arc.
Add limiting and bounding. Use to cap terminal velocity. Bounce off walls or wrap around using modular arithmetic on position.x and position.y.
Write the Particle class. Give it position, velocity, acceleration, and lifespan fields. Implement update (apply gravity, integrate, decrement lifespan), display (draw with ), and isDead.
Build the emitter loop. Declare in the sketch. Each frame of draw: push a new Particle, then loop backwards over the array calling update, display, and splicing dead ones.
Tune and stylize. Vary initial speed, spread angle, gravity strength, spawn rate, shape, color. Add wind. Make lifespan dependent on initial speed so fast sparks die young.

Produce the artifact.

Below is a complete, runnable particle system. Copy it into the p5.js web editor or a local HTML file. Read every comment; each line maps to a concept from this lesson.

Checkpoint: what you should see.

Move your mouse over the canvas. A continuous stream of colored dots erupts from the cursor, arcs downward under gravity, fades as each particle ages, and disappears, while the particle count shown in the top left stays roughly stable around 200 (spawn rate 3/frame no 70 frames of life ≈ 210). That steady state is the population equilibrium you designed by pairing birth rate with lifespan.

Extend it: wind.

Add wind that pulses with a sine wave:

Because applyForce accepts any vector, adding a second force requires zero changes to the Particle class.

Extend it: burst on click.

One hundred new particles in one event, the population spike drains away naturally as they age out.

Extend it: different emitter shapes.

Spawn along a line:

Spawn in a ring (uses cos/sin from Lesson 7 territory, but you can preview it now):

Pitfalls.
Mutating the shared force vector.

Problem: You pass the same gravity vector into every particle's applyForce, but inside applyForce you call, that is fine. The bug happens when someone writes to reset, that mutates force itself, zeroing gravity for every subsequent particle this frame.

Fix: Never modify the vector passed into applyForce. If you need to scale a force per particle, scale a copy.
Assigning vectors by reference.

Fix: Always use when you want an independent vector. This bites hardest in constructors: if you pass a position vector in and store it directly, the caller retaining that vector and mutating it will teleport your particle.
Iterating forwards while splicing.

Fix: Always iterate backwards when splicing by index, or filter into a new array. The filter approach is clean but allocates a new array every frame, fine for hundreds of particles, something to be aware of for tens of thousands.
Forgetting to reset acceleration.

If you add gravity to acceleration each frame without resetting it, acceleration grows without bound: after 60 frames your particles are moving at 60 no gravity speed. The fix is one line at the end of update. This is why the standard kinematic model is "forces becomes acceleration (reset each frame) becomes velocity becomes position."
Unbounded population growth.

If isDead never returns true, or if your spawn rate is so high that birth always exceeds death, the array grows until the browser chokes.

Fix: Always verify that lifespan reaches zero (log it or draw it to the screen during debugging). Add a hard cap if you need one.
Off screen particles not culled.

A particle that drifts off screen is not visible but still processed every frame. For long running sketches this leaks performance.

Fix: Extend isDead to also return true when the particle is well outside the canvas bounds:
vs.

The second form does not produce a uniform random direction, it favors diagonal directions because the x and y components are independently uniform, making the resulting vector more likely to point toward corners of the unit square than toward cardinal directions. picks a uniformly random angle and places the tip exactly on the unit circle.

Terms used.

Vector, A mathematical object with both magnitude and direction, represented in 2 D as an (x, y) pair. In p5, embodied by the p5.Vector class.

Magnitude, The length of a vector, computed as. Returned by.

Normalize, Scale a vector so its magnitude becomes 1 (a unit vector), preserving direction.

setMag(n), Convenience shorthand for normalize then scale: sets magnitude to exactly n.

limit(max), Clamp a vector's magnitude to at most max without changing direction. Useful for terminal velocity.

p5.Vector.random2D, Static method returning a unit vector pointing in a uniformly random 2 D direction.

Position / Velocity / Acceleration, The three kinematic quantities. Each is a vector. Velocity is the frame to frame change in position; acceleration is the frame to frame change in velocity.

Force, Any vector added to acceleration (or velocity, in simplified models) to influence motion. Examples: gravity, wind, friction.

Euler integration, The simple numerical method of advancing state one timestep at a time: add acceleration to velocity, add velocity to position. Sufficient accuracy for visual art.

Emitter, The origin point (or region) from which new particles are spawned each frame.

Lifespan, A scalar value on each particle, decremented each frame, used both to trigger culling (when it reaches zero) and to drive visual fading (mapped to alpha).

Particle class, A JavaScript class encapsulating a single particle's state (position, velocity, acceleration, lifespan) and behavior (applyForce, update, display, isDead).

Array of objects pattern, Keeping many independent entities in a single JavaScript array and operating on all of them with a loop. The workhorse pattern for generative motion in p5.

Population equilibrium, The steady state where birth rate (new particles per frame) equals death rate (particles dying per frame), keeping array size stable.

Culling, Removing dead particles from the array to prevent unbounded memory growth. Typically done by iterating backwards and splicing, or by filtering.

Static vector methods, Methods called on the class itself rather than an instance, returning a new vector and leaving inputs unchanged, etc. Essential when you do not want to mutate the operands.

Going deeper.

You now have the atom (one particle with vector physics) and the molecule (an array of atoms). The next rung of the curriculum turns this raw machinery into expressive, organic feeling motion.

Immediately useful extensions to try before moving on:
Friction as a force: Each frame, apply a force equal to. Watch particles coast to a stop rather than flying forever.
Attraction / repulsion: Compute a vector from particle to mouse with, set its magnitude to a small constant, and add it as a force. Particles will orbit the mouse.
Particle, particle interaction (basic): Iterate every pair, compute separation distance, apply repulsion if below a threshold. This is O(n²), you will feel it at a few thousand particles, which is a preview of why Lesson 10 covers performance.

Going further into forces:

Daniel Shiffman's The Nature of Code (free online at natureofcode.com) is the definitive treatment of everything introduced here, covering springs, oscillators, cellular automata, and steering behaviors, all built on the same p5.Vector foundation you just learned.

Bridge to Lesson 7 (The Motion Toolkit):

The particle system you built uses uniform random initial velocities. That produces visually noisy, "explode in all directions" motion. Lesson 7 introduces Perlin noise, a smooth, correlated random function, and trigonometry for targeting and rhythm. Replace with a noise driven angle and your emitter suddenly breathes instead of explodes. That is the next rung: same array of particles skeleton, much richer math driving the motion.


Part 11. Math For Motion Trig Noise Easing.

The Motion Toolkit: Trig, Noise, and Easing.
Math as vocabulary: sin, cos, atan2, Perlin noise, and lerp are the words that separate mechanical motion from motion that feels alive.

Tier: Advanced Lesson handle: Create a flow field: sample 2D Perlin noise across a grid to produce an angle at each cell, then push particles along those angles to render flowing, organic line art that re seeds reproducibly.

Intuition.

Picture three different artists drawing the same river.

The first draws a straight line with a ruler. Clean, precise, but wrong, no river on earth moves in a straight line.

The second draws by rolling dice at every step: jag left, jag right, jag down, jag up. This produces something chaotic and scratchy. Rivers don't move like that either.

The third closes their eyes and sways a brush slowly through the air, making gentle S curves, the stroke rises, falls, rises again, each bend naturally connected to the previous one. That's the river.

These three artists represent the three motion tools you are going to internalize in this lesson.

The ruler is trigonometry, sin and cos. They produce perfectly smooth, rhythmic repetition. A spinning wheel, a swinging pendulum, a bouncing spring, a shape that orbits another shape. The output is completely predictable because trig is deterministic. You know exactly where a point will be at any time t.

The dice are random. Each call is independent of every other call. Random numbers have their place, sudden events, one time decisions, initial scattering of particles, but as a driver of frame to frame motion they produce jitter, not flow.

The swaying brush is Perlin noise. noise is a function that looks random on any given call but is secretly correlated with its neighbors. Nearby inputs produce nearby outputs. Slide your input along slowly and the output glides: up a little, then down a little, then up again. The output forms smooth hills and valleys in any number of dimensions. This is what makes motion feel organic.

Between those two extremes, the rigid ruler and the swaying brush, lives easing. lerp (linear interpolation) is the simplest member of the easing family: given a start value, an end value, and a fraction between 0 and 1, it returns the value that fraction of the way from start to end. When you apply it recursively each frame, always moving a fraction of the remaining distance, a chasing, catching, settling behavior emerges naturally. This is how UI elements slide into place with that satisfying deceleration.

The artifact for this lesson is a flow field: a grid of angles derived from 2D Perlin noise that steers hundreds of particles across the canvas, producing organic line art. Building it forces you to use every tool in this toolkit at once.

What's Actually Happening.

Trigonometry: sin, cos, and atan2.

Sine and cosine are functions of an angle. In p5.js (and most creative coding contexts) angles are in radians by default unless you call.

The key identity is this: if you stand at the origin and point in direction angle, then:
is how far you move in the x direction per unit of step
is how far you move in the y direction per unit of step

This means is always a unit vector, a direction of length 1 pointing wherever angle points. To move a particle in a given direction at a given speed:

That's the fundamental motion formula. Everything, flow fields, orbits, spirals, descends from it.

Sine also works as an oscillator. oscillates between 1 and 1 as t grows. If you feed it frameCount scaled by some frequency, you get smooth periodic motion:

The amplitude (100) controls how tall the wave is. The frequency (0.05) controls how fast it oscillates. Double the frequency, the wave cycles twice as fast.

runs the same relationship in reverse. Given a vector, for instance, the direction from an enemy to the player, it returns the angle of that vector. This is how you make a turret aim:

Note the argument order, not. This is a classic trap.

Perlin Noise.

p5.js exposes, and. The function always returns a value between 0 and 1. The critical property: inputs that are close together produce outputs that are close together. The "bumpiness" of the noise landscape is controlled by two things:

Scale of your input: If you pass, the input marches by 1 each frame, which is large, so the output jumps around a lot. If you pass, the input moves slowly, and the output glides. The scale factor is sometimes called the zoom on the noise field. Smaller means more zoomed out, smoother.

Octaves and falloff: By default p5 noise has a certain roughness. lets you add octaves (lod = level of detail) for finer texture, and control how much influence each octave has (falloff). More octaves = more fine grained detail. You rarely need to touch this, but it exists.

For a 2D flow field you sample where x and y are grid cell coordinates, and scale is a small number like 0.005. This produces a smooth 2D landscape of values in 0, 1 that you then map to angles.

noiseSeed and randomSeed.

Both noise and random are deterministic given their seed. By default the seed changes each time the sketch runs. Call before your first noise call and the noise landscape is frozen to that seed, your sketch produces the same output every time. Same for.

This matters for generative art: you want to be able to share a seed number and have someone else reproduce your exact piece. The canonical pattern is to pick a seed, print it to the console, and use it. If you love the output, you have the seed. If you want variety, change the seed.

lerp and Easing.

returns. When you get start. When you get end. When you get the midpoint.

The trick that produces smooth following behavior is to call lerp each frame with a fixed small t, using the current value as the new start:

Each frame you close 10% of the remaining gap. The object accelerates when far away (because 10% of a large gap is a large move) and decelerates as it approaches (because 10% of a tiny gap is a tiny move). This is called exponential easing or asymptotic lerp. It never quite arrives, mathematically it approaches the target forever, but in practice it looks like it arrives cleanly because the remaining distance becomes sub pixel.

For flow fields, lerp shows up when you want particles to smoothly interpolate their color, opacity, or speed based on their position in the noise field.

does the same thing for colors, blending two p5 Color objects by fraction t.

The Flow Field.

A flow field is a 2D grid where every cell stores an angle. When a particle is at position, you look up which cell it's in, read that cell's angle, and steer the particle in that direction.

The grid is coarser than the canvas, each cell might be 20 no 20 pixels. This coarseness is intentional: you don't want every pixel to have a different direction; you want large sweeping regions that gradually curve into each other.

The angles come from Perlin noise. The map function rescales the noise output from 0,1 to 0, TWO PI, giving you a full circle of possible directions.

Particles then swim through this invisible field. Over time they trace paths that follow the noise landscape's topology, curving around "hills," spiraling into "valleys", producing the characteristic flow field aesthetic.

The Workflow (Copy This).
Pick a seed and set it. Call noiseSeed and randomSeed at the top of setup. Print the seed to the console so you can reproduce the result.
Choose your noise scale. Start with something like to. Too large and the field is chaotic; too small and it looks like one big sweep with no interesting variation.
Build the angle grid. In setup, loop over a grid of cells. For each cell at, call and map it to an angle in. Store the result in a 2D array.
Create particles. In setup, scatter particles randomly across the canvas. Each particle needs: x, y, prevX, prevY (for drawing a line segment), and optionally speed and color.
Each frame, update all particles. For each particle:
Look up the grid cell.
Read the angle at that cell.
Step.
Draw a line from to.
Update.
Wrap or respawn particles that leave the canvas.
Don't call background in draw. The lines accumulate, that's the art. The canvas is your paper, and particles are the pen. If you call background each frame you erase their history.
Stop drawing when it looks done. Call noLoop after a fixed number of frames, or let the user press a key to freeze the image. Alternatively, let it run until the canvas is saturated.
Add a key press to re seed. When the user presses 's', pick a new seed, clear the canvas, reinitialize the grid and particles, and call loop again. This gives you an interactive exploration tool.

Produce the Artifact.

Here is a complete, runnable flow field. Read it section by section.

What to notice in this code.

in the angle mapping. Mapping noise to gives every direction once. Mapping to lets the field curve more aggressively, a particle can effectively make a full loop. Experiment with multipliers between 1 and 4. Lower values produce broad sweeping fields; higher values produce turbulent spiraling ones.

Age based alpha fade. The branch fades a particle in during its first 10% of life, then fades it out over the remaining 90%. This prevents harsh pop on and pop off artifacts where a particle suddenly appears or vanishes.

No background in draw. Lines accumulate directly on the canvas. The deep dark background is painted once in reseed. This is the compositing pattern from Lesson 6's particle trail, here it produces the characteristic "wire drawing" look of flow fields.

Staggered initial ages. means particles start at random points in their lifespan. Without this, all 600 particles are born at frame 0 and die at frame 400 simultaneously, causing a visible flash and restart artifact.

The save key. bakes the seed into the filename. If you share this PNG, the seed is right there in the name.

Extensions to try.

Once the base field works, these modifications each teach something specific:

Time varying field. Add a third noise dimension driven by frameCount:

Now rebuild the field inside draw each frame instead of once in setup. The field slowly evolves, and particles swim through a living, breathing current. The cost is that you call noise times per frame, fine for moderate grid sizes, expensive for large ones.

Color from field angle. Instead of giving each particle a random hue, derive it from the local angle:

Now color encodes direction. Rightward flowing particles are one hue, upward flowing another. The color map itself becomes information.

Speed from noise. Sample a second, offset noise value to modulate speed:

The offset  shifts to a different region of the noise landscape so speed and angle are uncorrelated.

Oscillating stroke weight. Use to pulse the line thickness as each particle ages. Combined with alpha, this gives strokes a handmade, calligraphic feel.

Pitfalls.
Noise that jumps instead of flows.

Symptom: The field looks like static; particles scatter randomly.

Cause: Your noise scale is too large. Passing integers ( where col and row are 0, 1, 2.) steps the noise by 1 per cell. Perlin noise can change substantially over a step of 1.

Fix: Multiply by a small scale factor. Start at 0.005 and tune from there. Smaller values produce smoother fields.
All particles pile up in one corner.

Symptom: After a few hundred frames the canvas is nearly empty except for a dense cluster.

Cause: The noise field has a strong attractor, a region where all angles converge. Particles find it and accumulate. This is actually correct behavior; it's the field's topology showing itself.

Fix 1: Accept it, the attractor is interesting visual structure. Reduce LIFESPAN so particles respawn before reaching it.

Fix 2: Increase the noise scale slightly so the field has more variation and fewer strong attractors.

Fix 3: Add a small random jitter to each particle's step. This helps particles escape weak attractors but softens the flowing look.
atan2 arguments transposed.

Symptom: Aiming code points 90 degrees off from the target.

Cause: instead of. In p5 the signature is, the vertical component first. This is the standard mathematical convention but it's easy to flip.

Fix: Always write it as. Read it as "how far up, how far right."
Forgot to store prevX/prevY before stepping.

Symptom: Lines are drawn from random positions each frame, or particles leave long diagonal streaks that ignore the field.

Cause: Updating x and y before recording prevX and prevY, or not recording them at all.

Fix: Always do this in order:
lerp with t = 1 does not interpolate.

Symptom: The value teleports to the target instantly instead of sliding.

Cause: returns target exactly, every frame. There's no easing.

Fix: Use a small t for chasing behavior: to gives a satisfying deceleration. The closer to 0, the slower and softer the arrival.
Calling noiseSeed after the first noise call doesn't reset past values.

Symptom: Even after calling, the field looks the same.

Cause: noiseSeed works correctly, the field looks the same because you forgot to rebuild after reseeding. The angles are cached from the old seed.

Fix: Always rebuild the field immediately after calling noiseSeed. In the pattern above, reseed calls buildField every time.
Particles spawn out of bounds and look up invalid grid cells.

Symptom: JavaScript error, or particles teleport erratically.

Cause: Particle position goes slightly outside or, making col or row out of range for the field array.

Fix: Use constrain before accessing the grid:
Confusing degrees and radians.

Symptom: Particles move in strange directions; sin/cos produce unexpected values; atan2 output seems wrong.

Cause: p5 defaults to radians for all trig and noise to angle math. If you somewhere, it affects sin, cos, rotate, and atan2 globally.

Fix: Stick to radians for this sketch. Remove any call. If you map noise to angles, map to (or a multiple), not.

Terms Used.

Radian, The natural unit of angle. One full rotation is TWO PI radians ( 6.28). A half rotation is PI. A quarter rotation is HALF PI.

sin / cos, Trigonometric functions that decompose an angle into vertical and horizontal components, respectively. The pair is always a unit vector in direction a.

atan2(y, x), The inverse: given a vector, return its angle. Note: y argument comes first.

Oscillation, Periodic back and forth motion. oscillates between 1 and 1 as t increases.

Amplitude, The maximum displacement of an oscillation from its center. In, A is the amplitude.

Frequency, How fast an oscillation cycles. In, f is the frequency factor.

Perlin noise / noise, A smooth pseudorandom function invented by Ken Perlin. Inputs close together produce outputs close together, giving smooth gradients rather than jitter., Controls the octave count and falloff of the noise function, adjusting its roughness., Seeds the Perlin noise function so it produces identical output for the same inputs across runs., Seeds p5's random function for reproducibility.

Noise scale, The factor multiplied to coordinates before passing them to noise. Smaller scale = smoother, more zoomed out noise landscape., Linearly rescales value from the input range to the output range., Linear interpolation: returns the point t fraction of the way from a to b. t is in 0, 1., Same as lerp but for Color objects.

Exponential easing / asymptotic lerp, Applying each frame produces a motion that decelerates as it approaches the target, because each step closes a fixed fraction of the remaining distance.

Flow field, A 2D grid in which each cell stores a direction angle. Particles sample the cell they're in and travel in that direction, accumulating to reveal the field's structure as line art., Clamps n to the range. Essential for safe array indexing when positions drift near the canvas edge.

Attractor, A region of a flow field where angles converge, causing particles to accumulate.

Staggered lifespans, Initializing particles with random ages so they don't all die and respawn simultaneously.

Going Deeper.

You now hold the vocabulary of organic motion. The natural extensions from here:

Combine trig and noise. Rotate the noise angle by a trig offset. The trig adds global pulsing on top of the noise's local variation, your field breathes.

3D noise for time. Replace the 2D field rebuild with where t grows slowly. The field evolves over time without discontinuous jumps. This is the canonical animated flow field.

Curl noise. Instead of reading one noise value per cell, read four nearby values and compute their spatial derivative. The resulting vector field has zero divergence, particles loop and swirl without piling up. This is the fluid simulation trick.

Easing libraries. Robert Penner's easing equations (ease in quad, ease out cubic, ease in out elastic, and so on) are the standard vocabulary for UI and animation polish. They're all functions that take t in 0, 1 and return a shaped t. They're worth having in your toolkit alongside lerp.

Export. Lesson 9 covers saving frames and compositing them into video, and saving at higher resolution for print. Your flow field output is a natural first piece to export, the static image format suits it perfectly.

The next rung, Lesson 8: Images, Pixels, and Offscreen Buffers, treats images as data. You will read the raw pixel array of a source image and use the pixel colors to steer or color your particles. Imagine a flow field where particle hue comes from an underlying photograph, or where particles are only spawned on the bright regions of a face. The bridge from this lesson is that you already know how to steer a particle with an angle and color it from a value, in L08 the angle and color come from image pixels instead of from noise.


Part 12. Images Pixels And Offscreen Buffers.

Images, Pixels, and Offscreen Buffers.
Images are data: read pixels directly from a photo and use them to drive generative output, composited through offscreen buffers.

Tier: Advanced Lesson handle: Build an image reinterpreter: load a photo, read its pixels, and re render it as a grid of shapes whose size/color samples the source pixels, compositing onto an offscreen createGraphics buffer.

Intuition.

Think about how a pointillist painter like Seurat worked. He didn't copy the scene onto canvas stroke for stroke, he stood back, sampled the color of each region of his subject, and placed a dot of that color. Step close and you see dots. Step back and your eye fuses them into a coherent image. His brain was doing what we're going to make p5 do: treat the subject as a grid of color samples and re express those samples as discrete marks.

That is the heart of this lesson. A photograph is not magic, it is a rectangular grid of numbers. Each cell holds four values: red, green, blue, and alpha. When you load an image in p5, you can crack it open and read any of those numbers directly. Once you have a color value, you can use it for anything: the fill of a circle, the length of a line, the brightness of a rectangle. The image stops being decoration and becomes a data source.

The second concept is the offscreen buffer. Imagine you are building a scene with multiple layers of acetate stacked on a lightbox. You paint each layer separately, background wash, mid ground silhouettes, foreground detail, and only then stack them. createGraphics gives you exactly that: a second canvas that lives in memory. You draw onto it independently, then stamp it onto the main canvas whenever you like. This lets you cache expensive operations (you only recompute a layer when its inputs change), composite with blend modes, and keep concerns cleanly separated.

What's Actually Happening.

Loading images: preload and loadImage.

p5 runs setup almost immediately after the page loads. Network requests, like fetching an image file, are asynchronous. If you call loadImage inside setup, the image object often isn't ready by the time your first draw fires, so you'd try to read pixels from something that hasn't arrived yet.

p5 solves this with a dedicated lifecycle hook: preload. Any loadImage (or loadFont, loadJSON, etc.) call placed inside preload causes p5 to pause and wait until every asset has fully loaded before it calls setup. No callbacks, no promises, p5 handles the synchronization for you.

The returned object is a p5.Image. It knows its width and height in pixels, and it carries the raw pixel data once you call loadPixels on it.

Drawing an image: image.

The simplest thing you can do with a loaded image is display it:

The nine argument form is powerful: it lets you crop and zoom into any sub region of the image without loading a second file.

tint and blendMode.

Before calling image, call to colorize the image or adjust its opacity. makes the image 50% transparent. tints it red. Reset with noTint.

blendMode changes how pixels from a new draw call combine with what is already on the canvas. The default is BLEND (normal alpha compositing). Other modes, ADD, MULTIPLY, SCREEN, OVERLAY, DIFFERENCE, work exactly as they do in Photoshop. makes overlapping bright areas blow out to white, useful for glow effects. Always reset with when you're done, because blendMode persists like fill does.

Direct pixel access: loadPixels, updatePixels.

This is the mechanism that lets you treat images as data. The pixels array is a flat, one dimensional Uint8ClampedArray where every four consecutive entries represent one pixel. For a 100 no 100 image, the array has 40 000 entries (100 no 100 no 4).

To find the pixel at column x, row y in an image (or the main canvas) of width w:

Crucially, you must call loadPixels first. This copies the pixel data from the GPU framebuffer into the JavaScript array. Without it, the array is stale or empty.

If you modify and want to push the changes back to the canvas, call updatePixels afterward.

Both the main canvas and any p5.Image object have their own pixels array and their own loadPixels / updatePixels methods. To read from an image (not the canvas), call and then read from.

get and set: the convenient wrappers.

The raw index math is tedious. p5 provides two helpers:

get is much slower than direct array access because it creates a new array object on every call. For a single pixel lookup it's fine. For a loop that visits every pixel of a 1080p image, that's over two million calls, use the index math instead. Reserve get for one off reads and debugging.

Pixel density and pixelDensity.

On retina / HiDPI displays, the canvas's internal pixel count is higher than its CSS size. A 400 no 300 canvas on a 2 no display actually has 800 no 600 pixels internally. p5 exposes this as pixelDensity. If you're doing manual pixel math on the main canvas (not an image), you must account for it:

To sidestep this entirely during development, call in setup. Your canvas will look slightly soft on retina screens, but your index math stays simple. For an image loaded from a file, density is always 1, no adjustment needed.

Sampling an image to drive drawing.

Once you can read a pixel's color, the creative possibilities open up. The core pattern:
Divide the canvas into a grid.
For each cell, compute which image pixel sits at the corresponding location.
Read the color (and optionally the brightness) of that pixel.
Draw something, a circle, a rectangle, a character, a line, whose visual properties reflect that color.

Brightness is often the most useful scalar you can extract from a color sample. p5's brightness function returns a value on the HSB scale (0, 100) for a given color. You can use red, green, blue to pull individual channels, or alpha for transparency.

createGraphics offscreen buffers.

returns a p5.Graphics object, essentially a second, invisible canvas. It supports almost every p5 drawing function: fill, ellipse, rect, text, image, and even loadPixels.

You draw onto it by prefixing calls with the buffer reference:

The buffer persists between frames, what you draw onto it accumulates until you explicitly clear it with or. This is the caching superpower: if your generative rendering is expensive, draw it once onto a buffer and then just every frame. The per frame cost drops to a single texture blit.

Buffers also let you apply tint and blendMode to entire composed layers, not just individual images.

The Workflow (copy this).

Follow these steps in order every time you build an image driven generative sketch.

Step 1, Prepare a source image.
Use a photo with strong contrast and recognizable color regions. Resize it to something modest (400, 600px wide) before loading, you'll be visiting every pixel, and a 4K source image is brutal. Most image editors and online tools can resize in seconds. Name it something simple (photo.jpg) and drop it in your sketch folder (or the subfolder if you use the p5 web editor).

Step 2, Load it in preload.

Never put loadImage in setup or draw.

Step 3, Call once in setup.
You only need to do this once if the source image doesn't change. After this call, photo.pixels is populated.

Matching the canvas to the photo's dimensions means your grid math is a clean 1:1.

Step 4, Decide on a cell size and build the grid.
Pick a cellSize (start with 10). Loop over the image in steps of cellSize:

Step 5, Sample the pixel color at the cell's center.

Use integer coordinates, the index must be a whole number, so call floor on px and py if needed.

Step 6, Map color to a visual property.
At minimum, use the sampled color as the fill:

For something more interesting, map brightness to circle size:

Step 7, Create an offscreen buffer and draw into it.
Move your grid loop into setup (since the source image is static) and draw into a buffer rather than directly to the canvas:

Step 8, Composite in draw.

Now you can layer additional live elements, mouse trails, overlays, on top of the cached buffer without recomputing it.

Produce the Artifact.

Here is the full image reinterpreter sketch. Copy it, supply your own photo.jpg, and run it. Then experiment with the parameters marked.

Variant A, ASCII art reinterpreter.

Instead of circles, map brightness to a character. Use a string of characters ordered from dense to sparse:

Variant B, Mosaic (square tiles).

Replace the ellipse call with rect and remove the brightness to size mapping. Each cell becomes a solid colored square, the classic photomosaic effect:

Variant C, Two buffer compositing.

Create two buffers: one for the dot grid (rendered once), one for an animated noise layer (updated each frame). Composite them with:

Pitfalls.

Pitfall 1, Loading the image in setup instead of preload

Symptom: the canvas is blank, or you get a console error like "Cannot read properties of undefined (reading 'width')".

Fix: move every loadImage call into preload. There is no exception to this rule.

Pitfall 2, Forgetting loadPixels before reading

Symptom: every value in is. The image displays fine but your generative output is solid black.

Fix: call (on the image object) before the loop that reads photo.pixels. If you're reading the main canvas, call the global loadPixels instead. Remember: and the global loadPixels are different, they populate different arrays.

Pitfall 3, Off by one pixel index crashes or wrong colors

Symptom: colors are consistently wrong, everything is shifted one pixel, or you see color bleeding between rows.

Fix: verify your index formula. The correct formula is, where imageWidth is specifically photo.width, not width (the canvas width). If the image is a different size from the canvas, these differ and using the wrong one corrupts every row.

Pitfall 4, Reading out of bounds coordinates

Symptom: occasional garbled colors, especially at the right and bottom edges of the output.

Fix: always constrain your sample coordinates before computing the index:

Without this, a cell whose center lands one pixel outside the image boundary produces an out of bounds index.

Pitfall 5, Using get in a per pixel loop (severe performance)

Symptom: the sketch takes 10, 30 seconds to render even a modest 600 no 400 image.

Fix: replace with direct index math into. get allocates a new JavaScript array for every call and is many times slower than array indexing. Direct index math costs essentially nothing per call.

Pitfall 6, colorMode mismatch between main canvas and buffer

Symptom: colors look correct on the buffer but wrong when stamped on the main canvas, or brightness returns unexpected values.

Fix: set colorMode consistently. If you set on the main canvas, set it on the buffer too. The buffer has its own color mode state, independent of the main canvas. If you're only using brightness for arithmetic (not for calling ), you can use on the main canvas for the brightness calculation while keeping the buffer in RGB, just be deliberate about which context you're operating in.

Pitfall 7, Drawing into the buffer inside draw without clearing it

Symptom: the generative output accumulates correctly once, then doubles or blurs on the next frame because you're drawing the grid again on top of itself.

Fix: if the source image is static, call renderToBuffer only once in setup and never again. If you need to regenerate it (e.g., the user changes the cell size), call or first to wipe the buffer before redrawing.

Pitfall 8, Retina display pixel count mismatch on the main canvas

Symptom: pixel reads from the main canvas are off by a factor of 2 in both axes.

Fix: call in setup before any pixel reading. Alternatively, use and scale all your index coordinates by d. This issue only affects the main canvas, image files always have a pixel density of 1.

Pitfall 9, blendMode left in a non default state

Symptom: everything drawn after your compositing step looks wrong, washed out, inverted, or missing entirely.

Fix: always reset after any non default blend mode, just as you'd call noTint after tint. Treat blend mode like a global switch you are responsible for restoring.

Pitfall 10, CORS errors when loading images from another domain

Symptom: the browser console shows "Tainted canvases may not be exported" or "Cross Origin Request Blocked", and loadPixels throws.

Fix: host the image on the same server as your sketch, or use a server that sends the correct CORS headers. The p5 web editor's Assets panel handles this automatically. Local file:// access also triggers CORS on some browsers, run a local server (VS Code Live Server, Python's http.server, etc.) instead of opening the HTML file directly.

Terms Used.

preload, A p5 lifecycle function that runs before setup. Any asset loading functions placed here (like loadImage) cause p5 to wait until all assets are ready before proceeding. The only correct place to call loadImage., Fetches an image file and returns a p5.Image object. Must be called inside preload.

p5.Image, The object type returned by loadImage. Has, and other methods for reading and modifying image data., Draws a p5.Image (or p5.Graphics) onto the canvas at the specified position, optionally scaled., Applies a color tint (and/or opacity) to all subsequent image calls. Reset with noTint., Sets how new drawing operations combine with existing pixels. Modes include BLEND (default), ADD, MULTIPLY, SCREEN, OVERLAY, DIFFERENCE, and others. Persists until changed.

loadPixels, Copies pixel data from the GPU into the JavaScript array. Must be called before reading or writing. Exists as both a global function (for the main canvas) and as a method on p5.Image and p5.Graphics objects., A flat Uint8ClampedArray where every four entries represent one pixel as, each 0, 255. The pixel at column x, row y in an image of width w starts at index.

updatePixels, Pushes modified data back to the GPU. Must be called after writing to to make changes visible., Returns the color of the pixel at as a array. Convenient but slow, avoid in tight loops., Writes a color to the pixel at. Requires updatePixels afterward. Also slow, prefer direct index math for bulk operations.

pixelDensity, Returns (or sets) the ratio of physical pixels to CSS pixels. Retina displays have a density of 2 or higher, which inflates the internal array. Call in setup to normalize this for pixel math on the main canvas., Returns the HSB brightness of a color as a value in the current brightness range. Requires either or passing a color object created under HSB mode. Useful for extracting a single luminance scalar from a sampled pixel., Creates an offscreen p5.Graphics buffer of the given dimensions. Supports nearly all p5 drawing functions as methods. The buffer persists between frames and accumulates drawing unless explicitly cleared.

p5.Graphics, The object returned by createGraphics. Has its own color mode, transform stack, and pixel array. Draw onto it by prefixing calls with the object reference (e.g., ). Stamp it onto the main canvas with.

RGBA layout, The pixel data format used by HTML canvas and p5: four bytes per pixel in Red, Green, Blue, Alpha order, each ranging from 0 (none) to 255 (full). The alpha channel controls opacity.

Pixel sampling, Reading the color value of an image pixel at a specific coordinate, typically to use that color as input for drawing something else. The core operation in image driven generative art.

Compositing, Combining multiple layers of imagery using alpha transparency and blend modes to produce a final visual result.

Going Deeper.

Explore further in the p5 docs. The p5.Image reference covers resize, mask, filter (built in pixel effects like BLUR, THRESHOLD, GRAY), and save. The p5.Graphics reference covers remove (cleans up GPU memory when you're done with a buffer). Check the current docs for the most up to date method signatures, the API has evolved across versions.

Push the pixel loop harder. Try rendering to the main canvas's array directly using loadPixels and updatePixels instead of drawing shapes. This is the fastest path to full per pixel effects like custom blur kernels, edge detection, or reaction diffusion simulations.

Study blend modes systematically. Spend time with each mode using simple colored rectangles before applying them to complex imagery. MULTIPLY darkens (useful for shadows), SCREEN lightens (useful for glow), OVERLAY does both depending on base brightness. Understanding them opens up the full Photoshop style layering toolkit inside p5.

Introduce animation into the grid. The static grid you built here becomes dynamic if you call renderToBuffer each frame with slowly evolving parameters, a cellSize that oscillates with, or a color offset that drifts through the noise field from L07. The offscreen buffer makes this cheap to redraw.

Try image filtering via. Implement a 3 no 3 convolution kernel (Sobel edge detection, sharpen, emboss) manually. This is the gateway to understanding how GPUs and shader programs work, and why they're so much faster than JavaScript pixel loops.

Next rung, L09: Generative Systems, Sound, Video, and Export. Now that you can drive output from static image data, the next step is wiring in live media. L09 introduces p5.sound for amplitude and FFT analysis, createCapture for webcam input, and frame export strategies for producing reproducible, saveable work, closing the loop from generative sketch to finished artifact.


Part 13. Generative Systems Media And Export.

Generative Systems, Sound, Video, and Export.
The whole composition: Wire procedural algorithms to live media and close the loop with reproducible output.

Tier: Expert Lesson handle: Build one audio or webcam reactive generative piece using a procedural system (e.g. a recursive tree or L system whose growth responds to FFT bands or video brightness), and export a reproducible still and a short clip.

Intuition.

Every lesson up to here has been about ingredients: how to move a dot, how to apply a transform, how to push pixels, how to ease between values. This lesson is about cooking, combining those ingredients into a complete, self contained work that can stand on its own.

Think of a living wall installation in a museum: the wall is covered in slowly branching, color shifting vines. Each vine grows according to a fixed rule set (turn left 25°, branch every fifth segment, shrink by 12% per generation). That rule set is the generative system, it produces infinite variation from a small description. But the vines also pulse with the beat of music playing in the room, and their color temperature shifts with the brightness of a camera pointed at the audience. That is media reactivity. And when the curator wants to reproduce that exact configuration for the catalog, she can type in the seed number and get the identical image back. That is reproducibility.

This lesson connects all three: a procedural algorithm that generates structure, live media (audio or video) that drives its behavior, and export tools that preserve the result.

The centerpiece artifact you will build is a recursive tree that breathes with sound: a fractal branching structure whose angles, branch counts, and color respond in real time to microphone amplitude and FFT frequency bands. You will save both a still frame (PNG) and a short animated GIF, tagged with the random seed so the exact composition can be reproduced any time.

What's actually happening.

Procedural generation: rules that describe infinite possibility.

A generative system replaces hand placed art with a description of how to place art. Two families matter most in p5.js:

Recursive / fractal systems call themselves. A tree drawing function draws a trunk, then calls itself twice at the tip, once angled left, once right, with slightly shorter branches each time. The recursion terminates when branch length falls below a threshold. The visual complexity (hundreds of branches) emerges from roughly ten lines of logic. Because p5's transform stack (from Lesson 5) keeps each branch in its own local coordinate frame, the code never has to track absolute positions.

L systems (Lindenmayer systems) encode the same idea as a string rewrite rule. You start with an axiom string such as, and a production rule like. Each generation, every F in the string is replaced by the right hand side. After several generations the string encodes the drawing instructions: F = draw forward, = turn, = push/pop the transform stack. L systems are powerful because the grammar is easy to version, serialize, and randomize, you can mutate a rule character and immediately see a different plant shape.

Both approaches share the same property: the same parameters always produce the same output, which is why seeding the random number generator makes the work reproducible.

Randomness and seeds. p5.js wraps a seedable PRNG. Calling before any random call means the entire random sequence is determined by n. Store that seed, print it on screen or in the filename, and you can replay the exact piece. Without seeding, every sketch run is a one off that cannot be recovered.

p5.sound: amplitude and FFT.

p5.sound is a separate library (loaded after p5.js) that wraps the Web Audio API. Three objects carry almost everything you need:
p5.AudioIn, opens the microphone. Call to begin capture, then each frame to get a normalized amplitude value (0, 1).
p5.Amplitude, analyzes any sound source (mic, file, oscillator) for its RMS amplitude. returns a smoothed scalar.
p5.FFT, decomposes the signal into frequency bins. returns an array of amplitude values across the frequency spectrum, from bass (index 0) to treble (high index)., extract named bands as single values between 0, 255, which you normalize to 0, 1 for your parameters.

The mental model: amplitude tells you how loud; FFT tells you what frequencies are present. A kick drum lights up the bass band. A hi hat lights up treble. A sustained chord spreads energy across mid and upper mid bands. You map these values to visual parameters, branch angle, color hue, growth rate, so the tree hears the music.

Browser autoplay policy means you cannot start audio capture without a user gesture. Always gate calls behind a click or keypress handler; p5's mousePressed is the natural place.

createCapture: the webcam as a data source.

returns a p5.Element wrapping an HTML that streams from the user's camera. You can:
Draw it directly, useful as a background layer.
Read its brightness: load the pixel array of a small sampled region and average the luminance. This gives you a scalar (0, 255) you can normalize to 0, 1 and use as a parameter.
Use pixel color: sample specific regions to extract dominant hue.

Video pixels in p5 work the same way as image pixels from Lesson 8: call before reading, where every pixel is four consecutive entries (R, G, B, A). To keep performance acceptable, either sample a small subset of pixels or downscale the capture element.

WEBGL mode.

Passing WEBGL as the third argument to createCanvas switches p5 to a WebGL renderer. Your 2D draw calls mostly still work, but:
The coordinate origin moves to the center of the canvas (not the top left corner).
You gain box, sphere, cylinder, cone, and torus primitives.
Lighting (ambientLight, directionalLight, pointLight) and materials (normalMaterial, specularMaterial) become available.
beginShape / endShape work with 3D vertices.

WEBGL is relevant here because generative trees extended into 3D look spectacular with a simple point light. Even without 3D geometry, WEBGL unlocks shader based effects in later exploration. The main gotcha: text rendering requires loading a font explicitly in WEBGL mode, loadFont in preload.

Export: stills, GIFs, and frame sequences., saves the current canvas as a PNG or JPG immediately. Call it from a keypress handler so the user controls when to capture. Embed the seed in the filename so the file self documents its provenance., records the next nSeconds of draw calls and writes a GIF. It runs synchronously through the frame buffer, so the sketch may appear to freeze during capture; this is normal. GIFs are limited to 256 colors, so they work well for simple generative graphics but poorly for photographic content.

Frame sequence for video: for higher quality output, save individual frames as PNGs on each draw call during a capture window, then stitch them in FFmpeg or a similar tool. This produces full color video but requires you to manage file I/O carefully, typically by setting a flag  and calling saveCanvas inside a conditional block.

Reproducibility checklist:
Pick seed before calling any random.
Print seed on canvas or in the filename.
Document which version of the sketch produced the file (a git commit hash or a version constant in the sketch is enough).
Verify: open a new browser tab, paste the seed, confirm the output matches.

The workflow (copy this).

Before you write a line of code, answer three questions:
What is the generative rule? (Recursive tree? L system? Grid tiling?)
What media signal drives which visual parameter? (Bass becomes branch angle? Amplitude becomes color saturation? Video brightness becomes branch length?)
What does "done" look like? (A still PNG with seed in filename + a 3 second GIF.)

Then follow this sequence:

Step 1, Scaffold the generative system in isolation.
Write the recursive tree (or L system interpreter) with hardcoded parameters. No sound yet. Confirm it draws correctly. Get comfortable with the transform stack: push before each branch call, pop after.

Step 2, Add randomness and seed it.
Replace any hardcoded variation (angle jitter, color offset) with random calls. Add a currentSeed variable, set it with at the top of draw (before drawing anything), and print it on screen. Verify that the same seed always gives the same picture.

Step 3, Wire in the audio input.
Add the p5.sound library tag to your HTML. In setup, create an AudioIn and an FFT. Gate behind mousePressed. In draw, call and extract the band values you need.

Step 4, Map media to parameters.
Pick two or three visual parameters. Map each one from its raw range (0, 1 or 0, 255) to a useful visual range using map. Example: bass energy (0, 255) becomes branch angle (15°, 45°). Keep mappings gentle at first, big swings look chaotic. Use lerp to smooth values across frames so the tree doesn't jerk.

Step 5, Add export controls.
In keyPressed: saves a PNG (with seed in filename), saves a GIF, picks a new random seed and calls randomSeed again. Print controls in the corner of the canvas.

Step 6, Polish and test.
Does it work with no microphone (all values at zero)?
Does the GIF actually capture the animated state you want?
Does re entering the seed reproduce the exact image?
Is the frame rate stable (check with frameRate in the console)?

Produce the artifact.

Below is a complete, runnable sketch. It is intentionally not minimal, it shows the full integration so you can read each piece and understand what it contributes. Study it section by section, then modify the parameters to make it your own.

HTML setup (save as index.html alongside sketch.js):

sketch.js, the full sonic tree:

How each part earns its place.

Extending to an L system (optional path).

If you want to replace the recursive function with an L system, here is the minimal interpreter. Swap drawBranch for this:

Call once in setup (expanding 5+ generations can produce very long strings, profile before going further), then call in draw, updating lsAngle from smoothBass before the call.

Adding webcam reactivity (alternative to microphone).

Replace the audio block with a capture source:

In draw, replace the audio lines:

Now the tree reacts to how bright the room is, or how much of your face fills the frame. Standing in front of a bright window vs. a dark room produces visibly different tree shapes.

Pitfalls.

1. Forgetting to re seed inside draw, not just setup.

If you call randomSeed only in setup, then the random sequence advances through each frame and the tree shape drifts. Put as the first thing inside draw, before any random call.

2. Audio not starting due to browser autoplay policy.

The browser will silently refuse to activate the microphone if you call anywhere other than a user event handler. The sketch appears to run but all audio values stay at zero. Fix: always call inside mousePressed or a button click handler. Show the user a prompt ("Click to start audio") so they know a click is required.

3. Infinite recursion / stack overflow.

If your termination condition is too weak (e.g., instead of ), the branch count explodes. Modern JavaScript engines throw a error. The fix: raise the minimum branch length. Also watch for, a scale at or above 1 means branches never shorten and recursion never stops.

4. saveGif captures a frozen or blank canvas.

saveGif internally drives draw for its duration. If your sketch depends on millis or frameCount for animation timing and those are somehow frozen, the GIF will be static. Use frame to frame state mutation (as taught in Lesson 3) rather than time absolute values for anything that should animate in the GIF.

5. FFT values look right but the visual doesn't respond.

Check that is called before in the same frame. analyze populates the internal buffer; getEnergy reads from it. Reversing the order gives you stale data.

6. Webcam pixels are always zero.

loadPixels must be called on the capture object every frame before reading capture.pixels. It's easy to call it once in setup and assume it stays current, it does not. Put at the top of the sampling function.

7. The GIF filename doesn't include the seed.

If you use, the file is named animation.gif and you lose the seed link. Always interpolate the seed into the filename: tree seed $ currentSeed anim.

8. WEBGL mode text is invisible.

In WEBGL mode, text requires a loaded font. Add in preload and in setup. Without this, text calls silently do nothing.

9. L system string length explosion.

Each expansion round multiplies the string length by the production rule's expansion ratio. A rule that turns F into 7 characters produces 7 n characters after n generations. Generation 6 could be 117,649 characters; generation 7 is 823,543. Parsing that string every frame is fine; expanding it every frame is not. Expand once in setup or whenever the generation count changes via a key press, and cache the result.

10. The HUD text flickers or becomes unreadable.

If background is drawn with full opacity, the HUD clears each frame (good). But if you're intentionally accumulating frames (drawing background in setup only, for trail effects), the HUD text accumulates too and becomes an illegible smear. Fix: draw the HUD on a separate createGraphics buffer drawn on top at full opacity every frame, or use only for the HUD layer.

Terms used.

Generative system, An algorithm that produces visual output from a small set of rules, capable of generating large scale complexity from a compact description.

Recursive tree, A fractal drawing technique where a function draws one branch, then calls itself at the tip to draw child branches, terminating when branch length falls below a threshold.

L system (Lindenmayer system), A formal grammar based generative method where a string is iteratively rewritten according to production rules. The resulting string is interpreted as drawing commands.

Axiom, The starting string of an L system before any rewriting occurs.

Production rule, In an L system, the substitution mapping that replaces each symbol with a new substring during each expansion step.

Termination condition, The base case in a recursive generative system that stops further recursion (e.g., branch length below a minimum).

p5.AudioIn, p5.sound class that accesses the device microphone and provides amplitude readings.

p5.FFT, p5.sound class that decomposes an audio signal into frequency domain bins, enabling analysis of bass, mid, and treble energy separately., p5.FFT method that returns the amplitude energy within a named frequency band ('bass', 'lowMid', 'mid', 'highMid', 'treble') as a value 0, 255., Computes the current frequency spectrum and caches it internally. Must be called each frame before getEnergy.

Amplitude smoothing (lerp), Applying to audio values each frame so rapid spikes in sound produce gradual visual changes rather than sharp jumps., p5 function that creates a live webcam stream element, usable as an image source or readable as a pixel array., p5 function that saves the current canvas contents as a PNG or JPG file, triggering a browser download., p5 function that records the next N seconds of the sketch and downloads an animated GIF.

Seedable PRNG, A pseudo random number generator whose sequence is fully determined by its initial seed value, enabling reproducible randomness., p5 function that sets the seed of the internal PRNG. Calling it with the same value at the start of every frame ensures the random sequence is identical on each frame.

Autoplay policy, A browser restriction that prevents audio/video activation until a user gesture (click, keypress) has occurred in the current tab.

Frame sequence, A series of individual PNG frames saved during animation that can be stitched into a video using external tools like FFmpeg.

WEBGL mode, p5's WebGL based renderer, enabled by passing WEBGL to createCanvas, which shifts the origin to canvas center and enables 3D primitives and lighting.

Going deeper.

Deepen the generative system. Stochastic L systems assign probabilities to competing production rules so different branches can follow different expansions, search for "stochastic L system p5" for community implementations. Space colonization algorithms (for tree like forms that grow toward attractor points) are another powerful technique that pairs well with audio reactivity.

Richer audio analysis. p5.FFT gives you up to 1024 frequency bins. Instead of just bass/treble, try slicing the spectrum into eight bands and mapping each to a separate visual parameter, a tree species for each octave. The overload lets you define custom band ranges in Hz.

Video driven color. Rather than sampling overall brightness from the webcam, sample hue from a specific region (e.g., top left quadrant vs. bottom right) and use the spatial variation to color code different parts of the tree. The left half of the screen's dominant hue colors left branches; right half colors right branches.

Frame accurate video export. For professional output, use CCapture.js (a third party library) with p5.js to capture a lossless PNG sequence synchronized to a fixed frame rate, then encode with FFmpeg using. This bypasses the 256 color limit of GIF and gives you full quality video.

Reproducibility infrastructure. Go further than embedding the seed in the filename: serialize the full parameter set (seed, branchAngle range, lengthScale range, color palette) to a JSON blob and append it as a comment in the PNG metadata using a canvas to blob pipeline. Now every file is self describing.

The bridge to Lesson 10. You now have a piece with significant per frame cost: recursion with potentially hundreds of branch draws, FFT analysis, and pixel reads from a video capture. The next rung, Performance and Architecting a Large Sketch, is exactly about measuring where that cost lives, deciding what to cache versus recompute, and structuring a growing sketch so it remains readable when it reaches thousands of lines. The profile then fix discipline from Lesson 10 is the tool that lets you push generative complexity further without hitting frame rate walls.


Part 14. Performance Architecture And Scaling A Sketch.

Performance and Architecting a Large Sketch.
Operate at architect level: keep a complex sketch fast and maintainable by profiling its frame budget, eliminating per frame waste, and organizing code with instance mode, classes, and a state machine.

Tier: Master Lesson handle: Refactor a sprawling single file sketch into instance mode with scene/state machine architecture and a parameter panel, then profile and optimize it to hold target frame rate under heavy load (document the before/after frame budget).

Intuition.

Think of your sketch as a live theatrical production. Every 16 milliseconds, roughly 60 times per second, the stage manager calls "action," and every performer on stage must do their job before the curtain drops again. If even one performer is slow, the whole show stutters. The audience sees a drop in frame rate; the immersion breaks.

In a small sketch with five moving circles, the stage is tiny and nobody gets in each other's way. But as you add scenes, particles, image effects, sound reactivity, and a parameter panel, the cast explodes. Suddenly you have 200 performers all blocking each other backstage, doing redundant costume changes every take, and passing messages through a single shared bulletin board (global variables). Chaos.

Architecting a large sketch is the art of running a professional production: give every performer a clear role (classes), organize the show into distinct acts (state machine), do costume changes in the dressing room before the curtain rises (offscreen buffers), hire fewer extras (object pooling), and keep the stage manager's checklist short (minimize per frame work). When the show still stutters after all that, you call in the lighting crew with their specialized rigs (WEBGL, shaders).

This lesson teaches you to think like the production director, not just a performer.

What's Actually Happening.

The frame budget.

At 60 fps the browser gives you about 16.67 ms per frame. At 30 fps, 33.33 ms. p5's draw must complete, including all JavaScript execution, canvas compositing, and browser paint, within that window. Miss it and the browser queues the next frame late; miss repeatedly and you drop to 30 fps, then 15, then an unresponsive slide show.

The browser's rendering pipeline looks like:

You control only the first step. The rest is mostly free, but large canvas operations can inflate Paint and Composite. Your frame budget is therefore slightly less than 16 ms in practice; treat 12, 14 ms as your ceiling.

Where time actually goes.

Per frame cost comes from three sources:
Computation, JavaScript logic: loops, math, object creation, garbage collection.
Canvas API calls, Each fill, stroke, ellipse, etc. is a call to a C++ drawing backend. The call overhead itself is real even if you're drawing nothing visible.
Pixel level operations, loadPixels / updatePixels, image filters, and get are the slowest. They stall the GPU pipeline and copy memory between CPU and GPU.

Per frame allocation and the garbage collector.

Every time you write inside draw, JavaScript allocates a new object on the heap. Do this 500 times per frame and the garbage collector (GC) runs frequently, pausing your sketch for milliseconds at a time, the dreaded "GC stutter." The fix is to allocate once (outside draw) and reuse.

Caching to createGraphics.

returns a p5.Graphics object, an offscreen canvas with its own full p5 drawing API. You can draw something expensive onto it once (or only when it changes), then stamp it onto the main canvas with each frame. Stamping a pre rendered buffer is a single GPU texture copy, far cheaper than re drawing dozens of shapes.

Instance mode vs. global mode.

p5's default (global) mode pollutes the global window object with every p5 function (setup, draw, mouseX, noise, etc.). This works fine for a single sketch on a blank page, but causes conflicts when:
You embed multiple sketches on one page.
Your project uses other libraries that define names like random or width.
You want to import p5 as a module in a bundler (Vite, webpack, etc.).

Instance mode wraps everything in a constructor function:

Now p is a local variable. You can create multiple independent sketches and they never collide.

State machines.

A large sketch usually has distinct phases: a loading screen, a menu, several "scene" types, a pause overlay, and an end screen. Without structure, you end up with sprawling chains gating every draw call. A finite state machine (FSM) codifies the phases:
A finite set of named states (LOADING, MENU, PLAYING, PAUSED, RESULTS).
Explicit transitions triggered by events (startGame, pause, reset).
Each state owns its update and draw methods.

The main draw loop shrinks to:

The SceneManager keeps exactly one scene active; a transition calls exit on the old scene and enter on the new one.

When p5 is the bottleneck.

p5 is a teaching friendly wrapper around the Canvas 2D API (and optionally WebGL). Its abstractions have cost. If you profile and find most time is spent inside p5 internals, not your code, it may be time to:
Switch to WEBGL mode and write GLSL shaders for per pixel effects.
Drop to raw calls for hot paths.
Move heavy computation to a Web Worker.
Use a dedicated library (Three.js, PixiJS) for 3D or GPU accelerated 2D.

These are escape hatches, not first resorts. Profile first.

The Workflow (copy this).

Phase 1, Profile first, optimize second.

Step 1: Establish a baseline. Open Chrome DevTools becomes Performance tab. Record 5 seconds of your sketch running under load (many particles, active transitions, whatever stresses it). Look at:
The flame chart: which functions consume the most time?
The FPS counter at the top: where do drops occur?
GC events (gray wedges): are they frequent?

Step 2: Add an in sketch frame timer. Drop this at the top of draw:

This tells you per frame cost without DevTools overhead.

Step 3: Comment out sections. Isolate expensive subsystems by temporarily disabling them. If commenting out the particle system drops frame time from 22 ms to 8 ms, that's your target.

Phase 2, Eliminate per frame allocation.

Step 4: Audit draw for new and object literals. Every, inside draw is a potential GC source. Move allocations outside:

Step 5: Pool objects. For entities that are frequently created and destroyed (bullets, sparks, debris), maintain a pool:

Note the reverse iteration when splicing, always iterate backward when removing elements in place.

Phase 3, Cache to offscreen buffers.

Step 6: Identify what doesn't change every frame. Background gradients, grid lines, static UI chrome, pre computed noise textures, these are perfect candidates for createGraphics.

Step 7: Invalidate the cache only when needed. If your background responds to a parameter that changes rarely (e.g., a color picker), add a dirty flag:

Step 8: Avoid loadPixels / updatePixels inside draw unless unavoidable. If you must do pixel manipulation, consider doing it every N frames instead of every frame, or do it in a Web Worker and transfer the result.

Phase 4, Convert to instance mode.

Step 9: Wrap the sketch. Replace the global setup / draw / etc. with:

Step 10: Mount multiple sketches if needed. Because everything is closure scoped, a second sketch is just:

No collisions. Each p is its own universe.

Phase 5, Wire up the state machine.

Step 11: Define scene classes. Each scene exposes a consistent interface:

Step 12: Build the scene manager. Keep it minimal:

Step 13: Trigger transitions from events, not from draw. Scenes signal the manager when they're done; the manager switches state. draw never needs to know what scene is running.

Phase 6, Add a parameter panel.

Step 14: Collect tunable values into one object. Having all parameters in one place means you can serialize them (JSON.stringify for sharing a configuration) and build a UI over them systematically:

Step 15: Build a minimal in sketch slider panel or use a library like (formerly dat.GUI). For a pure p5 approach, a slider is just a few lines that read mouseX against a rectangle, but lil gui gives you a professional panel in under 10 lines and lives outside the canvas DOM, so it never interferes with canvas events. Check the current lil gui docs for the exact API; the pattern is stable but version details shift.

Phase 7, Document the before/after.

Step 16: Record your frame budget at each milestone. A table like this turns invisible progress into a tangible deliverable:

Produce the Artifact.

Below is a skeleton of the fully refactored sketch. Fill in the scene logic with your own content; the architecture is what matters here.

What this skeleton demonstrates.
Instance mode, everything is scoped to p; the global namespace is untouched.
SceneManager, draw is four lines; scene transitions are a single call.
ParticlePool, particles are reused, not garbage collected.
Offscreen trail buffer, the trail effect is drawn into a p5.Graphics, stamped each frame with one image call.
Frame timer, avg and P95 frame times logged every 60 frames; easy to toggle off.
CONFIG object, all tunable values in one place; ready for a lil gui panel.

Pitfalls.

Pitfall 1: Forgetting to call on offscreen buffers.

createGraphics allocates a canvas element and GPU memory. If you create new buffers every time a scene is entered without calling on the old one in exit, you will leak GPU memory. Symptoms: progressively slower compositing, browser warnings after many scene transitions.

Fix: In every scene's exit, call and set the reference to null.

Pitfall 2: Global variables leaking into instance mode.

After converting to instance mode, you may find mouseX or width still work in some places, because you accidentally left references to the global p5 instance. This causes bizarre bugs when you add a second sketch.

Fix: Search for any bare mouseX, mouseY, width, height, random, noise, etc. that are not prefixed with p. Replace every one. There is no shortcut; the audit must be thorough.

Pitfall 3: Calling inside a hot loop.

get reads pixels back from the GPU to the CPU, it is one of the slowest p5 operations. Calling it inside draw (e.g., to sample colors for generative feedback) can alone blow your frame budget.

Fix: If you need a snapshot, call get once on a specific event (e.g., on scene entry), not every frame. If you need per pixel sampling, load the pixel array once and index into directly.

Pitfall 4: Iterating forward while splicing.

Alternatively, rebuild the array with filter, cleaner but allocates a new array each time, which matters in a hot loop.

Pitfall 5: Putting state machine transitions inside draw.

Calling go from inside draw triggers exit/enter on every frame until the condition clears. Scenes' enter runs 60 times per second, allocating buffers each time.

Fix: Transitions belong in event callbacks (mousePressed, keyPressed) or in a scene's own update dispatched exactly once when the condition first becomes true. Use a flag to ensure single fire:

Pitfall 6: Over engineering prematurely.

Instance mode, state machines, and object pools are the right tools for a sketch with multiple scenes and hundreds of entities. Applying all of this to a 50 line sketch that draws a spiral is overcomplicated.

Fix: Apply each layer only when it solves a concrete problem you have encountered. The workflow above is a checklist, not a mandatory waterfall.

Pitfall 7: Skipping the profiler.

Many developers assume which function is slow and optimize the wrong one. Classic example: spending an hour rewriting particle math, only to discover the bottleneck was a single loadPixels call they forgot to remove.

Fix: Always profile first. Let the data tell you where to spend your time.

Pitfall 8: createGraphics resolution mismatch on high DPI displays.

On a Retina / HiDPI display, the physical pixel density is 2 no or 3 no the CSS pixel count. If you create a buffer at CSS dimensions but stamp it on a canvas that's been scaled with, your buffer looks blurry.

Fix: Pass pixelDensity into your buffer creation:

Verify the current p5 API docs; the exact method name has not always been stable across minor versions.

Terms Used.

Frame budget, The time window (typically 16 ms at 60 fps) within which all per frame computation and rendering must complete. Exceeding it causes dropped frames.

P95 frame time, The 95th percentile frame time in a sample; 95% of frames completed faster than this value. Useful for catching intermittent spikes without being distorted by rare outliers.

GC stutter, A pause in animation caused by the JavaScript garbage collector reclaiming heap memory. Minimized by reducing per frame object allocation.

Object pool, A pre allocated collection of reusable objects. Rather than creating and destroying objects each frame, you acquire them from the pool and release them back when done.

Offscreen buffer, A p5.Graphics object (an off screen canvas) used to pre render expensive content. The result is stamped onto the main canvas each frame with image, which is a cheap GPU texture copy.

Dirty flag, A boolean that marks cached content as needing a redraw. Set it to true when inputs change; the render loop checks it and redraws only when true, then clears it.

Instance mode, The pattern of wrapping a p5 sketch in a constructor function so all p5 functions live on p rather than the global window. Enables multiple sketches and clean module imports.

Global mode, The default p5 mode where functions like setup, draw, and random are injected directly into window. Convenient but pollutes the global scope.

Finite state machine (FSM), A model of a system with a fixed set of named states and explicit rules (transitions) for moving between them. In a sketch, each state is a scene with its own update/draw logic.

State transition, The act of leaving one state and entering another. In the scene manager, this means calling exit on the current scene and enter on the next.

Scene, A self contained unit of sketch behavior (menu, gameplay, pause screen) that implements a common interface (enter, exit, update, draw).

CONFIG object, A single plain object holding all tunable parameters. Centralizing parameters makes it easy to serialize configurations, build UI panels, and avoid magic numbers scattered throughout code.

lil gui, A lightweight JavaScript library for building parameter panels (sliders, color pickers, checkboxes) that bind directly to object properties. Successor to dat.GUI., A browser API returning a high resolution timestamp in milliseconds. Used to time code sections with sub millisecond precision.

WEBGL mode, p5's optional rendering backend that uses WebGL instead of Canvas 2D. Enables GPU accelerated 3D, custom shaders (GLSL), and certain effects that would be too slow on the CPU.

Shader, A small program written in GLSL (OpenGL Shading Language) that runs directly on the GPU. Used in WEBGL mode for per pixel effects at full hardware speed.

Web Worker, A browser API for running JavaScript in a background thread, separate from the main thread that drives rendering. Used to offload heavy computation (physics, pathfinding, noise generation) without blocking draw.

Going Deeper.

Profiling deeper. Chrome's Performance tab is your best tool, but its UI has a learning curve. Spend time with the "Bottom Up" and "Call Tree" views, they pinpoint the exact functions eating your budget, not just the high level flame chart.

GLSL shaders in p5. Once you've hit the ceiling of what Canvas 2D can do, and the API let you write custom GLSL vertex and fragment shaders. A fragment shader that runs a noise field entirely on the GPU can handle millions of "pixels" per frame with ease. The Book of Shaders (thebookofshaders.com) is the standard starting resource.

Web Workers for heavy computation. If your bottleneck is JavaScript computation (not canvas calls), moving it off the main thread is the lever. You communicate with a Worker via postMessage and onmessage; transferable objects like SharedArrayBuffer avoid copying large data. This is advanced browser programming but unlocks true parallel computation.

PixiJS and Three.js. When p5's abstraction cost is the problem, these libraries offer GPU accelerated 2D (PixiJS) and full 3D (Three.js) with far lower per draw overhead. The trade off is a steeper API and less beginner friendly documentation. Knowing when to reach for them, and confidently porting a p5 mental model to a new renderer, is the mark of a mature creative coder.

Reactive parameter systems. The CONFIG object in this lesson is a start, but real creative tools often need presets, undo/redo, and URL serialization of parameters. Libraries like Zustand (React), or a hand rolled observable pattern, can elevate your parameter system from a plain object to a full state store with history.

You have reached the top of the p5.js Creative Coding curriculum. The skills in this lesson, profiling, caching, pooling, architecture, apply to any rendering environment, not just p5. The moment you understand that a frame is a budget, that every object has a cost, and that clean architecture makes optimization tractable, you are equipped to build ambitious real time visual systems in any technology stack.


Part 15. Debug.

p5.js, Creative Coding: Debugging at Staff Level.
How to diagnose a sketch that's wrong on the canvas, where the bug repaints sixty times a second, there's no stack trace, and "it looks off" is often your only symptom.

Debugging p5.js is unlike debugging a backend service in one decisive way: the failure is usually visual, not exceptional. Your code doesn't throw, it just draws the wrong thing. There's no red stack trace, no failing assertion, no log line screaming at you. A shape is in the wrong place, the motion stutters, the colors are muddy, the whole thing crawls. The bug is a picture, and pictures don't come with line numbers. The staff level skill is converting that visual wrongness back into a specific value, a specific frame, and a specific line, and knowing the characteristic ways this particular layer betrays you so you look in the right place first.

How this layer fails.

Creative coding bugs cluster into a handful of shapes that recur across every sketch you'll ever write. Learn the taxonomy and half your diagnoses become pattern matching.

Transform stack imbalance. Every push must have its pop. Miss one and the coordinate system drifts a little more each frame, shapes creep, rotate, or fly off cumulatively because the matrix never resets. The tell is a bug that worsens over frames rather than being wrong from frame one. This is the single most common intermediate level bug and it's covered head on in L05: transforms, push, pop, matrix.

The NaN cascade. One bad arithmetic operation, a divide by zero, a sqrt of a negative, an atan2 on a zero vector, normalize on, produces NaN, and NaN is contagious: it propagates through every subsequent calculation and every affected shape silently vanishes (p5 draws nothing at a NaN coordinate rather than erroring). You see a shape disappear with no error in the console. The disappearance is the error message.

Draw order occlusion. The painter's algorithm means later draws cover earlier ones. Your shape is there, correctly positioned, perfectly fine, and being painted over by a background call or a fill covering rectangle drawn afterward. Nothing is broken except the ordering. This masquerades as a "missing" shape and wastes hours if you go hunting in the geometry.

The accumulation/clear confusion. Forgetting background in draw (so frames stack into trails) or calling it when you wanted trails, the classic rung 1 confusion that never fully goes away. Symptoms: unwanted smearing, or conversely, a trail effect that won't render because you're clearing every frame.

Per frame allocation rot. Minting objects inside draw, a fresh createVector per particle per frame, a new array every loop, feeds the garbage collector until it stutters. The sketch starts smooth and degrades. This is a performance failure with a temporal signature, and it's the heart of L10.

Unbounded growth. The array of particles/agents/shapes that spawns but never culls. Frame rate bleeds out as the array climbs into the thousands. Cousin of allocation rot; the fix is a cull pass, not an optimization.

Radians/degrees mismatch. You reason in degrees, p5 defaults to radians (or you set angleMode in one place and forget it in another). Rotations are wildly wrong, a "45 degree" turn spins 2578 degrees. The geometry is correct; the units are lying.

Async asset races. An image or sound used in setup or draw before it finished loading, because you called loadImage outside preload. Intermittent blank draws or errors that depend on network timing. Covered in L08: images, pixels, and offscreen buffers.

The triage sequence.

When a sketch is visually wrong, resist the urge to start editing geometry. Run this ordered sweep, it's ordered by cost to check and likelihood, so you eliminate the cheap common causes before the expensive rare ones.

First: freeze it. noLoop, or drop the frame rate to a crawl. You cannot diagnose a moving target. Get the wrong frame to hold still so your eyes can actually read it. This costs one line and buys you the ability to think.

Second: check the console for NaN and errors, even though you assume there are none. A NaN doesn't throw, but if you log the suspect coordinates you'll see it immediately, and a vanished shape plus a NaN log is an instant diagnosis. Rule out the silent contagion before you theorize.

Third: interrogate draw order and the clear. Is background where it should be? Is something painting over your shape afterward? Comment out later draws one at a time, if your shape reappears, you had an occlusion bug, not a geometry bug. This is seconds of work and catches an enormous fraction of "missing shape" reports.

Fourth: audit the transform stack. Count your push and pop calls, they must balance. If the bug worsens each frame, this is almost certainly your culprit. Temporarily drawing the origin as a dot after each transform block shows you exactly where the coordinate system has wandered.

Fifth, and only now, suspect the math. Log the actual values feeding the misbehaving shape: the vector, the angle, the mapped range. By this point you've eliminated the framework shaped bugs (order, clear, transforms, NaN) and what remains is genuinely your arithmetic.

The why of this order: the first four checks are cheap, near instant, and catch the bugs that are specific to p5's execution model, the ones a general JS debugger wouldn't prime you to look for. The math check is last because it's the most expensive to reason through and the least likely once the framework level causes are ruled out. Beginners invert this order, start with the math, and burn an hour on geometry when the real bug was a missing pop.

Localizing the fault.

The core question in any hard sketch bug is which subsystem is lying, and your job is to cut that search space in half with each move.

Comment out bisection on draw order. The fastest cut. Systematically comment out halves of your draw body. If the bug survives with the back half gone, it's in the front half, recurse. Because p5 draws are largely independent statements, this bisection is unusually clean; you can binary search a hundred line draw down to the offending block in a handful of reloads.

Freeze and step to bisect in time. Some bugs aren't about where in the code but when in the animation. Bind redraw to a key, pin the seed for determinism, and step frame by frame. The frame where a value spikes or a shape teleports localizes the bug to whatever transition happens at that moment, the edge collision, the particle spawn, the state change. You've bisected the timeline instead of the code.

Isolate the subsystem in a scratch sketch. When a particle system misbehaves inside a busy composition, rebuild just the particle system in an empty sketch. If the bug reproduces, it's in that subsystem and you've stripped away all the confounding neighbors. If it doesn't, the bug lives in the interaction between subsystems, often a shared transform or a global variable one system is mutating out from under another.

Bisect the population. With a hundred agents and one misbehaving, don't inspect all hundred. Halve the count. Still broken? The bug's in the surviving half, or it's not population dependent at all, which is itself a strong clue (it's in the shared setup, not per agent logic). the whole array in one frozen frame and scan for the outlier row.

Toggle features via your parameter panel. If you built the knobs (see tools), turn subsystems off one at a time until the bug vanishes. The last thing you turned off owns the bug. This is bisection over features rather than code lines, and it's the fastest cut when the sketch is large.

The hard bugs.

The intermittent spawn / one in a thousand glitch. A particle occasionally flings off screen; a flow field occasionally knots. Intermittent means input dependent or seed dependent, and the nightmare is that you can't reproduce it to study it. How you corner it: pin randomSeed/noiseSeed and, if that doesn't reproduce it, the non determinism is entering through live input (mouseX, deltaTime, audio, webcam), so log every spawn's initial values and add a guard that freezes the sketch (noLoop) the instant a value exits its expected range. Now the bug catches itself and holds the frame for you to inspect. You've built a trap instead of hunting.

The transform leak. A missing pop deep in a nested helper, so the whole scene drifts imperceptibly each frame, imperceptible until a minute in when everything's visibly askew. How you corner it: it accumulates, so freeze at frame 1 (looks fine) and frame 500 (visibly wrong) and confirm the drift is progressive, that signature alone says "stack imbalance." Then draw the origin as a dot at the top and bottom of every transform block; the dot that's in the wrong place after a block names the unbalanced pair.

The GC stutter / allocation heisenbug. The sketch runs at a buttery 60fps in isolation but stutters when you profile it or when the tab's been open a while, because garbage collection fires irregularly, so the stutter moves around and vanishes when you look too hard. How you corner it: don't chase individual stutters; take two heap snapshots minutes apart and diff object counts. Growing counts of transient objects (vectors, arrays) that should be stable name the allocation site. The fix is to hoist allocation out of draw, reuse vectors, preallocate arrays. See L06: vectors and particle systems and L10.

The pixel buffer desync. You manipulate but forget the loadPixels/updatePixels bracket, or you mix direct pixel writes with get/set and the buffer and the canvas disagree about reality. How you corner it: the canvas shows stale or partial data with no error. Isolate the pixel operation into an off screen createGraphics buffer you draw to the corner of the screen at 1:1, so you can see the buffer's actual contents separately from the composited result. The discrepancy between what the buffer holds and what the canvas shows localizes the missing sync call. See L08.

The frame rate dependent physics bug. Motion tuned at 60fps that behaves differently on a 30fps machine or a 144Hz monitor, bounces too hard, drifts too slow, because the code advances state per frame instead of per unit time. How you corner it: it's a heisenbug of hardware, not code, so it hides on your dev machine. The tell is "works for me, wrong for them." Reproduce by throttling the frame rate deliberately and confirming the behavior changes; the fix is to scale motion by deltaTime so a frame's worth of movement is proportional to elapsed time, not frame count. This is the discipline established back at L03: variables, motion, and frame state.

False trails.

Some symptoms in this domain reliably point people at the wrong cause. Knowing them saves you from confident wrong turns.

"The shape is gone, so my coordinates are wrong." Usually false. A missing shape is far more often NaN contamination, draw order occlusion, or a transform pushing it off canvas than it is a genuinely miscomputed position. Check those three before you touch the coordinate math, the geometry is innocent most of the time.

"It's slow, so I need to optimize my draw calls." Often false. Degradation over time is a memory/culling problem, not a per frame cost problem, and optimizing individual draw calls does nothing for a leaking array. Read the shape of the slowdown first: bad from frame one is a cost problem; gets worse over time is a growth problem. They have opposite fixes.

"The rotation is wrong, so my trig is wrong." Frequently it's a units mismatch, radians vs degrees, or an angleMode set in one place and assumed elsewhere. Your trig is probably fine; your units are lying. Check the angle mode before you re derive the math.

"It works in the editor but breaks when I deploy it." Rarely a code bug, usually an asset loading race (an image referenced before preload finished) or a path/CORS issue with how assets load from the deployed origin versus the editor. Chasing the render logic wastes the afternoon; check that assets actually arrived.

"The particle count is fine, so it's not a memory issue." The count you see isn't the count in the heap. Dead objects you've spliced from your own array can still be retained if something else references them, and off screen WEBGL resources leak invisibly to a casual count. Trust the heap snapshot diff, not your array's.

When to stop debugging.

A staff engineer knows that root causing and stabilizing are different jobs, and that doing them in the wrong order costs you. For a personal sketch, root cause freely, the stakes are low and the learning is the point. But the moment a sketch is shipped, an installation running at an event, an embedded piece on a live page, a generative tool people depend on, the calculus flips: stabilize first, root cause second.

Mitigate first triggers: if the sketch is live and degrading (the GC stutter creeping in over a long running installation, an array leaking toward a crash), your first move is not the diagnosis, it's the stopgap. Add a hard cap on the particle array so it can't grow unbounded, or wire a periodic soft reset that clears accumulated state on a timer, buying uptime while you investigate offline. A running but imperfect installation beats a perfect one you took down to debug in front of an audience.

Rollback first triggers: if a bug appeared after a change and you can't localize it fast, revert to the last known good version rather than debugging live. Creative code is especially prone to this because "good" is subjective and visual, you'll know the good version when you see it, and getting back to it is often faster than reasoning forward from the broken one.

Preserving evidence while you stabilize: the trap is that stabilizing destroys the repro. Before you reset or roll back, capture what you'll need to root cause later, log and save the seed (the single most valuable artifact; it lets you replay the exact bad run offline), saveCanvas the broken frame so you have the visual symptom on record, and note the frame count and any input state at the moment of failure. A seed plus a saved frame plus a frame number is a complete bug report you can reproduce at leisure. Reset the live sketch, walk away with the evidence, and do the real diagnosis where no one's watching the canvas.

See also.
Tools, your instrument panel
Concepts ladder, the route up
three.js, when the sketch outgrows 2D and needs a real 3D/WEBGL pipeline
Web performance, frame budget, the render loop, and profiling at the browser level
Debugging, the general discipline this guide specializes for the canvas


Part 16. Tools.

p5.js, Creative Coding: Tools.
Your instrument panel for a running sketch: the handful of tools that turn "it looks wrong" into "here is the frame, the value, and the line that produced it."

A p5.js sketch is a strange thing to instrument. There is no server log, no stack trace waiting in a file, no test suite that fails loudly. There is a canvas repainting sixty times a second and a draw loop that has already moved on by the time you notice something is off. The tools below are the ones that give you leverage on that moving target. None of them are p5 specific gadgets, they are the browser's own instruments, plus two or three habits of thought, but a staff level creative coder reaches for them in a different order and with different intent than the tutorial does.

The through line: you cannot debug what you cannot freeze. Every tool here is, at bottom, a way to stop time, sample a value, or replay a frame so you can look at it with human eyes instead of guessing at 60 fps.

The toolbox at a glance.

Core tools, deeply.

console.log, but disciplined.

The tutorial move is to sprinkle and watch the console fill with a thousand identical lines a second until the tab chokes. The staff move is to treat logging as sampling, not streaming. You gate it on frameCount so it fires on a schedule you control: log once at frame 1 to see initial state, log every 60th frame to watch a slow drift, or log only when a value crosses a boundary you care about (the frame a particle's y first exceeds the canvas height, the frame velocity first goes NaN). A single well placed conditional log that fires ten times over ten seconds tells you more than a firehose that fires ten thousand times and drowns the signal.

The deeper habit: log deltas and invariants, not raw values. "Position is 340" is weak. "Position jumped 87px in one frame when every other frame moved 4px" is a diagnosis. Log the thing that should be constant and watch for the frame it isn't.

Power move: for arrays of particles or objects. When you have a hundred particles and one is misbehaving, dumping the array as a table (gated to a single frame with noLoop or a frameCount check) lets you scan every particle's position, velocity, and age in an aligned grid and spot the outlier row instantly, the one with the negative lifespan or the velocity of nine thousand.

Blind spot: logging tells you a value but destroys your sense of timing and rate. A number in the console has no frame budget attached. It cannot tell you that reading that value cost you 8ms, or that the real problem is you're computing it 400 times per frame instead of once. For anything performance shaped, the log lies by omission, you need the Performance panel.

The DevTools Performance panel.

This is the single most under used tool by people who write beautiful p5 sketches that mysteriously chug. The tutorial never mentions it. A staff engineer records a few seconds of the running sketch and reads the flame chart like an X ray: each frame is a bar, and inside each bar you see exactly which functions ate the milliseconds. You are hunting for two shapes. First, the fat frame, one draw call that towers over its neighbors, usually a per frame allocation or an accidental nested loop over pixels. Second, the staircase, frames that get steadily wider over time, the signature of a leak or an unbounded array you forgot to cull.

You do not use it to admire a good frame. You use it to find the one function that owns your budget. At 60 fps you have 16.7ms per frame for everything, your draw calls, the browser's compositing, garbage collection. The panel shows you how much of that you're actually spending and where.

Power move: record while you deliberately stress the sketch, spawn ten times the particles, drag the mouse frantically, resize the canvas, then find the function whose bar grows fastest under load. That's your scaling bottleneck, and it's almost never the function you'd have guessed. It's usually something innocent looking that runs once per element per frame.

Blind spot: the profiler tells you where time goes but never why the design demands it. It will happily show you that updatePixels costs 6ms and let you optimize around it, when the real answer was to cache that render to a createGraphics buffer and not recompute it every frame at all. The flame chart measures the world as built; it cannot imagine the sketch rearchitected.

noLoop / redraw, freezing time.

The draw loop is a liability when you're debugging because the evidence repaints before you can read it. noLoop stops the loop dead so the canvas holds a single frame; redraw advances it exactly one frame on demand. Wire redraw to a key press and you get a manual frame stepper, space bar through your animation one frame at a time and watch a bug develop in slow motion, the way a film editor scrubs a reel. This is how you catch the specific frame where a shape teleports or a value spikes, which is nine tenths of the diagnosis.

Power move: combine frame stepping with randomSeed. Seed the sketch so the "random" sequence is fixed, then step frame by frame, now the bug is both slowed down and perfectly reproducible, so you can step to frame 47, add a log, reload, and land on the identical frame 47 with fresh instrumentation. You've turned a live animation into a deterministic replay you can interrogate.

Blind spot: freezing time changes the physics. Anything that depends on deltaTime or real elapsed time behaves differently when stepped manually, a frame stepped sketch runs at whatever wall clock rate you press the key, so timing bugs that only appear at true 60fps can vanish under the microscope. Freeze to inspect state, not to reproduce timing races.

The Memory panel and heap snapshots.

Reach for this when the tell is degradation over time: the sketch is smooth for thirty seconds, then gradually grinds. That temporal signature almost always means allocation, you're minting new objects every frame (a fresh createVector inside a tight loop, a new array each draw) and the garbage collector is falling behind, or worse, something is holding references and never releasing. Take a heap snapshot early, run the sketch, take another, and diff them. Growing object counts that should be stable are your leak.

Power move: the comparison view between two snapshots, filtered to your own class names. If your Particle count climbs to 4,000 when your emitter should hold it at 300, you have a culling bug, you're spawning but never removing dead particles from the array. The snapshot diff names the exact class and count; you don't have to guess.

Blind spot: it sees objects, not canvas pixels or GPU state. A WEBGL sketch can leak textures or framebuffers that the JS heap snapshot barely reflects. And it says nothing about whether the allocation matters, allocating is only a problem if it's on the hot path, and the snapshot can't tell you the difference between a harmless setup allocation and a per frame catastrophe.

Seeds as a debugging instrument.

randomSeed and noiseSeed are taught as art tools, "make your generative piece reproducible so you can iterate." Their sharper use is as a debugging primitive. The worst p5 bugs are intermittent: a particle occasionally spawns with a velocity that flings it off screen, a flow field occasionally knots up. Intermittent means unreproducible, and unreproducible means you're debugging by superstition. Pinning the seed converts "it sometimes does the thing" into "it does the thing every run at frame N," and a reproducible bug is a nearly solved bug.

Power move: when you hit an intermittent bug in the wild (unseeded), log the seed you were running so you can pin that exact bad run afterward. Generate a random seed at startup, log it, feed it to randomSeed, now every session is secretly reproducible, and when something breaks you have the magic number to replay it.

Blind spot: seeding only controls p5's own generators. It does nothing for non determinism that enters through mouseX, real deltaTime, millis, webcam frames, audio input, or async image loads. A bug that rides in on any of those inputs will laugh at your fixed seed, reproducibility there means recording and replaying the input, not the seed.

On canvas debug drawing.

The most p5 native tool of all: when a number won't tell you what's wrong, draw the number. Vector math and transforms are where intuition fails hardest, a velocity of means nothing to your eyes, but a red line drawn from the particle along that vector means everything. Draw velocity vectors as arrows, draw bounding boxes, draw the origin as a dot after every translate, draw the noise field as a grid of short lines showing each cell's angle. You are converting invisible state into pixels your visual cortex can debug at a glance.

Power move: a toggle able debug layer bound to a key. Press d and every particle sprouts its velocity arrow and ID, the coordinate origin lights up, frame rate prints in the corner. Press it again and you're back to the clean art. Build this early; it becomes the lens you see the whole sketch through, and it costs nothing when toggled off.

Blind spot: debug draws are subject to the same transform stack they're trying to reveal. If your bug is a mismatched push/pop, your debug arrow gets drawn under the same broken matrix and lies right along with everything else. When the transform stack itself is suspect, drop your debug draw outside all transforms, in raw screen coordinates, or it inherits the very corruption you're hunting.

Choosing under pressure.

"A shape is off screen / invisible / in the wrong place." Freeze first: noLoop so it stops moving. Then check the cheap, common causes in order, is background painting over it, is it drawn before a fill covering rect, are the coordinates NaN (log them), is it outside the canvas, is there an unmatched transform pushing it into another zip code? Draw the origin as a dot to see where "0,0" actually is after your transforms. Ninety percent of vanished shape bugs are one of: NaN coordinate, transform stack imbalance, or draw order occlusion.

"It's chugging / dropping frames." Do not optimize by intuition, record the Performance panel first. Find the fat function. Only then decide whether the fix is caching to createGraphics, cutting per frame allocation, or reducing element count. Guessing at the bottleneck is how you spend an afternoon optimizing the function that wasn't the problem.

"It gets slower the longer it runs." That temporal signature points straight at memory, take two heap snapshots and diff them. Look for an array that grows without bound (missing cull) or objects that should be transient surviving across frames. Don't touch the Performance panel first here; degradation over time is a memory shape, not a per frame cost shape.

"It only breaks sometimes." Reproducibility is job one. Pin randomSeed and noiseSeed, and if the non determinism comes from input, record the input sequence. You cannot fix what you can't reproduce, so your first move isn't a fix, it's converting the intermittent bug into a deterministic one.

Setup that pays rent.

The staff move is that the incident is not the time to add your instruments. By the time the sketch is misbehaving in front of you, wiring up debug scaffolding costs you your momentum and your train of thought. Build the panel before you need it.
A debug draw toggle, from day one. Bind a key to a boolean that turns on velocity arrows, origin dots, bounding boxes, entity IDs, and a live frame rate/particle count readout in a corner. Cheap when off, invaluable when on. This is the single highest leverage habit in the whole discipline, most creative coding debugging is on canvas debugging, and you want the lens already ground.
Seed logging at startup. Generate a seed, log it, feed it to randomSeed/noiseSeed. Now every run is quietly reproducible and every wild bug comes with a replay ticket. This costs three lines and buys you out of superstition debugging forever.
A frame rate readout you never remove. A tiny always on frameRate display in the corner turns "feels a bit sluggish" into a number you can watch degrade in real time. You want the trend visible before it becomes a complaint.
createGraphics seams around expensive draws, planned, not retrofitted. Structure the sketch so that anything static or slow changing (a background field, a rendered image reinterpretation, cached geometry) already lives on its own off screen buffer. Retrofitting this under performance pressure means untangling draw order; designing it in means the optimization is a one line change when the profiler finally points at it.
Instance mode before you think you need it. Global mode is fine until the day you embed a second sketch, or a testing harness, or a parameter panel, and the global namespace bites. Reaching for instance mode is far cheaper as an architectural decision at the start than as a desperate refactor at rung 10. See L10: performance, architecture, and scaling a sketch for the full argument.
A tunable parameter surface. Even a crude set of variables you can nudge (or a lightweight on screen control panel) lets you bisect a visual bug by turning features off until it disappears, the fastest way to localize which subsystem is lying. Building the knobs before the incident means you can twist them the moment something looks wrong.

See also: Concepts ladder Debugging at staff level


Part 17. Dictionary.

p5.js, Creative Coding Dictionary.
An exhaustive, alphabetically sorted glossary of p5.js terms of art. Each entry is defined plainly in 1, 3 sentences with a brief example where it helps clarify usage. Verify precise API details against the official p5.js reference as the library evolves.

A.

alpha / transparency
The fourth component of a color value that controls opacity, ranging from 0 (fully transparent) to 255 in RGB mode (or 0, 100 in HSB mode, depending on colorMode settings). Pass it as a fourth argument to fill, stroke, or background: gives a semi transparent red.

amplitude (p5.sound)
A measure of the loudness of an audio signal at a given moment, typically a value between 0 and 1. The p5.Amplitude object (from the p5.sound library) continuously analyzes an audio source and exposes the current level via its method, making it easy to drive visuals with sound volume.

angleMode
Sets whether p5.js interprets angle arguments as radians or degrees. Call or at the top of setup; the default is radians. Affects functions like rotate, sin, cos, and atan2.

atan2
Returns the angle (in the current angleMode) from the origin to the point, correctly handling all four quadrants. Commonly used to point one object toward another.

B.

background
Fills the entire canvas with a single color, effectively clearing whatever was drawn in the previous frame. Calling it at the start of draw creates the classic animation loop; omitting it lets drawing accumulate over time, which is a valid creative technique.

beginShape / endShape
Mark the start and end of a custom polygon or polyline defined by a series of vertex calls. Pass CLOSE to to automatically connect the last vertex back to the first, forming a closed shape. Between the two calls you can also use curveVertex or bezierVertex for curved paths.

blendMode
Controls how new pixels are composited onto existing canvas pixels. Modes such as ADD, MULTIPLY, SCREEN, DIFFERENCE, and OVERLAY produce different optical effects; BLEND is the default (standard alpha compositing). Particularly powerful in generative art for building up luminous or dark textures.

C.

canvas coordinate system
p5.js uses a 2 D Cartesian system where the x axis runs left to right and the y axis runs top to bottom. The origin is at the top left corner of the canvas; increasing y moves downward, which is the opposite of standard mathematical convention.

colorMode
Switches p5.js between RGB (red, green, blue) and HSB (hue, saturation, brightness) color interpretation, and optionally rescales the numeric ranges. Example: lets you write for a vivid green using typical HSB values.

constrain
Clamps a number to stay within a given range. Returns low if value is below it, high if above, otherwise the value itself. Useful for keeping objects within canvas bounds or capping user driven parameters.

createCanvas
Creates the HTML element and sets its width and height in pixels. Called once inside setup; the returned p5.Renderer object can be used to style or position the canvas. Pass the optional third argument WEBGL to switch to 3 D rendering mode.

createCapture
Accesses the device's camera (or microphone) and returns a p5.Element wrapping a element. The stream can be drawn onto the canvas with image or fed into pixel manipulation routines for real time video effects. Requires browser permission and an HTTPS context (or localhost) in most browsers.

createGraphics
Creates an off screen graphics buffer, essentially a second, invisible canvas, that you can draw onto independently and then render onto the main canvas with image. Useful for caching complex drawings, applying different blendMode layers, or building reusable textures.

createVector
Factory function that returns a new p5.Vector object. Equivalent to but more idiomatic inside a p5.js sketch.

D.

deltaTime
A built in variable holding the number of milliseconds elapsed since the last call to draw. Multiplying movement values by deltaTime (and a speed constant) makes animations frame rate independent, so they look the same on both a 30 fps and 120 fps display.

degrees
Converts a radian value to degrees: returns. The companion to radians. Useful when you need a human readable angle for display or math but your sketch is in RADIANS mode.

draw
The heart of the animation loop. p5.js calls draw repeatedly, by default targeting 60 frames per second (subject to hardware limits). All dynamic visuals, moving shapes, responding to input, are updated here. Stopping the loop with noLoop freezes the sketch on the last rendered frame.

E.

easing / interpolation
A technique for smoothing motion by moving a value only a fraction of the remaining distance each frame. The result decelerates as it approaches the target, producing a natural "ease out" feel without any easing library. lerp provides the same idea with an explicit formula.

ellipse
Draws an oval (or circle when width equals height). The x and y arguments refer to the center by default; change this with ellipseMode. Passing only three arguments uses the third value for both width and height.

ellipseMode
Controls how ellipse (and arc) interprets its positional arguments. CENTER (default) treats x/y as the center; RADIUS treats w/h as radii rather than diameters; CORNER and CORNERS mirror the behavior of the same rectMode options.

F.

FFT (Fast Fourier Transform, p5.sound)
A frequency analysis object from the p5.sound library (p5.FFT) that decomposes an audio signal into its constituent frequencies in real time. Calling returns an array of amplitude values for each frequency bin, enabling visualizations like spectrum bars or waveform displays.

fill
Sets the color used to paint the interior of all subsequently drawn shapes. Accepts RGB values, grayscale, or a CSS color string. Calling noFill makes interiors transparent.

flow field
A grid of vectors (or angles) that guide the movement of particles. Each particle samples the vector at its current grid cell to determine where to move next, producing organic, fluid paths. Flow fields are often driven by noise to give smooth, coherent directionality.

frameCount
A built in variable that increments by 1 every time draw is called, starting at 0. Useful as a time variable: produces a smoothly oscillating value. It continues incrementing even while noLoop is active if redraw is called manually.

frameRate
When called with an argument, sets the target frames per second. When called without an argument, returns the current actual frame rate as a float. The browser does not guarantee the exact rate; it is a ceiling, not a contract.

G.

get
Reads one or more pixels from the canvas. returns a array for the pixel at; returns a p5.Image cropped to that region. Relatively slow for pixel by pixel access, use loadPixels / for bulk work.

global mode
The default way to write a p5.js sketch: all p5.js functions (setup, draw, fill, etc.) are injected into the global JavaScript scope, so you call them without a namespace prefix. Simple and beginner friendly but can conflict with other libraries that share the same global names.

H.

HSB color mode
Hue, Saturation, Brightness, an alternative color model activated with. Hue is an angle around the color wheel (0, 360 by default), saturation controls vividness (0 = gray, 100 = pure), and brightness controls lightness (0 = black, 100 = full color). Often more intuitive than RGB for cycling through colors or controlling vibrancy independently.

I.

image
Draws a p5.Image, p5.Graphics, or video element onto the canvas: or to resize. The coordinate is the top left corner by default; use to change that. Must be called after the asset is loaded (use preload for synchronous loading).

instance mode
A way to write a p5.js sketch where all p5.js methods belong to a specific object rather than the global scope. Enables multiple independent sketches on one page and avoids global namespace pollution. Slightly more verbose than global mode.

K.

key
A built in string variable holding the character of the most recently pressed key, e.g., or for space. For non printable keys (arrows, Shift, etc.) check keyCode instead.

keyCode
A built in integer variable holding the numeric key code of the most recently pressed key. p5.js provides named constants like UP ARROW, DOWN ARROW, LEFT ARROW, RIGHT ARROW, ENTER, BACKSPACE, ESCAPE, TAB, and SHIFT for readable comparisons.

keyPressed
A callback function you define that p5.js calls once each time any keyboard key is pressed. Use it alongside key and keyCode to trigger discrete actions (toggle a mode, spawn an object) rather than continuous input, which is better handled by checking key state in draw.

L.

lerp
Linear interpolation between two values. amount of 0 returns start, 1 returns stop, and 0.5 returns the midpoint. Calling each frame produces a classic smooth follow / easing effect.

line
Draws a straight line segment between two points. Its appearance is controlled by stroke, strokeWeight, and strokeCap. noStroke makes lines invisible; noFill has no effect since lines have no interior.

loadImage
Initiates an asynchronous request to load an image file and returns a p5.Image object. Because loading is async, you should call it inside preload so p5.js waits for it to finish before running setup. After loading, draw the image with image.

loadPixels
Copies the current canvas pixel data into the array so you can read or modify it directly. You must call this before accessing; after making changes, call updatePixels to push them back to the canvas.

loadSound (p5.sound)
Loads an audio file and returns a p5.SoundFile object. Like loadImage, it should be called inside preload to ensure the file is ready before setup runs. The returned object exposes methods like, and.

loop / noLoop / redraw
noLoop halts the automatic repeated calling of draw, freezing the sketch. loop resumes it. redraw triggers exactly one additional call to draw while the loop is stopped, useful for rendering on demand (e.g., redraw only when the user clicks).

L systems (Lindenmayer systems)
A formal grammar that describes branching, recursive structures by iteratively applying string rewriting rules. In creative coding, the resulting string is interpreted as turtle graphics commands (e.g., F = draw forward, = turn right) to generate plant like or fractal shapes. p5.js has no built in L system support, but they are straightforward to implement from scratch.

M.

map
Re maps a number from one numeric range to another. Example: converts the mouse's horizontal position into a color value. An optional fifth argument clamps the result to the output range.

mousePressed
A callback function you define that p5.js calls once each time a mouse button is pressed. Useful for discrete actions. For detecting continuous held down state inside draw, check the built in boolean mouseIsPressed.

mouseDragged
A callback that fires repeatedly as the mouse moves while a button is held down. Commonly used for freehand drawing tools or dragging objects.

mouseX / mouseY
Built in variables that always hold the current horizontal and vertical position of the mouse cursor relative to the canvas, in pixels. Updated every frame. pmouseX and pmouseY hold the values from the previous frame, enabling velocity based effects.

N.

noise (Perlin noise)
Returns a smoothly varying pseudo random value based on Ken Perlin's noise algorithm. Unlike random, nearby inputs produce similar outputs, giving a natural, organic quality. is 1 D; is 2 D (good for terrain); is 3 D. Values always fall between 0 and 1.

noiseSeed
Sets the seed for the Perlin noise function so that noise produces the same sequence of values on every run. Like randomSeed for random, this is essential for reproducible generative art.

noFill
Disables the interior fill of subsequently drawn shapes, making them transparent inside. Shapes will still show their stroke (outline) unless noStroke is also called.

noLoop
See loop / noLoop / redraw.

noStroke
Disables the outline drawn around subsequently drawn shapes and lines. Often paired with fill for solid, borderless shapes.

O.

object oriented sketch structure
Organizing a sketch so that entities (particles, agents, buttons) are encapsulated in JavaScript classes with their own update and display methods. draw then iterates over an array of instances, keeping each entity's logic self contained and the main loop clean.

origin (top left)
The default point of the canvas coordinate system, located at the top left corner of the canvas. All drawing coordinates are measured from this point rightward (x) and downward (y), unless shifted by translate.

P.

particle system
A pattern where many small, independent objects (particles) each maintain their own position, velocity, acceleration, and lifespan, and are updated and drawn every frame. Particles are typically spawned, aged, and removed from an array, producing effects like fire, smoke, sparks, or rain.

PI / TWO PI
Built in numeric constants. PI is π ≈ 3.14159; TWO PI is 2π ≈ 6.28318, representing a full rotation in radians. Also available: HALF PI (π/2) and QUARTER PI (π/4).

pixel density / pixelDensity
On high DPI ("retina") screens, one CSS pixel maps to multiple physical pixels. pixelDensity returns this ratio; calling forces a 1:1 mapping for consistent, non upscaled output. When using loadPixels, the array is sized by.

pixels
A flat Uint8ClampedArray of raw RGBA pixel data for the entire canvas, exposed after calling loadPixels. Each pixel occupies four consecutive values. The index for pixel is (accounting for pixel density). Write changes then call updatePixels.

p5.sound
An official add on library (loaded separately from p5.js) that provides audio loading, playback, synthesis, and analysis. Key classes include p5.SoundFile, p5.Oscillator, p5.Amplitude, and p5.FFT. Check the p5.sound reference for the current API, as it evolves independently from core p5.js.

p5.Vector
A class representing a 2 D or 3 D vector, with properties x, y, and optionally z. Provides methods for common vector math (add, subtract, multiply, divide, normalize, magnitude, dot product, cross product, distance, linear interpolation, and more). Vectors are the foundation of physics based and agent based sketches.

pop / push
push saves the current drawing state (transform matrix, fill, stroke, colorMode, etc.) onto a stack. pop restores the most recently saved state. They must be called in matched pairs. Used to apply temporary transformations to one object without affecting the rest of the scene.

preload
A lifecycle function called once before setup. p5.js pauses execution of setup until all asset loading calls made inside preload (loadImage, loadSound, loadJSON, etc.) have completed. This avoids drawing with undefined assets.

R.

radians
Converts a degree value to radians: returns PI. The companion to degrees. Most p5.js trigonometric and rotation functions expect radians by default.

random
Returns a pseudo random floating point number. random gives a value in 0, 1); gives 0, max); gives min, max). You can also pass an array and random will return a random element. Results are not reproducible across runs unless randomSeed is called first.

randomGaussian
Returns a random number drawn from a Gaussian (normal) distribution. The optional arguments set the mean and standard deviation; defaults are mean 0, SD 1. Produces clustering around the mean rather than uniform spread, useful for natural looking variation.

randomSeed
Sets the seed for the random and randomGaussian functions, ensuring the same sequence of values is produced on every run. Invaluable for debugging generative work or making reproducible art.

recursion / fractals
Recursion is a programming pattern where a function calls itself with a simpler or smaller input. In creative coding, recursive functions naturally produce fractal patterns (Koch snowflake, Sierpinski triangle, recursive trees) because each branch repeats the same structure at a smaller scale. Always include a base case to stop the recursion.

rect
Draws a rectangle. By default x/y is the top left corner (change with rectMode). Optionally pass corner radii as additional arguments to draw rounded rectangles.

rectMode
Controls how rect interprets its arguments. CORNER (default) treats x/y as the top left; CENTER treats x/y as the center; CORNERS treats the four arguments as two opposing corners; RADIUS treats w/h as half widths/heights from the center.

redraw
See loop / noLoop / redraw.

RGB color mode
The default color model in p5.js, representing colors as mixtures of red, green, and blue channels, each ranging from 0 to 255. A fourth alpha channel (also 0, 255 by default) controls transparency. Switch to HSB with.

rotate
Rotates the coordinate system by the given angle around the current origin. In RADIANS mode, tilts 45°. Because it rotates the whole coordinate system, combine it with translate and push/pop to rotate an individual object around its own center.

S.

saveCanvas
Downloads the current canvas as an image file (PNG by default, or JPEG). saves a file named myArt.png. Calling it inside keyPressed is a common pattern for on demand export.

saveGif
Captures a specified number of frames from the sketch and assembles them into an animated GIF file. The function signature and options may vary across versions; check current docs. Encoding can be slow for large canvases or long durations.

scale
Scales the coordinate system by a factor: doubles all sizes; halves them. You can pass separate x and y factors: stretches horizontally without affecting vertical size. Like all transforms, it affects everything drawn afterward until pop restores the previous state.

set
Sets the color of a single pixel at without needing the full loadPixels / / updatePixels workflow. Convenient for occasional single pixel writes but noticeably slower than bulk pixel access for large operations.

setup
A lifecycle function called exactly once when the sketch starts. Used to configure the canvas (createCanvas), set global drawing parameters, and initialize variables. p5.js calls setup before the first call to draw.

sin / cos
Standard trigonometric functions that operate in the current angleMode. Return values range from 1 to 1. Commonly combined to produce circular motion.

state machine
A design pattern where a sketch (or object) can be in one of a finite set of named states (e.g., ), with defined rules for transitioning between them. Implemented in p5.js via a variable holding the current state and if/switch logic in draw.

stroke
Sets the color of lines, points, and shape outlines drawn afterward. Accepts the same arguments as fill. Call noStroke to remove outlines entirely.

T.

tint
Applies a color tint to images drawn with image. gives images a red cast; makes them semi transparent without changing hue. Call noTint to remove the tint.

touches
An array of active touch points on a touch screen device, each with, and properties. Updated every frame; you can iterate over it to handle multi touch input. On non touch devices the array is empty.

transform matrix stack
The internal data structure that stores the cumulative sequence of translate, rotate, and scale operations. push pushes a copy of the current matrix onto the stack; pop restores the previous one. This allows hierarchical, nested coordinate transforms (e.g., a planet orbiting a sun, with a moon orbiting the planet).

translate
Moves the origin of the coordinate system to a new point. All subsequent drawing is offset by that amount. Combine with rotate inside a push/pop pair to draw shapes that rotate around their own center rather than the canvas origin.

TWO PI
See PI / TWO PI.

U.

updatePixels
Writes the modified array back to the canvas after you have made changes via direct pixel manipulation. Must be called after loadPixels and any edits to, or your changes will not appear.

V.

vector add / mult / normalize / mag
Core p5.Vector operations. adds another vector component wise. scales all components. scales the vector to unit length (magnitude 1) while preserving direction. returns the vector's current magnitude (length). Static versions  return new vectors without mutating the originals.

vertex
Specifies a single point in a custom shape being defined between beginShape and endShape. Each call adds one corner or waypoint. Use curveVertex for Catmull Rom curves or bezierVertex for cubic Bézier curves within the same shape.

W.

WEBGL mode
Activated by passing WEBGL as the third argument to createCanvas. Switches the renderer from 2 D Canvas API to WebGL, enabling 3 D geometry, lighting, shaders, and p5.Geometry. In WEBGL mode the coordinate origin moves to the center of the canvas and the z axis points toward the viewer.

Z.

z axis (WEBGL)
The depth axis in 3 D space, perpendicular to the screen. In p5.js WEBGL mode, positive z values move objects toward the viewer; negative z values move them away. Functions like, box, sphere, and camera become available in this mode.

Last updated: 2026 06 13. Always cross reference with the p5.js official reference for the most current signatures and behavior.
