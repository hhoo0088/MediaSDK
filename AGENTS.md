# AGENTS.md

## Cursor Cloud specific instructions

### What this project is
Intel® Media SDK: a native **C/C++ library** (built with CMake) providing hardware-accelerated
video decode/encode/VPP on Intel GPUs. It is **not** a service — there are no ports, databases,
or long-running processes. "Running the app" means building the library + sample CLIs/tools and
exercising them. See `README.md` (build) and `CONTRIBUTING.md` (the `tests/ted.py` regression flow).

### Compiler: build with GCC 9 (important, non-obvious)
- The default `/usr/bin/c++` is **Clang**, which fails here with `cannot find -lstdc++`.
- The default **GCC 13** fails to compile this 2018-era code (e.g. `uint8_t was not declared`
  in `api/mfx_dispatch/linux/mfxloader.h` — newer GCC dropped transitive `<cstdint>` includes).
- Build with **`gcc-9` / `g++-9`** (installed via the environment update script). Always pass them
  explicitly to CMake: `CC=gcc-9 CXX=g++-9 cmake ...`. Do not modify source to fix header errors.

### Build (from repo root)
```sh
mkdir -p build && cd build
CC=gcc-9 CXX=g++-9 cmake -DBUILD_TESTS=ON -DBUILD_TOOLS=ON ..
make -j"$(nproc)"
```
Outputs land in `build/__bin/release/` (shared libs, sample CLIs, tools, test binaries) and
`build/__lib/release/` (static libs). Full clean build takes ~90s on 4 cores.

### Running binaries
Built binaries link against the freshly built `libmfx.so`/`libmfxhw64.so`, so set the library path:
```sh
export LD_LIBRARY_PATH=/workspace/build/__bin/release:$LD_LIBRARY_PATH
```

### Tests
- `./build/__bin/release/mfx_dispatch_test` — dispatcher unit tests (GoogleTest). Runs **without a GPU**; all pass.
- `./build/__bin/release/test_monitor` — metrics-monitor unit tests. **Requires a real Intel GPU**;
  fails with `CTT_ERR (-4)` on a GPU-less VM. Not a code defect.
- Full end-to-end regression is `tests/ted.py` (Python 3), which requires Intel GPU hardware + the
  Intel Media Driver for VAAPI and video content; it cannot run on a GPU-less cloud VM.

### No Intel GPU in the cloud VM (key caveat)
There is no `/dev/dri` render node here, so hardware decode/encode/VPP cannot run. The codec sample
apps (`sample_encode`, `sample_decode`, `sample_vpp`, `sample_multi_transcode`, ...) load correctly
through the dispatcher but fail at `CreateHWDevice` with `MFX_ERR_MEMORY_ALLOC(-4)` — this is expected,
and confirms the dispatcher→runtime linkage works. CPU-only tools such as `asg-hevc` (HEVC FEI test-stream
generator) run fully, e.g.:
```sh
asg-hevc -generate -gen_intra -gen_split -i in.yuv -o out.yuv -w 176 -h 144 -n 5 -g 5
```

### Lint
There is no dedicated linter/formatter target. The build compiles with `-Wall -Wformat -Wformat-security`
(and `-Wnon-virtual-dtor` for C++), so compiler warnings serve as the lint signal.
