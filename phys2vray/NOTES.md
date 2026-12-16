# phys2vray — technical notes

> Handover note. Read this before picking the development back up. The
> [`README.md`](README.md) next to it is the usage doc; this file records the
> design decisions and what is still unverified. Please do not undo a decision
> without reading why it is there.

---

## Status: in test — written blind, being corrected on real imports

v1.0 was written without a 3ds Max at hand. Property names were taken from
Autodesk's MAXScript docs and from scripts known to work (Chaos developer
Emanuele Lecchi's V2A and normalBumpConverter, James Vella's converters), then
reviewed line by line. Every property access goes through `getP` / `setP`,
which check that the property exists first: a wrong name cannot crash the tool,
it just leaves that slot unset — and a slot left unset on a map is reported in
the Listener.

**1.9 (2026-11-30) is a new panel only** (two tabs, settings folded): the code of the conversions is the one of
1.8, token for token. The panel was laid out by hand and has **not been opened in 3ds Max** (questions 30, 31).

**1.9.1 (2026-12-01)**: two warnings at the start of EXPORT (rendering colour space, materials neither V-Ray nor
Physical), read-only. Used for real exports from 2026-12-02 on (several scenes, up to 377 objects): the EXPORT tab works,
the rendering space is read (question 32, answered).

**1.10 (2026-12-15)**: EXPORT reworked from the logs of those exports (checks before writing, the log kept next to the
files, a dozen corrections to the conversion to Physical). **Written without 3ds Max, not run yet**: questions 33 to 38.
The file was checked offline for what breaks at load time (brackets, strings, a function used before its definition),
nothing more. If the button fails after a `git pull`, `git checkout <previous commit> -- phys2vray/aioli-phys2vray.ms`
brings 1.9.1 back at the next click.

**First thing to do: run REPORT on a real Blender FBX import and read the
Listener.** That output is the ground truth the open questions below need.

---

## Open questions (to settle with a REPORT on a real import)

| # | Question | Why it matters | Where in the code |
|---|---|---|---|
| 1 | Where does the 3ds Max FBX importer put Blender's roughness map, and with which Inv state? | Blender writes its roughness texture into FBX `ShininessExponent`, a glossiness-style channel. If the importer sets Inv on, the map is read the wrong way round → use *Roughness map is: Roughness*. | `convertMaterial`, roughness |
| 2 | Where does Blender's alpha land: `transparency_map` or `cutout_map`? Inverted or not? | Blender writes alpha into FBX `TransparencyFactor` (its own exporter notes it "will be inverted in fact"). The *Transparency map → Opacity* option assumes the map arrives as-is. | `convertMaterial`, transparency |
| 3 | Does the normal map arrive as a Normal Bump, or as a bare bitmap in the bump slot? Which bump amount? | Decides whether the Normal Bump rebuild or the *named \*normal\** wrap does the work. | `toVRayNormal` |
| 4 | What reflectivity / reflection colour does the importer set? | Blender's specular 0.5 may come in as reflectivity 0.5. The PBR option ignores it on purpose. | reflection block |
| 4b | Does the FBX importer set `flipgreen` on the Normal Bumps it creates? | The OpenGL option adds a flip only where there is none; a flip already set is kept. | `toVRayNormal` |
| 5 | Normal_Bump flags: `flipred` / `flipgreen` / `swap_rg` (Autodesk docs) or `flip_red` / `flip_green` / `swap_red_green` (Lecchi's scripts)? | Both are tried, the first that exists wins. | `toVRayNormal` |
| 6 | `ColorPipelineMgr.mode` and `GetFileIOColorSpaceList()` in OCIO mode, `bm.colorSpace` / `bm.gamma` on a reloaded bitmap | The linear reload checks what Max gives back when it can. A REPORT/CONVERT log saying "gamma 1.0" in an OCIO scene means mode detection failed. | `detectColorMgmt`, `linearize` |
| 7 | VRayMtl names no reference script uses: `refraction_thinWalled`, `texmap_coat_color`, `coat_bump_lock`, `texmap_sheen_multiplier` | Unset slots are reported, nothing breaks. `showProperties (VRayMtl())` settles them. | — |
| 8 | Physical names no reference script uses: `trans_depth`, `emission_map`, `transparency_map`, `coat_color_map`, sheen and thin film names | Same: `showProperties (PhysicalMaterial())`. | — |
| 9 | Physical anisotropy default: 1.0 (isotropic, as V2A implies) or something else? | If the default is not 1.0, every material warns "anisotropy not converted". Noise, not damage. | end of `convertMaterial` |
| 10 | Displacement amount: × 100 here; V2A copies it 1:1 the other way while dividing bump by 100. | One of the two is wrong. A warning asks to check. | displacement block |
| 11 | Are `replaceInstances` and the bitmap reload undone by one Ctrl+Z? | Expected, not verified. | `runTool` |
| 12 | VRayBitmap: default `maptype`, `color_space` and `rgbColorSpace` of a new one, and do the indices hold in V-Ray 7? | **Indices confirmed** in V-Ray 7 (update 4) for 3ds Max 2026, from the dropdowns: `color_space` 0 None, 1 Inverse gamma, 2 sRGB, 3 From 3ds max, 4 Auto; `rgbColorSpace` 0 Default, 1 sRGB primaries, 2 ACEScg primaries, 3 Raw. A new VRayBitmap comes out as Auto (4) + Default (0). Still open: default `maptype` (4 = 3ds Max standard, from Lecchi's scripts). | `transferFor`, `primariesFor`, `makeVRayBitmap` |
| 13 | VRayBitmap names for `monoOutput`, `rgbOutput`, `alphaSource`, `output`, `coords` | Copied when the names match; a non-default value that cannot be set is warned (alpha cutouts read from the alpha channel depend on it). | `makeVRayBitmap` |
| 14 | VRayUVWRandomizer defaults, and does `mapSource` bypass the VRayBitmap's own tiling? | The randomizer's properties are printed when it is created. A bitmap with non-default tiling gets a warning. | `materialRandomizer` |
| 15 | ~~After a `replaceInstances` on a map, one node per map in the Slate view, or twice?~~ Twice (test of 1.2). Hence 1.3: maps are no longer swapped in place. | — | — |
| 16 | Does `DeleteSelection` in a Slate view only remove nodes, or can it also cut a reference in a material? | Only maps whose every owner is an old Physical of the run are removed, so a material in use is never wired to them. Undo of the Slate clean-up not verified. | `cleanViews` |
| 17 | What does the 3ds Max FBX exporter write for a Physical Material, and what does Blender's FBX importer read back? Base colour, Normal Bump, roughness (and the *Inv* flag), metalness, cutout? | The whole reverse way rests on it. Expected: base colour and normal pass, roughness / metalness unsure. First test: export one asset, import it in Blender, look at the Principled BSDF. | `toPhysical`, `exportFbx` |
| 18 | Class name of the glTF exporter (`exporterPlugin.classes`, matched on `*gltf*`), and does `#noPrompt` take its default settings? Does it pack roughness and metalness into one texture, and honour *Inv*? | The log prints the class used. No exporter found → warning, no `.glb`. | `exportGlb` |
| 19 | `FBXExporterGetParam "EmbedTextures"` (and `"PreserveInstances"`, 1.8) exists? | If not, the setting is set but not put back: the exporter keeps the tool's value afterwards. | `exportFbx` |
| 20 | VRayNormalMap `normal_map_type` (name and numbering, 0 tangent … 3 world, same as Normal Bump `method`?) | A non-tangent map is warned and its space copied as is. | `exportMap` |
| 21 | `getSaveRequired` / `setSaveRequired`: does an EXPORT leave the scene unmodified for 3ds Max? | Cosmetic: Max would ask to save a scene that did not change. | `runReverse` |
| 22 | `vrayExportVRScene … exportSelectionOnly:true`: are materials, lights and the environment limited to the selection too? | An asset must not carry the whole scene. Lights are only asked for when the selection holds some. | `exportVrscene` |
| 23 | V-Ray for Blender, *Native Objects* import: which of VRayMtl, VRayBitmap (transfer function, primaries), VRayNormalMap, VRayUVWRandomizer come back as editable nodes, which as blackboxes? | Decides whether the `.vrscene` route replaces the FBX / glTF one for V-Ray users. | — |
| 24 | Normal maps through a `.vrscene`: V-Ray for 3ds Max reads them as DirectX, V-Ray for Blender as OpenGL. Does the relief stay right in Blender? | A flipped relief would need the green flip changed on the way. | `exportVrscene` |
| 25 | Scale and settings: does the import read the units from the exported render settings (3ds Max often works in cm, Blender in m)? Does it also apply those settings to the Blender scene? | `exportSettings:true` is there for the units; if it overwrites the Blender scene's settings, turn it off and give the scale another way. | `exportVrscene` |
| 26 | Which exporter leaves the viewport redraw off, V-Ray's `.vrscene` one or the FBX one? | Fixed either way (1.7.1): in the test of 1.7.1 every FBX + `.vrscene` export needed one step. A `.vrscene`-only export would tell. | `restoreRedraw` |
| 27 | Besides the Physical Material, which 3ds Max materials does V-Ray's `.vrscene` exporter leave out (*Unsupported material* in V-Ray's log)? Standard, Arch & Design, Blend…? | Only the Physical is converted for the export (1.7.2); another one would need the same treatment. | `vrayFor` |
| 28 | ~~`FBXExporterSetParam "PreserveInstances"`: does it take, and does Blender's FBX importer give linked meshes?~~ Yes on both counts (3ds Max 2026, Blender 5.2: the log says *Preserve Instances on*, the instances come in as linked meshes). | — | `exportFbx` |
| 29 | `vrayExportVRScene … exportView:true` with a VRayPhysicalCamera as the active view: are `RenderView` and `CameraPhysical` both written, with the camera's own focal length, shift and focus? With the render view locked to another viewport, which one is written? And with `exportView:false`, is a selected camera written at all? | Blender rebuilds the camera from these (animation pilot, 2026-10-30: `RenderView` transform, `CameraPhysical` field of view, shift = − V-Ray offset). | `exportVrscene` |
| 30 | 1.9, the panel: does `rollout.height` resize the dialog when it is set in the `open` handler (it is set once more right after `createDialog`)? Do `.visible` and `.pos` behave on every control type used (checkbox, button, checkbutton, label, dropdownlist, groupBox)? Does a control hidden then shown come back enabled? **Partly answered:** the EXPORT tab has been used for real exports since 2026-12-02 without a complaint; the CONVERT tab and the unfolded options have no report yet. | A tab showing the other tab's controls, a dialog that stays 224 px high, or greyed boxes after a tab change. | `showTab` |
| 31 | 1.9: positions were set by hand, without 3ds Max: any caption cut or overlapping at the right edge (300 px wide), on a display scaled above 100 %? | Cosmetic; give the `pos:` / `width:` to change. | UI block |
| 32 | ~~1.9.1: where does 3ds Max give V-Ray's rendering colour space?~~ `ColorPipelineMgr.renderingColorSpace` answers, with the name (`ACEScg`), on 3ds Max 2026 in OCIO mode. The fallback on the renderer's properties has not been needed; gamma mode not tried. | — | `renderingSpaceInfo` |
| 33 | 1.10, the log file: does `createFile` take a path with a space (`<name> LOG.txt`), in which encoding does `format … to:` write a material name with an accent, and is the file complete if the export stops on an error (it is closed at the end of the run, and at the start of the next one)? | The file is what travels with the export; a reader takes the lines starting with `!`. | `logOpen`, `logClose` |
| 34 | 1.10, flat colours: are `VRayColor.color`, `.rgb_multiplier`, `.gamma_correction` and `ColorMap.solidcolor`, `.map`, `.mapEnabled`, `.gamma`, `.gain` the right names, and in which space are those colours (rendering space, or managed like a swatch)? What does the gamma of each do, exactly? | A wrong name leaves the map plugged as before, with the old warning. The gamma is not applied, and warned about. | `solidColorOf` |
| 35 | 1.10, VRayLightMtl: `color`, `multiplier`, `texmap`, `texmap_on`, `opacity_texmap`, `opacity_texmap_on`; and does the FBX exporter write a Physical emission that Blender reads back? Is 477.464 × multiplier a sensible luminance for a light material? | Otherwise the object reaches Blender dark instead of without a material: no worse than before. | `lightToPhysical` |
| 36 | 1.10: do `createInstance (classOf m)` and the comparison of the two maps' properties give the settings of a Color Correction that are off their default? Is *monochrome* `rewireMode` 1, or `rewireR/G/B` 8? | The line *its settings:* under a map left out. Empty when it fails. | `mapSettings` |
| 37 | 1.10: where does `getSaveFileName` open when the folder of its `filename:` does not exist? An export was once written in the last folder used, another project's. The tool now checks the folder (`doesDirectoryExist`, else `getDirectories`) and falls back on 3ds Max's export folder: does that open where it says? | The reason for the *Export folder…* setting and for the check of `maxFilePath`. | `exportPaths`, `dirExists` |
| 38 | 1.10, the panel: the two buttons and the label added under *More options* of EXPORT (`Export folder…`, `Scene folder`, the folder in use), dialog 346 px high when unfolded: anything cut or overlapping? Does `getSavePath` take `initialDir:`? | Cosmetic. | UI block, `showDir` |

---

## Design decisions (do not undo without a reason)

### Replaced wherever used, with a question first

`replaceInstances` swaps every reference to the Physical, so objects outside
the selection that share it get the VRayMtl too, as do Multi/Sub-Object slots
and Material Editor slots. That is what keeps a shared material shared. The
alternative (assign only on the selection) would split one material in two and
would need to duplicate Multi/Sub-Object materials. Instead the tool counts the
outside users and asks before converting.

### Maps are reused, not copied

The VRayMtl points at the very same map nodes, and the scene does not grow
duplicate maps. Two kinds are rebuilt: Normal Bumps (as VRayNormalMap) and,
since 1.1, Bitmaps (as VRayBitmap), once per material since 1.3 (see below). A
shared map is never modified in place.

### Roughness convention: follow the Physical, convert values, never maps

Physical has an Inv toggle per roughness; V-Ray has one *Use roughness* switch
for reflection, refraction, coat and sheen. The VRayMtl takes the reflection
convention. Scalar values that use the other convention are converted
(`1 - v`); maps cannot be inverted without adding nodes, so a map in the other
convention gets a warning instead. The untouched V-Ray glossiness defaults are
flipped too when *Use roughness* is on, so they keep meaning "smooth".

### PBR reflection on by default

With Fresnel on, a white reflection and an IOR around 1.5 is what a Principled
BSDF means. A reflection colour below white (an imported reflectivity of 0.5,
say) halves the reflections of every material. The option can be turned off
for hand-made Physicals with a tinted reflection.

### Weights on mapped channels: black swatch + map amount

A V-Ray map amount blends the map with the colour swatch. With a black swatch,
amount = weight × 100 gives map × weight, which is what a Physical weight does
to its map. Used for base weight, reflectivity, transparency and sheen. Not
applied when the map is switched off in the Physical (the swatch must then
carry colour × weight).

### Transparency weight 0 means opaque

A Physical with a transparency colour map but weight 0 renders opaque. The
refraction branch only runs on weight > 0 or a transparency weight map.

### Linear reload is cautious (Bitmaps that stay Bitmaps)

Since 1.3 this only applies to data Bitmaps a converted material still uses
as Bitmaps: VRayBitmap option off, or a Bitmap inside a map reused as it is
(Output, Mix, a kept Normal Bump). Only bitmaps found in data slots are
reloaded; one that is also in a colour slot of the run, or used by a
material, a modifier or an object in the scene outside the run, is left as it
is. `linearize` checks what Max gave back (`bm.colorSpace` / `bm.gamma`) when
the bitmap exposes it, and logs "not verifiable" otherwise. Known limit: a
bitmap also used as the environment map is not detected.

Reloading writes the resolved absolute path back into the Bitmap node; the log
says so when the path changed.

### Per material: VRayBitmaps, VRayNormalMaps, randomizer (1.3)

Rule given by victor.oli after the first test: the VRayBitmaps of one material
share one VRayUVWRandomizer; two materials never share one. All maps of a
material must move together (colour and normal map misaligned would show at
once), but each material is tuned on its own. So everything built for a
material is its own: a Bitmap used by two materials gives one VRayBitmap in
each, on each material's randomizer; a Normal Bump used by two materials gives
two VRayNormalMaps. The randomizer is plugged through `mapSource`, the way
Chaos staff showed on their forum, and created with V-Ray's defaults, which the
log prints once: if they randomize, unwrapped textures (one UV layout per
asset, the usual Blender case) end up misplaced — the log says to check.

### Maps are plugged, never swapped in place (1.3)

1.1 and 1.2 swapped Bitmaps and Normal Bumps with `replaceInstances`. It kept
sharing, but `replaceInstances` also rewires the Slate view nodes: every map
ended up shown twice, once wired to the material and once cut off (test of
1.2). Since 1.3 the new maps are plugged straight into the maps built for the
material (the VRayMtl, its VRayNormalMaps) with `setSubTexmap`, and the old
Bitmaps / Normal Bumps are left as they are — which also means a map shared
with something outside the run is never touched. A Bitmap inside a map reused
as it is (Output, Mix, a kept Normal Bump) stays a Bitmap: modifying that map
would modify it for everyone who shares it.

The old maps' nodes are then removed from the Slate views (`sme.GetView`,
`GetNodeByRef`, `SetSelectedNodes`, `DeleteSelection`), but only for maps whose
every owner found is an old Physical of the run. A map with no owner found
(environment…), or used by anything else — a converted VRayMtl, a material in
a sample slot, a modifier — keeps its node. REPORT builds throw-away materials;
at the end of a REPORT their maps are unplugged, so they never count as users.

Transfer function: *none* for data maps, *sRGB* for colour maps since 1.5
(1.1 to 1.4 used *from 3ds Max*, letting Max's colour management decide per
file; after testing, victor.oli wants *sRGB* set explicitly on the diffuse, which
is what 8-bit and 16-bit textures are written in). Floating-point files (`.exr`,
`.hdr`, `.pfm`) are already linear and get *none*. With *Data maps in linear*
off, a data map gets *from 3ds Max*. A new VRayBitmap is not trusted to have a
sensible default: older VRayHDRI defaulted to inverse gamma 1.0, made for HDR
environments. RGB primaries: *Raw* for data maps (Chaos
recommends transfer function none + Raw for bump, normal, displacement and
roughness), *sRGB* for colour maps since 1.6. Until 1.5 colour maps were left
on *Default*, which converts nothing unless a file name carries a colour space
tag (Chaos forum): in an ACEScg rendering space, an sRGB texture was then read
as if it were ACEScg, colours over-saturated. With *sRGB*, V-Ray converts the
texture to whatever space it renders in, and does nothing when that space is
sRGB. Floating-point colour maps keep *Default* (their primaries are not known)
and are warned about. V-Ray's own default for a new VRayBitmap is *Auto* +
*Default*, which leaves both choices to V-Ray's automatic detection; the tool
states them explicitly instead, so the result does not depend on that
detection. Values are copied, not controllers: animated tiling or output is
not carried over.

### Normal maps: flip green by default (1.1)

V-Ray for 3ds Max reads normal maps as DirectX (Y-), to match 3ds Max's own
Normal Bump; other V-Ray integrations read OpenGL. Chaos staff confirmed it in
March 2026 and decided to keep it that way. Blender writes OpenGL (Y+), so
Blender normal maps need their green flipped. For a Normal Bump, a flip already
set is kept (OR, not XOR: Normal Bump and VRayNormalMap read the same way, so a
Normal Bump that was right stays right). The settings key was renamed so an old
saved *off* does not override the new default.

### The button reads the file at every click (1.2)

The first launchers (all four tools until 1.2) called the function already in
memory when the tool had been loaded once in the session, and only read the
file after a restart. So a `git pull` did not reach the button until 3ds Max
was restarted — most likely why the first 1.1 test showed no VRayBitmap. The
phys2vray macro now always runs `fileIn` on the file, and only falls back to
the function in memory (with a message) when the file is gone.

### Old Normal Bumps left in the Slate view (1.2, replaced in 1.3)

1.1 left the Normal Bump cut off in the Slate view; 1.2 swapped it with
`replaceInstances`, which showed the VRayNormalMap twice instead. 1.3 removes
the old node from the views (see *Maps are plugged, never swapped in place*).

### V-Ray → Physical: the export never touches the scene (1.4)

The need: export an asset to Blender with its textures, the scene
staying in V-Ray. EXPORT does not swap materials in the scene: it assigns
throw-away materials to the selected **objects** (`o.material = …`), exports,
and gives every object its own material back — the material tree, the
Material Editor and the Slate views are never touched, and it runs under
`undo off`, so nothing lands in the undo stack. The restore runs whatever
happens before it (conversion error, exporter error, export interrupted), and
the throw-away materials then let go of the scene's maps so they never count
as users later. A Multi/Sub-Object is copied with its VRayMtl converted; the
original is untouched. CONVERT IN SCENE is the forward way mirrored:
`replaceInstances`, one undo, old maps' Slate nodes removed when dead.

The V-Ray maps are never modified, in both modes: Bitmaps are reused,
VRayBitmaps get a new Bitmap, VRayNormalMaps a new Normal Bump, a Normal Bump
holding VRayBitmaps a new Normal Bump. The cache is keyed on the map **and**
its reading (data or colour), so a VRayBitmap used as both gives two Bitmaps.

Choices made for Blender rather than for the Max render:
- a reflection glossiness **value** is turned into a roughness (Inv off), what
  every exporter reads; only a glossiness **map** keeps Inv on, with a warning,
  since an exporter may drop the flag;
- a wrapper map holding one texture (Output, Color Correction, Triplanar…) is
  replaced by that texture by default, because FBX and glTF only carry plain
  bitmaps — the log names what is lost;
- a container material FBX does not know (VRay2SidedMtl, VRayBlendMtl…) is
  exported as its first sub-material;
- the green flip is not changed: Blender reads the file, not the flag. A map V-Ray
  reads with the flip is an OpenGL file, fine for Blender; one read without the
  flip is DirectX, and only a warning can help (fixing it means rewriting the
  image).

### .vrscene for V-Ray for Blender (1.7)

Once V-Ray was installed in Blender, the need became: hand the assets
over with their V-Ray materials. V-Ray for Blender imports a `.vrscene` as
Blender objects with editable V-Ray materials (*Native Objects*, Chaos docs),
so nothing is converted: the file is V-Ray's own export
(`vrayExportVRScene`, documented on Chaos' MAXScript page), written after every
object got its own material back — and not at all if one did not. Options set:
`exportSelectionOnly:true`; `exportView:false` (an asset, not a shot);
`exportLights` only when lights are selected; `exportSettings:true`, because
the scene units travel with the render settings; `stripPaths:false`, the
collective's machines see the same drive. Chaos: the exporter takes its
settings from V-Ray GPU, which must be the production renderer — warned
otherwise, not changed. Off by default until the import is tested
(questions 22 to 25).

### The viewport redraw is put back after a run (1.7.1)

First test of 1.7 (FBX + `.vrscene` of three objects): the files were written,
but the viewports stayed frozen afterwards, `isSceneRedrawDisabled()` true.
The tool switches the redraw off and on once around a run; one of the
exporters switched it off once more and left it so. Since 1.7.1 a run notes
whether the redraw was on before it and, if it is still off at the end,
switches it back on — in a loop bounded to 50 steps, never an open `while` —
and warns. A redraw already off before the run is left off. The selection the
export started with is put back if it changed (it was found empty after the
same test; whether the export or a click emptied it is not settled). Every
file written logs how long it took, and the status line the total.

### Physical Materials written as VRayMtl in the `.vrscene` (1.7.2)

Test of 1.7.1 on a production scene: V-Ray's `.vrscene` exporter logs *Unsupported
material* for every Physical Material and leaves it out, so those objects came
without their material. Since 1.7.2 the `.vrscene` export does what the FBX one
does the other way: the objects get, for the export only, a VRayMtl built by
the forward converter (`convertMaterial`, same options as CONVERT TO V-RAY, so
the same VRayBitmaps, randomizer and normal maps), then their own material
back. A Multi/Sub-Object holding a Physical is rebuilt slot by slot, another
container (VRayBlendMtl, VRay2SidedMtl…) copied with the Physical swapped.
Nothing of the scene is modified: the forward converter only reads the
Physical and plugs new maps into the new VRayMtl; the in-place linear reload
(`linearFallback`) and the Slate clean-up are not run — so a data map that
stays a Bitmap keeps the scene's colour space, and the log counts them. The
temporary materials let go of the scene's maps afterwards — only the ones
built in that run, since `builtMaps` of an earlier CONVERT are in use in the
scene, and only when every object got its own material back (one still
carrying a temporary material would be left empty).

Found in review, true of the FBX / glTF export since 1.4 as well: with
*Propagate Materials to Instances* on (`instanceMgr.autoMtlPropagation`), an
`o.material = …` also reaches every instance of the object, and the restore
would then put one object's material on another. EXPORT switches it off for
the run and puts it back after, whatever happens.

### Instances kept, cameras said, view on demand (1.8)

Animation pilot (2026-10-30): a set exported with EXPORT SELECTION came into
Blender with no instance at all — 77 linked objects, 77 meshes, some at 750 k
vertices each. The FBX exporter's *Preserve Instances* was off. 1.8 sets it from
an option (on by default) and puts the exporter's own value back, like *Embed
Media*. Kept as an option rather than forced: if an instance with its own
modifiers on top comes out wrong in Blender, it can be switched off.

The same pilot found that FBX turns a VRayPhysicalCamera and the V-Ray lights
into empties (standard and Physical cameras are not warned about: FBX carries
them as cameras), and that the camera is best rebuilt in Blender from the
`.vrscene`. The log now says it when cameras or V-Ray lights go out without a
`.vrscene`. The `.vrscene` keeps `exportView:false` for an asset (decision of
1.7) and writes the view only when the active viewport looks through a selected
camera: selecting the camera and looking through it is the explicit request,
nothing else changes. `.vrscene` stays off by default: the box is remembered in
the `.ini`, so a user who ticks it keeps it, and the formal import test of 1.7
has still not been run.

### Two tabs, rare settings folded (1.9)

2026-11-30: the panel showed 15 settings and 4
buttons at once, and EXPORT SELECTION is the button used most. Now two tabs,
**EXPORT** (first, the default) and **CONVERT**. The first draft called them
Import / Export: *Import* was misleading, that part imports nothing, it
converts the materials of objects already in the scene. So the split is by what
happens to the scene: EXPORT writes files and leaves it alone, CONVERT changes
it. The two conversions got symmetric names, **PHYSICAL -> V-RAY** and
**V-RAY -> PHYSICAL**. REPORT and every conversion setting are under *More
options*: they stay on their defaults for a Blender FBX.

How it is built, and why: **all the controls stay in the one rollout, under the
names of 1.8**, so the conversion code reads them as before (the token stream
of that code, comments and strings aside, is identical to 1.8). Every control
has a fixed `pos:`; a tab sets `.visible` on its controls, *More options* only
makes the dialog taller (`rollout.height`), and nothing is moved but the status
line and the *More options* button. A hidden control is also disabled
(MAXScript reference), so `showTab` says again what is enabled. A folded
setting that is off its default is counted on the button: a rare setting must
not be forgotten because it is out of sight. `Plug the texture found inside
other maps` sits on the EXPORT tab and is read by V-RAY -> PHYSICAL too.

Defaults: `.vrscene` is now ticked — this **reverses the decision of 1.8**
(the formal import test is still not run, but FBX + `.vrscene` is our rule and
has carried the 61 assets of a production) — and glTF is unticked. Both under new `.ini`
keys (`WriteVrscene`, `WriteGlb`), like `FlipGreenOpenGL` in 1.1, so a box
remembered by an older version does not override them.

`aioli_phys2vray_tab` (global, 1 or 2) lets a caller choose the tab before it
opens the window; it is read once and cleared. fbx2vray sets it to 2.

### EXPORT checked before it writes, its log kept, its counts explained (1.10)

From the logs of four real exports (22 to 377 objects, 12 to 59 VRayMtl). What
they showed, and what was decided:

- **The renderer is asked about, not changed.** One export ran with Arnold as
  the production renderer: the FBX was written, the `.vrscene` was not, and one
  line at the end of a long log said so. The tool now asks before the file
  dialog. It does not switch the renderer: no tool of this repo writes to the
  render settings. The answer *export anyway* keeps the `.vrscene` box as it
  is (V-Ray is left to try), so a renderer the tool does not recognise as
  V-Ray cannot cost a `.vrscene`.
- **No space in an export name.** Most exports were named with
  spaces, and the scripts reading them had to copy them under another name.
  Spaces become `_` after the dialog; nothing else is touched (accents stay).
  Since the dialog asked about the name as typed, the tool asks again when
  files of the new name exist.
- **The folder.** The dialog opens in the folder of the `.max` file, as before,
  unless an *Export folder* is set under More options (stored in the `.ini`,
  so per machine: the repo assumes no location). The folder is checked first:
  see question 37.
- **The log is a file.** `<name> LOG.txt`, next to the files; the Listener
  still gets everything but the list of objects. The space in that name is on
  purpose: it is the name our library's import already looks for. Every line
  that needs attention still starts with `!`, as before, so a reader of the
  older logs reads this one.
- **Warnings by kind.** A log of 66 warnings held 13 times the same sentence
  about a Color Correction and 12 times the same one about a normal map.
  `warn` takes a `kind:` label; the summary gives one line per kind with its
  count and the materials. The summary lines do not start with `!`: they
  repeat, they do not add.
- **Counts explained.** "33 objects selected, 31 given their own material
  back" and "59 VRayMtl, 58 converted" left the reader looking for the
  missing ones. The log now names the objects that got no temporary material
  and the VRayMtl behind the first sub-material of a container.
- **The objects.** One line per exported object in the log file (class,
  vertices, faces, size, material, shared base object). An export carried
  five models already exported from another scene under other names, and
  three scaled copies; they were found by comparing vertex counts and sizes
  after the import. The list lets that be done before.

Conversion to Physical, same source:

- **Normal maps: the file name is read, nothing is concluded against it.**
  1.4 to 1.9.1 said "read without green flip, so its file is DirectX". Three
  files named `…_NormalGL.png` were read without flip in one scene: the
  sentence was wrong, the scene's setting was. Now three cases: the name
  agrees (said plainly), the name says nothing (the direction is "what the
  scene's setting implies"), the name disagrees (said, to check in 3ds Max,
  no conclusion). The flip itself is still not changed, for the reason given
  in 1.4.
- **A flat colour map goes to the swatch** (VRayColor, Color Map without a
  texture), blended with the swatch by the map amount, as V-Ray does. Only in
  the diffuse and the fog, where it was met; elsewhere the old warning stays.
  Its gamma is not applied, and warned about (question 34).
- **VRayLightMtl** becomes a Physical that only emits (question 35). Before,
  it was exported as it is and the object reached Blender without a material.
- **A VRayBitmap without a file plugs nothing.** It used to give an empty
  Bitmap in the slot, which reads as black. `exportMap` can now return
  `undefined`, and a Normal Bump left with no map at all is not plugged.
- **`.tx`**: neither 3ds Max's Bitmap, FBX nor Blender read it. An image of the
  same name next to it is used when there is one (the `.vrscene` keeps the
  `.tx`, which V-Ray reads); otherwise one warning says the texture is missing
  from the FBX, instead of "not read as linear: could not be opened".
- **Refraction under 1 % is none.** A swatch of 0.9 / 255 was written as a
  transparency of 0.003, which Blender then read as an alpha.
- **Unlocked IOR: the refraction one on a mostly transparent material** (map
  on, or refraction above 50 %). A glass with a reflection IOR of 2.2 and a
  refraction IOR of 1.517 was exported with 2.2. Elsewhere the reflection IOR
  is kept, as before.
- **A fog map on a material that does not refract** is left out with a plain
  line (it colours nothing), unless the translucency is on.
- **What a map left out did** is printed: its properties that differ from a
  new map of the same class (question 36).
- **File name against channel**: only clear contradictions are warned (see the
  README). The last word of the name that says something wins, so
  `Metal_coated_100_Roughness` is a roughness file.

Not done, on purpose: the map amount is still not carried (FBX and glTF have
nowhere to put it; the `.vrscene` keeps it); anisotropy is still not converted
(same reason); the view is still not written for a camera that is selected
but not the active view (it would mean changing the view).

### No `return` inside `try`

MaxScript implements `return` with an exception, which a surrounding `try` can
swallow. The code uses if/else instead. Keep it that way.

### Emission ratio

Self-illumination multiplier = emission weight × luminance (cd/m²) / 477.464.
477.464 ≈ 1500 / π is the factor Lecchi's V-Ray → Physical converter uses
(`emit_luminance = selfIllumination_multiplier * 477.464`), applied in reverse.

---

## Ideas, not done

- Standard materials (older FBX imports) could get the same treatment.
- Glossiness ↔ roughness map inversion through an Output map, instead of a
  warning, if the import turns out to need it often.
- An option to assign on the selection only, duplicating shared materials.
- Reverse way: Corona materials (CoronaPhysicalMtl, CoronaBitmap) — asked for
  later, VRayMtl only for now. Flipping the green of DirectX normal maps by
  writing a new image for the export. A REPORT for the reverse way.
- EXPORT: textures next to the FBX instead of embedded, for a large scene (one
  export weighed 1.4 GB, with 50 MB images twice; the `.vrscene` cites the
  paths anyway). A unique mark on maps that share a 3ds Max name in the log
  (`Map #…` met twice for two different maps). Simple Color Corrections
  carried as a colour multiplier.
