# The image: how an address maps to the file

`default.xex` holds one encrypted, LZX-compressed PowerPC PE image. Decompressed, it is `0xCE0000` bytes for load
address `0x82000000`, entry `0x82612BF0`, linked 14 October 2006 against XDK 2.0.3529 (`D3D9LTCG`, `XAUDLTCG`:
Direct3D and XAudio are linked in and were optimised together with the game).

**Every section sits at image base + its `VirtualAddress`.** The compressed image is already laid out that way, so a
loader copies it flat and does not move sections. `.text` therefore starts at `0x82170000`. Its `PointerToRawData`
(`0x16B200`, `0x4E00` lower) describes the linker's file, which is not what the XEX holds: placing sections by those raw
offsets, or moving the flat image's sections again "from raw to virtual", shifts everything from `.text` on by `0x4E00`
and shows plausible but wrong functions.

Evidence: `.pdata` lists 25,239 function starts, 23,747 of which hold a usual prologue (`mflr r12` or `stwu r1`) at the
address read this way and 974 when read by raw offset; `D3DResource_AddRef` `0x8222E868` reads `7D8802A6` (`mflr r12`),
as it does in the running title.

Addresses taken before the `0x4E00` shift was understood were checked again here: every name in
`config/symbols/gears1.txt` typed `func` starts a function of the split.

The compiler's exception tables lie among the code: 768 functions with C++ and 64 with C exception handlers each have
two data words in `.text` just before them. `.embsec0` to `.embsec6` are seven code sections the linker all called
`.embsec_`; `BINK*` is the Bink video library.

The import table names 236 imports from `xam.xex` and `xboxkrnl.exe`: 226 functions, each with a thunk in `.text` from
`0x82AC61C4`, and ten variables such as `VdGlobalDevice` (`0x82000868`).

## Compiler helpers

Functions save registers through shared entry ladders: `__savegprlr` `0x828D27E0` and `__restgprlr` `0x828D2830` (one
instruction per register from r14), `__savefpr` `0x828D4200`, `__restfpr` `0x828D424C`, `__savevmx` `0x828D7860` and
`__restvmx` `0x828D7AF8` (two instructions per register, v14-v31 and v64-v127, up to `0x828D7D90`). A tool that takes
them for functions that do not return loses the body of every caller.
