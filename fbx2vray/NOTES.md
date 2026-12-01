# fbx2vray — technical notes

Design decisions, traps already hit, and what is still unverified. Read before
changing something that looks odd: it may be a fix.

## Status: in test

- **1.3 (2026-12-01)**: normal maps turned the right way for 3ds Max, normal maps read directly by the VRayMtl
  rebuilt as such, primaries set as written. Checked outside 3ds Max against the fake `pymxs`: 1.2 against 1.3
  on the 157 `_vray.json` of our library (401 materials): 301 identical, the 100 others differ only by these
  changes — 63 `VRayNormalMap` with the green flip turned over, 37 normal maps read directly now going
  through a `VRayNormalMap` (same bump multiplier), one bitmap's primaries (sRGB instead of Raw, see
  *Colour spaces*) — with every flip and every primaries code checked against the file; 30 scenarios
  (OpenGL / DirectX maps, flips kept, bump types 0, 1, 5, every primaries name). **Not tried in 3ds Max**
  (question 18).
- **1.2 (2026-11-30)**: the summary window. Checked outside 3ds Max against a fake `pymxs` (ten runs: own file,
  no file, piece of a set, cancel, reuse, unreadable file, import refused, APPLY, no panel, nothing picked);
  **not tried in 3ds Max** (questions 16 and 17). The materials and lights are built by the code of 1.1.
- **1.0 tried in 3ds Max 2026 / V-Ray 7 (2026-11-30, victor.oli)**, IMPORT FBX
  on seven assets of our library, scene in centimetres: no Python error;
  materials built for six assets (19 `VRayMtl` and `VRayLightMtl`), the 11
  lights of an artwork created. Four defects, all fixed in 1.1:
  1. a piece of a set (`SOFA_Cliff_02Left.fbx`) has no `_vray.json` of its own:
     it kept its Physical Materials and was missing from the V-Ray GPU render;
  2. the lights of the artwork were 100 times too far and too big: its root
     came in with scale `[100, 100, 100]`, and a light expected 2.31 m above it
     was at `[209.9, -1866.3, 23143]`;
  3. three Blender point lights that are not V-Ray lights (candles): "light
     None not created";
  4. a concrete whose graph ends with a × 0.08 rendered almost white: the
     multiplier was on *Output Amount*. Checked by hand in the same scene:
     Output Amount 1 and **RGB Level 0.08** gives the dark concrete.
- **Tried in 3ds Max before that** (as our library's script): VRayMtl,
  VRayBitmap, Color Correction, Output, VRayNormalMap on two artworks and a
  spotlight; Noise in XYZ object coordinates confirmed by eye.
- **1.1 is not tried in 3ds Max yet.** New property names are guesses until
  then (question 9). Still untried from 1.0: APPLY .JSON TO SELECTION, the Ask
  / Reuse / Rebuild window, `replaceInstances` on a rebuild, the single undo,
  and the material families the tried assets do not carry (question 1).
- **Tested outside Max** against a fake `pymxs` that records every object
  created and every property set, and does 3ds Max's matrix arithmetic:
  - **1.1 against 1.0 on the 155 `_vray.json` of our library** (395 materials,
    106 lights): 314 materials give the identical sequence of objects and
    properties; the 81 others differ only by what 1.1 changes on purpose, each
    difference sorted by cause, none left unexplained — Output Amount no longer
    set (54 materials), fog depth and bias (29), translucency amount and
    illumination method (22), thin-walled refraction (7), an Output of its own
    for a multiplier after an invert (2), clamp carried (2). Values checked
    too: the product of all Output multipliers of each material is the same in
    1.0 and 1.1, and the fog depth is the number 1.0 set as a multiplier.
    Lights: same matrices as 1.0 when the scene has no stray scale; 3 more
    lights (the candles).
  - the defect of the trial reproduced in numbers: with the root at scale 100,
    1.0 puts the light at `[209.9, -1866.3, 23143]` — the position read in
    3ds Max — and 1.1 at 231.4 cm above the root, scale 1;
  - 132 checks on scenarios: set pieces (own file first, set's file, wrong
    family, unreadable file, lights of a piece, V-Ray materials already in the
    scene with Reuse / Rebuild / Cancel), roots scaled, turned, in a metre
    scene, a parent really scaled in the source, a missing parent, animated
    lights under a scaled root, native point / area / spot lights, every
    combination of `TexOutput` level / offset / invert / multiplier, fog from
    both kinds of file, thin wall / translucency / fog depth against the
    files' own values on 300+ materials, refused property names, and the
    flows of 1.0 (import, second import with reuse / rebuild / cancel, APPLY
    on a selection or the whole scene) giving the same Listener and the same
    events as 1.0 on an asset 1.1 does not change.
  - What these tests cannot say: the fake accepts every property name, and
    the formula `TexOutput` is compared with is the one written in the code.
- **Reviewed by a separate agent** (it had not seen the code being written).
  Fixed from its findings: a set's file acted on scene materials the piece
  does not carry (Rebuild); `output_clamp` dropped; a numeric translucency
  type stopped the material; a plugged fog depth read inverted; settings of
  the older translucency models set on every model; keys of a light whose
  parent is missing set in the world; one `!` line per key when a transform
  cannot be read. Left open, listed below: questions 9 to 15.
- 1.0 was tested the same way against the library's script on 64 files
  (identical sequences), and on 32 scenarios.

## Open questions (to settle in Max)

| # | Question | Where |
|---|---|---|
| 1 | Property names only checked on the families the tried assets carry. Untried: glass with falloff, `VRayDirt`, `VRayTriplanarTex`, `Composite`, `Tiles` (names guessed among several, `_set_first`), `VRayMultiSubTex.texmap`, `VRayBlendMtl.coatMtl[i]`, `VRay2SidedMtl` options, `VRayIES` shape. A wrong name prints a `!` line; collect them on the first asset that has them. | `Builder`, `make_light` |
| 2 | Does `python.ExecuteFile` run the file as `__main__` in 3ds Max 2026? The file also runs `main()` when the panel's request global is set, so the panel works either way; Run Script relies on `__main__`. | end of `fbx2vray.py` |
| 3 | The modal window (`createDialog … modal:true`) opened from Python, itself called from a rollout button: does it block and return the answer? Fallback if the call throws: a Yes / No / Cancel box. | `ask_existing`, `aioli_fbx2vray_ask` |
| 4 | `ColorPipelineMgr.renderingColorSpace`: right property name? If not, the Listener just says the space was not read. | `check_rendering_space` |
| 5 | `rt.replaceInstances(oldMtl, newMtl)` on a rebuild: does it reach Multi/Sub slots of objects outside the selection, and the Material Editor slots, as with phys2vray's maps? | `apply_materials` |
| 6 | Names: does the FBX importer ever change a material name (characters, a second import of the same name)? Matching is exact; the Listener lists file materials not found on the objects. | `apply_materials` |
| 7 | `m.materialList[i] = x` from Python writes through to the Multi/Sub (it did in the library script, on one asset). | `apply_materials` |
| 8 | A 300 MB FBX (25 scans with 8K textures): import time, and the selection of every imported node at the end. | `run_import` |
| 9 | New in 1.1, names not confirmed: `refraction_thinWalled`, `refraction_fogDepth` (when refused: `refraction_fogMult` = 1 / depth, and a `!` line), `refraction_fogBias`, `translucency_amount`, `texmap_translucency_amount`, the illumination method (`translucency_surfaceLighting` / `_illumMethod` / `_illuminationMethod`), `output.clamp`; for the older translucency models only: `translucency_thickness`, `translucency_scatterCoeff`, `translucency_fbCoeff`, `translucency_multiplier`. Is `translucency_on` numbered like the plugin (5 volumetric, 6 SSS), and the illumination method (0 directional, 1 uniform)? `showProperties (VRayMtl())` settles it. | `Builder.fog`, `Builder.translucency`, `vraymtl` |
| 10 | Fog: render `TABLE_NewWave` (green resin, depth 1.5 cm) and a glass block (depth 600 cm) next to their Blender vignettes. 1.0 set these numbers as multipliers. | `Builder.fog` |
| 11 | `RGB_Level` above the spinner's range: 13 materials get 4.5 to 48 on the self-illumination map. The value is read back and a `!` line says if 3ds Max kept another one; if it clamps, the multiplier belongs on `VRayMtl.selfIllumination_multiplier` instead. Does V-Ray GPU also take RGB Level and RGB Offset on float maps (roughness)? | `_rgb_level` |
| 12 | **Order of operations of an inverted `TexOutput`.** The code reads V-Ray as (x × colour multiplier + offset), invert, × output multiplier — written in our library's script since October, **not checked against V-Ray**. Seven maps depend on it, all flagged in the Listener: four with invert and level / offset in one Output (`PP_SnowDrift`; 3ds Max's own order inside one Output is not known either), three with invert and an output multiplier, built as two Outputs = (1 − x) × m (`PP_Federico_FoggedGlass` × 2, `PP_LaPierreQuiParle`). If V-Ray multiplies first, these three should be 1 − x × m. One render of a ramp through such a node in Blender, next to both constructions in 3ds Max, settles it. Level before offset inside one Output is assumed too (every linear `TexRemap`). | `Builder.map`, `TexOutput` |
| 13 | `node.transform.row1` … `row4` read from Python: if 3ds Max refuses, a `!` line says so and the light is placed with the transform as it is (the 1.0 behaviour). | `_reference` |
| 14 | Native lights: `VRayLight` sphere in radiant power — is a 0.044 W candle flame as bright as in the Blender render after V-Ray for Blender's own conversion? A point light of radius 0 gets 1 mm. | `_native_light` |
| 15 | Lights 1.0 placed 100 times too far are not repaired by a second run: same name under the same parent = already there. Delete them first. | `place_lights` |
| 16 | 1.2, the summary window: called from Python at the end of the run, does the non-modal `createDialog` open and stay? Does the read-only multi-line `edittext` wrap long lines and break on `\r\n` (one line break, not two)? Is it placed to the right of the panel (`GetDialogPos` + 316)? | `show_summary`, `aioli_fbx2vray_summary` |
| 17 | 1.2: `rt.execute("global aioli_phys2vray_tab = 2")` before phys2vray is opened: does phys2vray 1.9 open on CONVERT? | `_open_phys2vray` |
| 18 | 1.3, normal maps: on one asset with a DirectX map behind a green flip (`CHAIR_Wishbone_Wood`, `Wood095` `NormalDX`), one with an OpenGL map without flip (`CHAIR_Wishbone_Fabric`) and one with a normal map read directly (`FLOOR_ParquetHungarianPoint`), is the relief raised where the Blender vignette shows it raised? A raking light makes it plain. | `Builder.map` (`TexNormalBump`), `vraymtl` (Bump Map) |

## Design decisions (do not undo without a reason)

### A tool of its own, next to phys2vray
phys2vray converts **any** Physical by correspondence (and does the way back to
Blender); fbx2vray rebuilds **exactly** what a `_vray.json` describes. Different
inputs, different languages (phys2vray is single-file MAXScript, this is Python
because it parses JSON graphs), tested and versioned separately. They meet in one
place: no `_vray.json` → phys2vray opens.

### The panel is MAXScript, the work is Python
The `.ms` is the launcher (same macro mechanism as the other tools) and a native
rollout; each button sets the global `aioli_fbx2vray_request` (`key=value` lines:
action, existing, lights, folder) and runs `fbx2vray.py` with
`python.ExecuteFile`. Both files are read again at every click, so a `git pull`
applies without restarting Max. No PySide: nothing to keep in sync with Max's Qt.

### The question comes before the import
Which V-Ray materials of the file are already in the scene does not depend on
the import (it only brings Physical Materials), so the question is asked first:
Cancel then means nothing imported, not an FBX left half done.

### Reuse or rebuild, never a second material of the same name
Before 1.0, a second FBX sharing a material name gave a second VRayMtl with that
name. Our files follow "one name = one setting", so the scene keeps one material
per name: **reuse** puts the existing one on the new objects; **rebuild** makes it
again from the file and swaps it everywhere with `replaceInstances` (a new export
version must reach every object that uses it). **Ask** is the default because
rebuild throws away tweaks made in Max.

### Every imported object, not the first root
The library script took the first top-level node of the import (an asset has one
`…_ROOT`) and only converted under it. An FBX with several top-level nodes kept
the rest in Physical. 1.0 converts every node the import created; the root is
still used to place lights that have no parent.

### Already V-Ray = left alone
A slot already holding a V-Ray material (`VRayMtl`, `VRayLightMtl`,
`VRayBlendMtl`, `VRay2SidedMtl`) is never converted again by a slot-by-slot pass;
only **rebuild** replaces it, deliberately. Running APPLY a second time finds the
file's V-Ray materials already there: Ask opens the window, Reuse changes
nothing, Rebuild makes them again.

### What counts as "already in the scene"
The materials on the objects, top level and Multi/Sub slots, of the four V-Ray
classes above. A material only in the Slate, nested in a Blend / 2-Sided, or of
another V-Ray class (wrapper, override) is not seen: the file's material is then
built as new, and the scene has two of that name. **Reuse** also merges
duplicates of the same name (left by imports before 1.0) into the first one.

### One failure does not stop the run
Each material is built, and each light created, in its own `try`: a broken graph
or a missing key gives a `!` line and leaves that material as it was; the others
go on, inside the same undo. A `_vray.json` that cannot be read stops IMPORT
before the FBX, with a question: import the FBX alone?

### Lights: position and rotation of the parent, not its scale (1.1)
The file gives each light in metres, in its parent and in the root. 1.0
multiplied those rows, converted to scene units, by the parent's transform as
it is in 3ds Max. A root imported from an FBX can carry a scale that is only a
unit conversion: 100 on our library's roots in a centimetre scene. The light
then went 100 times too far and was 100 times too big. 1.1 takes where the node
is and how it is turned, and gives it the scale it had **in the source**
(worked out from the file: reference = inverse(rows in it) × rows in the world;
1 for the 106 lights of our library). The keys of an animated light are in its
parent's space: when the parent is not found they are not set (1.0 set them in
the world), and the Listener says so. Decided by victor.oli on 2026-11-30 after
reading the positions in 3ds Max: lights in the world, scale 1.
Consequence: on an asset someone scaled on purpose in 3ds Max, APPLY places the
lights at the source's distances — scale them with the asset.

### A piece of a set takes the set's file (1.1)
Our library exports a set as one FBX of the set, one FBX per piece, and one
`_vray.json`, the set's. The piece is looked up by its name
(`<set>_<piece>.fbx`), shortened one `_part` at a time; an own file always
wins. A file found by a name alone can be the wrong one, so it is given less
power than an own file: the FBX is imported **first**, and the file then acts
only on the materials the piece carries — the question about V-Ray materials
already in the scene, Reuse and Rebuild are limited to those names. A material
of the set that is not on the piece, or of another family, is never rebuilt or
merged. When the piece carries none of the file's names, nothing is touched,
the Listener says the file is not this FBX's and phys2vray opens. (Cancel at
the question therefore leaves the FBX imported, with its Physical Materials.)
Generic materials shared by several families (`MAT_…`: one name, one setting
in our library) are built from whichever set file was found. Lights: only
those whose parent is among the imported objects (a piece is exported centred
on its own root; the set's root is not in it).

### Native Blender lights: V-Ray for Blender's own conversion (1.1)
A light without `plugin` is a Blender light V-Ray for Blender does not hold as
a V-Ray light. It is rebuilt with the rule that add-on uses when it converts a
native light (7.5, `exporting/light_convert.py`): radiant power in W = energy ×
mean of the colour × 1.46 (their measured factor between Cycles and V-Ray),
colour divided by its peak when above 1, hidden from the camera. A point light
becomes a sphere of the light's radius (the add-on makes it an omni with that
shadow radius; the sphere is the nearest `VRayLight`), an area light a
rectangle or a disc. Spot and sun need values
the file does not hold.

### Multipliers on RGB Level, never on Output Amount (1.1)
V-Ray does not multiply a map by the *Output Amount* of its Output (trial of
2026-11-30). Every multiplier of these nodes is on **RGB Level**: the result
multiplier of `TexCombineColor` / `Float` / `LightMtl`, and in `TexOutput` the
colour multiplier × the output multiplier (the offset × the output
multiplier); `output_clamp` is carried to the Output's clamp. With an invert,
the output multiplier gets an Output of its own on top of the inverting one:
see question 12 for what that assumes. A bitmap's own colour multiplier is
not carried (one material in our library, said in the Listener).

### Fog: the file holds a depth (1.1)
1.0 set `refraction_fogMult` from the file's `fog_mult`. In a file written from
a V-Ray for Blender node that number is the **depth** in cm — the add-on shows
`fog_mult` as "Depth (cm)" and inverts it when it exports
(`plugins/BRDF/BRDFVRayMtl.py`, 7.5) — so the fog came in inverted: a glass at
depth 600 cm got a multiplier of 600. 1.1 sets `refraction_fogDepth`, and reads
plugin values (a file written from a `.vrscene`, no "Depth (cm)") as
`fog_depth / fog_mult`. See FORMAT.md. With a translucency on, colour and depth
are set even when the colour is white: they are the scatter colour and radius.

### The summary window (1.2)

Asked for by victor.oli (2026-11-30): until then a run said nothing on screen,
everything was in the Listener. `fbx2vray.py` fills a `SUMMARY` dictionary as
the run goes and hands five things to `aioli_fbx2vray_summary` (in the `.ms`,
like the Reuse / Rebuild question): the file, objects, materials, lights, and
the lines to check. Kept to the essential on purpose: the lines to check are
the `!` lines plus the materials left non V-Ray (an object with a Physical
Material was missing from the V-Ray GPU render in our trial); the names built
or reused stay in the Listener. APPLY on a whole scene counts those materials
instead of naming them.

Not modal, and one window: a second import replaces it, nothing has to be
closed to go on. No window when the run did nothing (cancelled before the
import, no file picked); a run that stops on an error does get one, saying so.
Without the panel (Run Script on the `.py`), the same lines go to the Listener
only. The list is a read-only multi-line `edittext` because a `listbox` cuts
long lines; its lines are joined with `\r\n`, as the MAXScript reference asks.

### Lights: already there = same name under the same parent
Before 1.0 a light was skipped when any node of that name existed in the scene,
so a second copy of an asset came without lights. Now it is skipped only when
its parent (or, without a parent, the top level) already holds that name.

### Handles, not lists
Deduplication of nodes, materials and maps goes through `getHandleByAnim` sets:
`x in list` on pymxs wrappers crosses into MAXScript at every comparison, and
APPLY on a whole scene can meet thousands of nodes.

### Single undo, the import outside it
Materials and lights are created in `pymxs.undo(True, "aioli-fbx2vray")`. The FBX
importer is not undoable in 3ds Max; it runs before the undo block. The old
materials are taken out of the Slate views inside the same block: after Ctrl+Z
they are back on the objects but probably not in the Slate views (as with
phys2vray) — open them again from the objects if needed.

### Colour spaces of bitmaps: the writer decides
`image.color_space` is how **V-Ray** decoded the image in the source scene, not
Blender's setting. Since 2026-12-01 our library follows the official
documentations (Blender, Autodesk, Chaos): colour = sRGB curve + sRGB primaries,
data (roughness, normal, height, masks, specular level…) = linear + Raw, whatever
the bit depth; the 2026-10-27 exception (an 8-bit data map read as sRGB because
V-Ray's *auto* mode had rendered it so) is gone. V-Ray's *auto* mode, measured in
V-Ray for Blender 7.50, reads an RGB or RGBA image (8 or 16 bits) as sRGB and a
greyscale one as linear; the writer resolves it into `color_space`.

fbx2vray sets the transfer from `color_space`: sRGB (2) for a colour, none (0)
for data. Never *auto* in 3ds Max: its own decides from the file name and the
bit depth, not from what V-Ray for Blender rendered. Primaries (1.3) as the file
names them: `lin_srgb` / `srgb` → sRGB (1), `acescg` → ACEScg (2), `raw` → Raw
(3); none named: sRGB for a colour, Raw for data; an unknown name gets the same
default and a `!` line. Until 1.2 every colour whose primaries were not sRGB fell
on Default (0, no conversion), and every data map on Raw whatever the file said.
In our library today: 89 colour bitmaps in sRGB, 226 data bitmaps in Raw, and
one RGB 16-bit TIFF read in *auto* that an older writer recorded as linear
(`PP_WithARhythmicInstinction`, to be rewritten by the library).

### Normal maps: OpenGL in the file, DirectX in 3ds Max (1.3)
V-Ray for Blender reads normal maps as OpenGL (Y+); V-Ray for 3ds Max as DirectX
(Y-), see phys2vray's notes, "flip green by default". Measured in V-Ray for
Blender 7.50 (2026-12-01, a dome lit from +Y, one render per case): an OpenGL map
reads right read directly by the `BRDFVRayMtl` (bump type 1) and in a
`TexNormalBump` without flip, and the `TexNormalBump` green flip does act. So the
flips written in the file are those of an OpenGL reader, and in 3ds Max the green
flip is the **opposite** of the file's: an OpenGL map without flip gets the flip,
a DirectX map flipped in Blender loses it. Red flip and red/green swap are
carried as they are.

A normal map read directly by the `BRDFVRayMtl` (`bump_type` 1, no
`TexNormalBump`) was put in the bump slot as a plain bump until 1.2: its colours
were read as heights. 1.3 puts it through a `VRayNormalMap`, green flipped, the
bump slot keeping the same multiplier (`Bump Amount`). Other bump types are
plain bumps; types other than 0 and 1 without a `TexNormalBump` (5, two
materials in our library) get a `!` line.

### Format 2 in English, format 1 still read
The repo is in English, so is the format. Files already written stay valid:
`upgrade_v1` renames the keys on load, values untouched, and nothing is
rewritten on disk. The code reads format 2 only. The equivalence test above is
what guarantees the upgrade lost nothing.

### Kept from the library script (hit in test, 2026-10-27)
- **Units:** the FBX importer's automatic setting; `ConvertUnit` expects a unit
  as text, not a boolean, and broke the scale when forced.
- **3D maps in XYZ object coordinates**, including V-Ray's world mapping: the
  pattern follows the object when it is moved.
- **Old materials leave the Slate views** when nothing in the scene uses them
  any more (phys2vray's method); a material nothing uses is not saved with the
  scene.
- **Fog:** superseded in 1.1, see "Fog: the file holds a depth".

## Ideas, not done

- Socket multipliers other than 100 % (`multiplier` on a link): two sockets in
  our 155 files (a self-illumination at 50 %, a refraction at 80 %).
- The subdivision modifier of the source is not in the FBX on purpose; a
  TurboSmooth is put back by hand where needed (victor.oli, 2026-11-30).
- A per-channel multiplier (`color_mult` with three different values) is set as
  its mean: no such node in our files.
- A REPORT button (what would be built, without touching the scene), as in phys2vray.
- Rebuild lights too on **rebuild** (today a light already under its parent is skipped).
