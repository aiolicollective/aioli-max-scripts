# phys2vray

> **In test.** Written without a 3ds Max at hand, now being tried on real
> Blender imports and corrected as we go. Run **REPORT** first (CONVERT tab,
> *More options*), read the
> Listener (`F11`) after every run, and expect changes on `git pull`. What is
> still unverified is listed in [`NOTES.md`](NOTES.md).

Replace the native **Physical Materials** on the selected objects with
**VRayMtl**, every texture map plugged back into the right V-Ray slot as a
**VRayBitmap**; the VRayBitmaps of a material share one **VRayUVWRandomizer**,
each material has its own. Made for FBX files exported from Blender, works on
any Physical Material.

And the other way round, since 1.4: the **VRayMtl** of the selection become
**Physical Materials** for an **FBX** and / or **glTF** export that opens in
Blender with its textures — without touching the scene, or in the scene if you
want to export it yourself. See [V-Ray → Physical](#v-ray--physical-exports-to-blender).
Since 1.7 the export can also write a **.vrscene** that keeps the VRayMtl as
they are, for **V-Ray for Blender**.

When the FBX comes with a `_vray.json` (written by our V-Ray for Blender
exporter), [fbx2vray](../fbx2vray/) rebuilds the source scene's exact V-Ray
materials instead of a correspondence; without one, it hands over to this tool.

- **File:** `aioli-phys2vray.ms` — single file, no dependency
- **Compatibility:** 3ds Max 2017+ (Physical Material), V-Ray 5+ (metalness,
  roughness mode, coat, sheen). Written for 3ds Max 2026 / V-Ray 7.
- **Version:** 1.10 — **in test**, see [`NOTES.md`](NOTES.md) and the [changelog](#changelog)

---

## The problem

A Blender asset exported to FBX comes into 3ds Max with Physical Materials:
Blender's Principled BSDF goes through FBX and the importer rebuilds it as a
Physical. To render with V-Ray, each one has to be replaced by hand with a
VRayMtl and every map re-plugged — base colour, roughness, metalness, normal,
opacity — on every material of every asset.

This does it on the selection in one click.

---

## Install and run

Drag `aioli-phys2vray.ms` into a 3ds Max window, or `Scripting > Run Script…`.
The panel opens and a macro is registered under the **`aiolicollective`** category
(action `phys2vray`) for a toolbar button or a keyboard shortcut.

The path to this file is baked into the macro when you drag it in, so the button
survives a restart of Max. **The button reads the file again at every click**, so
a `git pull` applies at the next click, without restarting Max. Move the clone
and you just drag the `.ms` in once more — see the
[root README](../README.md#toolbar-buttons).

Settings are remembered between sessions in an `.ini` in `getDir #plugcfg`.

### The panel (1.9)

Two tabs, and the tab you left is the one that opens next time:

- **EXPORT** — V-Ray → Blender. Three boxes (FBX, `.vrscene`, glTF) and one
  button, **EXPORT SELECTION…**. It writes files; the scene is left as it was.
- **CONVERT** — changes the materials in the scene, one undo each:
  **PHYSICAL -> V-RAY** (called *CONVERT TO V-RAY* until 1.8) and
  **V-RAY -> PHYSICAL** (called *CONVERT IN SCENE* until 1.8).

The settings that rarely change are folded under **+ More options** on each
tab; folded, the button says how many of them are off their default value
(*1 changed*). REPORT is there too, on the CONVERT tab.

---

## Use

1. Select the imported objects. The panel counts the Physical Materials found on
   them, including inside Multi/Sub-Object materials.
2. **REPORT** (CONVERT tab, *More options*) — prints to the MAXScript Listener
   (`F11`) what each Physical holds (values, maps, bitmap files) and what the
   conversion would do with it. Changes nothing.
3. **PHYSICAL -> V-RAY** (CONVERT tab) — builds the VRayMtl, swaps it in, in a single undo. Every
   step is logged in the Listener, with a `!` in front of anything that needs a look.

A material is replaced **wherever it is used**, the way the material editor
would do it. If objects outside the selection share one of the materials, the
tool asks before going on.

---

## Mapping

| Physical | VRayMtl |
|---|---|
| Base colour × base weight, base colour map | Diffuse, diffuse map (weight → map amount) |
| Diffuse roughness + map | Diffuse roughness + `texmap_roughness` |
| Reflectivity × reflection colour + maps | Reflection: white (PBR option, default) or reflectivity × colour |
| IOR + map | Refraction IOR, Fresnel on, IOR locked |
| Roughness + map, Inv toggle | Reflection glossiness + map, *Use roughness* following the Inv toggle |
| Metalness + map | Metalness + map |
| Cutout map | Opacity map |
| Transparency map | Opacity (alpha option, default) or refraction |
| Transparency × transparency colour + maps | Refraction colour + map; depth → fog colour and depth |
| Transparency roughness (locked or not) | Refraction glossiness + map |
| Thin-walled | Thin-walled, when the VRayMtl has it |
| Emission × colour × luminance + maps | Self-illumination colour, map, multiplier = weight × luminance / 477.464 |
| Coating, colour, roughness, IOR, bump + maps | Coat layer |
| Sheen, colour, roughness + maps | Sheen layer |
| Bump map + amount | Bump map, amount × 100 |
| Normal Bump in the bump slot | VRayNormalMap (option, default), green flipped for OpenGL maps (option, default) |
| Bitmap, in any slot | VRayBitmap (option, default) + one VRayUVWRandomizer per material (option, default) |
| Displacement map + amount | Displacement map, amount × 100 |

Maps other than bitmaps (Output, Color Correction, procedurals…) are **reused,
not copied**: the VRayMtl points at the same nodes. Two kinds are rebuilt, for
each material on its own:

- **Bitmaps become VRayBitmaps** — same file, UVW coordinates (tiling, offset,
  angle, channel, blur), output settings, mono / RGB output and alpha source.
  Data maps (roughness, metalness, normal, bump, opacity…) get the transfer
  function *none* and the RGB primaries *Raw* (no conversion at all, as Chaos
  recommends); colour maps (diffuse, reflection, self-illumination…) get the
  transfer function *sRGB* and the RGB primaries *sRGB*, so V-Ray converts them
  to its rendering colour space (ACEScg or sRGB) — except floating-point files
  (`.exr`, `.hdr`), already linear: transfer function *none*, primaries left on
  *Default*, with a warning to set them by hand in an ACEScg scene. The
  VRayBitmaps of a material share that material's VRayUVWRandomizer
  (`mapSource`); two materials never share one. A Bitmap used by two materials
  gives one VRayBitmap in each.
- **Normal Bumps become VRayNormalMaps**, with the same maps, multipliers and
  flips.

The old Bitmaps and Normal Bumps are **never modified**: another material may
still use them. Once nothing in use needs them, their nodes are taken out of
the Slate views, so no cut-off node is left next to the new material. A Bitmap
inside a map reused as it is (Output, Mix, a Normal Bump that is kept) stays a
Bitmap, and the log says so.

Not converted, and reported as such: sub-surface scattering, thin film,
anisotropy, base weight map, emission colour temperature. Any other map left in
a Physical slot is listed by name in the Listener — nothing is dropped silently.

---

## Options

| Control | Effect |
|---|---|
| Bitmap → VRayBitmap | Every Bitmap plugged in a converted material becomes a VRayBitmap in that material. The Bitmap itself is not modified. |
| VRayUVWRandomizer per material | Each material gets its own VRayUVWRandomizer, named after it (`<material> UVW randomizer`) and shared by all its VRayBitmaps. **Check its settings**: random offset, rotation or scale misplace unwrapped (non-tiling) textures. |
| White reflection, Fresnel from IOR (PBR) | Reflection white, Fresnel driven by the IOR: what a Principled BSDF means. Off, the reflection is the Physical reflectivity × reflection colour and their maps are plugged. |
| Roughness map is | *As set in the Physical* follows the Inv toggle. *Roughness* / *Glossiness* force how the map is read, when the import got it wrong; the scalar value is converted to match. |
| Normal Bump → VRayNormalMap | Rebuilds Normal Bumps as VRayNormalMap. Off, the Normal Bump is plugged as it is (V-Ray renders it too). |
| Bump bitmap named \*normal\* → normal map | A bare bitmap in the bump slot whose file name says normal (`normal`, `nrm`, `_nor`, `_n`) is wrapped in a VRayNormalMap instead of being read as a height map. Its bump amount is set to 100. |
| Flip green: OpenGL normal maps (Blender) | **On by default.** V-Ray for 3ds Max reads normal maps as DirectX (Y-), Blender writes OpenGL (Y+) — confirmed by Chaos. A flip already set on a Normal Bump is kept. Untick for DirectX maps (made for 3ds Max, Unreal, Substance's DirectX preset). |
| Transparency map → Opacity | Reads a map in the transparency slot as an alpha cutout (Blender exports its alpha there) and sends it to opacity instead of refraction. |
| Data maps in linear | Roughness, metalness, normal, bump, opacity are data, not colour. As VRayBitmap: transfer function *none*, RGB primaries *Raw* (off: *from 3ds Max*). A data map that stays a Bitmap (option off, or inside a reused map) is reloaded with gamma 1.0 (gamma mode) or the `Raw` colour space (OCIO, 3ds Max 2024+), unless something outside the run uses it. A bitmap also used in a colour slot is treated as colour. |

---

## Behaviour and edge cases

- **The Physical is only read.** The VRayMtl is built next to it, then
  `replaceInstances` swaps every reference: objects, Multi/Sub-Object slots,
  Material Editor slots. Material name and effects channel are kept.
- **Shared materials stay shared.** A Physical used by ten objects becomes one
  VRayMtl used by the same ten objects. Maps rebuilt (VRayBitmap,
  VRayNormalMap) belong to one material each.
- **One undo** for the whole conversion, Auto Key forced off during it.
- **V-Ray not loaded**: the tool says so and does nothing.
- **Older V-Ray** (no metalness, roughness mode, coat or sheen): what cannot be
  set is reported, the rest is converted.

---

## V-Ray → Physical (exports to Blender)

FBX and glTF exporters know the Physical Material, Bitmaps and Normal Bumps, not
V-Ray's classes: a VRayMtl reaches Blender without its textures. The EXPORT
tab, and V-RAY -> PHYSICAL on the CONVERT tab, convert the other way.

- **EXPORT SELECTION…** — asks for a file name, gives the selected objects
  Physical Materials **for the export only**, writes the `.fbx` and / or `.glb`
  (same name, same folder), then gives every object its own material back. The
  scene is left as it was: nothing to undo, nothing to save. Before it writes,
  it checks what would spoil the export, and it keeps its log next to the files
  (see [Before the export, and the log](#before-the-export-and-the-log-110)).
- **V-RAY -> PHYSICAL** (CONVERT tab) — replaces the VRayMtl of the selection with Physical
  Materials in the scene, wherever they are used (it asks first if objects
  outside the selection share them), in a single undo. Export yourself, Ctrl+Z
  to go back.

| VRayMtl | Physical |
|---|---|
| Diffuse + map (amount on a black swatch → base weight) | Base colour + map |
| Diffuse roughness + map | Diffuse roughness + map |
| Reflection colour / map | Reflectivity × reflection colour / map (white with a map) |
| Reflection glossiness + map, *Use roughness* | Roughness + map: a value alone is turned into a roughness; a glossiness **map** gets *Inv* on |
| Metalness + map | Metalness + map |
| IOR (lock on: refraction IOR; off: reflection IOR, or the refraction one when the material is mostly transparent) + map | IOR + map |
| Refraction colour / map (under 1 %: none), fog colour and depth | Transparency, transparency colour / map, depth |
| Refraction glossiness + map | Transparency roughness (locked when it matches the reflection) |
| Opacity map | Cutout map |
| Self-illumination, multiplier, map | Emission, luminance = multiplier × 477.464, map |
| Coat, sheen + maps | Coating, sheen + maps |
| Bump map + amount, VRayNormalMap | Bump map, amount ÷ 100, Normal Bump (flips and space kept) |
| Displacement map + amount | Displacement map, amount ÷ 100 |
| VRayBitmap | Bitmap: same file, UVW coordinates, output; data maps read linear. No file: nothing plugged. A `.tx`: the image of the same name next to it, if there is one |
| VRayColor, Color Map without a texture (diffuse, fog) | The colour goes to the swatch, blended by the map amount; the map is left out |
| VRayLightMtl | A Physical that only emits: colour, luminance = multiplier × 477.464, map, opacity map as cutout |

- **Bitmaps** already in the VRayMtl are reused as they are. **VRayBitmaps**
  become Bitmaps; their UVW randomizer is not carried over (FBX, glTF and
  Blender do not know it).
- **Other maps** (Output, Color Correction, Triplanar…) are not carried by FBX
  or glTF. With *Plug the texture found inside other maps* (default), a map
  holding a single texture is replaced by that texture, and the log says what
  is lost: the settings of the map that are off their default, on one line,
  so that it can be redone in Blender (a Color Correction that turned its
  texture grey is said to be *monochrome*). Otherwise the map is plugged as it
  is and Blender will not see it: procedural maps, composites and the like are
  to bake, and the summary of the log lists the materials concerned.
- **Multi/Sub-Object** materials are kept, their VRayMtl converted. Another
  container (VRay2SidedMtl, VRayBlendMtl, VRayMtlWrapper…) is exported as its
  first sub-material; the log names the sub-materials and maps left out.
- **Normal maps:** a V-Ray normal map read with the green flipped is read as an
  OpenGL file, what Blender reads. One read without the flip is read as
  DirectX: its green will be inverted in Blender. Since 1.10 the file name is
  read too (`NormalGL`, `NormalDX`, `_OpenGL`, `_DirectX`…): when the name and
  the flip disagree, the log says so and concludes nothing — the relief is to
  check in 3ds Max; when the name says nothing, the log says the direction is
  only what the scene's setting implies.
- **File name against channel:** a file whose name says one thing, read as
  another (a `…_Roughness` file as a normal map, a `…_Displacement` file in the
  base colour), is warned about: the scene may be wired wrong. A colour file in
  a data slot is common practice and is not warned.
- **Refraction:** Blender reads an FBX transparency as alpha (see-through), not
  as glass. The log warns on every transparent material.
- **Not converted, and reported:** anisotropy, translucency, map amounts below
  100 % (the map is plugged at 100 %), and any other map left in a VRayMtl slot.
- **V-Ray cameras and lights** reach Blender through FBX / glTF as empties: no
  optics, no light. When the selection holds some and `.vrscene` is not ticked,
  the log says so. Export the FBX **and** the `.vrscene`: the camera can be
  rebuilt in Blender from the `.vrscene` (see below).

| Control | Effect |
|---|---|
| FBX / glTF (.glb) | Which files EXPORT writes. glTF is unticked by default since 1.9 (we export FBX + `.vrscene`); it needs 3ds Max 2023+; Blender rebuilds a full Principled BSDF from it (roughness, metalness, normal, alpha), more faithfully than from an FBX. |
| Embed textures in the FBX | Embed Media: the `.fbx` carries its textures and Blender unpacks them. The FBX exporter's own setting is put back afterwards. The other FBX settings are the exporter's current ones. |
| Keep instances in the FBX | Preserve Instances (on by default): instanced objects share one mesh in the `.fbx`, and Blender imports them as linked meshes. Off, every object gets its own copy — a scene of 77 instanced objects came into Blender as 77 meshes. The exporter's own setting is put back afterwards. |
| Plug the texture found inside other maps | See above. |
| .vrscene | Also writes a `.vrscene` of the selection for V-Ray for Blender, see below. On by default since 1.9. |
| Export folder… / Scene folder | The folder the file dialog opens in. By default the folder of the `.max` file; *Export folder…* sets one for every scene (a library inbox, say), remembered on the machine; *Scene folder* goes back to the default. |

### Before the export, and the log (1.10)

EXPORT checks, before it writes anything:

- **the production renderer** — under another renderer than V-Ray (Arnold,
  Scanline…) V-Ray's exporter writes no `.vrscene`. The tool asks before the
  export instead of saying so on the last line of the log; it does not change
  the renderer (render settings are not its to change);
- **the images** — every image map under the materials of the selection whose
  file is not on disk is listed (a scene moved and not saved again, a texture
  left on a desktop): the FBX would come without it, and the `.vrscene` would
  cite a path Blender cannot open. `.tx` files are counted: only V-Ray reads
  them;
- **the name** — spaces in the name typed become `_`, so that scripts and
  command lines read the name as it is; if files of the new name are already
  there, the tool asks before replacing them;
- **the folder** — if the folder of the `.max` file no longer exists (scene
  moved and not saved again), the log says so and the dialog opens in 3ds Max's
  export folder.

The log of the run is printed in the Listener as before, and written next to
the files as **`<name> LOG.txt`**: it travels with them. Warnings are the lines
starting with `!`. At the end, the log file lists the exported objects (class,
vertices, faces, size, material, shared base object: enough to recognise a
model already exported under another name, or a scaled copy), and the
warnings **by kind**, one line each with the materials concerned. The log also
explains its counts: the objects that got no temporary material (nothing to
convert on them) and the VRayMtl the FBX will not hold (behind the first
sub-material of a container).

### .vrscene for V-Ray for Blender (1.7)

With V-Ray installed in Blender, the materials do not need converting: V-Ray
for Blender imports a `.vrscene` exported from 3ds Max as Blender objects with
editable V-Ray materials (*File > Import > V-Ray Scene (.vrscene)*, mode
*Native Objects*; what it cannot rebuild comes in as a "blackbox" that renders
as it is but cannot be edited). The *V-Ray Scene Reference* mode imports the
file as one proxy instead.

The `.vrscene` box makes EXPORT write one, next to the `.fbx` / `.glb`, with
V-Ray's own exporter (`vrayExportVRScene … exportSelectionOnly:true`):

- the objects keep their own materials: the file is written after they got
  them back, and V-Ray materials go in as they are;
- **Physical Materials** are the exception (1.7.2): V-Ray's exporter does not
  write them (its log says *Unsupported material*), so for the export only they
  become the VRayMtl that PHYSICAL -> V-RAY would make, inside a Multi/Sub-Object
  or a blend too. The scene keeps its Physicals. One difference: a data map
  that stays a Bitmap is not reloaded linear, since that would change the scene
  (the log says how many);
- the selected objects only; lights only when the selection holds some; the
  render settings go along (the scene units travel with them);
- the view is written only when the **active viewport looks through a selected
  camera** (1.8): a shot rather than an asset. Select the camera with the
  objects, make it the active view, export. A camera selected without being the
  active view is warned about, and the view is left out as before;
- texture paths are written as they are: Blender must see the same files
  (same drive, same folders);
- V-Ray takes the export settings (displacement, proxies…) from V-Ray GPU,
  which should be the production renderer; the log warns otherwise.

The log gives the 3ds Max system unit, to check the asset's size in Blender,
and how long each file took to write.

---

## Changelog

- **1.10** — EXPORT, from the logs of real exports. Checked before writing: the
  production renderer (no `.vrscene` under Arnold: asked first), images not on
  disk, `.tx` files, the folder of a moved scene; spaces taken out of the
  export name; an export folder can be set for every scene. The log is written
  next to the files (`<name> LOG.txt`), with the exported objects and the
  warnings grouped by kind. Conversion to Physical: the direction of a normal
  map is no longer concluded against its file name (`NormalGL` read without
  flip); VRayColor and Color Map go to the colour swatch (diffuse, fog);
  VRayLightMtl becomes an emitting Physical; a VRayBitmap without a file plugs
  nothing; a `.tx` is replaced by the image next to it; a refraction under 1 %
  writes no transparency; an unlocked IOR keeps the refraction one on a
  material that is mostly transparent; a map left out has its settings
  printed; a container names what it leaves out; a file whose name contradicts
  its channel is warned about. PHYSICAL -> V-RAY is unchanged. Written without
  3ds Max: see the open questions 33 to 38 in [`NOTES.md`](NOTES.md).
- **1.9.1** — EXPORT says, before writing, what the files will not: the
  rendering colour space of the scene (in sRGB, colour values and colour
  bitmaps reach Blender as sRGB values, to convert in an ACEScg scene; our
  library's import does), and each material that is neither V-Ray nor Physical
  (Corona, Standard…), with its objects: EXPORT converts none of them. Nothing
  in the scene changes. PHYSICAL -> V-RAY is unchanged: data maps none + Raw
  (*Data maps in linear*, on by default), colour maps sRGB + sRGB primaries.
- **1.9** — The panel, nothing else: the conversions are the code of 1.8.
  Two tabs, **EXPORT** (opens first) and **CONVERT**; the settings that rarely
  change are folded under *More options*, REPORT with them. *CONVERT TO V-RAY*
  is now **PHYSICAL -> V-RAY** and *CONVERT IN SCENE* is **V-RAY -> PHYSICAL**.
  `.vrscene` is ticked by default and glTF unticked (new `.ini` keys: boxes
  remembered by an older version do not override the new defaults; tick glTF
  once and it stays ticked). Another tool can ask for a tab: fbx2vray opens
  this one on CONVERT.
- **1.8** — Asked for after the MCA animation pilot (Max → FBX → Blender).
  The FBX keeps the instances of the selection (*Keep instances in the FBX*,
  on by default; the exporter's own setting is put back after). The log counts
  the objects sharing a mesh, and warns when cameras or V-Ray lights go out
  through FBX / glTF without a `.vrscene`. The `.vrscene` writes the view when
  the active viewport looks through a selected camera.
- **1.7.2** — The `.vrscene` export writes Physical Materials as VRayMtl (the
  ones CONVERT TO V-RAY would make), for the export only: V-Ray's exporter left
  them out (*Unsupported material*). The scene is not changed. EXPORT switches
  *Propagate Materials to Instances* off while it runs (and back after), so the
  temporary materials never reach instances outside the selection.
- **1.7.1** — Fix from the first test of 1.7: after an export the viewports
  could stay frozen, because an exporter left the viewport redraw switched off.
  The tool now switches it back on (and says so in the log), puts the selection
  back if it changed, and logs how long each file took to write.
- **1.7** — EXPORT can also write a `.vrscene` of the selection, its V-Ray
  materials as they are, for V-Ray for Blender (*File > Import > V-Ray Scene*,
  *Native Objects*). Off by default.
- **1.6** — Colour VRayBitmaps get the RGB primaries *sRGB* instead of
  *Default*. *Default* converts nothing, so in an ACEScg rendering space an sRGB
  texture was read as ACEScg (over-saturated colours); with *sRGB*, V-Ray
  converts it, and nothing changes in an sRGB rendering space.
- **1.5** — Colour VRayBitmaps (diffuse and the other colour maps) get the
  transfer function *sRGB* instead of *from 3ds Max*, asked for after a test;
  `.exr` / `.hdr` files get *none*. The log shows the transfer function of every
  VRayBitmap it makes.
- **1.4** — The other way round: VRayMtl → Physical Material, for an FBX and / or
  glTF export that Blender opens with its textures. EXPORT SELECTION… does it
  for the export only and leaves the scene as it was; CONVERT IN SCENE does it
  in the scene, in one undo. VRayBitmap → Bitmap, VRayNormalMap → Normal Bump,
  wrapper maps replaced by their single texture (option). The forward CONVERT
  button is now *CONVERT TO V-RAY*.
- **1.3** — One VRayUVWRandomizer **per material**, shared by that material's
  VRayBitmaps (1.1 and 1.2 had one for the whole scene). VRayBitmaps and
  VRayNormalMaps are now built per material and plugged straight into the new
  VRayMtl: the old maps are never swapped in place any more, which is what left
  every map twice in the Slate view. The old maps' nodes are then removed from
  the Slate views when nothing in use needs them. Data VRayBitmaps get the RGB
  primaries *Raw*. A data map that stays a Bitmap is still made linear.
- **1.2** — The toolbar button reads the file again at every click: until now
  it reopened the version already in memory, so a `git pull` only applied after
  restarting 3ds Max (most likely why the first 1.1 test showed no VRayBitmap).
  The old Normal Bump is swapped for its VRayNormalMap everywhere instead of
  being left orphaned in the Slate view.
- **1.1** — Bitmaps become VRayBitmaps (data maps linear, colour maps *from 3ds
  Max*), all sharing one VRayUVWRandomizer, reused by name between runs. *Flip
  green* on by default: V-Ray for 3ds Max reads normals as DirectX, Blender
  writes OpenGL. A flip already set on a Normal Bump is now kept (it used to be
  toggled). Bitmaps used by a modifier or object outside the run are left alone.
  Settings key renamed (`FlipGreenOpenGL`) so an old saved *off* does not
  override the new default.
- **1.0** — First version, in test.

---

## Credit

The emission ratio (luminance in cd/m² ÷ 477.464) is the one used by Emanuele
Lecchi's V-Ray → Physical converter
([Lele's V-Ray MaxScript Tools](https://github.com/EmanueleLecchi/Lele-s-V-Ray-MaxScript-Tools)),
read in reverse.

MIT licence — © /ai.oli collective.
