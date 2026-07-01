# L08 — Lighting Models: Diffuse, Specular, and the Physically Based Turn

> **Light does not exist in a pixel — it is computed, approximated, and lied about beautifully**: every shading model in real-time graphics is a deliberate fiction that costs as little as possible while convincing your eyes as much as possible.

**Tier:** Advanced  ·  **Lesson handle:** Explain why one object looks different across its surface and from different angles, and contrast a classic Blinn-Phong material with a PBR metallic/roughness material at a conceptual level.

---

## Intuition

Imagine you are holding a Christmas ornament — one of those perfectly smooth, silvery spheres. Tilt it in a bright room and you will see three things happen simultaneously.

First, the whole ball darkens or brightens depending on which side faces the window. The side turned away from the light is dim even though it is the same material. That is **diffuse** shading: how much light lands on a surface depends on the angle between the surface and the incoming light ray.

Second, somewhere on the ball there is a tiny blinding white dot — the reflection of the bulb. That dot moves as you move your eye. That is the **specular highlight**: it depends on *both* where the light is and where you are standing.

Third, the shadowed side is not black. It receives a faint overall brightening from light bouncing around the room from walls and ceiling — the **ambient** term.

Now set that ornament next to a wooden cutting board. The cutting board has no moving white dot at all. The wood scatters light in every direction equally. It is purely diffuse. No specular.

The entire discipline of lighting models is about capturing those three observations — and then spending the next three decades improving the approximation until it is physically believable.

---

## What's Actually Happening

### Surfaces, Normals, and the Geometry of Incidence

Before any lighting math makes sense, you need a firm grip on the **surface normal** — the vector that points directly away from a surface at any given point. Think of it as the surface's "which way is out" arrow.

When you built geometry in earlier rungs, normals were just attributes attached to vertices that the interpolation hardware smoothed across the triangle. Now those normals become the central input to every lighting calculation you will ever write.

The key insight: the amount of energy a surface receives from a light source is proportional to the cosine of the angle between the incoming light direction and the surface normal. This is **Lambert's cosine law**, named after the eighteenth-century Swiss mathematician who proved it by observing sunlight hitting tilted surfaces. Formally:

```
diffuse_intensity = max(0, dot(N, L))
```

Where `N` is the surface normal (unit vector pointing away from the surface) and `L` is the unit vector pointing *toward* the light source. The `dot` product of two unit vectors is exactly the cosine of the angle between them. When the light hits head-on the angle is zero, cosine is one, full brightness. When the light grazes the surface at ninety degrees, cosine is zero, no contribution. When the light would hit the back face, the dot product goes negative — you clamp to zero because a surface cannot receive negative light.

This single equation — diffuse = max(0, N · L) — is the foundation of all real-time shading. Everything built on top of it is refinement.

### Light Types

Not all lights behave the same way geometrically.

**Directional light** models a light source so far away that all its rays are effectively parallel — the sun is the canonical example. Every point in your scene receives light from the exact same direction `L`. This is the cheapest light to compute because `L` is a constant. Shadow maps for directional lights use an orthographic projection.

**Point light** models a light source that radiates in all directions from a single position in world space — a light bulb, a campfire ember, a muzzle flash. The direction `L` is different for every surface point: `L = normalize(lightPosition - surfacePosition)`. The light also **attenuates** — it gets dimmer with distance. Physically, intensity falls off as the inverse square of distance. In practice, games often use a modified falloff that goes to zero at a configurable radius, because true inverse-square falloff never reaches zero and makes culling expensive.

**Spot light** is a point light with a cone constraint. A direction vector and two angles — inner cone (full intensity) and outer cone (falls to zero) — define the cone. You compute a smooth falloff based on the angle between `L` and the spot direction, typically using a `smoothstep` between the two cone angles. Flashlights, headlights, and stage spots are all spot lights.

Most engines also have **area lights** — rectangles, discs, or tubes that emit from a surface rather than a point. These are expensive to compute correctly in real time and often require approximations (like the "representative point" technique), but they produce softer, more realistic specular highlights. PBR pipelines increasingly support them.

### The Phong Shading Model

The Phong model, introduced by Bui Tuong Phong in 1975, was the dominant real-time shading model for decades and is still worth understanding in full because every subsequent model is a commentary on it.

Phong breaks surface shading into three additive terms:

**Ambient:** A constant fudge factor that prevents shadowed areas from going completely black. In the original formulation it is literally a constant multiplied by a material color:

```
ambient = K_a * ambientLightColor
```

There is no directionality whatsoever. Every point on every surface receives the same ambient contribution regardless of where it is or what faces it. This is physically wrong in every conceivable way, but it is cheap and it works well enough to prevent the dark-side-of-the-moon look. Modern engines replace this crude ambient with **image-based lighting (IBL)** or **ambient occlusion**, but the spirit — "add a little everywhere" — persists.

**Diffuse (Lambert):** Exactly the Lambert term described above, multiplied by the material's diffuse color and the light color:

```
diffuse = K_d * lightColor * max(0, dot(N, L))
```

This is independent of view direction. You can move the camera anywhere and the diffuse contribution does not change. That is by definition what diffuse scattering means: light is re-emitted equally in all directions.

**Specular (Phong):** This is where view dependence enters. Phong's idea was to compute the reflection of the light direction about the surface normal, then measure how close your view direction is to that reflection:

```
R = reflect(-L, N)          // reflection of light direction
specular = K_s * lightColor * pow(max(0, dot(R, V)), shininess)
```

`V` is the unit vector from the surface toward the camera. When your eye is perfectly aligned with the mirror reflection of the light, `dot(R, V)` is one and you see the full specular highlight. As you move off axis, the dot product falls and the `pow(..., shininess)` term — the exponent — controls how fast it falls. A shininess of 2 gives a broad, soft highlight like waxed cardboard. A shininess of 128 gives a tiny, sharp highlight like polished chrome.

The total Phong shading is just:

```
finalColor = ambient + diffuse + specular
```

Per light, summed across all lights.

### Blinn-Phong: A Practical Upgrade

Phong's specular computation involves reflecting `L` about `N`. That reflection is a slightly expensive operation. In 1977, Jim Blinn proposed a shortcut that turns out to also look better for many materials.

Instead of computing the reflection vector, compute the **halfway vector** `H`: the unit vector exactly halfway between `L` and `V`.

```
H = normalize(L + V)
specular = K_s * lightColor * pow(max(0, dot(N, H)), shininess)
```

When the surface normal is exactly aligned with `H`, you are at peak specular — which is equivalent to saying the light's mirror reflection points straight at the camera. The math works out to be the same situation as Phong, but:

1. No explicit reflection computation.
2. The `N · H` term is geometrically more stable at grazing angles (Phong can produce highlights on back-facing geometry; Blinn-Phong does not).
3. The resulting highlight shape matches a broader class of real materials more accurately.

Blinn-Phong was the dominant real-time model from the late 1970s through the mid-2000s and is still used in countless projects where artistic control matters more than physical accuracy. OpenGL's fixed-function pipeline used Blinn-Phong. Many mobile shaders today still use it because it is fast.

The key **limitation** of both models: the parameters — K_a, K_d, K_s, shininess — are not physically meaningful. An artist tweaks them until the object looks right. There is nothing stopping you from choosing a shininess of 50 and a K_d of (0.9, 0.2, 0.2) that violates energy conservation (reflects more light than arrives). This makes it extremely difficult to achieve consistent, realistic results across different lighting environments. An asset that looks good in your sunny outdoor scene can look completely wrong in a dimly lit dungeon.

### Energy Conservation: Why It Matters

In the physical world, a surface cannot reflect more light than it receives. The total energy leaving a surface — summed across all directions — must be at most equal to the energy arriving (the remainder is absorbed as heat). This is **energy conservation**.

Blinn-Phong violates it constantly. The specular and diffuse terms are simply added together with no accounting for whether they collectively exceed the incoming energy budget.

Why does this matter in practice? Because non-conserving materials look wrong when you change the lighting. If you move an object from a studio lighting rig to outdoors, or you add an HDR sky, the material blows out or looks flat in ways that require re-tweaking the parameters. Artists end up making lighting-environment-specific material variants. This was the main pain point that PBR was invented to solve.

### The Rendering Equation: A Conceptual Map

Before diving into PBR, it helps to know what equation the whole field is trying to approximate. In 1986, James Kajiya published the **rendering equation**, a single integral that describes all light transport in a scene:

```
L_out(x, ω_out) = L_emit(x, ω_out) + ∫ f(x, ω_in, ω_out) · L_in(x, ω_in) · cos(θ) dω_in
```

In plain English: the light leaving a point `x` in direction `ω_out` equals what the surface emits at that point plus — integrated over every possible incoming direction — how much the surface reflects incoming light toward `ω_out` (the `f` term, called the BRDF), scaled by how much incoming light there is from that direction and the cosine falloff.

You do not need to understand the integral symbol to take away the key lessons:

1. **Light comes from all directions.** A correct rendering must account for light bouncing from every surface in the scene, not just direct illumination. This is why real-time shading is always an approximation — computing the full integral in real time is impossible without tricks like precomputed radiance, light probes, ray tracing, etc.

2. **The BRDF is the heart of the material.** The function `f(x, ω_in, ω_out)` — the **Bidirectional Reflectance Distribution Function** — completely defines how the surface scatters light. Blinn-Phong is one particular (non-physical) choice of BRDF. PBR is a physically-grounded choice.

3. **Lighting models are approximations to this equation.** Every trick in real-time graphics — ambient terms, precomputed lighting, screen-space effects — is a strategy for cheaply estimating parts of that integral without computing it exactly.

### Physically Based Rendering: The Metallic/Roughness Model

Starting around 2012, the games industry underwent a significant shift. Studios including Naughty Dog (with *The Last of Us*) and Disney (with *Wreck-It Ralph*) published research showing that by constraining materials to physically plausible parameters, artists could create assets that worked correctly across radically different lighting environments — and that inter-team consistency improved dramatically because parameters had real-world meaning.

The **metallic/roughness** PBR model that Unity, Unreal, Godot, and most other modern engines use is built on three core parameters:

**Albedo** (sometimes called Base Color): The base color of the surface if it were lit by pure white light from the surface's own direction. Not a diffuse color in the Phong sense — it is the raw pigmentation. For metallic surfaces, it represents the tint of specular reflection; for non-metallic surfaces it is the color of the diffuse scatter.

**Metallic**: A scalar from 0 to 1 that controls whether the surface behaves like a metal or a dielectric (non-metal). Metals and dielectrics reflect light in fundamentally different ways at the physical level. Metals are conductors: they absorb light into their electron cloud and re-emit it mostly as specular reflection with the metal's own color (that's why gold specular looks gold, not white). Dielectrics — wood, skin, plastic, stone — reflect a small amount specularly (the Fresnel contribution) and scatter the rest diffusely.

In practice: metallic = 0 means the surface has a white specular highlight tinted by the light, and diffuse color from albedo. Metallic = 1 means no diffuse, specular is colored by albedo, and the specular is much more intense. Values between 0 and 1 exist to blend corroded metals or painted metal, but in many physically-based workflows, intermediate values are discouraged — real surfaces are either metallic or they are not.

**Roughness**: A scalar from 0 to 1 controlling the microsurface detail. At roughness = 0, the surface is a perfect mirror — a single sharp specular highlight. At roughness = 1, the surface is perfectly matte — light scatters in every direction. Most real surfaces are somewhere between these extremes.

Roughness does not just make the highlight bigger. It changes its shape, its brightness, and its interaction with Fresnel (more on that shortly). A correct PBR implementation redistributes energy as roughness increases — a wide diffuse highlight on a rough surface is dimmer per-unit-area than a sharp highlight on a smooth surface, and the total reflected energy remains the same. This is energy conservation built into the model.

Some engines use **Smoothness** instead of Roughness — just roughness = 1 - smoothness. Same concept, inverted axis.

### Fresnel: The Other Secret Ingredient

Look at a puddle of water from directly above — you see mostly through to the bottom. Look at it from a very shallow angle — you see a near-perfect mirror reflection of the sky. That angle-dependence of reflectivity is the **Fresnel effect**, described by Augustin-Jean Fresnel in the nineteenth century.

Every non-metallic surface has this property. At normal incidence (looking straight at the surface), you get a small base reflectivity — around 2-5% for common dielectrics like plastic or skin. At grazing incidence (almost tangent to the surface), reflectivity approaches 100% for every material.

PBR materials encode base Fresnel reflectivity as **F0** — "Fresnel at zero degrees." For common dielectrics, F0 is a small gray value around 0.04. For metals, F0 is derived from the albedo. The Schlick approximation — a computationally cheap formula that gives you F0 at any angle — is ubiquitous in real-time PBR shaders:

```
F(θ) ≈ F0 + (1 - F0) * pow(1 - cos(θ), 5)
```

where θ is the angle between the view direction and the halfway vector. Even if you never implement this yourself, knowing that edges of non-metallic surfaces always brighten toward white tells you when a material looks wrong: if the rim of a ceramic mug is not brightening toward white, the shader is missing Fresnel.

### The GGX Microfacet Model

Blinn-Phong treats the surface as smooth at the micro scale. Real surfaces are not. Even polished metal has microscopic bumps and valleys. The **microfacet model** assumes the surface is made of infinitely many tiny perfectly-flat mirrors, each oriented slightly differently, and their distribution is described by a function.

The **GGX** (also called Trowbridge-Reitz) distribution function is the most widely used in modern PBR. It produces a highlight with a softer falloff at the edges compared to Phong — a bright core that trails off more gradually, which better matches photographed highlights on real-world materials.

You do not need to derive GGX to use it. The practical takeaways are:

1. Roughness in a PBR material controls the spread of the GGX distribution.
2. GGX with energy conservation (via geometric shadowing-masking terms) means that rough surfaces always look "correct" regardless of lighting intensity, whereas Phong needed manual re-tweaking.
3. The combination of GGX distribution + Smith shadowing-masking + Schlick Fresnel is sometimes called the **Cook-Torrance BRDF** (after the researchers who first proposed a microfacet model for computer graphics in 1981) and is the default in most PBR pipelines.

### Blinn-Phong vs PBR: A Side-by-Side Summary

| Property | Blinn-Phong | PBR (Metallic/Roughness) |
|---|---|---|
| Specular model | Power-of-N on half vector | GGX microfacet distribution |
| Energy conservation | Not guaranteed | Built-in by design |
| Parameters | K_a, K_d, K_s, shininess | Albedo, Metallic, Roughness |
| Physical meaning of params | None — arbitrary tweaking | Direct physical correspondence |
| Consistent across lighting | Needs re-tweaking per scene | Yes — works in any lighting |
| Performance | Very cheap | Slightly more expensive, but acceptable on modern GPUs |
| Fresnel | Usually ignored or hacky | Schlick approximation built in |
| Common uses today | Mobile, stylized, legacy assets | All AAA titles, modern engines |

### Linear vs sRGB Color Space: The Invisible Trap

Here is a problem that trips up many developers even after they have mastered the shading math: color textures stored in image files are almost always in **sRGB** color space, not linear.

Why does this matter? Because lighting math — every dot product, every multiply, every lerp — is only physically correct when done in **linear** color space. Light doubles when you double the energy. But sRGB is a perceptually encoded format: it spends more bits describing the darker tones that human eyes are sensitive to, and less on the brighter tones. The gamma curve is roughly a power of 2.2: `linear = sRGB ^ 2.2`.

If you sample an sRGB texture and do lighting math with those values without converting to linear first, your diffuse will be wrong. Ambient occlusion will be wrong. Color blending in your emissive materials will be wrong. The scene will look washed out or over-contrasted in ways you cannot fix by tweaking material parameters.

The correct pipeline:

1. **Input:** sRGB textures are marked as sRGB in the engine. When sampled in a shader, the GPU hardware automatically converts them to linear space.
2. **Processing:** All lighting math happens in linear space.
3. **Output:** The final framebuffer is converted back to sRGB (gamma-corrected) before display. This is called **gamma correction** and usually happens via a hardware framebuffer conversion or a post-processing step.

Most modern engines handle this automatically when you use their standard material systems. Unity calls it "linear color space" in Project Settings. Unreal is linear by default. The trap is when you write custom shaders that bypass the engine's pipeline and forget to account for the conversion, or when you incorrectly mark a linear-data texture (like a roughness map) as sRGB — roughness values should not be gamma-corrected because they are not color data.

**Normal maps** are another common culprit. Normal map textures store direction vectors encoded as colors. They are *not* perceptually encoded — the values are raw data. They must be sampled as linear (non-sRGB), or your normals will be completely wrong after hardware conversion.

The rule of thumb: **color/albedo textures → sRGB. Everything else (roughness, metallic, normal, AO) → linear.**

---

## The Workflow (copy this)

Here is a concrete procedure for setting up a physically correct material in a modern engine:

1. **Establish your lighting environment first.** Add a directional light for your sun/key light and an HDR sky or environment map for ambient/IBL. Do not judge materials under placeholder flat-color ambient — you will make bad artistic decisions.

2. **Create a calibration sphere.** A perfect sphere lets you see all shading gradients simultaneously: the diffuse falloff on the hemisphere facing away from the light, the specular highlight, the Fresnel rim brightening, and the ambient fill on the back.

3. **Set Metallic to 0 for a dielectric material test.** Set Albedo to a medium gray (RGB 128, 128, 128 in sRGB, which is about 0.5^2.2 ≈ 0.21 in linear). Set Roughness to 0.5. This is your baseline "boring plastic." Verify: the dark side is not black (ambient), the highlight is not pure white (Fresnel on a dielectric is small), the rim brightens toward white (Fresnel).

4. **Vary Roughness from 0 to 1.** Watch the highlight go from a sharp pinpoint to a broad diffuse spread. Confirm that the total visual energy looks roughly consistent — a rough surface should not look brighter overall than a smooth one.

5. **Switch Metallic to 1.** Watch the diffuse component disappear. Color your Albedo gold (RGB 255, 198, 66 in sRGB). Your specular highlight should now look gold, not white. The rim should still brighten because Fresnel still operates, but the F0 is now the albedo color.

6. **Add a second light and a different-colored light.** Verify that highlights from both lights appear correctly without re-tweaking any material parameters. This is PBR's key promise: consistent across lighting.

7. **Check your texture import settings.** Confirm Albedo texture is marked sRGB. Confirm Roughness/Metallic/Normal textures are marked linear (non-sRGB or "Normal Map" type for normals). This is the most common source of subtle wrongness.

8. **Validate with a reference photo.** Find a photo of the real material (polished steel, raw wood, matte plastic) and compare lighting gradients and specular shape to your calibration sphere. PBR is supposed to be measurably close to reality — if it looks very different, something in your pipeline is misconfigured.

---

## Produce the Artifact

To deliver the lesson handle — "Explain why one object looks different across its surface and from different angles, and contrast a classic Blinn-Phong material with a PBR metallic/roughness material at a conceptual level" — walk through this in your own words:

**Part 1: Why an object looks different across its surface and from different angles.**

Pick a mental object — a polished dark-blue car hood. Explain it in three layers:

- The side of the hood facing the overhead sun is bright because the surface normal at that point is angled toward the light, maximizing N · L. Roll Lambert's law off in your head: as the surface curves away, N · L decreases, and the diffuse contribution dims. This is the foundational reason any curved surface has a gradient.

- At a specific location — determined by where your eye is — the half vector H between the sun direction and your view direction aligns with the surface normal. This is where you see the specular highlight. Move your head. The highlight moves too, because H has changed. This is the view-dependent nature of specular reflection.

- The underside of the hood, in shadow from the body, is not black. Bounced light from the ground, the engine bay, the sky — this fills in the shadow. In real-time graphics, this is approximated by the ambient term or IBL.

**Part 2: Blinn-Phong vs PBR conceptual contrast.**

Explain it without equations:

Blinn-Phong asks you to set a diffuse color, a specular color, and a shininess. These are artistic knobs. The model adds diffuse and specular together without checking whether the total exceeds the incoming light energy. The highlight is always white (or whatever color you pick for K_s) regardless of the material. You can have a shiny red object with a white highlight, which does not occur in nature for metals. The parameters are not connected to physical properties you could measure.

PBR metallic/roughness asks: is this surface a metal or a dielectric? How rough is it? What color is its base pigment? From those three numbers, it derives both the diffuse and specular behavior using physically grounded math. A metal's specular is tinted by albedo because that is what metals actually do. Roughness controls the microfacet spread and keeps total reflected energy constant. Fresnel is automatically included — you cannot forget it because it is built into the BRDF. The result is a material that looks the same kind of "right" across a sunset, a studio light, and a rainy day, without re-tweaking.

The single most important conceptual difference: Blinn-Phong separates diffuse and specular arbitrarily. PBR derives them from a shared physical model that enforces their relationship.

Self-check questions to answer before moving on:
- If you move the camera 90 degrees around a Blinn-Phong sphere, does the diffuse contribution change? (No — diffuse is view-independent.) Does the specular? (Yes — it depends on V.)
- What happens to a PBR metallic sphere's diffuse when you set Metallic to 1? (It goes to zero — metals do not diffuse-scatter.)
- Why should a roughness texture not be imported as sRGB? (It contains raw scalar data, not perceptual color. Gamma-correcting it changes the physical roughness values incorrectly.)

---

## Pitfalls

1. **Lighting without an environment map and then wondering why PBR looks flat.**
   *Fix:* PBR materials depend on IBL (image-based lighting) for ambient specular. Without an environment map or reflection probe, metallic surfaces have no ambient specular to draw from and look dark or wrong even with correct settings. Set up an HDRI sky or at least a reflection probe before evaluating any PBR material.

2. **Importing all textures as sRGB, including roughness and normal maps.**
   *Fix:* Only albedo/color textures should be marked sRGB. Set roughness, metallic, ambient occlusion, and normal maps to linear (or "Normal Map" mode for normals). This is configurable per texture in every major engine's import settings.

3. **Using Blinn-Phong shininess values (like 64 or 128) and expecting them to be physically meaningful.**
   *Fix:* Shininess exponents are not transferable between scenes or compared meaningfully to real materials. If you are using Blinn-Phong for stylized work, that is fine — but do not expect cross-scene consistency. If you need consistency, move to PBR roughness.

4. **Forgetting the `max(0, N · L)` clamp and getting negative diffuse contributions.**
   *Fix:* Always clamp the dot product. Negative values mean the light is hitting the back face and should contribute nothing. Without the clamp, you subtract light and get nonsense dark bands.

5. **Setting Metallic to a mid-range value (like 0.5) and expecting it to look like a real material.**
   *Fix:* In the metallic/roughness model, intermediate metallic values represent transitions like oxidized or painted metal. For most materials, use 0 (dielectric) or 1 (metal). Mid-values are for blending in special cases, not for "kind of shiny plastic."

6. **Ignoring Fresnel on dielectrics because it seems subtle, then wondering why glass, water, and plastic look wrong.**
   *Fix:* Fresnel is what makes non-metallic surfaces look realistic at glancing angles. A correctly implemented PBR shader includes it automatically. If you are writing custom shaders, add the Schlick approximation. The effect is especially visible on water, glass, and any surface viewed at a steep angle.

7. **Running the lighting loop incorrectly — multiplying final colors instead of summing per-light contributions.**
   *Fix:* Light contributions are additive. For each light, compute diffuse + specular for that light, then add it to the running total. Do not multiply lights together — that produces incorrect dimming instead of correct brightening.

8. **Forgetting that the ambient term in Blinn-Phong is a hack, and treating its value as an artistic constant.**
   *Fix:* For anything beyond a quick prototype, replace the constant ambient term with an ambient occlusion map and/or IBL. The constant ambient produces flatness in concave areas (corners, crevices) that immediately reads as "old game" to players. Ambient occlusion darkens those areas correctly without full global illumination.

---

## Terms Used

- **Surface normal**: A unit vector perpendicular to a surface at a given point, pointing away from the surface. The fundamental input to all lighting computations.

- **Lambert's cosine law**: The principle that the intensity of light on a surface is proportional to the cosine of the angle between the light direction and the surface normal.

- **Directional light**: A light source with parallel rays and no position — models the sun. Computationally cheap because the direction L is constant across the scene.

- **Point light**: A light source that radiates equally in all directions from a single position. L varies per surface point. Attenuates with distance.

- **Spot light**: A point light constrained to a cone shape, defined by a position, direction, and inner/outer cone angles.

- **Diffuse reflection**: Light scattered equally in all directions after hitting a surface. View-independent. Modeled by the Lambert term.

- **Specular reflection**: Light reflected in a preferred direction determined by both the incoming light direction and the surface's mirror orientation. View-dependent.

- **Ambient term**: A constant added to all surface shading to approximate indirect bounced light. A deliberate approximation with no directional basis.

- **Phong shading model**: A shading model (1975) combining ambient, diffuse (Lambert), and specular terms, where specular uses the reflection of the light direction about the surface normal.

- **Blinn-Phong**: A modification of Phong (1977) that replaces the reflection vector with the halfway vector H = normalize(L + V). More efficient and better-behaved at grazing angles.

- **Halfway vector (H)**: The unit vector bisecting the angle between the light direction L and the view direction V. Used in Blinn-Phong specular.

- **Shininess exponent**: The power applied to the Phong/Blinn-Phong specular dot product. Higher values produce tighter, sharper highlights.

- **Energy conservation**: The principle that a surface cannot reflect more total light than it receives. Violated by naive Blinn-Phong; enforced in PBR.

- **Rendering equation**: Kajiya's 1986 integral equation describing all light transport. The theoretical framework that all real-time shading approximates.

- **BRDF (Bidirectional Reflectance Distribution Function)**: The function describing how a surface reflects light from any incoming direction to any outgoing direction. Defines the material's interaction with light.

- **Physically Based Rendering (PBR)**: A shading approach where materials and lights use physically grounded parameters and math, providing energy conservation and consistent appearance across lighting environments.

- **Albedo**: In PBR, the base color/pigment of the surface, independent of lighting. Not the same as the Phong diffuse color.

- **Metallic**: A PBR parameter (0–1) indicating whether the surface behaves as a conductor (metal) or dielectric (non-metal). Controls how specular and diffuse are derived from albedo.

- **Roughness**: A PBR parameter (0–1) controlling the microsurface roughness, which determines the size and sharpness of specular highlights. 0 = mirror, 1 = fully diffuse.

- **Fresnel effect**: The phenomenon where reflectivity increases at glancing angles. Every surface reflects more at near-parallel view angles than head-on.

- **F0 (Fresnel at zero degrees)**: The base specular reflectivity of a surface at normal incidence. ~0.04 for common dielectrics, colored for metals.

- **Schlick approximation**: A cheap analytic formula approximating the Fresnel effect: F(θ) ≈ F0 + (1 − F0) × (1 − cos θ)^5.

- **GGX / Trowbridge-Reitz**: The most widely used microfacet normal distribution function in PBR, producing highlights with a soft-edged rolloff characteristic of real-world materials.

- **Microfacet model**: A surface model treating any surface as a collection of infinitely small perfect mirrors whose orientation follows a statistical distribution, characterized by roughness.

- **sRGB color space**: A perceptually encoded color space used by most image formats and displays, with a gamma curve of approximately 2.2. Not suitable for lighting math directly.

- **Linear color space**: A color space where values are proportional to physical light intensity. Required for correct lighting computation.

- **Gamma correction**: The process of converting linear light values to sRGB (or display-native) encoding for correct perceptual appearance on a monitor.

- **Image-Based Lighting (IBL)**: Using an environment map (typically an HDRI photograph of a real environment) as a light source, providing realistic ambient and specular lighting from all directions.

- **Ambient occlusion (AO)**: A technique approximating how much ambient light reaches a surface point, based on local geometry. Darkens crevices and concave areas that receive less bounced light.

---

## Going Deeper

Before climbing to the next rung, spend time on these:

**Practice tasks:**

- In your engine of choice, create three calibration spheres: one Blinn-Phong with tweaked K_s and shininess, one PBR dielectric (metallic=0, roughness=0.3), one PBR metal (metallic=1, roughness=0.1). Place them under an HDRI sky and one directional light. Move the directional light and observe which materials adapt naturally and which require re-tuning.

- Deliberately misconfigure a texture: import an albedo texture as linear (disable sRGB) and observe what happens to the material in varied lighting. Then correctly configure it and note the difference. Burning this error into your visual memory prevents hours of future debugging.

- Write a minimal Blinn-Phong shader from scratch in GLSL or HLSL (whichever you prefer from L07). Implement ambient + diffuse + specular for a single directional light. Then extend it with a point light with distance attenuation. This forces you to own the math rather than trust the engine's black box.

- Look up the PBR metallic/roughness texture conventions for your primary engine (Unity's standard shader, Unreal's metalness workflow, or Godot's PBR shader). Note which channels of the ORM texture pack Occlusion, Roughness, and Metallic. Understand why texture packing is used (bandwidth reduction — one sample instead of three).

**To read:**

- Naty Hoffman's *Physics and Math of Shading* talk (available on the SIGGRAPH proceedings or YouTube) is the clearest real-time explanation of the microfacet model and energy conservation you will find. It is the reason half the industry switched to PBR.
- Disney's *Physically-Based Shading at Disney* (Burley, 2012) introduced the "principled" material model that influenced every engine's PBR system.
- The Filament documentation (by Google, open-source physically based renderer) has an exceptional technical description of its shading model with derivations accessible to developers rather than academics.

**Bridge to L09:**

You now understand how a single point on a surface is shaded under direct light. But there are massive gaps in the picture: what happens when another object blocks the light? That is a shadow, and computing it requires rendering the scene from the light's point of view and comparing depths — a completely separate render pass. And what about objects you can partially see through — glass, water, leaves, smoke? Transparency requires a different compositing strategy because the order in which you blend pixels matters.

Rung 9 pulls back from the single-surface view and looks at multi-pass rendering: shadow maps, transparency sorting, and the techniques that let your GPU compute effects that cannot be done in a single forward pass. If Rung 8 was about what happens to one surface, Rung 9 is about what happens when surfaces interact — with light sources, with each other, and with the camera.
