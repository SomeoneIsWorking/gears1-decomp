# Direct3D

The XDK's Direct3D library is linked into `.text`, about `0x82214000` to `0x8223F000`. Offsets are in
`config/layouts/gears1.txt`.

| Function | What it does |
|---|---|
| `D3DDevice_SetTexture` `0x82220858` | Binds a texture; copies its six-dword fetch descriptor into the register shadow at device `+0x400`. |
| `D3DDevice_SetVertexShaderConstantFN` `0x82222350` | Copies `r6` vec4s from unaligned `r5` to device `r3 + (r4 + 0x70) * 16`, then ORs the 64-bit mask `r7` into device `+0`. |
| `D3DDevice_SetPixelShaderConstantFN` `0x82222460` | The same copy at register base `0x170`. |
| `D3DDevice_SetPixelShader` `0x82222808` | Stores the shader at device `+0x3080`; patch header at shader `+0x28`. Marks dirty bits 52 and 49, for a null shader too. |
| `D3DDevice_SetVertexShader` `0x82222B98` | Stores the shader at device `+0x3084`; patch header at shader `+0x368`. Marks dirty bit 51 and clears the vertex-mode bit at `+0x2A3A`. |
| `D3DDevice_SetColorWriteGamma` `0x82229B28` | Gamma (sRGB) on colour write: stores the request at `+0x2DEC`, switches the colour target's format between the pairs 2/10 and 3/12, and marks dirty bit 37 of `+0x18`. |
| `D3DDevice_BeginVertices` `0x8222CFF8` | Draw of vertices the caller then writes into the command stream. |
| `D3DDevice_BeginIndexedVertices` `0x8222D4F8` | The same with indices. |
| `D3DDevice_DrawVertices` `0x8222DA48` | Draw from the bound streams, automatic indices. |
| `D3DDevice_DrawIndexedVertices` `0x8222DE50` | Draw from the bound streams and index buffer. |
| `D3DResource_AddRef` `0x8222E868`, `D3DResource_Release` `0x8222E8E0` | Reference counts, below. |
| `D3DResource_Destroy` `0x82214C70` | Frees the data through `XPhysicalFree` or `VirtualFree`, chosen by a flag on the resource, and does so with a null pointer when the data was never filled in. |
| `D3D_FlushShaderState` `0x822346A8` | Emits the ordered sequencer loads (`IM_LOAD`) of the bound shaders; may roll the command storage. |
| `D3D_RollCommandStorage` `0x82221980` | Closes the current piece of command storage and starts the next. |
| `D3DDevice_Resolve` `0x82235528` | Copies a render target out of EDRAM. Flag bits 0-2 choose the source: colour target 0-3, or 4 for depth. |
| `D3D_ReplayCommandList` `0x8223B200` | Walks a recorded command list of records tagged `0x80000000` to `0x85000000`; the case at `0x8223B2AC` is tag `0x84000000`. It is Direct3D's own code, not the game's. |
| `D3D_RetrainEDRAM` `0x8223E3E0` | Calls `VdRetrainEDRAM` and submits what it asks for; from device creation and from the swap. |
| `D3DDevice_Swap` `0x8223E860` | Presents; the only caller of `VdSwap`. |
| `D3D_GpuWaitPoll` `0x8222F460` | One turn of every wait on the GPU, below. |

`Rhi_ResetDeviceState` `0x82487510` is the engine's, not Direct3D's: it clears the 16 vertex-stream slots at device
`+0x2F9C` and the strides at `+0x2FE0`. `g_VdGlobalDevice` `0x82000868` is the kernel's `VdGlobalDevice` import slot,
through which the graphics interrupt finds the device; the device's worker events are at `+0x2BDC`, `0x38` bytes each.

## Resources

`+0x0` flags, whose low four bits are the type; `+0x4` the reference count; `+0x18` a linked resource. When a resource
of type 4 with flag `0x40000000` gains its first reference, `D3DResource_AddRef` calls itself on the linked one
(`0x8222E8C0`); the port has run that call in the real image and seen it.

A texture holds a six-dword Xenos fetch descriptor. An index buffer's flags carry 32-bit indices in bit 31 and the
endian swap in bits 29-30. The GPU address of a vertex buffer is
`(address & 0x1FFFFFFF) + ((((address >> 20) & 0xFFF) + 0x200) & 0x1000)`.

## Waiting for the GPU

The caller keeps a small state on its stack (`GpuWaitState`). Each poll spins four rounds of hint instructions, leaves at once when bit 1 of device
`+0x2A39` is set, notes the tick when the GPU's progress word (through device `+0x2A10`) has moved, and gives up to the
hang handler at `0x8222FD78` after 5000 ticks without progress. While the calling thread is the one at device `+0x2A08`
(`GetCurrentThreadId`) and `+0x2A70` is not zero, the time limit is refreshed.

## Shader containers

The big-endian magic is `0x102A11tt`, `tt` 0 for pixel and 1 for vertex. `+0x04` is the header size, `+0x10` points to
the D3D metadata, and `+0x18` to the shader information, whose first two words are the byte sizes of the constant block
and of the Xenos microcode. After the header come the constants, then the microcode, a multiple of 12 bytes.

The disc's packages hold 425 distinct microcode payloads. Vertex fetch strides are patched into the bound copy, so the
packaged bytes are templates; what the GPU runs is known only from the `IM_LOAD` or `IM_LOAD_IMMEDIATE` packet.

## Presenting

`0x8223E7B8` (`li r10, 2`, in the function at `0x8223E6D8`) is the present interval: two refreshes, 30 frames a second.
`0x824A4D7C` (`li r10, 0x2D0`) is the back buffer's height.
