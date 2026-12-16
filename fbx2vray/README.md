# fbx2vray

> **In test.** 1.0 was tried in 3ds Max 2026 / V-Ray 7 on seven assets of our
> library (2026-11-30): materials and lights came in, with four defects. 1.1
> fixes them and adds three material settings; it is tested outside 3ds Max on
> the 155 files of the library, **not yet tried in 3ds Max**. 1.2 adds the
> summary window, 1.3 turns normal maps the right way for 3ds Max and sets the
> primaries written in the file: **not tried in 3ds Max either**. Read the Listener
> (`F11`) after every run. What is still unverified is listed in
> [`NOTES.md`](NOTES.md).

Import an FBX into 3ds Max with its **exact V-Ray materials and lights**, rebuilt
from the `<name>_vray.json` written next to it — on import, or on an FBX that is
already in the scene.

An FBX exported from Blender carries the geometry and a simplified material
(Principled BSDF → Physical Material). When the scene was set up in **V-Ray for
Blender**, the real materials are V-Ray node graphs the FBX cannot carry. Our
Blender-side exporter writes them, with the V-Ray lights, into a `_vray.json`
next to the FBX; fbx2vray reads it and rebuilds each material in 3ds Max with the
matching V-Ray classes, finding the materials by their name.

- **Files:** `aioli-fbx2vray.ms` (panel and launcher) + `fbx2vray.py` (the work) —
  Python on what 3ds Max ships (`pymxs`, standard library), nothing to install
- **File format:** [`FORMAT.md`](FORMAT.md) — format 2 (English keys); format 1
  (French keys, our earlier files) is read too
- **Compatibility:** 3ds Max 2022+ (Python 3), V-Ray 5+. Written for 3ds Max 2026 / V-Ray 7.
- **Version:** 1.3 — **in test**, see the [changelog](#changelog)

---

## fbx2vray or phys2vray?

| | fbx2vray | [phys2vray](../phys2vray/) |
|---|---|---|
| Needs | the FBX's `_vray.json` | nothing: any Physical Material |
| Gives | the V-Ray materials of the source scene, node for node (falloffs, dirt, blends, light materials, triplanar…) and its V-Ray lights | a VRayMtl per Physical, by correspondence of the PBR slots |
| Use it for | FBX from our V-Ray for Blender scenes and library | any other FBX; and the way back (V-Ray → Blender) |

They work together: IMPORT FBX without a `_vray.json` imports the FBX, selects
what came in and opens phys2vray on its CONVERT tab, one click away from
PHYSICAL -> V-RAY.

---

## Install and run

Drag `aioli-fbx2vray.ms` into a 3ds Max window, or `Scripting > Run Script…`.
The panel opens and a macro is registered under the **`aiolicollective`** category
(action `fbx2vray`) for a toolbar button or a keyboard shortcut. Keep the `.ms`
next to `fbx2vray.py`.

The path is baked into the macro when you drag it in, so the button survives a
restart of Max, and **both files are read again at every click**: a `git pull`
applies at the next click. Move the clone and you drag the `.ms` in once more —
see the [root README](../README.md#toolbar-buttons).

Options are remembered between sessions in an `.ini` in `getDir #plugcfg`, with
the last folder used.

---

## Use

**When a run ends, a small window sums it up** (1.2): the file, three lines
(objects, materials, lights), then only what deserves a look — the `!` lines of
the Listener, and the materials that are still not V-Ray. It does not block:
leave it open or close it, the next run replaces it. COPY puts the summary on
the clipboard. The Listener keeps the details.

**IMPORT FBX…** — pick an FBX.
- With `<name>_vray.json` next to it: the FBX is imported (no dialog: smoothing
  groups, animation, no cameras or lights from the FBX, units automatic), then
  every material named in the file is replaced by its V-Ray rebuild on **all the
  imported objects**, and the file's lights are created.
- **A piece of a set.** A set (the modules of a sofa, six pieces of cutlery) has
  one `_vray.json` for all its pieces and one FBX per piece, named
  `<set>_<piece>.fbx`. An FBX without a file of its own takes the one of its set:
  `SOFA_Cliff_02Left.fbx` → `SOFA_Cliff_vray.json` (the name is shortened one
  `_part` at a time until a file is found; the Listener says which one is used).
  Such a file acts only on the materials the piece carries: other V-Ray
  materials of the scene are never rebuilt from it. Only the lights whose
  parent object is in the piece are created.
- Without any: the FBX is imported alone with its Physical Materials, the new
  objects are selected and phys2vray opens. Convert them: in our trial an object
  left with a Physical Material was missing from the V-Ray GPU render.

**APPLY .JSON TO SELECTION…** — for an FBX imported earlier (File > Import, or
before the `_vray.json` existed). Pick a `_vray.json`: its materials replace the
materials of the same name on the selection **and its children**. Nothing
selected: it asks before taking the whole scene. Materials that are not in the
file are left as they are and listed (phys2vray handles those).

**A V-Ray material with the same name is already in the scene** (a second FBX
sharing materials with the first, a new version of an export, a second run):

| Option | |
|---|---|
| **Ask** (default) | a window lists them before anything happens: **Reuse**, **Rebuild from .json**, or **Cancel** (with IMPORT, nothing is imported) |
| **Reuse it** | the existing V-Ray material goes on the new objects, untouched (your tweaks stay) |
| **Rebuild it from the .json** | made again from the file and swapped **everywhere it is used** in the scene — for a new version of the export |

Either way the file's materials end up as one material per name on the
objects: with **Reuse**, duplicates of the same name left by earlier imports are
merged into the first one. The check looks at the materials on the objects
(Multi/Sub slots included), not at materials only sitting in the Slate or nested
in a Blend. A slot already in V-Ray is never converted again by accident.

Materials and lights are created in a **single undo**. The FBX import itself
cannot be undone in 3ds Max (delete the objects).

**Create the lights of the .json** (on by default): `VRayLight` (sphere,
rectangle, disc) and `VRayIES`, placed in their parent object (same name in the
scene) or relative to the export's root, animated ones keyed frame by frame,
lights hidden in Blender created off and hidden. A light whose name is already
under the same parent is not created again; a second copy of an asset gets its
own lights.

Lights are placed **at the distances of the source scene, in scene units**: the
position and rotation of the parent are used, with the scale it had in the
source scene, not the one it has in 3ds Max. An FBX root often
comes in with a scale that is only a unit conversion (100 in a centimetre
scene); the Listener names such a node. A light the source scaled itself keeps
that scale.

**Blender lights that are not V-Ray lights** (the flame of a candle left as a
Blender point light) are created too, as a `VRayLight` in radiant power (W),
from the Blender colour, power and radius — point lights as a sphere, area
lights as a rectangle or a disc, with the rule V-Ray for Blender itself uses to
convert a native light. Spot and sun lights are listed, not created.

The Listener lists what was built, reused, rebuilt, what the file has that the
objects do not, and every `!` — a property 3ds Max refused, something not
carried over, a material or light that could not be built (left as it was).
The rest of the run goes on. A `_vray.json` that cannot be read: IMPORT asks
before importing the FBX alone.

---

## What is rebuilt

| V-Ray for Blender | 3ds Max |
|---|---|
| `BRDFVRayMtl` | `VRayMtl` (diffuse, reflection, glossiness or roughness, Fresnel IOR, metalness, refraction, thin-walled refraction, fog colour / depth / bias, opacity, self-illumination, coat, sheen, translucency (type, colour, amount, illumination method; thickness, scatter and light multiplier for the older models), bump / normal) |
| `BRDFLight` | `VRayLightMtl` |
| `BRDFLayered` | `VRayBlendMtl` |
| `Mtl2Sided` | `VRay2SidedMtl` |
| `MetaImageTexture` | `VRayBitmap` — colour: transfer sRGB; data: transfer none; primaries as the file names them (sRGB, ACEScg, Raw; by default sRGB for a colour, Raw for data) |
| `TexNormalBump` (normal map) | `VRayNormalMap`; green flip opposite to the source's (V-Ray for Blender reads OpenGL, V-Ray for 3ds Max DirectX), red flip and swap as in the source |
| normal map read directly by `BRDFVRayMtl` (bump type 1) | `VRayNormalMap`, green flipped, in the bump slot |
| `TexFalloff` | `Falloff`, mix curve from the `TexRemap` that drives it |
| `TexDirt` | `VRayDirt` |
| `TexNoiseMax`, `TexCellular`, `TexTiles`, `TexMix` | `Noise`, `Cellular`, `Tiles`, `Mix` |
| `TexTriPlanar` | `VRayTriplanarTex` |
| `TexMulti` | `VRayMultiSubTex` |
| `TexLayeredMax` | `Composite` |
| `ColorCorrection` | `Color Correction` |
| `TexOutput`, `TexCombineColor` / `Float`, linear `TexRemap` | `Output` (and `Mix`); every multiplier goes on **RGB Level** (V-Ray does not multiply by *Output Amount*) |
| `UVWGenChannel` | tiling and map channel of the map |
| object / world coordinates | XYZ object (3D maps), planar from object (bitmaps) |

Sizes given in metres (dirt radius, noise size, triplanar size, light sizes,
translucency thickness) are converted to the scene units. The **fog depth** is
in centimetres on both sides and set as it is (`refraction_fogDepth`; before
V-Ray 6, the multiplier, its inverse). Not carried over, and said in the
Listener: `UVWGenRandomizer`, UV offsets, non-linear `TexRemap` curves, channel
rewiring in a colour correction, a fog depth driven by a texture, a bitmap's
own colour multiplier. An inverted `TexOutput` with a multiplier is flagged:
its order of operations is not confirmed. Not carried
over and not said: socket multipliers other than 100 %, the subdivision
modifier of the source (put a TurboSmooth back where it is needed).

**Colours** are set as the linear values of the source scene's rendering space
(ACEScg by default, see `rendering_space` in [`FORMAT.md`](FORMAT.md)): right in a
scene that renders in the same space.

---

## Changelog

- **1.3** (2026-12-01) — in test. Normal maps:
  - the green flip of a `VRayNormalMap` is the opposite of the source's: the file
    is written from V-Ray for Blender, which reads normal maps as OpenGL, and
    V-Ray for 3ds Max reads them as DirectX (until 1.2 every DirectX map flipped
    in Blender, and every OpenGL map, came in with the relief inverted);
  - a normal map read directly by the V-Ray material (bump type 1) goes through a
    `VRayNormalMap` (it was read as a height bump);
  - the primaries of each bitmap are set as the file names them (ACEScg and Raw
    colours fell on Default).
- **1.2** (2026-11-30) — in test. A summary window when IMPORT or APPLY ends
  (see [Use](#use)); phys2vray 1.9 is opened on its CONVERT tab when the FBX has
  no `_vray.json`. The materials and lights are built by the code of 1.1.
- **1.1** (2026-11-30) — in test. After the first trial in 3ds Max (seven
  library assets):
  - a piece of a set takes the `_vray.json` of its set (it came in with Physical
    Materials, which V-Ray GPU does not render);
  - lights are placed with the position and rotation of their parent, not its
    scale (under a root imported with scale 100 they were 100 times too far and
    too big);
  - Blender lights that are not V-Ray lights are created (they were skipped:
    "light None not created");
  - multipliers of `TexCombine*` / `TexOutput` go on **RGB Level**, not on
    *Output Amount*, which V-Ray ignores (a concrete at × 0.08 rendered almost
    white);
  - new on `VRayMtl`: thin-walled refraction, fog depth and bias, translucency
    amount and illumination method (thickness, scatter and light multiplier
    for the older models); `TexOutput` clamp;
  - fog: the value was set as a *multiplier* where the file holds a *depth* —
    the inverse. It is now set as the depth.

- **1.0** (2026-11-02) — in test. The library's import script, put into this
  repo: panel and macro, APPLY .JSON TO SELECTION for an FBX already in the scene,
  materials replaced on every imported object (not only under the first root),
  existing V-Ray materials of the same name reused or rebuilt (with a question by
  default), a single undo, format 2 in English with format 1 still read; a
  material or light that fails is skipped, the rest goes on; lights skipped only
  when already under the same parent.
