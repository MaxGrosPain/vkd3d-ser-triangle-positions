# Temporary vkd3d-proton patch for games that break with SER (NVIDIA, Linux)

I'm a Linux gamer, not a programmer. I just want to help the community because I dream of the day I can let Windows go for good. I did the testing. The patch, the analysis and the first draft of this page were made with my friend Claude.

I found the problem with 007 First Light and that's the only game I tested the patch with, but the patch is not made only for 007.

## How I got here

Over the holidays I compared Windows 11 and Linux on the same PC with the same settings, in games I wanted to play.

| 4K, average FPS, no frame generation | Windows 11 | Linux | Linux with SER |
|---|---|---|---|
| Gears of War: E-Day, DLSS Performance | 92 | 73 | black screen, crash |
| Gears of War: E-Day, native TSR | 45 | 38 | not tested |
| Black Myth: Wukong benchmark, RT Very High | 53 | 44 | 50 |

To see where the time goes in Wukong, I took Nsight captures on Windows and compared them with GPU profiles on Linux. A big part of the gap was in ray tracing. The game asks for SER (Shader Execution Reordering) and on my Linux setup the answer was "not supported" by default. There is already a dxvk-nvapi option to turn it on:

`DXVK_NVAPI_D3D12_NV_SHADER_EXTN=1`

Be careful with it, it does not work in every game. In Gears of War: E-Day it gave me a black screen and a GPU crash, so I keep it off for that game. That was without this patch, and this patch is not made to fix it.

Gears needs another change in vkd3d-proton. From what I saw, the game never tells NVAPI which slot it uses for these calls (it's u0, space1001). I have a small change for that and it gives the right results in my own test program, but I could not test it in the game, because Nexus (the launcher I use for Gears) refuses to start it with a modified vkd3d-proton. The game also has an anti-cheat, so please don't swap the DLLs there. I don't expect a performance gain anyway, because none of the 448 shaders I recorded before the crash calls SER. That list is not complete, so I can't be 100% sure.

Later I replayed one captured Wukong frame on both systems. It took 22.1 ms on Windows and 23.9 ms on Linux with SER.

I wanted to make SER turn on automatically, but there is already work on that in [dxvk-nvapi](https://github.com/jp7677/dxvk-nvapi/tree/d3d12-extras). Some games still break with SER and 007 First Light is one of them, so I made this temporary patch in case it helps.

## 007 First Light demo

With SER on and no patch, vkd3d-proton (f5210c14) logs "NVAPI opcode 99 not supported" and the game dies at startup. With the patch it starts and runs with path tracing.

| 4K, path tracing, DLSS Quality, frame generation x3 | Displayed FPS |
|---|---|
| Linux, patch, SER off | 132 |
| Linux, patch, SER on | 150 (+13%) |

That's one run each, same save, standing still, with a build that also counts the ray dispatches. In real rendered frames it's 44 and 50 FPS.

I also checked that SER was not just removing the path tracing. As far as I can tell it's still there: same 7 ray dispatches per frame, same resolutions, same overall lighting. The biggest dispatch takes 1.4 ms instead of 4.2 ms. I played about 10 minutes with SER on and saw no visual glitches.

## What the patch does

Opcode 99 asks for the triangle positions of a hit object. The older NVIDIA Vulkan extension for SER can't give them, but the newer EXT one can. When a shader needs them, the patch translates all the SER calls of that shader to the EXT extension. The other shaders are not changed.

There is no game name in the patch, so any game that uses opcode 99 goes through the same code. Games that don't use it, like Wukong, only need the option above. The patch does not turn SER on by itself.

There is one limit. Some SER calls only exist in the NVIDIA extension, for exemple building a hit by hand, Mega Geometry clusters, spheres and hair curves. If the same shader needs opcode 99 and one of those, it is still refused. I don't know any game that does this.

## Earlier work

- [jp7677](https://github.com/jp7677/dxil-spirv/pull/8) already has a workaround for this same game. It returns zeros so the game can start. They also looked at the EXT extension, but one NVIDIA call has no equivalent there (the limit above). My patch uses EXT only for the shaders that need opcode 99, so it returns the real positions. I did not compare the two in the game.
- Saancreed is the developper who wrote the SER support in dxil-spirv that this patch builds on ([vkd3d-proton #2420](https://github.com/HansKristian-Work/vkd3d-proton/issues/2420)).

I found no other public patch that returns the real positions (checked December 30, 2026).

## My setup

- RTX 5080 (400 W limit, memory overclocked), Ryzen 9 9950X3D, 64 GB DDR5-6000, LG C3 4K TV
- Linux: CachyOS, kernel 7.4.0-6, NVIDIA 621.73.07, a copy of proton-cachyos 11.0-20261204 with the patched DLLs
- Windows 11 Pro (Insider Preview), NVIDIA 621.47

## Not tested yet

Other games that use this call, 007 on Windows, a detailed side by side image comparaison, other GPUs, and sessions longer than 30 minutes.

This is not an official fix. The patch applies to vkd3d-proton f5210c14 and its dxil-spirv submodule, under the same licenses as those projects.
