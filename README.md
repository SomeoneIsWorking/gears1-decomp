# Gears of War decomp

Reverse engineering of **Gears of War** for the Xbox 360 (2006): the retail disc's `default.xex`. It holds the pinned
image, a symbol map and structure layouts from our own work, and notes on how the game does things. The image splits
into assembly and object files that equal it byte for byte; no source is matched yet.

The PC port [gears1](https://github.com/SomeoneIsWorking/gears1) uses this repository as a submodule.

## Bring your own copy of the game

No game file, and nothing made from one, is in this repository. Take `default.xex` from your own disc.

## Progress

Counted by re-harness's `tools/decomp_progress.py` over the split: C is functions written in matched C, by count and by code bytes; named is functions the symbol map names; noted is functions a doc under `docs/` describes.

<!-- progress -->
| image | functions | C | C (bytes) | named | noted |
|---|---:|---:|---:|---:|---:|
| gears1 | 30804 | 0.0 % | 0.0 % | 0.1 % | 0.3 % |
| **all** | **30804** | **0.0 %** | **0.0 %** | **0.1 %** | **0.3 %** |

As of 2026-12-23.
<!-- /progress -->

## Splitting

1. Get [jeff](https://github.com/rjkiv/jeff/releases/tag/v0.5.2) 0.5.2, the Xbox 360 fork of decomp-toolkit.
2. Get [re-harness](https://github.com/SomeoneIsWorking/re-harness), which holds the tool that runs it.
3. From this repository's root:

```
python3 <re-harness>/tools/xex_split.py . <default.xex> --jeff <jeff>
```

It refuses any other `default.xex`, gives jeff the names from the symbol map, writes the assembly to `asm/gears1/` and
the object files to `build/xex/out/obj/` (both ignored by git), and then compares every code word and every object byte
with the image. Only relocated fields and the import table, which a loader fills in, may differ.

## Layout

| path | what |
|---|---|
| `config/images.toml` | the image: size, SHA-256, sections |
| `config/symbols/gears1.txt` | the symbol map (`Name = 0xADDR; // type:func`) |
| `config/layouts/gears1.txt` | structures and their field offsets |
| `docs/notes/` | the image, Direct3D, engine objects, audio and system, Act 1 |
| `docs/re-frontier.md` | what is read and what comes next |
| `docs/prior-art.md` | other work on this image |
| `docs/our-names.md` | where the port still uses other names |

## Licence

MIT (`LICENSE`), for this repository's own files only. Gears of War is © Epic Games and Microsoft; nothing of it is
distributed here.

Built with AI assistance (Claude and other LLMs).
