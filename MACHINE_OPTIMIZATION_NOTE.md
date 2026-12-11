# Machine Profile & Performance Setup Guide

> **Hardware Baseline & Canonical Paths** — current engine/calibration readings live in **§6 Version Log**.
>
> - **GPU:** NVIDIA GeForce RTX 4090 (`24 GB` VRAM, PCIe Gen4 x16, Ada `sm_89`, Resizable BAR `32,768 MiB` active)
> - **CPU:** AMD Ryzen 7 3700X (8 Cores / 16 Threads, Zen 2, AVX2)
> - **RAM:** 32 GB DDR4 (`64 GB` NVMe pagefile on `D:`)
> - **OS:** Windows 11 (`CUDA 13`)
> - **Target Models (Multi-Model Setup on `0.0.0.0:8081`, one active at a time):**
>   1. **Model 1 (`ISTA Official` + `SC117 Abliterated` Qwen3.8 `GSQ-RCO IQ2_XS`, Dual Setup):** Canonical baseline in `M:\llm_models\ista-qwen3.8-iq2_xs\` (`00001` `36.53 GiB` + shared `00002` PLE `26.82 GiB` + `mmproj-BF16.gguf` `0.85 GiB` + isolated `expert-profile-learned.bin`) plus `SC117` abliterated overlay in `M:\llm_models\sc117-qwen3.8-iq2_xs\` (`00001` `36.94 GiB` + NTFS-hardlinked `00002` + isolated `expert-profile-learned.bin`), sharing `M:\Strata-data\dflash2\` (`strata1.q4_0-selq4.pack` `0.32 GiB`) and `dense.bin` (`1.43 GiB` hardlinked) on `component:strata-engine` `0.1.73` (`262K` `k8v4`, CPU vision `12` thr; `~110–113s` SATA boot, `0` cold SSD reads at decode)
>   2. **Model 2 (`Inkling 2 Mini Unbound v2`, English + 1M context):** `nokeepai/Inkling-2-Mini-Unbound-GGUF` (`v2-Q4_K_M.gguf`, `17.78 GB` + `inkling-2-mini-vision.safetensors` `0.64 GB`) on `component:strata-inkling` `0.1.73` (`1M` `k8v8`, `100%` GPU0 experts, CPU vision `12` thr)
>   3. **Model 3 (`Unsloth Official` + `SC117 Abliterated` Qwen4-35B-A3B `UD-IQ4_XS` — Dual 3-Tier Setup):** Canonical baseline in `llm_models\unsloth-qwen4-iq4_xs\` (`trunk40-UD-IQ4_XS.gguf` `18.55 GiB` + shared Unsloth `UD-Q4_K_XL` `IQ4_NL` PLE `10.73 GiB` via `--ple-io direct` + `dflash2` `q4_0-selq4` / `mtp-rt` `12-07` + `mmproj-BF16.gguf` + `expert-profile-40x256.bin`), plus uncensored `SC117` trunk overlay in `llm_models\sc117-qwen4-iq4_xs\` (`trunk40-UD-IQ4_XS.gguf` + isolated `expert-profile-learned.bin`) on `component:strata-q4-lite` `0.1.77` (`Max` `1M`/`int8`, `Mid` `512K`/`k8v4`, `Min` `256K`/`k8v4`, CPU vision `12` thr)
> - **Canonical Paths:** Keep repo at `D:\workspace\github\devxplay-forks\Strata\`, Qwen4 weights in `D:\workspace\github\devxplay-forks\llm_models\` (Inkling and Qwen3.8 weights in `M:\llm_models\`), Qwen4 packs in `D:\workspace\github\devxplay-forks\Strata-data\packs\` (Inkling and Qwen3.8 packs/`dflash2` in `M:\Strata-data\`), and **all local `*.json`, `run-*.bat`, and `logs\` outside git** in `D:\workspace\github\devxplay-forks\Strata-data\{configs,logs}\` (`C:\Users\payne\github\` is only a junction to `D:\workspace\github\`).

---

## 1. Quick Re-Setup Commands

### Step 0: Mandatory OS Prerequisite — Virtual Memory (Pagefile)

On 32 GB RAM Windows, Strata needs `~55–65 GB` commit space to lock resident RAM expert complements; without it, Strata falls back to slow SSD mmap (`17–32 tok/s`).

1. Open `Win + R` → `sysdm.cpl` → **Advanced** → **Performance Settings** → **Advanced** → **Virtual memory → Change**.
2. Uncheck **Automatically manage paging file size for all drives**.
3. On your fastest NVMe SSD (`D:` or `C:`), set **Custom size**: Initial `32768` MB, Maximum `65536` MB → click **Set** → **OK** → reboot.

### Step 1: Model Assets & Packs

1. **`ISTA Official` + `SC117` Qwen3.8 `GSQ-RCO IQ2_XS` (`M:\llm_models\{ista,sc117}-qwen3.8-iq2_xs\`):** Store `ISTA-DASLab` shard 1 (`36.53 GiB`) + shared `00002` PLE (`26.82 GiB`) + `mmproj-Qwen3.8-Flash-Next-BF16.gguf` (`0.85 GiB`) in `M:\llm_models\ista-qwen3.8-iq2_xs\`; keep `SC117` abliterated shard 1 (`36.94 GiB`) + NTFS-hardlinked `00002` in `M:\llm_models\sc117-qwen3.8-iq2_xs\`; pack both via `terminal\tools\iq_pack.py` into `M:\Strata-data\packs\{ista,sc117}-qwen3.8-iq2_xs\` (with byte-identical `dense.bin` `1.43 GiB` hardlinked), keep `M:\Strata-data\dflash2\qwen3.8-flash-next-dflash2.strata1.q4_0-selq4.pack` (`339 MB`) + `draft_vocab.bin` (`106K` CJK+EN) (legacy `mtp\` removed since `DFlash2` runs with `--draft-fallback none`), and keep isolated `expert-profile-learned.bin` (`48×512`) inside each model folder.
2. **`Inkling 2 Mini Unbound v2` (`M:\llm_models\inkling-2-mini-unbound\`):** Place `Inkling-2-Mini-Unbound-v2-Q4_K_M.gguf` + `inkling-2-mini-vision.safetensors` + `dflash2.safetensors` (`945 MB`, copied from `dflash2\model.safetensors`) in `M:\llm_models\inkling-2-mini-unbound\`, tokenizer in `M:\Strata-data\packs\inkling-2-mini-unbound\tokenizer\`, and cache in `D:\...\Strata-data\conversations\inkling\`.
3. **`SC117 Qwen4 UD-IQ4_XS` (`D:\workspace\github\devxplay-forks\llm_models\sc117-qwen4-iq4_xs\`):** Split `SC117` abliterated shard 1 (`UD-IQ4_XS`) via `terminal\tools\qwen4_split_gguf.py` into `trunk40-UD-IQ4_XS.gguf`, pack standalone with `terminal\tools\iq_pack.py --compat-bf16` into `Strata-data\packs\sc117-qwen4-iq4_xs\`, pack `dflash2\model.safetensors` via `terminal\tools\dflash2_pack.py --q4_0 --q4_0-selector` into `Strata-data\dflash2\qwen4-35b-a3b-dflash2.q4_0-selq4.pack` (`222.7 MB`), and keep shared shard 2 (`UD-Q4_K_XL` PLE), `mmproj-BF16.gguf`, refreshed `12-07` `mtp-rt` (`mtp-rt.bak` backup), and `expert-profile-40x256.bin` in `llm_models\sc117-qwen4-iq4_xs\`.

### Step 2: Out-of-Git Config Invariants (`D:\workspace\github\devxplay-forks\Strata-data\configs\`)

All 9 configs set `"cwd": "D:\\workspace\\github\\devxplay-forks\\Strata"`, `"log": "D:\\workspace\\github\\devxplay-forks\\Strata-data\\logs\\<name>.log"`, `"host": "0.0.0.0"`, `"port": 8081`, and `"api_key": "sk-local-llm"`.

1. **`{ista,sc117}-qwen3.8-flash-next-125b-a6b-iq2_xs.json` (`component:strata-engine` `0.1.73`):**
   - `model_name`: `ista-qwen3.8-flash-next-125b-a6b-iq2_xs` or `sc117-qwen3.8-flash-next-125b-a6b-iq2_xs`; `--ple-gguf`: `M:\llm_models\ista-qwen3.8-iq2_xs\Qwen3.8-Flash-Next-GSQ-RCO-IQ2_XS-00002-of-00002.gguf`; isolated `--expert-profile` / `expert_profile_save`: `M:\llm_models\{ista,sc117}-qwen3.8-iq2_xs\expert-profile-learned.bin` (`48×512`); `vision`: `engine\0.1.73-...\strata-vision.exe` (`mmproj` in `M:\llm_models\ista-qwen3.8-iq2_xs\`, `gpu: false, elastic: true, threads: 12`).
   - `args`: `--max-context 262144 --kv k8v4 --prefill auto:16384 --vram-reserve-mib 1600 --resident-experts --pcie-frac 0.90 --adapt-every 1 --adapt-swaps 160 --adapt-decay 0.97 --adapt-async 1 --host-core last --prompt-cache 8 --prompt-cache-tail --prompt-cache-spread --conversation-cache-mib 1536 --conversation-cache-park-gain 1024 --conversation-cache-min-tokens 4096 --vision`; `"drafting": "dflash2"`, `"draft_model": "M:\\Strata-data\\dflash2\\qwen3.8-flash-next-dflash2.strata1.q4_0-selq4.pack"`, `user_args`: `--spec 6 --draft-conf 0.35 --mtp-draft-vocab M:\Strata-data\dflash2\draft_vocab.bin`.
   - `env`: `STRATA_RESIDENT_HEADROOM_GIB=4`, `STRATA_PF_FUSED=1`, `STRATA_SPEC_COUPLED=1`, `STRATA_SPEC_GUMBEL=1`, `STRATA_SPEC_COST=1`, `STRATA_PIN_BY_NEED=1`, `STRATA_PCIE_MIN1=1`, `STRATA_RAM_ADAPT=2`, `STRATA_RAM_ADAPT2=1`, `STRATA_DEQUANT_WIDE=1`, `STRATA_PROMPT_ATTN_IMMA=1`, `STRATA_ATTN_DAILY=1`, `STRATA_GU_SWIGLU=1`, `STRATA_GR_UP75=1`, `STRATA_QSA_ROWS=1`, `STRATA_SIDE_MIXER=2`, `STRATA_CACHE_MESSAGE_BOUNDARY=1`, `STRATA_KV_PREFETCH=1`, `STRATA_PREFILL_ROUTED_STREAM=1`, `STRATA_FUSE_HEAD_GR=1`.
2. **`nokeepai-inkling-2-mini-26.4b-a3.4b-q4_k_m-unbound.json` (`component:strata-inkling` `0.1.73`, `arch`: `inkling2_loop`):**
   - `model_name`: `nokeepai-inkling-2-mini-26.4b-a3.4b-q4_k_m-unbound`; `"drafting": "dflash2"`, `"draft_beam": 1`, `"draft_adapt": true`; `"inkling_image_max_mp": 1.5`.
   - `args`: `--max-context 1048576 --kv k8v8 --kv-offload auto --chunk 1024 --threads 12 --vision-reader cpu --vision-idle-s 120 --slot-cache-mib 1024 --conversation-cache-dir D:\...\conversations\inkling --conversation-cache-gb 8`.
3. **`sc117-qwen4-35b-a3b-iq4_xs-{max,mid,min}.json` (`component:strata-q4-lite` `0.1.77`, `arch`: `qwen4exp_q4_lite`):**
   - Shared: `--ple-io direct`, `--adapt-async 1 --host-core last --adapt-every 1 --adapt-decay 0.97`, `--prompt-cache 12 --prompt-cache-tail --prompt-cache-spread --conversation-cache-park-gain 1024 --vision --mtp-draft-vocab D:\...\Strata\terminal\data\draft_vocab.bin`, `"drafting": "dflash2"`, `"dflash2": {"pack": "...\\qwen4-35b-a3b-dflash2.q4_0-selq4.pack", "family": "qwen4", "tap": "block-input"}`, `"draft_vocab": "cjk"`, `"qwen4_mtp_mode": "auto"` *(required so `qwen4_kind.py` preserves `dflash2`)*, isolated `expert_profile_save` (`llm_models\sc117-qwen4-iq4_xs\expert-profile-learned.bin`, `40×256`), `vision`: `shapes\q4_lite\engine\0.1.77-...\strata-vision.exe` (`threads: 12`), base `env`: `STRATA_QFUSE=1`, `STRATA_SMALL_UNR=3`, `STRATA_CACHE_MESSAGE_BOUNDARY=1`, `STRATA_KV_PREFETCH=1`, `STRATA_DEQUANT_WIDE=1`, `STRATA_PREFILL_ROUTED_STREAM=1`, `STRATA_SUFFIX_CONS=1`, `STRATA_SUFFIX_DIGIT0=1`.
   - **`Max` (`sc117-qwen4-35b-a3b-iq4_xs-max`):** `1M` (`1048576`), `--prefill 4096 --vram-reserve-mib 1600 --resident-experts --kv int8 --kv-resident 32768 --adapt-swaps 160`, `user_args`: `--spec 6 --draft-conf 0.35`, plus `STRATA_SPEC_COST=1`, `STRATA_SPEC_COUPLED=1`, `STRATA_SPEC_GUMBEL=1`.
   - **`Mid` (`sc117-qwen4-35b-a3b-iq4_xs-mid`, Medium Gaming):** `512K` (`524288`), `--prefill 2048 --vram-reserve-mib 12288 --ram-experts-gb 9 --conversation-cache-mib 0 --kv k8v4 --kv-resident 20480 --adapt-swaps 160`, `user_args`: `--spec 6 --draft-conf 0.35`, plus `STRATA_RAM_ADAPT=2`, `STRATA_RAM_ADAPT2=1`.
   - **`Min` (`sc117-qwen4-35b-a3b-iq4_xs-min`, Heavy AAA Gaming):** `256K` (`262144`), `--prefill 2048 --vram-reserve-mib 15360 --ram-experts-gb 9 --conversation-cache-mib 0 --kv k8v4 --kv-resident 20480 --adapt-swaps 80 --pcie-frac 0.35 --pool-workers 5`, `user_args`: `--spec 6 --draft-conf 0.8`, plus `STRATA_RAM_ADAPT=2`, `STRATA_RAM_ADAPT2=1`, `STRATA_PCIE_MIN1=1`.

### Step 3: Hardware Calibration (Hybrid Profiles, When Idle with `>= 25.8 GiB` Free RAM)

```powershell
python -c "import copy, json, pathlib, sys; sys.path[:0] = [str(pathlib.Path('terminal').resolve()), str(pathlib.Path('terminal/tools').resolve())]; import calibrate as CAL; p = pathlib.Path(r'D:\workspace\github\devxplay-forks\Strata-data\configs\sc117-qwen3.8-flash-next-125b-a6b-iq2_xs.json'); cfg = copy.deepcopy(json.loads(p.read_text('utf-8-sig'))); cfg['args'] = CAL.apply(cfg['args'], {}); print(json.dumps(CAL.run(cfg), indent=1))"
```

> Resolve `"component:..."` `cfg["exe"]` via `serve.server._component_exe(cfg["exe"], cfg)` before calling `CAL.run(cfg)`, and gate `CAL.run` winners against live `:8081` baselines (`CAL.apply` resets existing `--adapt-*`/`--pcie-frac`/`--spec-min-p` to defaults before `MIN_GAIN = 3%`). `Inkling` is excluded (`100%` GPU0 experts, ignores `strata_tune`).

---

## 2. Daily Routine & Golden Health Checklist

Launch one server at a time on `0.0.0.0:8081` (`Ctrl+C` before switching):

```powershell
D:\workspace\github\devxplay-forks\Strata-data\configs\run-unsloth-qwen4-35b-a3b-iq4_xs-max.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-unsloth-qwen4-35b-a3b-iq4_xs-mid.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-unsloth-qwen4-35b-a3b-iq4_xs-min.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-sc117-qwen4-35b-a3b-iq4_xs-max.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-sc117-qwen4-35b-a3b-iq4_xs-mid.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-sc117-qwen4-35b-a3b-iq4_xs-min.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-ista-qwen3.8-flash-next-125b-a6b-iq2_xs.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-sc117-qwen3.8-flash-next-125b-a6b-iq2_xs.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-nokeepai-inkling-2-mini-26.4b-a3.4b-q4_k_m-unbound.bat
```

- **`Qwen4 Max` / `Mid` / `Min` (`logs\{unsloth,sc117}-qwen4-iq4_xs-*.log`):** Confirms `session is up (engine 0.1.77)`, `strata dflash2: 106299-token draft head (170.3 MiB)`, `DFlash2 drafter on`, `PLE direct read probe`, `KV streaming`, `host thread on 14 (--host-core last)`, isolated `llm_models\{unsloth,sc117}-qwen4-iq4_xs\expert-profile-learned.bin`, and `/health` `"images": true, "loaded": true`.
- **`Qwen3.8` (`logs\{ista,sc117}-qwen3.8-iq2_xs.log`):** Confirms `resident RAM mode` (`21.97` / `21.88 GiB`), `expert cache` (`10,039` / `9,736` slots), `DFlash2 drafter on` (`M:\Strata-data\dflash2\qwen3.8-flash-next-dflash2.strata1.q4_0-selq4.pack`), `host thread on 14`, isolated `M:\llm_models\{ista,sc117}-qwen3.8-iq2_xs\expert-profile-learned.bin`, and `/health` `"images": true, "loaded": true`.
- **`Inkling` (`logs\inkling-2-mini-unbound.log`):** Confirms `experts=3072 GPU0 + 0 GPU-1 / 0 host`, `[InkDFlash2] DFlash 2 drafter on` (`432 MiB`), `Auto Host KV Offload` (`55,296` VRAM + host), `[inkling2-vision] picture reader: CPU`, and `/health` `"family": "inkling2", "images": true, "loaded": true`.

---

## 3. What to NEVER Touch (Traps & Lossy Flags)

- ❌ **No `--kv-grow` on `Max` / `Mid` / `Min` / `sc117`:** Hard-disabled by `engine/src/program/generate.cpp:8094` (`o.kv_resident <= 0 && !o.resident_cpu_experts`) and rejected by `strata-q4-lite`.
- ❌ **No `STRATA_FILE_RELEASE=1` on `Qwen4`:** `strata-q4-lite` does not link `FileExpertSource` (`engine/src/q4lite/CMakeLists.txt`).
- ❌ **No lossy quality shortcuts:** Never enable `STRATA_HC_Q8=1`, `STRATA_Q8_INPLACE=1`, `STRATA_ROUTE_RESIDENT=1`, `.strata` `Balanced`/`Compact` packs, `--ple-io ram`, or `--kv k8v4` on `Inkling`.
- ❌ **No `--kv-resident` or `--conversation-cache-mib > 1536` on `sc117` (32 GB RAM):** `FileExpertSource` pins resident experts first, and `--conversation-cache-mib 1536` only parks when free RAM exceeds the `2,560 MiB` floor (otherwise spilling to `Strata-data\conversation-spill\`); `--kv-resident` steals expert RAM.
- ❌ **No `--prefill auto:32768` or `nvidia-smi -pl 510`:** 32K prefill chunks are ~3x slower on 32 GB RAM, and 510W power adds heat with zero decode gain. *(Note: `sc117` `DFlash2` `strata1.q4_0-selq4.pack` replaces `1,137 MiB` `mtp-rt` and increases expert slots `9,393 → 9,736` with `+26.5%` coding / `+20.2%` JSONL in **§6 Round 8**.)*
- ❌ **No `UPDATE.bat` / `START-HERE.bat --update`:** Use **§5** (`strata.py update --no-control --yes`).

---

## 4. Key Tuning Rationale & Hardware Limits

- **CPU Vision (`12` threads, `elastic: true`):** Frees `~1.4 GB` VRAM for GPU expert cache slots on `4090`.
- **`--vram-reserve-mib 1600` (`Max`/`sc117`) / `12288` (`Mid`) / `15360` (`Min`):** Eliminates WDDM page-eviction cliffs (`1600`) or leaves fixed gaming VRAM headroom (`12.64 GiB` / `15.64 GiB` free with `--spec 4`).
- **`--ple-io direct` (`Qwen4`) + `--kv int8 --kv-resident 32768` (`Max`):** Keeps `11.52 GB` PLE on `D:` NVMe (`0` VRAM/RAM) and pins `1M` KV in host RAM (`10.31 GiB`), leaving `9,480` GPU expert slots (`99.4%–99.8%` cache hit).
- **`STRATA_SUFFIX_CONS=1` + `STRATA_SUFFIX_DIGIT0=1` (`Qwen4` `0.1.75.1`):** Zero VRAM/RAM cost on `Max` (`+34.8%` JSONL `351.6 → 474.0 tok/s`), and with `--spec 4` (`-24 MiB` VRAM) raised `Mid` (formerly `Half`, `+12.3%` warm `154.8 → 173.9 tok/s`, `+8.4%` JSONL `172.4 → 186.9 tok/s`) and `Min` (`+6.5%` JSONL `105.8 → 112.7 tok/s` alongside calibration).
- **32 GB RAM Ceiling & ReBAR:** `Gigabyte X570 AORUS ELITE` (`BIOS F32`) has `CSM Disabled`, `Above 4G Enabled`, `Re-Size BAR Auto` (`32,768 MiB` BAR1 active). Upgrading to `64 GB DDR4` is the only hardware change that removes DDR4/SSD tail reads on `sc117` (`> 120–150 tok/s`) and enables `PLE-Q8_0` on `Qwen4`.

> **Rebase Note (`2026-12-09`, upstream `3c18849d1` / feed `seq 154`):** `strata-engine` and `strata-inkling` remain `0.1.73` in the live signed feed (despite `docs/data/release.json` `0.1.74` stamp); `strata-q4-lite` was upgraded to `0.1.77` (`84b1e8307f54+cuda13.0`) and verified on `:8081` (see **§6**).

---

## 5. Upgrading & Rollback Procedure

```powershell
# 0. Ensure no strata* process is running (update exits 7 while serving)
Get-Process strata* -ErrorAction SilentlyContinue

# 1. Update engine components via signed feed (keeps repo Control synced)
cd D:\workspace\github\devxplay-forks\Strata\terminal
python strata.py update --no-control --yes

# 2. Update vision.exe in Strata-data\configs\sc117-qwen4-35b-a3b-iq4_xs-*.json (or sc117-qwen3.8-flash-next-125b-a6b-iq2_xs.json) to the new folder
Get-ChildItem "$env:LOCALAPPDATA\Strata\components\shapes\q4_lite\engine" -Directory | Select-Object Name

# Rollback if a release regresses:
python strata.py components rollback
```

---

## 6. Version Log (Verified Runs)

### 2026-12-09 (Round 8) — DFlash2 Across All 5 Profiles, Qwen4 `12-07` MTP Refresh & Lossless A/Bs

- **Phase 0 (`0.1.77` vs `0.1.75.1` Same-Harness Parity Gate):** Pre-warmed coding/JSONL probe confirmed full `0.1.77` parity (`Mid` `140.4 vs 142.6 tok/s`, peak `148.6 vs 147.7`, JSONL `173.0 vs 174.9`; `Min` `86.4 vs 86.8 tok/s`, peak `92.4 vs 88.5`, JSONL `111.5 vs 114.1`) — **kept `0.1.77`**.
- **Phase 1 (Qwen4 `2026-12-07` MTP Refresh):** Rebuilt `llm_models\sc117-qwen4-iq4_xs\mtp-rt` from `Qwen/Qwen4-35B-A3B` (`e45bb952`, `mtp_fetch.py` → `mtp_pack.py --experts q8_0` → `mtp_rt.py`, backup in `mtp-rt.bak`): `Qwen4 Max` (`12-07` MTP) measured `329.4 tok/s` warm med (`363.4` peak), `4,298.2` / `284.1` 5.2K decode, `357.3` JSONL (`20/20`).
- **Phase 2 (`DFlash2` Pack/Fetch & Paired `:8081` A/B):** Promoted `DFlash2` across **all 5 profiles** (note: `qwen4_kind.py:307` strips `dflash2` if `qwen4_mtp_mode == "off"`, so `Mid`/`Min` set `"qwen4_mtp_mode": "auto"` with `"drafting": "dflash2"`):
  - **`Qwen4 Max` (`0.1.77`, `conf=0.35` vs `12-07` MTP):** **`433.3 tok/s`** med (`+31.5%`, peak **`518.6`**, `+42.7%`), `5,601.1` / `300.7` 5.2K (`+5.8%`), **`479.5`** JSONL (`+34.2%`), `9,701` slots (`+226`), `2.30 GiB` free VRAM; clean non-refusal (`400`/`1600` tok).
  - **`Qwen4 Mid` (`0.1.77`, `conf=0.35` vs stock `0.1.77`):** **`188.1 tok/s`** med (`+34.0%`, peak `205.6`), **`208.1`** JSONL (`+20.3%`), `12.74 GiB` free VRAM (`3,710` slots). Rejected `conf=0.7` (`jsonl 106.8`, `-48.7%`).
  - **`Qwen4 Min` (`0.1.77`, `conf=0.8` vs stock `0.1.77`):** **`99.9 tok/s`** med (`+15.6%`, peak `107.9`), **`118.6`** JSONL (`+6.4%`, `405/414` accepted), `15.75 GiB` free VRAM (`2,060` slots). (`conf=0.35` had dropped JSONL to `100.2`.)
  - **`Inkling 2 Mini` (`0.1.73`, `dflash2` vs `off`):** **`206.2 tok/s`** med (**`+102.8%`**, peak `208.0`), **`202.1`** JSONL (**`+102.5%`**), boot `57.46s` (`-18.1s`), **bit-identical greedy parity (`7577c2031bceba7e`)**, `1.69 GiB` free VRAM (`432 MiB` drafter, `55,296` context).
  - **`sc117 IQ2_XS` (`0.1.73`, `strata1.q4_0-selq4.pack` `conf=0.35` vs `mtp-rt`):** **`162.2 tok/s`** med (`+26.5%`, peak `188.7`), **`154.5`** JSONL (`+20.2%`), `9,736` slots (`+343`), `2.24 GiB` free VRAM, `3.94 GiB` free RAM (`+0.52 GiB`). (`conf=0.7` was `123.7` med.)
- **Phase 3 (Single-Factor Lossless Switches):**
  - **Promoted:** `STRATA_PCIE_MIN1=1` on `Qwen4 Min` (**`108.7 tok/s`** med `+8.8%` over `99.9` / `+25.8%` over stock `86.4`, `111.5` JSONL `20/20`); `--conversation-cache-min-tokens 4096` on `sc117` (`162.9 vs 162.2` coding parity, `152.9` JSONL, prevents `<4096`-tok chats from evicting long sessions).
  - **Rejected:** `STRATA_SUFFIX_SHADOW=1` on `Qwen4 Max` (`316.6 vs 433.3` coding `-26.9%`, `433.1 vs 479.5` JSONL `-9.7%`); `STRATA_FUSE_HEAD_GR=1` on `Mid`/`Min` (`171.5` med & `19/20` JSONL on both); `STRATA_PIN_BY_NEED=1` on `Mid`/`Min` (`172.2`/`184.8` on `Mid`); `STRATA_PCIE_MIN1=1` omitted on `Mid` (`pcie-frac 0`, no-op).

| Profile (`Engine`, `DFlash2`) | Boot | Long Prompt / Decode | Warm Med (`3x` Coding) | JSONL (`20/20`) | Free VRAM / RAM |
| --- | --- | --- | --- | --- | --- |
| **`Qwen4 Max`** (`0.1.77`, `q4_0-selq4`, `0.35`) | `24.71s` | `5,601.1` / `300.7 tok/s` *(4.3K)* | **`433.3 tok/s`** *(peak `518.6`)* | **`479.5 tok/s`** | `2.30` / `8.51 GiB` |
| **`Qwen4 Mid`** (`0.1.77`, `q4_0-selq4`, `0.35`) | `20.18s` | — | **`188.1 tok/s`** *(peak `205.6`)* | **`208.1 tok/s`** | `12.74` / `10.17 GiB` |
| **`Qwen4 Min`** (`0.1.77`, `q4_0-selq4`, `0.8` + `PCIE_MIN1`) | `18.19s` | — | **`108.7 tok/s`** *(peak `108.7`)* | **`111.5 tok/s`** | `15.75` / `9.43 GiB` |
| **`Inkling 2 Mini`** (`0.1.73`, `dflash2.safetensors`) | `57.46s` | — | **`206.2 tok/s`** *(peak `208.0`)* | **`202.1 tok/s`** | `1.69` / `7.43 GiB` |
| **`sc117 IQ2_XS`** (`0.1.73`, `strata1`, `0.35` + `cmin=4096`) | `42.35s` | — | **`162.9 tok/s`** *(peak `186.2`)* | **`152.9 tok/s`** | `2.24` / `3.96 GiB` |

### 2026-12-09 — Upstream Rebase (`3c18849d1`), `q4_lite` `0.1.77` Upgrade & `STRATA_SM89_PERF=1` A/B

- **Component Feed & Config Sync (`seq 154`):** Upgraded `strata-q4-lite` `0.1.75.1 → 0.1.77` (`84b1e8307f54+cuda13.0`) via `strata.py update --no-control --yes` and updated `vision.exe` across `sc117-qwen4-35b-a3b-iq4_xs-{max,mid,min}.json`. `strata-engine` (`sc117`) and `strata-inkling` (`Inkling`) remain `0.1.73` in the live signed feed (`up to date`).
- **`#8211` A/B (`STRATA_SM89_PERF=1` on `Qwen4 Max`, `0.1.77`):** **Rejected (`unset` kept).** Paired `:8081` testing showed `STRATA_SM89_PERF=1` diverged on greedy parity (`parity_exact=False`; both non-refusal) and regressed across every metric: warm median `271.7 vs 280.5 tok/s` (`-3.1%`, peak `316.0 vs 323.8`), `4,263`-tok prompt `4,319.1 vs 4,421.7 tok/s` (`-2.3%`), long decode `258.6 vs 274.9 tok/s` (`-5.9%`), and `20/20` JSONL `306.9 vs 309.5 tok/s` (`-0.8%`). Conditional `CAL.run` re-sweep was skipped because stock defaults won and `calibrate.py` is unchanged.
- **Live `:8081` Verification (`2026-12-09`, desktop `568 MiB` VRAM pre-used):**

| Profile (`Engine`) | Boot | Long Prompt / Decode | Warm Med (`3x`) | JSONL (`20/20`) | Vision / Free VRAM / RAM |
| --- | --- | --- | --- | --- | --- |
| **`Qwen4 Max`** (`0.1.77`, `1M`) | `29.28s` | `4,421.7` / `274.9 tok/s` *(4.3K)* | **`280.5 tok/s`** *(peak `323.8`)* | `309.5 tok/s` | `"red"` / `1.87` / `3.98 GiB` |
| **`Qwen4 Mid`** (`0.1.77`, `512K`) | `20.23s` | `911.9` / `126.0 tok/s` *(2.6K)* | **`132.1 tok/s`** *(peak `141.2`)* | `163.1 tok/s` | `"red"` / `12.19` / `6.47 GiB` |
| **`Qwen4 Min`** (`0.1.77`, `256K`) | `18.16s` | `682.1` / `74.3 tok/s` *(2.6K)* | **`78.5 tok/s`** *(peak `84.2`)* | `88.3 tok/s` | `"red"` / `15.20` / `8.80 GiB` |
| **`sc117 IQ2_XS`** (`0.1.73`, `262K`) | `40.85s` | — | `65.9 tok/s` *(smoke)* | — | `/health` OK / `1.81` / `3.41 GiB` |
| **`Inkling 2 Mini`** (`0.1.73`, `1M`) | `77.03s` | — | `101.7 tok/s` *(smoke)* | — | `/health` OK / `1.04` / `3.06 GiB` |

### 2026-12-08 — Full `<provider>-<model full name>-<quant>-<variant>` Config & Launcher Alignment

- Renamed all 5 `Strata-data\configs\` `.json` + `run-*.bat` pairs (and updated each `.bat` `--config` path) to match exact `model_name` stems (`sc117-qwen4-35b-a3b-iq4_xs-{max,mid,min}`, `sc117-qwen3.8-flash-next-125b-a6b-iq2_xs`, `nokeepai-inkling-2-mini-26.4b-a3.4b-q4_k_m-unbound`); existing historical `Strata-data\logs\` filenames were kept unchanged.

### 2026-12-06 — `SC117` Abliterated Qwen4 Cutover & Unified Config Naming

- **Model Cutover (`SC117/Qwen4-35B-A3B-abliterated-UD-GGUF` `UD-IQ4_XS`):** Replaced censored `Qwen4-35B-A3B` weights with `SC117` abliterated `UD-IQ4_XS` (`trunk40-UD-IQ4_XS.gguf`, standalone `iq_pack.py --compat-bf16` pack in `packs\sc117-qwen4-iq4_xs\`), reusing shared Unsloth `UD-Q4_K_XL` PLE shard 2, `mmproj-BF16.gguf`, and `mtp-rt\`; deleted censored artifacts and raw abliterated shard 1 post-gate (`109.14 GiB` free on `D:`).
- **Unified Naming (`Strata-data\{configs,logs}\` + `~/.pi/agent/`):** Dropped the `strata-` prefix across all 5 `.json`, `run-*.bat`, and `.log` triplets (`sc117-qwen4-iq4_xs-{max,mid,min}`, `sc117-qwen3.8-iq2_xs`, `inkling-2-mini-unbound`) and updated `dotfiles\pi\agent\{models,settings}.json`.
- **Side-by-Side `:8081` Verification (`0.1.75.1`):**
  - **`sc117-qwen4-iq4_xs-max` (`Max`, `1M`):** Boot `28.83s`, `5.2K` `4,858.8` / `277.5 tok/s`, warm `334.8 tok/s` (`MTP` `81.8%–84.2%`), JSONL `348.9 tok/s`, CPU vision `"red"`, `2.21 GiB` free VRAM; dual-mode refusal probe (`none` `269 tok` / `high` `1,585 tok`) passed with `finish_reason="stop"`, zero refusals, and zero loops.
  - **`sc117-qwen4-iq4_xs-mid` (`Mid`, `512K`):** Boot `20.20s`, `3.1K` `1,087.0` / `120.1 tok/s`, JSONL `174.4 tok/s`, CPU vision `"red"`, `12.64 GiB` free VRAM (`>= 12.4 GiB`).
  - **`sc117-qwen4-iq4_xs-min` (`Min`, `256K`):** Boot `17.16s`, `3.1K` `1,051.0` / `74.8 tok/s`, JSONL `91.2 tok/s`, CPU vision `"red"`, `15.64 GiB` free VRAM (`>= 15.4 GiB`).

### 2026-12-06 (Round 7) — Multi-Model Calibration Sweeps & `Half`/`Min` Suffix Drafter

- **Calibration & A/B Summary:**
  - **`Qwen4 Full` (`0.1.75.1`):** Targeted `pcie_frac` (`0.0`/`0.2`: `302.2 tok/s`), `spec_min_p` (`0.3`/`0.5`/`0.7`: `302.2–302.3 tok/s`), and `pool_workers` (`2–7`: `299.9–300.9 tok/s`) confirmed existing config sits at ceiling — **unchanged**.
  - **`Qwen4 Half` (`0.1.75.1`):** `CAL.run` confirmed `pcie_frac=0.0` default (`131.7 vs 131.7`), `7` workers (`141.2 tok/s`), and `settings: {}` (`<3%` `MIN_GAIN`); isolated `:8081` A/B promoted `STRATA_SUFFIX_CONS=1` + `DIGIT0=1` + `--spec 4` (`+12.3%` warm `173.9 vs 154.8`, `+10.0%` 3.1K decode `126.4 vs 114.9`, `+8.4%` JSONL `186.9 vs 172.4`, `-24 MiB` VRAM).
  - **`Qwen4 Min` (`0.1.75.1`):** `CAL.run` promoted `--pool-workers 5` (`100.8 vs 97.8`, `+3.1%`) and `--adapt-every 1 --adapt-swaps 80 --adapt-decay 0.97` (`118.1 vs 112.6`, `+4.9%`); `:8081` gate promoted `--pcie-frac 0.35 --pool-workers 5 --adapt-swaps 80 --spec 4` + `STRATA_SUFFIX_CONS=1` + `DIGIT0=1` (JSONL `112.7 vs 105.8`, `+6.5%`, `-24 MiB` VRAM).
  - **`sc117 IQ2_XS` (`0.1.73`):** `CAL.run` (`26.44 GiB` free RAM) kept `7` workers (`100.2 tok/s`) and `1/160/0.97` (`98.4 vs 95.9` default), while `0.90/0.30` beat `0.0/0.5` (`98.0 vs 95.1`, `+3.0%`); `:8081` gate promoted `--pcie-frac 0.90 --spec-min-p 0.30` (`+6.4%` 3.1K decode `100.4 vs 94.4`, `+3.9%` JSONL `106.8 vs 102.8`, peak `170.9 vs 166.1 tok/s`).
  - **`Inkling 2 Mini` (`0.1.73`):** Excluded from calibration (`100%` GPU0 experts, ignores `strata_tune`); live `:8081` parity verified.

| Profile (`Engine`) | Boot | 5.2K Prompt / Decode | Warm Med (`3x`) | JSONL | Free VRAM / RAM |
| --- | --- | --- | --- | --- | --- |
| **`Qwen4 Full`** (`0.1.75.1`, `1M`) | `27.35s` | `5,127.6` / `269.8 tok/s` | **`344.0 tok/s`** | `352.1 tok/s` | `2.20` / `8.37 GiB` |
| **`Qwen4 Half`** (`0.1.75.1`, `512K`) | `21.18s` | `1,084.4` / `119.2 tok/s` | **`180.1 tok/s`** *(peak `191.2`)* | `169.5 tok/s` | `12.64` / `9.21 GiB` |
| **`Qwen4 Min`** (`0.1.75.1`, `256K`) | `18.68s` | `1,014.4` / `84.1 tok/s` | `105.3 tok/s` *(run2 `107.5`)* | `111.8 tok/s` | `15.64` / `8.88 GiB` |
| **`sc117 IQ2_XS`** (`0.1.73`, `262K`) | `43.38s` | `992.2` / `95.5 tok/s` | `119.2 tok/s` *(peak `176.5`)* | `112.4 tok/s` | `2.13` / `1.43 GiB` |
| **`Inkling 2 Mini`** (`0.1.73`, `1M`) | `78.59s` | — | `103.4 tok/s` | — | `1.43` / `7.53 GiB` |

### 2026-12-06 (Round 6) — `q4_lite` `0.1.75.1` Update, Out-of-Git Configs & Suffix Drafter A/B

- **Component Feed & Binary State:** `strata-q4-lite` upgraded `0.1.74 → 0.1.75.1` (`strata.exe` + `strata-vision.exe`); `strata-engine` (`sc117`) and `strata-inkling` (`Inkling`) remain at `0.1.73` (latest in signed feed `seq 149`). Repo `0.1.75.1` delta (`afac607c6..209be8e61`) only changed `.strata` `q4lite/` + opt-in `STRATA_SUFFIX_CONS` / `STRATA_SUFFIX_DIGIT0` (`generate.cpp:16971,25618`).
- **`LCZ_ME_REVIEW_2026-12-06.md` Final Verdicts:** `0.1.75.1` update **executed**; `reasoning_effort="none"` pinning **adopted**; `--kv-grow` **rejected** (`generate.cpp:8094` hard-incompatible with `--kv-resident` / `--resident-experts` / `--ram-experts-gb`); `.strata` `Balanced`/`Compact` & `PLE-Q8_0` **skipped** (`qwen4_fit.py:546` notes `0.1.75.1` 4090 `Ultra` MTP regression `88 vs 95 tok/s`); `dflash2` on `sc117` **skipped** (`~1.2 GB` VRAM slot trade vs `78–88%` MTP).

| Profile (`Engine`) | Boot | 3.1K Prompt / Decode | Warm Med (`3x`) | Free VRAM / RAM | Round 6 Notes |
| --- | --- | --- | --- | --- | --- |
| **`Qwen4 Full`** (`0.1.75.1`, `1M`) | `26.70s` | `4,667.7` / `279.9 tok/s` | **`284.5 tok/s`** *(peak `301.1`)* | `2.21` / `8.01 GiB` | **Kept `STRATA_SUFFIX_CONS=1` + `DIGIT0=1`**: `100.0%` general parity (`284.5 vs 284.4`) + **`+34.8%`** structured JSONL (`474.0 vs 351.6 tok/s`) |
| **`Qwen4 Half`** (`0.1.75.1`, `512K`) | `21.22s` | `961.2` / `119.0 tok/s` | `161.5 tok/s` *(run3 `164.5`)* | `12.66` / `10.52 GiB` | Clean `0.1.75.1` parity (`Full` predecessor left `10.52 GiB` free RAM vs idle `11.50 GiB`) |
| **`Qwen4 Min`** (`0.1.75.1`, `256K`) | `18.65s` | `695.7` / `83.6 tok/s` | `113.7 tok/s` *(run3 `113.8`)* | `15.66` / `12.45 GiB` | Clean `0.1.75.1` parity |
| **`sc117 IQ2_XS`** (`0.1.73`, `262K`) | `42.31s` | — | `110.7 tok/s` *(smoke)* | `2.14` / `3.51 GiB` | Live `:8081` smoke check OK (`/health` `200`, `images: true`, `loaded: true`) |
| **`Inkling 2 Mini`** (`0.1.73`, `1M`) | `75.59s` | — | `110.8 tok/s` *(smoke)* | `1.44` / `6.97 GiB` | Live `:8081` smoke check OK (`/health` `200`, `images: true`, `loaded: true`) |

### 2026-12-05 (Rounds 4–5) — Lossless Gaming Tiers, Unique Model IDs & Ceiling Verification

- **Round 5 (`0.1.74` / `0.1.73`):** Confirmed lossless ceiling across all 4 MoE profiles (`Full` `270.1` warm / `284.3` 3.1K, `Half` `176.9` warm / `12.68 GiB` VRAM / `11.50 GiB` RAM free, `Min` `126.9` warm / `15.68 GiB` VRAM / `13.46 GiB` RAM free, `sc117` `158.2–169.4`). Reverted `STRATA_RESIDENT_PIN=0`, `--ram-experts-gb 8/7/6`, `--prefill 1024`/`6144`, `--spec 2` (`Full`), and `STRATA_SMALL_UNR=3` (`sc117`).
- **Round 4:** Lowering `Half`/`Min` context (`512K`/`256K`) + `--conversation-cache-mib 0` + `--prefill 2048` gained `+4.17 GiB` RAM / `+23.8%` decode on `Half` (`182.1 tok/s`) and `+6.19 GiB` RAM / `+64.1%` decode on `Min` (`135.7 tok/s`), while `qwen4_kind.py` `_resolve_build` enabled unique `-half`/`-min` model IDs without breaking vision/MTP. `STRATA_GRAPH_PRIO=1` failed and was reverted on all 4 profiles.

---

## 7. Execution Rulings — DFlash2 & Lossless Tuning (Completed 2026-12-09)

- **Executed Phases 0–3** on `0.0.0.0:8081` (results in **§6 Round 8**) and wrote verified winners to all 5 out-of-git configs in `D:\workspace\github\devxplay-forks\Strata-data\configs\`.
- **Key Config/Tool Rulings:**
  - `Qwen4` GGUF configs require `"qwen4_mtp_mode": "auto"` alongside `"drafting": "dflash2"` because `"qwen4_mtp_mode": "off"` triggers `qwen4_kind.draft_layer_off` (`terminal/serve/qwen4_kind.py:307`) and strips DFlash2.
  - `Qwen4 Min` (`2,060` slots) uses `--draft-conf 0.8` + `STRATA_PCIE_MIN1=1` (instead of `0.35`, which regressed JSONL `-10%`).
  - `sc117` uses `"draft_model"` pointing to `qwen3.8-flash-next-dflash2.strata1.q4_0-selq4.pack` (`ensure_tuned`) because its `sc117-` prefix bypasses `_SUPPORTED_NAME`.
  - Excluded non-goals remained untouched (`--rope-scaling yarn`, `STRATA_SM89_PERF=1`, `GSQ-RCO-IQ3_XXS`, `--kv q4_0`, `STRATA_ROUTE_RESIDENT`, `STRATA_SELECT_F16=3`).
---

## 8. Dual Unsloth Official & SC117 Qwen4 (`UD-IQ4_XS`) + Pi Config (Executed & Verified 2026-12-09)

> **Status:** **Executed & Verified** (`2026-12-09`). Zero engine code changes; both `Strata` (`0.1.77`) and `seppia` share `~13.4 GiB` byte-identical official sidecars under `llm_models\unsloth-qwen4-iq4_xs\` and switch cleanly between censored (`unsloth-*`) and uncensored (`sc117-*`) on `0.0.0.0:8081`.

### Calls Made

- **Shard-1-only intake:** `terminal/tools/qwen4_split_gguf.py` reads only shard 1 (`UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, `~19.1 GiB`) and drops `per_layer_token_embd.weight`; do not re-download Unsloth's `10.73 GiB` shard 2.
- **Standalone `Strata` pack:** `terminal/tools/iq_pack.py:663` forbids `--base` with `--compat-bf16`, so `unsloth` uses its own standalone `Strata-data\packs\unsloth-qwen4-iq4_xs\` (`+0.76 GiB`).
- **Canonical official directory:** Move shared official sidecars from `llm_models\sc117-qwen4-iq4_xs\` into `llm_models\unsloth-qwen4-iq4_xs\` so `unsloth-qwen4-iq4_xs\` is complete and `sc117-qwen4-iq4_xs\` retains only its differing `trunk40-UD-IQ4_XS.gguf` and isolated `expert-profile-learned.bin`.
- **Cleanup:** Delete `sc117-qwen4-iq4_xs\mtp-rt.bak\` (`-0.86 GiB`) when moving `mtp-rt\`.
- **Pi routing (`magpie`-only):** Register `unsloth-qwen4-35b-a3b-iq4_xs-{max,mid,min}` alongside `sc117-*` under `"magpie"` in `~/.pi/agent/models.json` (`"local"` provider removed as unneeded); keep `defaultModel: "group/gemini-4-hydrogen"` in `~/.pi/agent/settings.json` with `unsloth-*` ordered above `sc117-*` in `enabledModels`.

### Target Storage Layout & `D:` Budget

```text
llm_models\
├── unsloth-qwen4-iq4_xs\                               (Canonical baseline)
│   ├── trunk40-UD-IQ4_XS.gguf                          (+18.55 GiB, split from unsloth shard 1)
│   ├── expert-profile-learned.bin                      (new, <=80 KB)
│   ├── Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf    (10.73 GiB, moved from sc117)
│   ├── mmproj-BF16.gguf                                (0.84 GiB, moved from sc117)
│   ├── dflash2\                                        (0.74 GiB, moved from sc117)
│   ├── mtp-rt\                                         (0.86 GiB, moved from sc117)
│   └── expert-profile-40x256.bin                       (80 KB, moved from sc117)
└── sc117-qwen4-iq4_xs\                                 (Uncensored diffs only)
    ├── trunk40-UD-IQ4_XS.gguf                          (18.55 GiB, kept)
    └── expert-profile-learned.bin                      (80 KB, kept)

Strata-data\packs\unsloth-qwen4-iq4_xs\                 (+0.76 GiB via iq_pack.py --compat-bf16)
Strata-data\dflash2\qwen4-35b-a3b-dflash2.q4_0-selq4.pack (shared in place, 212.3 MiB)
```

- **Net Permanent `D:` Delta:** `+18.46 GiB` (`+18.55` trunk + `+0.76` pack `- 0.86` `mtp-rt.bak`), leaving **`~83.6 GiB` free** out of `102.11 GiB` *(temporary `~38 GiB` peak before deleting raw shard 1)*.

### Config & `~/.pi/agent/` Changes

1. **Update 6 existing `sc117` configs/launchers:** Re-point `--ple-gguf` / `--ple-path`, `--expert-profile`, `qwen4_mtp`, `--drafter-path`, and `--vision` / `vision.mmproj` in `Strata-data\configs\sc117-qwen4-35b-a3b-iq4_xs-{max,mid,min}.json` and `seppia-data\configs\run-sc117-qwen4-35b-a3b-iq4_xs-{max,mid,min}.bat` to `llm_models\unsloth-qwen4-iq4_xs\`.
2. **Add 9 `unsloth` configs/launchers:** Clone `Strata-data\configs\unsloth-qwen4-35b-a3b-iq4_xs-{max,mid,min}.json` + `run-unsloth-*.bat` and `seppia-data\configs\run-unsloth-qwen4-35b-a3b-iq4_xs-{max,mid,min}.bat` using `unsloth-qwen4-iq4_xs\trunk40-UD-IQ4_XS.gguf` (including `vision.model`), `packs\unsloth-qwen4-iq4_xs`, `unsloth-qwen4-iq4_xs\expert-profile-learned.bin`, `logs\unsloth-qwen4-iq4_xs-*.log`, and `model_name` / `--model-id` = `unsloth-qwen4-35b-a3b-iq4_xs-{max,mid,min}`.
3. **Update `~/.pi/agent/models.json` & `settings.json`:** Register `unsloth-qwen4-35b-a3b-iq4_xs-{max,mid,min}` alongside `sc117-*` under `"magpie"` (matching `1M`/`512K`/`256K` `contextWindow` and `maxTokens`; `"local"` provider removed), and enable all 6 under `magpie/` in `settings.json` `enabledModels` (`unsloth-*` ordered above `sc117-*`, `defaultModel` kept as `"group/gemini-4-hydrogen"`).

### Executed Verification (`2026-12-09`)

1. **Intake & Pack:** Downloaded `unsloth/Qwen4-35B-A3B-GGUF` `UD-IQ4_XS-00001-of-00002.gguf` (`19.11 GiB` in `98.9s`), split via `qwen4_split_gguf.py` (`1021` tensors, trunk `40`, `320` splits), built standalone `Strata-data\packs\unsloth-qwen4-iq4_xs\` via `iq_pack.py --compat-bf16` (`901` tensors, `252` native, `0.75 GiB` arena), deleted `_dl\` raw shard 1 and `sc117-qwen4-iq4_xs\mtp-rt.bak\`; **`83.64 GiB` free** confirmed on `D:`.
2. **Pi & Config Validation:** Confirmed NTFS hardlinks intact (`same_inode=True`) between `D:\workspace\github\devxpain\dotfiles\pi\agent\{models,settings}.json` and `~/.pi/agent/{models,settings}.json` (`35,762 B` / `2,316 B` valid JSON); verified `server.engine_args` (`--draft dflash2`, `--draft-conf 0.35/0.35/0.8`) and all disk paths across all 6 Strata JSONs, 6 Strata `.bat`s, and 6 `seppia` `.bat`s.
3. **Live `:8081` Boot-Smoke (`127.0.0.1:8081/v1`):**
   - `Strata unsloth-max`: `boot=24.42s`, `models=['unsloth-qwen4-35b-a3b-iq4_xs-max']`, `chat=200` (`'OK'`)
   - `Strata sc117-max`: `boot=25.36s`, `models=['sc117-qwen4-35b-a3b-iq4_xs-max']`, `chat=200` (`'OK'`)
   - `seppia unsloth-max`: `boot=18.26s`, `models=['unsloth-qwen4-35b-a3b-iq4_xs-max']`, `chat=200` (`'OK'`)
   - `seppia sc117-max`: `boot=12.17s`, `models=['sc117-qwen4-35b-a3b-iq4_xs-max']`, `chat=200` (`'OK'`)
   - **Full `23/23` Static Check:** Verified JSON syntax, `server.engine_args()`, and all referenced file/directory paths across `8/8` `Strata-data\configs\*.json`, `8/8` `Strata-data\configs\run-*.bat`, and `7/7` `seppia-data\configs\run-*.bat` (`missing=[]`); confirmed `../seppia/src/models/qwen4` uses no `qcache` (no cache collision with `inkling2` in `seppia-data\qcache`).
   - Note: With `"local"` removed from `~/.pi/agent/`, ensure the external `magpie` gateway (`100.119.221.61:3425`) maps `unsloth-qwen4-35b-a3b-iq4_xs-{max,mid,min}` to `:8081`.
---

## 9. Dual `ISTA-DASLab` (Main) & `SC117` (Diff) Qwen3.8 (`GSQ-RCO IQ2_XS`) + Pi Config (Executed & Verified 2026-12-11)

> **Status:** **Executed & Verified** (`2026-12-11`). Adds official `ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF` (`IQ2_XS`) as the main Qwen3.8 baseline alongside renamed `SC117` (`sc117-qwen3.8-iq2_xs`), sharing `00002` PLE (`26.82 GiB`, SHA `316b46f3...`), `mmproj` (`0.85 GiB`), `dflash2` (`0.32 GiB`), and `dense.bin` (`1.43 GiB` NTFS-hardlinked). Qwen3.8 remains `Strata`-only (`0.1.73`; `seppia` has no `Qwen3.8` support). **Qwen4 (`UD-IQ4_XS` across `Strata` + `seppia`) remains untouched.**

### Calls I Made

- **Why `ISTA GSQ-RCO IQ2_XS` instead of `Unsloth UD-IQ2_XS`:** Fits `100%` in `24 GB VRAM + 32 GB RAM` (`36.53 GiB` vs `43.79 GiB` on `UD-IQ2_XS`, `0` cold SSD reads, `162.9 tok/s` class), matches `AGENTS.md` (`ISTA-DASLab → Unsloth → Gyro`), shares the exact `26.82 GiB` PLE shard (`316b46f3...`) already on `D:`, and keeps **`42.13 GiB` free** on `D:` (vs `~26.6 GiB`).
- **Why Qwen4 stays on `Unsloth UD-IQ4_XS` + `seppia`:** `ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF` stops at `3.50 bpw` (`IQ3_S`; `SC117` only abliterated `IQ2_S`/`IQ3_XXS`, no `IQ4_XS`), `seppia` lacks `IQ1..IQ3` kernels, and `UD-IQ4_XS` (`top1=97.05%`, `KL=0.0207`) already beats 3-bit `GSQ-RCO` on 5-domain PPL (`4–5%` lower) while running in both `Strata` (`433 tok/s`) and `seppia` (`14.2K` prefill / `844 tok/s` HumanEval).
- **Main vs diff folders (mirroring Qwen4 §8):** Moved shared `00002-of-00002.gguf` (`26.82 GiB`) and `mmproj-Qwen3.8-Flash-Next-BF16.gguf` (`0.85 GiB`) into `llm_models\ista-qwen3.8-iq2_xs\`; renamed `llm_models\sc117-IQ2_XS\` → `llm_models\sc117-qwen3.8-iq2_xs\` and `Strata-data\packs\sc117-iq2_xs\` → `Strata-data\packs\sc117-qwen3.8-iq2_xs\`. Kept an NTFS hardlink to `00002` inside `sc117-qwen3.8-iq2_xs\` (`0` extra GiB, required by `gguf_split_paths`).
- **Isolated expert profiles & hardlinked `dense.bin`:** Moved `Strata-data\expert-profile-learned.bin` (`196,632 B`, `48×512`) into `llm_models\sc117-qwen3.8-iq2_xs\expert-profile-learned.bin`, seeded an isolated copy into `llm_models\ista-qwen3.8-iq2_xs\expert-profile-learned.bin` (required so `--prefill auto:16384` remains active per `generate.cpp:5405`, updated independently by `expert_profile_save`), packed `Strata-data\packs\ista-qwen3.8-iq2_xs\` via `iq_pack.py`, and NTFS-hardlinked its byte-identical `dense.bin` (`1.43 GiB`, SHA `d2af3d83...`) to `packs\sc117-qwen3.8-iq2_xs\dense.bin`.
- **Pi routing (`magpie`-only):** Registered `ista-qwen3.8-flash-next-125b-a6b-iq2_xs` above `sc117-qwen3.8-flash-next-125b-a6b-iq2_xs` in `~/.pi/agent/{models,settings}.json` (`262144` context, `["text", "image"]`).

### Storage Layout (`D:` `78.67 GiB` Free Before -> `42.13 GiB` Free After, `+36.54 GiB` Net)

```text
llm_models\
├── ista-qwen3.8-iq2_xs\                                                  (Main canonical baseline — 64.20 GiB total)
│   ├── Qwen3.8-Flash-Next-GSQ-RCO-IQ2_XS-00001-of-00002.gguf              (36.53 GiB, ISTA-DASLab, SHA 92cee27a...)
│   ├── Qwen3.8-Flash-Next-GSQ-RCO-IQ2_XS-00002-of-00002.gguf              (26.82 GiB PLE, nlink=2, SHA 316b46f3...)
│   ├── mmproj-Qwen3.8-Flash-Next-BF16.gguf                                (0.85 GiB, moved from sc117-IQ2_XS)
│   └── expert-profile-learned.bin                                         (196,632 B, isolated)
└── sc117-qwen3.8-iq2_xs\                                                   (Renamed from sc117-IQ2_XS\ — 36.94 GiB unique diff)
    ├── Qwen3.8-Flash-Next-GSQ-RCO-abliterated-IQ2_XS-00001-of-00002.gguf  (36.94 GiB, kept)
    ├── Qwen3.8-Flash-Next-GSQ-RCO-abliterated-IQ2_XS-00002-of-00002.gguf  (0 extra GiB, NTFS hardlink -> ista 00002, nlink=2)
    └── expert-profile-learned.bin                                         (196,632 B, moved from Strata-data\)

Strata-data\packs\
├── ista-qwen3.8-iq2_xs\                                                   (Main pack — dense.bin hardlinked nlink=2, +0.01 GiB)
└── sc117-qwen3.8-iq2_xs\                                                  (Renamed from sc117-iq2_xs\, dense.bin hardlinked nlink=2)
Strata-data\dflash2\qwen3.8-flash-next-dflash2.strata1.q4_0-selq4.pack     (shared in place, 0.32 GiB)
```

### Executed Verification (`2026-12-11`)

1. **Intake & Pack:** Downloaded `ISTA-DASLab/Qwen3.8-Flash-Next-GSQ-RCO-GGUF` `IQ2_XS-00001-of-00002.gguf` (`39,225,954,592 B` / `36.53 GiB`, SHA-256 `92cee27ae5bbadcd732416a0f7a7f0acc092399dbbe8f5a5efa707c2ec0a49d7` verified); packed `Strata-data\packs\ista-qwen3.8-iq2_xs\` via `terminal\tools\iq_pack.py` (`1,079` tensors, `302` native, `1.43 GiB` arena); hardlinked `00002` PLE (`nlink=2`) and byte-identical `dense.bin` (`d2af3d83...`, `nlink=2`); **`42.13 GiB` free** confirmed on `D:`.
2. **Static Audit & Pi (`~/.pi/agent/`):** Verified JSON syntax, `server.engine_args()`, and all referenced file/dir paths across `9/9` `Strata-data\configs\*.json`, `9/9` `Strata-data\configs\run-*.bat` (`missing=[]`), and `~/.pi/agent/{models,settings}.json` (`47` magpie models, no `"local"`, `ista-qwen3.8` ordered above `sc117-qwen3.8`).
3. **Live `:8081` Boot-Smoke (`127.0.0.1:8081/v1`):**
   - `sc117`: `boot=42.35s`, `9,736` GPU slots (`13.07 GiB` VRAM, `1,746 MiB` free), `20.20 GiB` resident RAM (`0` file reads), `DFlash2` on (`15 ms`), `images=True`, `models=['sc117-qwen3.8-flash-next-125b-a6b-iq2_xs']`, `chat=200` (`'OK'`).
   - `ista`: `boot=37.95s` (`39.32s` cold), `10,039` GPU slots (`13.47 GiB` VRAM, `1,746 MiB` free), `20.29 GiB` resident RAM (`0` file reads), `DFlash2` on (`9 ms`), `images=True`, `models=['ista-qwen3.8-flash-next-125b-a6b-iq2_xs']`, `chat=200` (`'OK'`, `28` completion / `25` reasoning tokens).
   - Note: Ensure the external `magpie` gateway (`100.119.221.61:3425`) maps `ista-qwen3.8-flash-next-125b-a6b-iq2_xs` to `:8081`.

---

## 10. Move Dual Qwen3.8 (`ISTA` + `SC117`) Completely to `M:` (Executed & Verified 2026-12-11)

> **Status:** **Executed & Verified** (`2026-12-11`). Moved all Qwen3.8 (`ISTA` + `SC117`) weights, packs, and `dflash2` from `D:` NVMe (`42.11 GiB` free before) to `M:` SATA (`PLEXTOR PX-256M6Pro`, `218.1 GiB` free before), mirroring Inkling's `M:`/`D:` split while keeping `Strata-data\configs\` and `Strata-data\logs\` unified on `D:`. Unused legacy Qwen3.8 `mtp\` (`~6.46 GiB`, replaced by `DFlash2` `--draft-fallback none`) was subsequently removed. **Qwen4 (`UD-IQ4_XS` across `Strata` + `seppia`) and `Inkling` remain untouched.**

### Calls I Made

- **Mirror Inkling's `M:`/`D:` boundary:** Moved `llm_models\{ista,sc117}-qwen3.8-iq2_xs\`, `Strata-data\packs\{ista,sc117}-qwen3.8-iq2_xs\`, and Qwen3.8's `dflash2` files (`qwen3.8-flash-next-dflash2.strata1.q4_0-selq4.pack*`, `draft_vocab.bin`, `LICENSE-dflash2-tuned`, `NOTICE-dflash2-tuned.md`) to `M:\`; kept `Strata-data\{configs,logs}\` on `D:` and kept `qwen4-35b-a3b-dflash2.q4_0-selq4.pack*` untouched on `D:`. Deleted unused legacy Qwen3.8 `mtp\` (`~6.46 GiB` freed).
- **SATA boot tradeoff accepted:** `M:` (`PLEXTOR PX-256M6Pro`) extends `~35.5 GiB` cold startup load from `~38–42s` to `~110–113s` (`110.30s` `ista` / `112.82s` `sc117`); steady-state generation is unaffected (`--resident-experts` runs in VRAM + RAM with `0` cold SSD reads and `--conversation-cache-mib 1536` is RAM-only). Windows pagefile (`32–64 GB`) remains on `D:` NVMe.
- **Isolated `expert-profile-learned.bin` (`196 KB`) inside `M:\llm_models\`:** Kept per-model profile files inside `M:\llm_models\{ista,sc117}-qwen3.8-iq2_xs\` (`196,632 B`); dropped empty `sc117-qwen3.8-iq2_xs\.cache\huggingface\` on purge instead of copying it.
- **Copy + Re-Hardlink + Verify `:8081` before purging `D:`:** Copied to `M:`, recreated `M:`-side NTFS hardlinks (`00002` PLE `26.82 GiB` + `dense.bin` `1.43 GiB`, `nlink=2`), verified SHA-256/`os.path.samefile == True` and live `:8081` smoke on both `ista` and `sc117` from `M:`, and then purged `D:` copies and unused legacy `mtp\` (**`151.47 GiB` free** on `D:`, **`115.19 GiB` free** on `M:`).
- **No `run-*.bat` or `~/.pi/agent/` edits:** Launchers reference `--config D:\...\Strata-data\configs\*.json`, and `~/.pi/agent/{models,settings}.json` only reference `model_name` via `magpie`.

### Storage Layout (`D:` `42.11 → 151.47 GiB` Free; `M:` `218.10 → 115.19 GiB` Free)

```text
M:\llm_models\
├── ista-qwen3.8-iq2_xs\                                                  (Main canonical baseline — 64.20 GiB total)
│   ├── Qwen3.8-Flash-Next-GSQ-RCO-IQ2_XS-00001-of-00002.gguf              (36.53 GiB, SHA 92cee27ae5bb...)
│   ├── Qwen3.8-Flash-Next-GSQ-RCO-IQ2_XS-00002-of-00002.gguf              (26.82 GiB PLE, nlink=2, SHA 316b46f3a2db...)
│   ├── mmproj-Qwen3.8-Flash-Next-BF16.gguf                                (0.85 GiB, SHA 2e788f8c511d...)
│   └── expert-profile-learned.bin                                         (196,632 B, isolated)
└── sc117-qwen3.8-iq2_xs\                                                   (36.94 GiB unique diff)
    ├── Qwen3.8-Flash-Next-GSQ-RCO-abliterated-IQ2_XS-00001-of-00002.gguf  (36.94 GiB, SHA 4acc3ebb5050...)
    ├── Qwen3.8-Flash-Next-GSQ-RCO-abliterated-IQ2_XS-00002-of-00002.gguf  (0 extra GiB, NTFS hardlink -> M:\...\ista 00002, nlink=2)
    └── expert-profile-learned.bin                                         (196,632 B, isolated)

M:\Strata-data\
├── packs\{ista,sc117}-qwen3.8-iq2_xs\                                     (1.45 GiB total; dense.bin hardlinked nlink=2, SHA d2af3d8331e5...)
└── dflash2\                                                               (0.32 GiB; qwen3.8-*, SHA 4df2e5ab2b47..., draft_vocab.bin, LICENSE-*, NOTICE-*)
```

### Executed Verification (`2026-12-11`)

1. **Transfer, Hardlinks & Parity:** Copied Qwen3.8 to `M:`, recreated `M:`-side NTFS hardlinks (`os.path.samefile == True`, `nlink=2` on both `00002` PLE `28,800,138,432 B` and `dense.bin` `1,538,035,200 B`), and verified matching SHA-256 hashes across `ista 00001`, `00002` PLE, `sc117 00001`, `mmproj`, `dense.bin`, and `qwen3.8-flash-next-dflash2.strata1.q4_0-selq4.pack`.
2. **Static Config Audit (`Strata-data\configs\`):** Updated `{ista,sc117}-qwen3.8-flash-next-125b-a6b-iq2_xs.json` to `M:\` paths; verified `server.engine_args()`, path existence (`9/9` JSONs, `9/9` `.bat` launchers, `missing=[]`), zero stale `D:\` weight/pack/`dflash2` paths in Qwen3.8 configs, and `qwen4-35b-a3b-dflash2.q4_0-selq4.pack*` untouched on `D:`.
3. **Live `:8081` Boot-Smoke (`M:` → `127.0.0.1:8081/v1`):**
   - `sc117`: `boot=112.82s`, `9,736` GPU slots, `21.88 GiB` resident RAM (`0` file reads), `DFlash2` on (`16 ms`), `images=True`, `models=['sc117-qwen3.8-flash-next-125b-a6b-iq2_xs']`, `chat=200` (`'OK'`, `20` completion / `17` reasoning tokens, `77.1 tok/s`).
   - `ista`: `boot=110.30s`, `10,039` GPU slots (`13.47 GiB` VRAM), `21.97 GiB` resident RAM (`0` file reads), `DFlash2` on (`10 ms`), `images=True`, `models=['ista-qwen3.8-flash-next-125b-a6b-iq2_xs']`, `chat=200` (`'OK'`, `27` completion / `24` reasoning tokens).
4. **Post-Purge & Cleanup State:** Purged `D:` Qwen3.8 copies and unused legacy Qwen3.8 `mtp\` (`D:` `151.47 GiB` free / `M:` `115.19 GiB` free), leaving `unsloth-qwen4-iq4_xs`, `sc117-qwen4-iq4_xs`, `unsloth-qwen4-iq4_xs\mtp-rt` (`qwen4_mtp`), and `qwen4-35b-a3b-dflash2.q4_0-selq4.pack*` untouched on `D:`.
