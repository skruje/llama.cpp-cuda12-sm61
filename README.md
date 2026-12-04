# llama.cpp for Pascal GPUs (CUDA 12 / sm_61)

## Overview

This repository builds [llama.cpp](https://github.com/ggml-org/llama.cpp) for Pascal generation GPUs (e.g. Tesla P4) using CUDA 12.2 and compute capability SM_61, and publishes the resulting binaries as tarballs.

Three independent workflows are provided:

| Workflow | Upstream | Purpose |
| --- | --- | --- |
| [`build.yml`](.github/workflows/build.yml) | [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | Mainline llama.cpp |
| [`build-prismml.yml`](.github/workflows/build-prismml.yml) | [PrismML-Eng/llama.cpp](https://github.com/PrismML-Eng/llama.cpp) | PrismML fork (private low-bit quant formats) |
| [`build-buun.yml`](.github/workflows/build-buun.yml) | [spiritbuun/buun-llama-cpp](https://github.com/spiritbuun/buun-llama-cpp) | buun fork (experimental inference research) |

All three poll their upstream on a schedule (every 2 hours for mainline, every 6 hours for the forks), compile with the same CUDA 12.2 / SM_61 configuration, and publish to this repository's releases. They are fully independent — disjoint tag namespaces, separate ccache keys, and each cleanup job prunes only its own tags — so none can disturb the others.

CUDA 12.2 is used to match the target environment. CUDA 13.0 dropped Maxwell, Pascal and Volta support entirely, so 12.x is the last series that can target Pascal.

## The PrismML Fork

[PrismML-Eng/llama.cpp](https://github.com/PrismML-Eng/llama.cpp) is a fork of llama.cpp whose distinguishing feature is a set of **Prism-private quantisation types** that mainline does not have:

| Type | ggml id | Description |
| --- | --- | --- |
| `PQ2_0` | 142 | 2-bit codec at group size 128 (mainline `Q2_0` is group 64) |
| `PTQ1_0` | 143 | Ternary at group size 128, 1.75 bpw |
| `PQ1_0` | 144 | `Q1_0` codec at group size 64 |
| `PQ2_0M` | 145 | Min/max range-scale `Q2_0`, group 128, KV-cache only |

These use ids ≥ 142 so they coexist with upstream's types rather than redefining them.

The fork's default branch is `prism`; releases are tagged `prism-b<build>-<sha>` (e.g. `prism-b12232-f702476`).

## The buun Fork

[spiritbuun/buun-llama-cpp](https://github.com/spiritbuun/buun-llama-cpp) is an experimental llama.cpp fork for inference research and development. It carries a large amount of work-in-progress on speculative decoding, KV-cache strategies, MoE routing and alternative backends, and its `master` branch moves quickly.

Unlike the other two upstreams, buun publishes **git tags but no GitHub releases** — so `build-buun.yml` polls tags rather than releases. Tags are `b####` (e.g. `b9637`) and occasionally `v#.#.#`.

Builds are **vanilla**: each tag is compiled as-is with no patches applied. The only additions are the Pascal build flags (`CMAKE_CUDA_ARCHITECTURES=61`, `GGML_CUDA_FORCE_MMQ=ON`, `GGML_CUDA_TURBO_FA=ON`).

Because buun's `b####` tags would collide with mainline's `b####` releases, buun releases are namespaced as `buun-<tag>` in this repository.

## Release Policy

All three workflows follow the same shape, with different tag patterns.

### `build.yml` (mainline)

- **Polling**: Upstream is checked every 2 hours. The newest numbered release and the newest `b####` release are each built if this repository doesn't already have a release with that tag.
- **Numbered releases** (e.g. `1.0.0`): published as normal releases and **kept forever**.
- **`b####` builds**: published as GitHub *pre-releases*. Only the **newest 10** are kept; older ones (and their tags) are deleted automatically. The count is set by `KEEP_PRERELEASES` in `.github/workflows/build.yml`.
- **Manual builds**: run the workflow from the Actions tab. Enter a `tag` (e.g. `1.0.0` or `b5000`) to build that specific upstream tag, or leave it empty to build whatever is new.

### `build-prismml.yml` (PrismML fork)

- **Polling**: The fork is checked every 6 hours. The newest `prism-b####-<sha>` release and the newest `v#.#.#-prism` tag are each built if not already present.
- **`prism-b####-<sha>` builds**: published as GitHub *pre-releases*. Only the **newest 10** are kept; older ones (and their tags) are deleted automatically.
- **`v#.#.#-prism` tags**: published as normal releases and **kept forever**.
- **Manual builds**: run the workflow from the Actions tab. Enter a `tag` (e.g. `prism-b12232-f702476`) to build that specific fork tag, or leave it empty to build whatever is new.

### `build-buun.yml` (buun fork)

- **Polling**: The fork's tags are checked every 6 hours. The newest `b####` tag and the newest `v#.#.#` tag are each built if not already present.
- **`b####` tags**: published as `buun-b####` GitHub *pre-releases*. Only the **newest 10** are kept; older ones (and their tags) are deleted automatically.
- **`v#.#.#` tags**: published as `buun-v#.#.#` normal releases and **kept forever**.
- **Manual builds**: run the workflow from the Actions tab. Enter a `tag` (e.g. `b9637`) to build that specific fork tag, or leave it empty to build whatever is new.

### All

- **Version info**: the build number and commit hash are passed to the build explicitly, so `llama-server --version` reports the correct values (for `b####` / `prism-b####` builds the build number matches the tag).
- **Scheduling caveat**: GitHub only runs `schedule` triggers from the default branch, and its scheduler is best-effort — runs can be delayed or dropped under load, so the real interval is often longer than the cron expression suggests. All three workflows must be on `main` for polling to fire.

## Why Use This?

- **Compatibility**: Ensures compatibility with older Pascal generation GPUs that may not support newer CUDA versions.
- **Automation**: Automates the build process to save time and reduce manual errors.
- **Ease of Use**: Provides pre-built binaries that can be easily downloaded and used without requiring extensive setup.

## How to Use

1. **Download the Tarball**:
   - Go to the [Releases page](https://github.com/skruje/llama.cpp-cuda12-sm61/releases) of this repository.
   - Download the tarball you want. All three workflows use the same naming scheme, so the tag tells you which upstream it came from:

     | Tag pattern | Upstream | Example asset |
     | --- | --- | --- |
     | `b####`, `v#.#.#` | mainline llama.cpp | `llama-cuda12-sm61-b12864.tar.gz` |
     | `prism-b####-<sha>`, `v#.#.#-prism` | PrismML fork | `llama-cuda12-sm61-prism-b12232-f702476.tar.gz` |
     | `buun-b####`, `buun-v#.#.#` | buun fork | `llama-cuda12-sm61-buun-b9637.tar.gz` |

   - Pre-releases (`b####` / `prism-b####-<sha>` / `buun-b####`) are the newest builds; numbered releases are the stable ones.

2. **Extract the Tarball**:
   ```sh
   tar -xzvf llama-cuda12-sm61-<tag>.tar.gz
   ```

3. **Run the Binaries**:
   - Navigate to the extracted directory.
   - Run the desired binary (e.g., `./llama-cli`).

### Which build should I use?

- **Mainline (`build.yml`)** — the safe default. Tracks upstream llama.cpp and supports the standard quantisation formats.
- **PrismML (`build-prismml.yml`)** — use this if you need the fork's private low-bit formats (`PQ2_0`, `PTQ1_0`, `PQ1_0`, `PQ2_0M`), which mainline cannot load.
- **buun (`build-buun.yml`)** — experimental. Use this to try the fork's in-progress work on speculative decoding, KV-cache strategies and MoE routing. Expect rough edges; it is a research fork, not a stable release channel.

All three are built with identical CUDA 12.2 / SM_61 settings and have the same runtime requirements, so you can switch between them freely.

### Requirements

The tarball contains the binaries only. The host needs:

- An NVIDIA driver (`libcuda.so.1`) — tested on 535.309.01.
- The CUDA 12.2 runtime libraries (`libcudart`, `libcublas`, `libcublasLt`), normally installed with the CUDA toolkit or available from the host's CUDA installation.
- OpenSSL 3 (`libssl.so.3`, `libcrypto.so.3`) — all three workflows build with `LLAMA_OPENSSL=ON`.

If the CUDA libraries are not in the default loader path, point at them explicitly:

```sh
LD_LIBRARY_PATH=/usr/local/cuda-12.2/lib64 ./llama-cli --version
```

### Example

```sh
# Mainline build
wget https://github.com/skruje/llama.cpp-cuda12-sm61/releases/download/b12864/llama-cuda12-sm61-b12864.tar.gz
tar -xzvf llama-cuda12-sm61-b12864.tar.gz
./llama-cuda12-sm61-b12864/llama-cli --version

# PrismML fork build
wget https://github.com/skruje/llama.cpp-cuda12-sm61/releases/download/prism-b12232-f702476/llama-cuda12-sm61-prism-b12232-f702476.tar.gz
tar -xzvf llama-cuda12-sm61-prism-b12232-f702476.tar.gz
./llama-cuda12-sm61-prism-b12232-f702476/llama-cli --version

# buun fork build
wget https://github.com/skruje/llama.cpp-cuda12-sm61/releases/download/buun-b9637/llama-cuda12-sm61-buun-b9637.tar.gz
tar -xzvf llama-cuda12-sm61-buun-b9637.tar.gz
./llama-cuda12-sm61-buun-b9637/llama-cli --version
```

Example output (build number and commit are filled in; values are illustrative):

```
version: 1.0.0 (build 9000, commit abc1234)
built with GNU 11.4.0 for Linux x86_64
```

## Troubleshooting

- **NVIDIA Drivers**: Check that your NVIDIA drivers are working with `nvidia-smi`. The driver must be **≥ 525.60.13** (any CUDA 12.x driver works, thanks to CUDA minor version compatibility).
- **CUDA Toolkit**: The CUDA 12.2 runtime libraries must be available on the host. If they are not in the default loader path, set `LD_LIBRARY_PATH`.
- **`libcuda.so.1: cannot open shared object file`**: The NVIDIA driver is missing or not loaded on the host.
- **`error while loading shared libraries: libcublas.so.12`**: The CUDA 12.2 runtime libraries are not installed, or not in the loader path. Set `LD_LIBRARY_PATH=/usr/local/cuda-12.2/lib64`.
- **`error while loading shared libraries: libssl.so.3`**: OpenSSL 3 is not installed on the host. Install `libssl3` (Debian/Ubuntu) or set `LD_LIBRARY_PATH` to a directory containing `libssl.so.3` and `libcrypto.so.3`.

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request with your changes.
