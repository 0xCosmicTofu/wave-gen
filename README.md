# wave-gen

An interactive iridescent ribbon shader for designing hero visuals. Built on top of [Liquid Carbon](https://www.shadertoy.com/view/llK3Dy) by Jochen "Virgill" Feldkötter — adapted to a glass/iridescent palette, composited over white (or transparent), with a full control panel for shaping the output.

## Run it

Open `index.html` directly in a browser. No build step, no server needed.

```sh
open index.html
```

If you'd prefer a local server (handy for live-reload tools):

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/
```

## What it does

- **Three shapes**: Strip (long flowing ribbon), Ring (torus with rectangular cross-section), Möbius (ring with intrinsic half-twist).
- **Full material control**: distance/perspective, rotation in X/Y/Z, twist (progressive wringing along the shape's length).
- **Iridescent palette**: five color slots (Core, Body, Edge, Rim, Mist) — each role describes where in the shader the color is applied.
- **Composition controls**: ribbon coverage, Fresnel (power, bias, scale), magenta rim intensity, inner glow, body color penetration.
- **Static render**: one frame per change — GPU idles when not interacting, so the fans stay quiet.
- **Pan**: drag anywhere on the canvas to translate the camera; double-click to reset.
- **Presets**: save named snapshots, load via dropdown, copy/import JSON to share with collaborators.
- **Export**: download the current frame as a PNG (transparent or white-backgrounded — your choice via toggle).

## Architecture

Single self-contained HTML file. Vertex + fragment shaders inline, no dependencies. Settings auto-save to `localStorage` under `ribbon-shader-v1`.

The fragment shader is a raymarched signed distance field with:

- 120-step ray cast for the surface hit
- 50-step refraction march
- 22-step soft shadow
- 128-step volumetric glow accumulation

It's heavy — that's why we render one frame on demand rather than continuously.

## License

Shader logic derived from Virgill's Liquid Carbon (CC-BY-NC-SA — see [original on Shadertoy](https://www.shadertoy.com/view/llK3Dy)). Iridescent palette adaptation and UI wrapper original to this project.
