# RE frontier

The ordered chain of what is read from the binary and what must come next, tracked with re-harness's
`tools/re_frontier.py` from this root. What the port can do is in its own `docs/project-state.md`.

## image

### identity — Exact image and its layout
- status: re-verified
- deps:
- evidence: tools of re-harness compare every byte of the split with the pinned default.xex; .pdata prologues; docs/notes/image.md
- where: config/images.toml; docs/notes/image.md
- gap:
- notes: Other revisions (Title Update 5, the Japanese disc) are other images; nothing here applies to them.

### split — Function boundaries and relocations
- status: re-partial
- deps: identity
- evidence: jeff 0.5.2 finds 30,800 functions; 25,239 of them are given by .pdata
- where: config/symbols/gears1.txt; asm/ (made locally)
- gap: One object file per section. The boundaries between the game's source files are not known, so nothing can be compiled and matched yet.
- notes: The compiler is the XDK's (2.0.3529), with link-time code generation in Direct3D and XAudio.

## direct3d

### d3d-draws — State setters, draws, resources and the resolve
- status: re-partial
- deps: split
- evidence: docs/notes/d3d.md; the port ran D3DResource_AddRef and its nested call in the real image
- where: docs/notes/d3d.md; config/layouts/gears1.txt
- gap: Device creation, tiling and the command list format are not described. Direct3D's other functions are named only by community leads (docs/prior-art.md).
- notes:

### gpu-wait — Waiting for the GPU
- status: re-verified
- deps: d3d-draws
- evidence: read whole at 0x8222F460; docs/notes/d3d.md
- where: docs/notes/d3d.md
- gap:
- notes:

## system

### audio — The mixer's two threads and AudioMix
- status: re-partial
- deps: split
- evidence: 577 of 577 traced frames; the port's native AudioMix equalled the original body on 33 million live calls
- where: docs/notes/system.md
- gap: The driver object, the sources and how XMA packets reach them are not read.
- notes:

### content — Checkpoint saves
- status: re-partial
- deps: split
- evidence: XContentCreate 0x82611900 read; saves and Continue Campaign work in the port
- where: docs/notes/system.md
- gap: The save file's format is not read.
- notes:

## engine

### engine-objects — Local player, pawns, weapons, names and navigation
- status: re-partial
- deps: identity
- evidence: read live in sp_prison_p; docs/notes/engine.md
- where: docs/notes/engine.md; config/layouts/gears1.txt
- gap: Measured in one level. HUD ammunition, weapon +0x450 and +0x498 and two reach-spec classes are not understood. No class is named by its own name table entry yet.
- notes:

### map-change — The engine's own level load
- status: re-partial
- deps: engine-objects
- evidence: the calls at 0x821B4F0C..0x821B4F48 in the function at 0x821B4620
- where: docs/notes/engine.md
- gap: The step that commits the change is not identified. With it a scene could be asked for directly.
- notes:
