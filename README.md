# llama.cpp for Pascal GPUs (CUDA 12 / sm61)

## Overview

This repository contains a GitHub Actions workflow that automates the build process for the [llama.cpp](https://github.com/ggml-org/llama.cpp) project, specifically for Pascal generation GPUs (e.g., Tesla P4) using CUDA 12.2 and compute capability SM_61. The workflow checks for new releases of `llama.cpp` (both numbered releases such as `1.0.0` and `b####` pre-releases), compiles them with the necessary configurations, and packages the resulting binaries as a tarball for easy distribution.

CUDA 12.2 is used to match the target environment. CUDA 13.0 dropped Maxwell, Pascal and Volta support entirely, so 12.x is the last series that can target Pascal.

## Release Policy

- **Polling**: Upstream is checked every 6 hours. The newest numbered release and the newest `b####` release are each built if this repository doesn't already have a release with that tag.
- **Numbered releases** (e.g. `1.0.0`): published as normal releases and **kept forever**.
- **`b####` builds**: published as GitHub *pre-releases*. Only the **newest 10** are kept; older ones (and their tags) are deleted automatically. The count is set by `KEEP_PRERELEASES` in `.github/workflows/build.yml`.
- **Manual builds**: run the workflow from the Actions tab. Enter a `tag` (e.g. `1.0.0` or `b5000`) to build that specific upstream tag, or leave it empty to build whatever is new.
- **Version info**: the build number and commit hash are passed to the build explicitly, so `llama-server --version` reports the correct values (for `b####` builds the build number matches the tag).

## Why Use This?

- **Compatibility**: Ensures compatibility with older Pascal generation GPUs that may not support newer CUDA versions.
- **Automation**: Automates the build process to save time and reduce manual errors.
- **Ease of Use**: Provides pre-built binaries that can be easily downloaded and used without requiring extensive setup.

## How to Use

1. **Download the Tarball**:
   - Go to the [Releases page](https://github.com/your-repo/llama.cpp/releases) of this repository.
   - Download the latest release tarball (e.g., `llama-cuda12-sm61-<tag>.tar.gz`). Pre-releases (`b####`) are the newest builds; numbered releases are the stable ones.

2. **Extract the Tarball**:
   ```sh
   tar -xzvf llama-cuda12-sm61-<tag>.tar.gz
   ```

3. **Run the Binaries**:
   - Navigate to the extracted directory.
   - Run the desired binary (e.g., `./llama-cli`).

### Requirements

The tarball contains the binaries only. The host needs:

- An NVIDIA driver (`libcuda.so.1`) — tested on 535.309.01.
- The CUDA 12.2 runtime libraries (`libcudart`, `libcublas`, `libcublasLt`), normally installed with the CUDA toolkit or available from the host's CUDA installation.

If the CUDA libraries are not in the default loader path, point at them explicitly:

```sh
LD_LIBRARY_PATH=/usr/local/cuda-12.2/lib64 ./llama-cli --version
```

### Example

```sh
# Download and extract the tarball
wget https://github.com/skruje/llama.cpp-cuda12-sm61/releases/download/<tag>/llama-cuda12-sm61-<tag>.tar.gz
tar -xzvf llama-cuda12-sm61-<tag>.tar.gz

# Run the llama-cli binary
./llama-cuda12-sm61-<tag>/llama-cli --version
```

Example output (build number and commit are now filled in; values are illustrative):

```
version: 1.0.0 (build 9000, commit abc1234)
built with GNU 11.4.0 for Linux x86_64
```

## Experimental `buun-pascal` Workflow

In addition to upstream `ggml-org/llama.cpp` builds ([`build.yml`](.github/workflows/build.yml)), this repository includes a manual workflow ([`build-buun-pascal.yml`](.github/workflows/build-buun-pascal.yml)) that builds [`spiritbuun/buun-llama-cpp`](https://github.com/spiritbuun/buun-llama-cpp) with Pascal (`sm_61`) kernel optimizations:

- **`joris-sta/llama-cpp-pascal`** (`apply_joris_patches`, default `true`): native Turbo3 compressed-KV Flash Attention, `PTQ1` ternary `DP4A` matmul kernels, chunk-staged Gated DeltaNet (`sm_61`), per-layer `q8_0` KV pinning, and server retention improvements.
- **`madsteph74/pascallama.cpp`** (`apply_pascallama_patch`, default `false`): optional toggle that retunes `mmq-config-pascal-dp4a.cuh` to 96-row tiles and uncomments the DP4A `#pragma unroll` directives in `mmq-vec-dot.cuh` (applied programmatically so it survives upstream quant additions). **Disabled by default** because benchmarking on a Tesla P4 (`sm_61`, CUDA 12.2) with `Qwen3.5-4B-Q4_K_M` showed a ~2x prompt-processing regression (`pp512`: `393.68` vs `816.77 t/s` on mainline; disabling `joris-sta`'s GDN kernel did not change `pp512`), consistent with register spilling / reduced SM occupancy in the MMQ prefill path, while `tg128` (MMVQ) remained faster (`38.74` vs `37.13 t/s`).
- **Oracle test binaries** (`include_tests`, default `true`): packages `test-turbo3-native`, `test-ptq1-pascal`, and `test-gdn-chunk-pascal` alongside `llama-cli`, `llama-server`, and `llama-bench` so you can validate the kernels directly on your Pascal GPU.
- **Base ref** (`buun_ref`, default `1c5e564bba73755efb306850aca6bf1bd303e1f0`): pinned to the `buun-llama-cpp` commit where all 5 `joris-sta` patches apply cleanly.
- **CPU & CUDA flags**: both workflows build with `-DGGML_NATIVE=OFF -DGGML_AVX2=ON -DGGML_FMA=ON -DGGML_F16C=ON -DGGML_AVX512=OFF` (safe for non-AVX-512 CPUs such as Coffee Lake / i7-9700 on GitHub-hosted runners) and `-DGGML_CUDA_FORCE_MMQ=ON -DGGML_CUDA_FA_ALL_QUANTS=ON` (plus `-DGGML_CUDA_FA=ON -DGGML_CUDA_TURBO_FA=ON` on `buun-pascal`).
- **Release**: published as a GitHub pre-release tagged `buun-pascal-<sha>` (not pruned by the `b####` cleanup job in `build.yml`).

### Runtime Tips (Tesla P4 / `sm_61`)

- Enable persistence mode on the host: `nvidia-smi -pm 1`.
- If you hit an upstream `sm_61` `mmvq` fusion regression, test running with `GGML_CUDA_DISABLE_FUSION=1`.

## Troubleshooting

- **NVIDIA Drivers**: Check that your NVIDIA drivers are working with `nvidia-smi`. The driver must be **≥ 525.60.13** (any CUDA 12.x driver works, thanks to CUDA minor version compatibility).
- **CUDA Toolkit**: The CUDA 12.2 runtime libraries must be available on the host. If they are not in the default loader path, set `LD_LIBRARY_PATH`.
- **`libcuda.so.1: cannot open shared object file`**: The NVIDIA driver is missing or not loaded on the host.
- **`error while loading shared libraries: libcublas.so.12`**: The CUDA 12.2 runtime libraries are not installed, or not in the loader path. Set `LD_LIBRARY_PATH=/usr/local/cuda-12.2/lib64`.
- **`error while loading shared libraries: libssl.so.3`**: OpenSSL 3 is not installed on the host. Install `libssl3` (Debian/Ubuntu) or set `LD_LIBRARY_PATH` to a directory containing `libssl.so.3` and `libcrypto.so.3`.

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request with your changes.
