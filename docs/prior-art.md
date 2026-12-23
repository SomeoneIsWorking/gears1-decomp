# Prior art

Other work on this exact image (title `4D5307D5`, retail disc for the USA and Europe, media `76E9DF5B`,
`config/images.toml`), with its licence, whether its addresses fit, and what is taken from it.

| project | kind | licence | fits our image | what we take |
|---|---|---|---|---|
| [GearsRecomp](https://github.com/Jauidev/GearsRecomp) | static recompilation to Android and PC, playable | GPL-3.0 | yes: image base, size `0xCE0000`, code base `0x82170000`, and media id are ours, and its function table holds our addresses | names of Direct3D functions, as leads (below); no code or text |
| [Xenia Canary game patches](https://github.com/xenia-canary/game-patches), `4D5307D5 - Gears of War.patch.toml` | memory patches (60 FPS, tiling, texture streaming, field of view) | none | yes: `0x8223E7B8`, `0x824A4D7C`, `0x8237F304` and `0x8245D088` hold what it says | facts. It names `GUseTilingCode` `0x82BB6BBB` and `GTilingMode` `0x82BB6B53`. Its `(TU5)` and `(Japan)` files are for other images |
| [jeff](https://github.com/rjkiv/jeff) | decomp-toolkit fork for Xbox 360 | Apache-2.0 | splits it (README) | the tool |
| [XenonRecomp](https://github.com/hedge-dev/XenonRecomp), [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk) | general Xbox 360 recompilers | MIT; BSD-3-Clause text | not about one title | nothing |

Not found (searched 13 October and 23 December 2026: GitHub repositories and code, decomp.dev): a decompilation of any
Gears of War, a public symbol map, or a Ghidra or IDA database. Recompilations of Gears 2, 3 and Judgment exist and are
other images. Leaked Unreal Engine 3 or Gears source, and anything built on it, is not consulted.

## Leads for Direct3D names

GearsRecomp found these by comparing call patterns with another title's library and marks most of them "check it". Its
names for the draws, setters, `Resolve`, `Release` and `Swap` agree with what we had measured ourselves, and those are in
our map. The rest wait here until read:

| address | its name | its evidence |
|---|---|---|
| `0x8221F978`, `0x8221FA08` | `LockTextureRectArray`, `LockTextureRect` | none given |
| `0x822212D8` | `KickOff` | calls, 0.83 |
| `0x82222710`, `0x82222AC8` | `CreatePixelShader`, `CreateVertexShader` | read by hand; likeness 0.83 |
| `0x822229D0` | `InitVertexShader` | called by the one above |
| `0x82228458` | `DirtyAllState` | calls, 0.84 |
| `0x8222AB30` | `SetScissorRect` | calls, 0.75 |
| `0x8222AE20` | `SetStreamSource` | calls, 0.97 |
| `0x8222AFD8` | `SetIndices` | calls, 1.0 |
| `0x8222B068`, `0x8222B398` | `SetRenderTarget`, `SetDepthStencilSurface` | calls, 0.89 and 0.87 |
| `0x8222C5C0` | `ClearRectangle` | calls, 0.73 |
| `0x8222E4C8`, `0x8222E758` | `LockResource`, `UnlockResource` | calls, 0.90 and 0.92 |
| `0x8222FD78` | `GpuHangHandler` | fits: `D3D_GpuWaitPoll` calls it after 5000 ticks |
| `0x82234D70` | `BindVertexShader` | read by hand |
| `0x82236370`, `0x822364F8`, `0x822369F0` | `SetPredication`, `BeginTiling`, `EndTiling` | calls, 0.74 to 0.85 |
| `0x82237E10`, `0x8223A0E0`, `0x8223A348` | `InitEngines`, `InitDisplayMode`, `InitDisplay` | calls, 0.76 to 0.91 |
| `0x8223B7D0` | `PresentWorker` | calls, 0.89 |
| `0x82612898` | `XMemFree` | read by hand |
| `0x827A8130` | `QueryPerformanceFrequency` | none given |
