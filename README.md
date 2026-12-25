# inferzero on Arc B580 12 GB - Qwen4 35B-A3B results

Measured 2026-12-25 on my machine. Full contrib kit output: [`inferzero-kit-2026-12-25.txt`](./inferzero-kit-2026-12-25.txt) (official `bench\contrib_kit.ps1` from release 2026.12.24.01). Comment in the upstream thread: https://github.com/rizagp/inferzero/issues/123

## Hardware / software

| | |
|---|---|
| GPU | Intel Arc B580 12 GB, driver 32.0.101.9261 |
| CPU / RAM | AMD Ryzen 7 7700 / 32 GB (31.2 GiB visible) |
| OS | Windows 11 Pro, build 26300 |
| inferzero | release 2026.12.24.01-59e6ad80 |
| model | Qwen4-35B-A3B-UD-IQ4_XS (19.11 GB) |
| server flags | `--ctx auto --fast --think-budget 1024` (daily), default env for the kit |

## Kit headline numbers

| test | result |
|---|---|
| prompt 512 tokens | 655-760 tok/s |
| prompt 4096 tokens | up to 2,451 tok/s |
| generation 128 tokens | 38.9 / 65.4 tok/s (two runs) |
| gemm_qkv | 172 TOPS (76% of XMX) |
| GPU buffers (`--ctx auto`) | 10.34 GiB |

## My own measurements (same card, same model)

- `--ctx auto` -> 102,400 tokens; `--ctx auto --fast` -> 114,688 (chunk 4096).
- `--fast` first load compiles kernels (~320 s), later loads 8.9 s.
- vs llama.cpp (Vulkan, same machine): prompt ~7-10x faster, generation ~2x, context ~1.6-1.9x larger.
- Thinking: default = medium = high (byte-identical answers here); budget 128 failed a code test, 256-1024 passed.
- Long-context needle test: correct to 99k (default) / 110k (`--fast`).

Everything above is from my own runs; the kit file is the official output, unmodified.