# Audio, threads, storage and the C runtime

## Audio

`AudioRenderDriverCallback` `0x825F3450` is what the title registers with the kernel; it loads the driver object from
`0x82BFAAAC` and goes to `AudioRenderDriverCallback_Run` `0x825EA7D8`. The mixing is done by a second thread, and each
frame is one round trip between the two:

1. the callback sets `g_AudioMixRequestEvent` `0x82BECC28` and waits for `g_AudioMixDoneEvent` `0x82BECC04` or the
   notification event `g_AudioStopEvent` `0x82BECC48`;
2. the mixer thread wakes, mixes, sets the done event, and waits for the next request.

577 of 577 traced frames went exactly so. The callback computes almost nothing: a slow mixer shows as a slow callback.

`AudioMix` `0x825F2D40`, called from `0x825F2948`, multiplies and adds vectors of four floats: 16 iterations of four
vectors, `0x400` bytes in and out. The vector unit's fused multiply-add rounds once and flushes denormal inputs to a
zero of the same sign; a native version must do both to match.

`AudioDriver_Create` `0x825E8FE0` reads the XMA context array's address from the device register at `0x7FEA1800` with a
byte-reversed load, keeps it at `0x82BECC58`, and goes on to make the driver object. A context is 64 bytes and is named by its index in that array.

## Threads

`WorkerThreadMain` `0x82941DF0` is the entry of a thread created in the function at `0x82941FC0`. The creator
duplicates the new handle (`DuplicateHandle` `0x8294F198`) and gives the duplicate to `XSetThreadProcessor`
`0x82613900`, so an affinity call can name a thread by a handle its creation never returned.
`GetCurrentThreadId` `0x827A7B08` returns `KTHREAD + 0x14C`.

## Memory

`VirtualFree` `0x82612658` and `XPhysicalFree` `0x82612758` pass their argument on unchecked, and freeing address 0 is
normal traffic (`D3DResource_Destroy`). Which heap owns an address follows from the address, not from the function
called.

## Saves

`XContentCreate` `0x82611900` adds the arguments `cacheSize` 0 and `contentSize` 0 and goes on to `XamContentCreateEx`,
whose overlapped block is the ninth argument, on the stack. The checkpoint loader needs `ERROR_IO_PENDING` back: told
"success", it takes it that there is nothing to load.

`SavePath_AppendUserName` `0x821B5DD8` writes the user's name after `save:\` with a buffer of four bytes, and relies on
`XamUserGetName` cutting the name short instead of failing.

`XLaunchNewImage` `0x827A9290` given a null path leaves the title for the dashboard.

## Time zone

`XapiGetTimeZoneInformation` `0x827A98D0` reads the console settings 1 to 7, four bytes each, into a Win32
`TIME_ZONE_INFORMATION`. The two names are four ASCII bytes that it widens itself; a shorter name is padded with zeros.

## Fatal errors

`_purecall` (`0x828D0790`) ends in `doexit` (`0x828D2FB8`), which calls `KeBugCheck(0)`; that call returns to
`doexit_BugCheckReturn` `0x828D30B0`. A stop with that return address has been a pure virtual call: look for `_purecall`
further up the stack.
