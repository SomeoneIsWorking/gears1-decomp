# Our names

No community symbol map with names of its own exists for this image, so the names in `config/symbols/gears1.txt` are
ours; the compiler's helpers carry the names jeff gives them. Names of Direct3D and XAPI functions follow the XDK's
public API. The port uses other names in these places until it takes its constants from the map:

| address | in the map | in the port | port file |
|---|---|---|---|
| `0x82000868` | `g_VdGlobalDevice` | `workerPoolGlobal` | `runtime/titles/gears1/gpu_diagnostics_profile.cpp` |
| `0x8222E868` | `D3DResource_AddRef` | `kGearsResourceLeafAddress`, `kResourceAddRef` | `tests/test_gears1_dynarec_boundary.cpp`, `tests/test_gears1_real_leaf.cpp` |
| `0x825F2D40` | `AudioMix` | `kAudioMixAddress` | `runtime/titles/gears1/audio_mix.h` |
| `0x82BED138` | `GEngine` | `kGEngineAddress` | `runtime/titles/gears1/guest_chain.h` |
| device `+0x2A08` | `D3DDevice.OwnerThreadId` | `kDeviceOwnerProcessorOffset` | `runtime/titles/gears1/gpu_ticket_wait_state.cpp` |

The last is more than another name: `KTHREAD + 0x14C`, which the port compares with it as a "processor", is the thread's
id. The comparison itself is the same.
