# The Holy Trinity: Scene, Camera, Renderer
> **One frame, three objects**: Every Three.js application is built on exactly three objects — the Scene that holds your world, the Camera that defines your view into it, and the Renderer that projects that view onto the screen.

**Tier:** Beginner  ·  **Lesson handle:** Render one static, correctly-sized, non-distorted mesh attached to a canvas.

---

## Intuition

Imagine you are filming a movie set.

The **Scene** is the set itself — the stage where everything lives. Props, furniture, lighting rigs, actors. The scene does not care about cameras. It just holds things and organizes them in space.

The **Camera** is, well, the camera. It sits somewhere on the set, points in some direction, and has a particular lens on it. A wide-angle lens captures more of the set; a telephoto lens compresses depth. The camera defines what portion of the three-dimensional world will be visible in any given shot.

The **Renderer** is the entire film crew and processing pipeline. It takes the set (Scene) and the shot setup (Camera) and produces the actual image — in our case, pixels on a `<canvas>` element in the browser.

Here is the crucial insight: **the Renderer does not store any world state.** It is stateless except for its GPU context. Every time you call `renderer.render(scene, camera)`, it re-projects the entire scene through the camera's lens onto the canvas from scratch. There is no magic — just math, executed by your GPU, on demand.

That single call — `renderer.render(scene, camera)` — is the heartbeat of every Three.js application. In this lesson you will call it exactly once, produce one correct frame, and understand every line that makes it work.

---

## What's Actually Happening

### The coordinate systems

Before touching any code, you need a mental map of coordinate spaces. Three.js works in a right-handed coordinate system by default:

- **X** points right
- **Y** points up
- **Z** points toward you (out of the screen)

This is the **world space**. When you write `mesh.position.set(1, 2, 0)`, you are placing the mesh at world coordinates (1, 2, 0).

When the Renderer draws a frame, it transforms every vertex through a pipeline:

```
World Space → View Space → Clip Space → NDC → Screen Space
```

- **World Space**: where your objects live, as you defined them.
- **View Space** (Camera Space): world coordinates re-expressed relative to the camera. The camera is at the origin; everything else shifts accordingly.
- **Clip Space**: after the projection matrix is applied. Coordinates are now in a 4D homogeneous form and objects outside the view frustum are clipped away.
- **NDC** (Normalized Device Coordinates): after dividing by the w component, all visible geometry is squashed into the cube `[-1, 1]` on all three axes. X = -1 is left, X = 1 is right, Y = -1 is bottom, Y = 1 is top. This space is resolution-independent.
- **Screen Space**: NDC coordinates are mapped to actual pixel positions on your canvas.

```mermaid
flowchart TD
    A["World Space<br/>(mesh.position)"] --> B["View Space<br/>(relative to camera)"]
    B --> C["Clip Space<br/>(after projection matrix)"]
    C --> D["NDC<br/>(divide by w, range -1 to 1)"]
    D --> E["Screen Space<br/>(pixels on canvas)"]
```
*The vertex transform pipeline every mesh passes through before a pixel is drawn.*

You almost never interact with these intermediate spaces directly. But you need to know they exist, because several common bugs live in the gaps between them — particularly in the clip-to-NDC step, which is where the **aspect ratio** lives.

### The PerspectiveCamera and the frustum

`THREE.PerspectiveCamera` takes four arguments:

```js
new THREE.PerspectiveCamera(fov, aspect, near, far)
```

- **fov** (field of view): the vertical angle of the camera lens in degrees. 75° is a common default — wide enough to feel natural, narrow enough not to distort. A 10° fov looks like a telephoto lens; a 120° fov looks like a fisheye.
- **aspect**: the ratio of canvas width to canvas height. This is the argument most beginners get wrong. If you set it incorrectly, your scene will look stretched or squished, because the NDC cube is always square but your canvas is not.
- **near**: the closest distance the camera can see. Geometry closer than this is clipped. Keep this as large as your scene allows — fighting Z-fighting artifacts often comes down to the near/far ratio.
- **far**: the farthest distance the camera can see. Geometry beyond this is also clipped.

Together, near and far define the **view frustum** — the truncated pyramid of space that the camera can see. Think of it as the camera's field of vision carved out of 3D space. Everything inside the frustum will potentially appear on screen; everything outside is discarded.

### WebGLRenderer and the canvas

`THREE.WebGLRenderer` creates a WebGL2 context (falling back to WebGL1 on older devices) and manages all the GPU machinery: compiling shaders, uploading buffers, issuing draw calls.

By default, calling `new THREE.WebGLRenderer()` creates a new `<canvas>` element for you. You can also pass in an existing one:

```js
const renderer = new THREE.WebGLRenderer({ canvas: document.getElementById('my-canvas') })
```

Two sizing calls you must always make:

```js
renderer.setSize(width, height)
renderer.setPixelRatio(window.devicePixelRatio)
```

`setSize` tells the renderer (and the canvas) how large to be in CSS pixels. `setPixelRatio` tells it how many physical pixels to render per CSS pixel. On a Retina or high-DPI display, `window.devicePixelRatio` is 2 or higher, meaning the actual framebuffer will be 2x larger in each dimension than the CSS size. If you skip `setPixelRatio`, text and edges will look blurry on high-DPI screens because the browser is upscaling a low-res framebuffer.

One subtle point: `setSize(width, height)` by default also sets `canvas.style.width` and `canvas.style.height` as CSS properties. If you want to control sizing purely via CSS and only set the render resolution, pass `false` as the third argument:

```js
renderer.setSize(width, height, false) // don't touch CSS styles
```

### The Scene and the Mesh

`THREE.Scene` is just a container — a root node of the **scene graph** (the topic of L02). You add objects to it with `scene.add(object)`.

The most common object is a `THREE.Mesh`, which combines:

- A **Geometry** (the shape — vertex positions, normals, UVs): `THREE.BoxGeometry`, `THREE.SphereGeometry`, etc.
- A **Material** (the surface appearance — color, shininess, texture): `THREE.MeshBasicMaterial`, `THREE.MeshStandardMaterial`, etc.

`MeshBasicMaterial` is the right choice for this lesson because it does not require lights. It just renders a flat color or wireframe. Once you add lighting (L04), you will switch to `MeshStandardMaterial`.

---

## The Workflow (copy this)

Follow these steps in order every time you start a new Three.js scene from scratch.

**1. Import Three.js**

Use the ES module CDN or install via npm. With the CDN:

```html
<script type="importmap">
  {
    "imports": {
      "three": "https://cdn.jsdelivr.net/npm/three/build/three.module.js"
    }
  }
</script>
<script type="module" src="./main.js"></script>
```

Or with npm:

```bash
npm install three
```

**2. Create the Renderer**

```js
import * as THREE from 'three'

const renderer = new THREE.WebGLRenderer({ antialias: true })
renderer.setPixelRatio(window.devicePixelRatio)
renderer.setSize(window.innerWidth, window.innerHeight)
document.body.appendChild(renderer.domElement)
```

`antialias: true` enables multi-sample anti-aliasing (MSAA) — smooth edges rather than jaggies. It has a small GPU cost, but at the beginner stage it is always worth it.

`renderer.domElement` is the `<canvas>` element the renderer created. You add it to the DOM yourself — the renderer does not assume where you want it.

**3. Create the Scene**

```js
const scene = new THREE.Scene()
scene.background = new THREE.Color(0x1a1a2e) // optional dark background
```

**4. Create the Camera**

```js
const camera = new THREE.PerspectiveCamera(
  75,                                    // fov in degrees
  window.innerWidth / window.innerHeight, // aspect ratio — MUST match canvas
  0.1,                                   // near clip
  1000                                   // far clip
)
camera.position.z = 5  // move the camera back so we can see the origin
```

The camera starts at position (0, 0, 0), which is the same as the default mesh position. If you do not move it, you will be inside your geometry and see nothing. Moving it to z = 5 puts it 5 world units in front of the origin.

**5. Build a Mesh and add it to the Scene**

```js
const geometry = new THREE.BoxGeometry(1, 1, 1)
const material = new THREE.MeshBasicMaterial({ color: 0x00ff88, wireframe: false })
const cube = new THREE.Mesh(geometry, material)

scene.add(cube)
```

**6. Render exactly one frame**

```js
renderer.render(scene, camera)
```

That is it. One call. The GPU does the rest.

---

## Produce the Artifact

Below is the complete, self-contained file. Create `index.html` and `main.js` in the same folder, open `index.html` in a browser, and you should see a green cube centered on a dark background.

**index.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L01 — First Frame</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { overflow: hidden; background: #000; }
  </style>
  <script type="importmap">
    {
      "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three/build/three.module.js"
      }
    }
  </script>
</head>
<body>
  <script type="module" src="./main.js"></script>
</body>
</html>
```

**main.js**

```js
import * as THREE from 'three'

// 1. Renderer — the output pipeline
const renderer = new THREE.WebGLRenderer({ antialias: true })
renderer.setPixelRatio(window.devicePixelRatio)
renderer.setSize(window.innerWidth, window.innerHeight)
document.body.appendChild(renderer.domElement)

// 2. Scene — the world container
const scene = new THREE.Scene()
scene.background = new THREE.Color(0x1a1a2e)

// 3. Camera — the observer
const aspectRatio = window.innerWidth / window.innerHeight
const camera = new THREE.PerspectiveCamera(75, aspectRatio, 0.1, 1000)
camera.position.z = 5

// 4. Geometry + Material = Mesh
const geometry = new THREE.BoxGeometry(1, 1, 1)
const material = new THREE.MeshBasicMaterial({ color: 0x00ff88 })
const cube = new THREE.Mesh(geometry, material)
scene.add(cube)

// 5. One render call — one frame
renderer.render(scene, camera)
```

**What you should see:** A solid green square (the front face of the cube) centered on a dark navy background, filling the browser window with clean, non-blurry edges. It will not animate — that comes in L02.

**Now verify your understanding line by line.** Ask yourself:

- What happens if I change `camera.position.z = 5` to `camera.position.z = 0`? (You end up inside the cube and see nothing — the near clip plane eats the geometry.)
- What happens if I change the aspect ratio to `1` instead of `window.innerWidth / window.innerHeight`? (The cube will be distorted — stretched vertically on a wide screen, squished on a tall one.)
- What happens if I remove `renderer.setPixelRatio(window.devicePixelRatio)`? (On a Retina display, the canvas becomes blurry. On a standard screen, no visible difference.)
- What happens if I call `renderer.render(scene, camera)` before `scene.add(cube)`? (The cube will not appear — the renderer only draws what is in the scene at the moment of the call.)

Try each one. Break it deliberately. Then fix it. This is how you own the mental model rather than just copy it.

---

## Pitfalls

### The camera is inside the object — nothing renders

**Symptom:** Black or background-colored canvas, no geometry visible.

**Cause:** The camera defaults to position (0, 0, 0). Your mesh also defaults to (0, 0, 0). The camera is inside the geometry.

**Fix:** Move the camera back on the Z axis.

```js
camera.position.z = 5  // or whatever distance clears the mesh
```

As a rule: if the scene is empty when you expect geometry, the very first thing you check is whether the camera can actually see the object. Is the object within the near-far range? Is it inside the frustum? Is the camera inside it?

### The aspect ratio is wrong — geometry looks stretched

**Symptom:** A cube renders as a rectangle. Circles look like ovals.

**Cause:** You passed the wrong aspect ratio to `PerspectiveCamera`. Common mistakes: hard-coding `1`, passing `height / width` instead of `width / height`, or forgetting to update the camera when the window resizes.

**Fix:** Always compute aspect from the actual canvas dimensions at the moment of construction, and update it on resize.

```js
// Construction
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)

// On resize (L02 covers the render loop, but here is the pattern)
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight
  camera.updateProjectionMatrix()  // REQUIRED after changing camera parameters
  renderer.setSize(window.innerWidth, window.innerHeight)
})
```

The call to `camera.updateProjectionMatrix()` is easy to forget. The camera caches its projection matrix internally. If you change `fov`, `aspect`, `near`, or `far` after construction, you must call this method or the change will not take effect.

### The canvas is blurry on high-DPI displays

**Symptom:** The scene looks fine on a standard monitor but blurry or soft on a Retina/HiDPI screen.

**Cause:** Missing `renderer.setPixelRatio(window.devicePixelRatio)`.

**Fix:** Call it once, right after creating the renderer. The renderer will allocate a framebuffer that is `devicePixelRatio` times larger in each dimension than the CSS size, giving you crisp physical pixels.

**Note:** Some developers cap this at 2 to avoid the large framebuffers that come with `devicePixelRatio` values of 3 on some phones:

```js
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))
```

This is a valid performance tradeoff on mobile. At the beginner stage, using the raw `window.devicePixelRatio` is fine.

### `renderer.domElement` is not added to the DOM

**Symptom:** Your JavaScript runs without errors, but you see nothing in the browser. The canvas does not appear anywhere on the page.

**Cause:** You created the renderer but never appended `renderer.domElement` to the document.

**Fix:**

```js
document.body.appendChild(renderer.domElement)
```

Or target a specific container:

```js
document.getElementById('canvas-container').appendChild(renderer.domElement)
```

### The object is behind the camera

**Symptom:** Black canvas even though the camera is not inside the object.

**Cause:** The object is at a positive Z position and the camera is also at a positive Z position, but the camera is looking toward negative Z by default. If the object's Z is greater than the camera's Z, the object is behind the camera.

**Fix:** Either move the object to a position in front of the camera, or use `camera.lookAt()` to point it at the object.

```js
camera.position.set(0, 0, 5)
// Camera looks toward -Z by default, so the object at origin is visible.

// Or explicitly:
camera.lookAt(cube.position)
```

### Colors look washed out or wrong

**Symptom:** Your material color `0xff0000` (red) renders as a dull or slightly orange-ish hue, or HDR colors look blown out.

**Cause:** Color management. Three.js defaults to linear color space for rendering but most monitors expect sRGB output. In recent Three.js versions, you should set the output color space on the renderer.

**Fix:**

```js
renderer.outputColorSpace = THREE.SRGBColorSpace
```

This is more relevant when you start using PBR materials and textures (L05). With `MeshBasicMaterial` and a simple hex color, the difference is subtle but worth knowing about. Check the current docs for the correct property name — it changed between major versions.

### Forgetting to call render

This sounds obvious, but it happens: you set up the scene, add objects, configure the camera, and then... the canvas is blank because you never called `renderer.render(scene, camera)`. The renderer does nothing until told to. It has no implicit run loop.

---

## Terms Used

**Scene** — `THREE.Scene`. The root container for all objects, lights, and cameras in your 3D world. Adding an object to the scene makes it eligible to be rendered.

**Camera** — in this lesson, `THREE.PerspectiveCamera`. Defines the observer's position and lens in the world. The camera is not automatically added to the scene (though it can be, for transform inheritance — see L02).

**Renderer** — `THREE.WebGLRenderer`. The stateless machine that projects the scene through the camera onto the canvas. Issues GPU draw calls. Creates and owns a `<canvas>` element (`renderer.domElement`).

**Canvas** — the HTML `<canvas>` element that receives the rendered pixels. The renderer's internal WebGL context is bound to this element.

**Scene Graph** — the tree of `Object3D` nodes that make up the scene. Covered in depth in L02.

**Mesh** — `THREE.Mesh`. Combines a Geometry (shape data) and a Material (appearance data). The fundamental renderable unit.

**Geometry** — `THREE.BufferGeometry`. Holds vertex positions, normals, UVs, and indices as typed arrays. The CPU-side description of a shape; Three.js uploads this to the GPU as vertex buffer objects.

**Material** — `THREE.Material` and its subclasses. Describes how a surface should be shaded. `MeshBasicMaterial` ignores lights; `MeshStandardMaterial` is PBR and requires lights.

**Frustum** — the truncated pyramid of 3D space visible through a perspective camera, bounded by the near plane, far plane, and the four sides defined by the fov and aspect ratio. Geometry outside the frustum is clipped.

**Field of View (fov)** — the vertical angle (in degrees) of the camera's view cone. Higher values produce a wider, more distorted view; lower values produce a narrower, more telephoto view.

**Aspect Ratio** — width divided by height of the render target. The camera needs this to correctly map the frustum onto a non-square canvas without distortion.

**Near / Far clip planes** — the minimum and maximum distances from the camera that are rendered. Geometry outside this range is clipped (discarded). The ratio of far/near affects Z-buffer precision.

**NDC (Normalized Device Coordinates)** — the coordinate space after the projection and perspective divide, where all visible geometry lives in the cube `[-1, 1]` on each axis. Resolution-independent; the same regardless of canvas size.

**World Space** — the global coordinate system where your objects live. When you set `mesh.position.x = 3`, you are working in world space.

**View Space / Camera Space** — world coordinates re-expressed relative to the camera's position and orientation. The camera sits at the origin of view space.

**devicePixelRatio** — the ratio of physical pixels to CSS pixels on the display. Value of 1 on standard screens, 2 on most Retina/HiDPI screens, up to 3 on some mobile devices.

**`renderer.render(scene, camera)`** — the call that triggers one frame. Projects every visible mesh in the scene through the camera and rasterizes the result to the canvas.

**`camera.updateProjectionMatrix()`** — must be called after changing any camera parameter (fov, aspect, near, far) so the internal projection matrix is recomputed. Easy to forget; causes subtle, baffling bugs.

**`renderer.domElement`** — the `<canvas>` element owned by the renderer. Must be appended to the DOM manually.

---

## Going Deeper

**Experiment 1 — Change the fov.** Try values from 30° to 120° and observe how the perspective distortion changes. A very high fov produces the "fisheye" distortion used in architectural visualization and VR; a very low fov compresses depth like a telephoto lens.

**Experiment 2 — Move the camera in 3D.** Try `camera.position.set(3, 2, 5)` and then call `camera.lookAt(0, 0, 0)` to aim it back at the origin. Observe that `lookAt` recomputes the camera's orientation automatically. This is the pattern used for any fixed-viewpoint camera.

**Experiment 3 — Change the mesh color.** Swap `MeshBasicMaterial` for `MeshNormalMaterial` (no arguments needed). Normal materials color each face by the direction its surface is pointing — red for X, green for Y, blue for Z. You will see that the "square" cube front is actually three-dimensional, because the side faces show different colors. This is your first glimpse of normals, which L03 covers.

**Experiment 4 — Add a second mesh.** Instantiate another geometry and material, create a second `Mesh`, call `scene.add(secondMesh)`, position it somewhere different (e.g., `secondMesh.position.x = 2`), and re-render. Notice you added one object to the scene and got it for free in the render call — the renderer iterates the entire scene graph.

**What comes next — L02: The Scene Graph and the Render Loop**

L01 produced one still frame. L02 makes it move. You will add `requestAnimationFrame` to call `renderer.render()` on every screen refresh, learn how to drive animation with delta time so it runs at the same speed regardless of frame rate, and build your first parent-child transform hierarchy — rotating a child object around a parent without manually computing the math.

The bridge concept: everything in L02 is just calling `renderer.render(scene, camera)` repeatedly. The scene changes between calls; the render machinery does not. You already understand the machine. L02 teaches you how to drive it.
