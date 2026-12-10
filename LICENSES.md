# Licenses & Attribution — VoltGuard Twin

This application runs **100% offline** with zero external CDN requests, zero external copyrighted 3D models (`.glb`/`.obj`/`.fbx`), and zero external copyrighted textures or audio files.

---

## 1. Three.js (r170) — `vendor/three.iife.min.js`

- **Project**: Three.js (`r170`) — <https://threejs.org/>
- **Origin**: Converted deterministically from local `three.module.min.js` (r170) into a classic global IIFE (`window.THREE`) so the bundle runs cleanly under both `file:///` `<script>` tags and local HTTP servers without ES module CORS issues.
- **License**: **MIT License**
- **Copyright**: `Copyright © 2010-2024 Three.js Authors`

```text
The MIT License

Copyright © 2010-2024 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

---

## 2. Procedural 3D Geometries, Textures & VFX (`src/scene.js`)

All 3D hardware assemblies (IP65 charging cabinet, DIN-rail breakers/contactors, PCB/LiFePO4 pack, In-Use sockets, inverted-V gas collector hood, AMG8833 IR window & FOV cone, electric & petrol scooters, Outdoor UTT campus & guardhouse, Basement structure & exhaust fan), PBR textures (`THREE.CanvasTexture`), Guard Room LCD canvas drawings, lighting rigs, and particle/RF VFX are **100% procedurally generated at runtime** in original project code (`src/scene.js`). No external copyrighted assets are bundled or referenced.

---

## 3. Typography & Offline Font Fallback Stack

UI typography and 3D `CanvasTexture` / floating HUD labels use a local/system offline font stack with **zero runtime network font requests**:

```css
font-family: "Be Vietnam Pro", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
```

If `"Be Vietnam Pro"` is installed locally on the user's workstation, it is used; otherwise the browser gracefully falls back to local system sans-serif fonts (`system-ui`, `Segoe UI`, etc.).
