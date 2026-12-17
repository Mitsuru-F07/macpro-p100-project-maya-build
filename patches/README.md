# DS4: include the existing sm_60 dp4a fallback in GGUF and IQ CUDA kernels

[Download the patch](ds4-sm60-dp4a.patch) · [Upstream base](https://github.com/mw00/project-maya/commit/223fb900e78bd4bca0eb41e987428686c353c1ce)

## What this changes

Both DS4 translation units call `__dp4a` without including Maya's existing Pascal fallback. With CUDA 12.8 and `CMAKE_CUDA_ARCHITECTURES=60`, the unmodified sources at mw00/project-maya@223fb900e78bd4bca0eb41e987428686c353c1ce fail with `identifier "__dp4a" is undefined` in ds4_gguf.cu and ds4_iq.cu. Include `maya/kernels/dp4a.hpp` in both files. No new implementation or build flag is needed.

## Answers

The header is gated to device architectures below 6.1. The native sm_61+ path is unchanged. On sm_60 the baseline does not compile, so there is no before/after token comparison. No quantization format changes are included.

## Tested on

Mac Pro 2019, Xeon W-3223, 96 GB RAM, Ubuntu 24.04, five Tesla P100 PCIe 16 GB and one Quadro GP100 16 GB. CUDA 12.8, Release, sm_60.

- Reproduced the failure in both original files. Both patched maya-ds4 CUDA objects compile with the same target flags.
- Ran `tests/dp4a_sm60_test.cu` on all six GPUs. Each reported zero mismatches in 1,073,741,824 signed and 1,073,741,824 unsigned cases.
- The same includes were exercised locally with DeepSeek V4.1 Flash 1214 HC-IQ2_XXS on the earlier f8cbd3e build, which also had separate Q2_0 Engram changes. That run does not establish end-to-end model support for this patch alone.

## Speed

Build compatibility fix. No inference speedup claimed.

## Checks

- [x] Both affected CUDA objects built
- [x] Existing sm_60 arithmetic test passed on six GPUs
- [x] HIP mapping check and git diff --check passed
- No settings changed. Full server suite, other architectures and end-to-end inference on the new base were not tested.

## Reproduce

Download the patch and set `PATCH` to its absolute path. Use a clean checkout of Project Maya at the linked commit, with CUDA 12.8 and Ninja on PATH.

```bash
git apply --check "$PATCH"
git apply "$PATCH"
cmake -S . -B build-sm60 -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=60 -DMAYA_ENABLE_CUDA=ON -DMAYA_BUILD_TESTS=OFF -DMAYA_WERROR=OFF
ninja -C build-sm60 -j2 CMakeFiles/maya-ds4.dir/src/ds4/ds4_gguf.cu.o CMakeFiles/maya-ds4.dir/src/ds4/ds4_iq.cu.o
nvcc -arch=sm_60 -O2 tests/dp4a_sm60_test.cu -o build-sm60/test60
CUDA_VISIBLE_DEVICES=0 build-sm60/test60
python3 tools/check_hip_compat.py
```

Repeat with each GPU index to test all devices. No model download is needed for these checks.
