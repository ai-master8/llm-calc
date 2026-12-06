# AGENTS.md — llama.cpp Inference & Memory Calculator

## Project Overview
- **Type**: Single-file web application (`index.html`), zero external dependencies, works offline via `file://` or HTTP.
- **Language**: Russian UI.
- **Layout**:
  - Desktop (`>= 1121px`): `100vh` viewport-locked 2-column grid (`470px` left input panel with 4 tabs: `Железо`, `Модель`, `Параметры`, `Сэмплинг`; right visualization column with KPIs, VRAM/RAM stacked bars, interactive layer map, diagnostics, and CLI generator).
  - Mobile (`<= 640px` / `<= 520px`): responsive single-column flow, `2×2` tab grid, `16px` inputs to prevent mobile auto-zoom, click-to-inspect layer tooltips.

## Default Configuration
- **Hardware preset (`i5_13600kf_4080`)**: Intel Core i5-13600KF (`14` cores, `20` threads), `32 GB` DDR4-3600 (`57 GB/s`), NVIDIA RTX 4080 (`16 GB` VRAM, `717 GB/s`, `CUDA`).
- **Model preset (`qwen4_35b_a3b`)**: Qwen4 35B-A3B (MoE), `35.0B` total / `3.0B` active, `40` layers, `d_model=2048`, `n_head=16`, `n_kv_heads=2`, `head_dim=256`, `vocab_size=248320`, `moeShare=88%`, `kvRatio=0.25` (hybrid Gated DeltaNet + Sparse Attention).
- **Inference & Sampling defaults**:
  - Quant: `UD-Q3_K_XL` (~`4.12 bpw`), full Unsloth Dynamic (`UD-*`) suite supported.
  - Context: `64 KB` (`65536` tokens), manual input + `<datalist>` presets; `--fit-ctx` auto-syncs on context change.
  - KV cache: `q8_0` (`-ctk q8_0 -ctv q8_0`), Flash Attention (`-fa on`).
  - Dynamic placement: `--fit off` (strict manual/calculator `--gpu-layers all` / `N`), `-ot "per_layer_token_embd=CPU"`, `--lazy-mode on`.
  - MTP & Multimodal: MTP disabled by default (optional `--spec-type draft-mtp --spec-draft-n-max 1`), `--mmproj ...` (`0.85 GB`).
  - MoE offload/cache: `--cpu-moe` / `--n-cpu-moe N`, `--moe-cache-mib` (`64 MiB` step with `0.25 GiB` VRAM headroom), `--moe-cache-cpu-share 0` (Zipf hit-rate & `9.0 GiB/s` PCIe model calibrated via `moe-cache-tune.py`).
  - Server/logging/priority/sampling: `--parallel 1`, `--log-verbosity 3`, `--prio 2`, `--cache-ram 4096`, `--temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0 --presence-penalty 0.0 --repeat-penalty 1.0`.

## Architecture & Key Functions (`index.html`)
- `readState()` — reads and clamps all UI inputs into a normalized state object.
- `calculateMemory(s)` — pure function computing weights, hybrid KV cache, MTP, `mmproj`, `ggml_gallocr` compute buffer, backend/driver VRAM overhead, host `llama.cpp` engine RAM overhead, OOM flags, and TG speed (`tok/s`).
- `autoOptimizeParams()` — non-mutating search comparing full GPU offload, partial `-ngl`, static `--n-cpu-moe N`, and `--cpu-moe` + `--moe-cache-mib` + `--moe-cache-cpu-share` (`0.0..1.0`) to maximize TG while prioritizing `q8_0` KV cache and falling back safely if RAM is constrained.
- `autoPickQuant()` — selects highest-quality GGUF quant fitting VRAM (or RAM fallback).
- `renderBar()`, `renderLayerMap()`, `renderDiagnostics()`, `renderCli()` — reactive UI renderers.
- Export/Import JSON config (`#btnExportCfg`, `#btnImportCfg`) saves/restores all `.inputs-col` fields and `activeBin`.

## Verification
After editing `index.html`, verify inline JS syntax with Node:
```powershell
node -e "const fs=require('fs'); const html=fs.readFileSync('index.html','utf8'); const m=html.match(/<script>([\s\S]*?)<\/script>/); new Function(m[1]); console.log('JS syntax OK');"
```
