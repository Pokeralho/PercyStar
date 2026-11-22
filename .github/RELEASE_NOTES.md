Unofficial community build of [PercyStar](https://github.com/rpatty-dev/PercyStar) by **@rpatty-dev (@rpatty)**, the original creator. It is upstream v1.4.7 plus the changes proposed back to the original repository in the `model-quality-audit` branch. Distributed under the same PercyStar license (see `LICENSE` in each archive); non-commercial.

## What this build adds to v1.4.7

- **Model viewer**: smooth shading rebuilt from mesh topology (hard edges stay hard), trilinear texture filtering with mipmaps, anti-aliasing, perspective-correct texturing, per-pixel lighting, rendering on all CPU cores. A **Smooth** toggle shows the real facets.
- **Export**: OBJ with normals, materials and textures; new binary glTF (`.glb`) export that opens directly in Blender and game engines.
- **Textures**: alpha channels that carry data no longer darken the color; BC2/BC3 color blocks and signed BC4/BC5 decode correctly.
- **Open faster**: `PercyStar <path>`, "Open with", or drag a folder, archive, `.obj` or `.ps09` onto the window.
- **Safety**: hardened updater; `binkplay.exe`, `bink2w64.dll` and `dxcompiler.dll` are never loaded from the working directory or from the folder of an opened file; exported file names cannot leave the chosen folder; about twenty crashes on corrupt or truncated files fixed.
- **Linux**: v1.4.7 does not compile on Linux; this build does.

## Things to know

- Built by GitHub Actions from the tagged source: Windows x64 (cross-compiled with MinGW) and Linux x86_64. `SHA256SUMS.txt` lists the checksums.
- The binaries are not code signed, so Windows SmartScreen may warn on first run.
- The in-app updater still follows the original repository: when upstream publishes a newer version it will offer that build, which does not include these changes until they are merged.
- OBJ export now writes texture V the way OBJ tools expect. A `dxcompiler.dll` found only through `PATH` is no longer loaded; put it next to `PercyStar.exe` or set `DXCOMPILER_DLL`.
- The changes were tested with synthetic data and the automated test suite; they were not run against game archives.
