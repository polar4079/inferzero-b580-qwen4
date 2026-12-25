# inferzero on Arc B580 12 GB - Qwen4 35B-A3B results

Measured 2026-12-25 on my machine. Full contrib kit output: [`inferzero-kit-2026-12-25.txt`](./inferzero-kit-2026-12-25.txt) (official `bench\contrib_kit.ps1` from release 2026.12.24.01). Comment in the upstream thread: https://github.com/rizagp/inferzero/issues/123

## Hardware / software

| | |
|---|---|
| GPU | Intel Arc B580 12 GB, driver 32.0.101.9261 |
| CPU / RAM | AMD Ryzen 7 7700 / 32 GB (31.2 GiB visible) |
| OS | Windows 11 Pro, build 26300 |
| inferzero | release 2026.12.24.01-59e6ad80 (base), 2026.12.25.01-c4276a48 (modes section below) |
| model | Qwen4-35B-A3B-UD-IQ4_XS (19.11 GB) |
| server flags | `--ctx auto --fast --think-budget 1024` (base runs), `--ctx auto --mode fast --think-budget 1024` (2026.12.25.01 runs) |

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

## MTP A/B test (negative result)

Same card, same model, same release. Three 256-token generations per phase, median of reported decode speed:

| config | decode (tok/s) | n_ctx |
|---|---|---|
| without `--mtp` | 55.2 / 56.8 / 56.7 | 114,688 |
| with `--mtp` | 49.2 / 48.6 / 48.6 | 90,112 |

`--mtp` costs ~14% decode speed and ~21% context on this card with UD-IQ4_XS. Docs report +9-10% on B70; on B580 the opposite. Not retried without a new lead.

Upstream confirmation (rizagp, [#123](https://github.com/rizagp/inferzero/issues/123)): the server log line `drafting off (27.2 ms a token drafted, 24.8 plain)` means the server measured both and took the faster one, plain generation. Drafting also takes GPU memory from the experts, so on a B580 with this file you are better off without `--mtp`.

## Context / cache measurements

Prefill throughput vs prompt size (`--ctx auto`, max_tokens=8):

| prompt tokens | prefill (tok/s) |
|---|---|
| 6,329 | 2,667 |
| 25,207 | 2,841 |
| 50,375 | 2,579 |
| 75,545 | 2,386 |

Almost linear up to the 114,688 limit.

Conversation cache (growing chat, ~4.8k-token context): turn 1 processes 4,753 tokens (3.5 s); turns 2-4 reprocess only the 29-token tail (`cache_n` grows, wall 1.4-1.5 s). Changing the last user message reprocesses 25 tokens (1.3 s). Prompt-cache reuse works out of the box.

## Modes on B580 / Windows - release 2026.12.25.01 (`--mode fast`)

The 2026.12.25.01 release adds `--mode fast|balanced|precise`; the old `--fast` / `--precise` switches are gone. Release notes say the modes ran on B580 under Linux and the Windows launchers were tested without a model, so these are B580 + Windows numbers with the new modes. Same card, same model, same driver.

| test | result |
|---|---|
| kernel warmup (once after the update) | 289.9 s, then serving |
| generation, 200 tokens | 63.6 tok/s (base: 55-57 tok/s with `--fast` on 2026.12.24.01) |
| prefill 4,388 tokens | 2,232 tok/s |
| prefill 25,243 tokens | 2,877 tok/s |
| expert cache | 5.27 GiB of 16.25 GiB experts (32%, 3,323 slots) |
| memory limit / model + buffers | 10.58 GiB / 5.31 GiB |

`--mode fast` is accepted cleanly (`mode: fast (--mode ...)` in the log). Generation is ~12% faster than the old `--fast`; prefill at 25k tokens lands above the old 2,386-2,841 tok/s band. The daily launcher now uses `--mode fast`.

Everything above is from my own runs; the kit file is the official output, unmodified.