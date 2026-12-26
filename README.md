# QXNative 0.2.5

QXNative is a Windows launcher and runtime for any supported Xbox title. This repository contains the launcher, engine, and build tools, no game files are included, please use your legally dumped files.

**Graphics cards:** made for cards with 4 GB to 8 GB of video memory.

## Performance

Measured on a laptop with a GeForce RTX 4060 (8 GB) at 1920x1080, DLSS Quality or Balanced, without counting generated frames:

| Scene | Frames per second |
| --- | --- |
| Driving and walking around | about 25 to 28, up to 30 |
| Big shootouts with many explosions | about 18 to 25, typically 22 |

**Expect the frame rate to drop in heavy shootouts and explosions.** Fire, smoke, debris and the many lights that come with them are a lot more to draw, and preparing the lighting on the processor takes most of the extra time. It recovers when the scene calms down. DLSS frame generation shows more pictures on top of that but does not make a slow scene respond faster. Another program that uses the processor heavily, slows the game too.

GeForce RTX 4050

| Scene | Frames per second |
| --- | --- |
| Driving and walking around | about 22 to 28 |
| Big shootouts with many explosions | about 16 to 24, typically 20 |

Please Measure with different cards and give feedback.

## Controls

- **Keys** (left side of the launcher): the keys for the FPS panel (F9), the settings menu (F10) and first person (F7). A change counts from the next start.
- **Controller \> Keyboard**: every key and mouse button of the game. It is saved in `Bin/bindings.ini`, the same file the F10 menu changes. **Reset this page** keeps the old file as `bindings.ini.old`.

## Build

Install Rust through rustup and Visual Studio Build Tools with the Desktop development with C++ workload. From the repository root, run:

```
powershell -NoProfile -File .\Source\build.ps1
```

Cargo uses the versions pinned by `Source/Cargo.lock`. Add `-LauncherOnly` to build the Windows launcher without building the Rust components. See [build details](Source/BUILDING.md).

## Repository layout

- `Source/Launcher.cpp` and `Source/Launcher.rc` contain the Windows launcher.
- `Source/apps/` and `Source/crates/` contain the Rust workspace.
- `Source/third-party/` contains the native libraries used by the build.
- `Source/docs/` describes the renderer and runtime.

The build writes to `Bin/` and `logs/`. At runtime the launcher uses `data/` for local saves and settings and `cache/` for generated data. Existing saves stay in the installation where they were created; **Import saves** in the launcher copies saves from another installation or a backup into `data/` and moves the ones there aside first.

The launcher's **Essentials** list shows what the runtime needs. **Get** downloads Direct3D 12 (nuget.org) or DLSS, frame generation and Reflex (NVIDIA Streamline, GitHub) through `shadermaker fetch`, which keeps a file only if it matches the tested version byte for byte. **Auto** gets everything missing, then compiles the shaders.

See [LICENSE](LICENSE), [credits](CREDITS.md), and [third-party notices](THIRD-PARTY-LICENSES.txt).
