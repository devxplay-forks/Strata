# Machine Profile & Performance Setup Guide

> **Hardware Baseline & Canonical Paths** — current engine/calibration readings live in **§6 Version Log**.
>
> - **GPU:** NVIDIA GeForce RTX 4090 (`24 GB` VRAM, PCIe Gen4 x16, Ada `sm_89`, Resizable BAR `32,768 MiB` active)
> - **CPU:** AMD Ryzen 7 3700X (8 Cores / 16 Threads, Zen 2, AVX2)
> - **RAM:** 32 GB DDR4 (`64 GB` NVMe pagefile on `D:`)
> - **OS:** Windows 11 (`CUDA 13`)
> - **Target Models (Multi-Model Setup on `0.0.0.0:8081`, one active at a time):**
>   1. **Model 1 (`SC117 IQ2_XS`, Chinese + deep knowledge):** `SC117/Qwen3.8-Flash-Next-GSQ-RCO-abliterated-GGUF` (`IQ2_XS`, `68.47 GB`) on `component:strata-engine` `0.1.73` (`262K` `k8v4`, CPU vision `12` thr)
>   2. **Model 2 (`Inkling 2 Mini Unbound v2`, English + 1M context):** `nokeepai/Inkling-2-Mini-Unbound-GGUF` (`v2-Q4_K_M.gguf`, `17.78 GB` + `Inkling-2-Mini-Vision.strata` `0.64 GB`) on `component:strata-inkling` `0.1.73` (`1M` `k8v8`, `100%` GPU0 experts, CPU vision `12` thr)
>   3. **Model 3 (`SC117 Qwen4-35B-A3B Abliterated UD-IQ4_XS` — 3-Tier Setup):** `SC117/Qwen4-35B-A3B-abliterated-UD-GGUF` (`UD-IQ4_XS` `20.52 GB` + Unsloth `UD-Q4_K_XL` `IQ4_NL` PLE `11.52 GB` via `--ple-io direct` + `mtp-rt` + `mmproj-BF16.gguf`) on `component:strata-q4-lite` `0.1.75.1` (`Max` `1M`/`int8`, `Mid` `512K`/`k8v4`, `Min` `256K`/`k8v4`, CPU vision `12` thr)
> - **Canonical Paths:** Keep repo at `D:\workspace\github\devxplay-forks\Strata\`, heavy assets in `D:\workspace\github\devxplay-forks\Strata-data\` (Inkling model/pack on `M:\Strata-data\`), and **all local `*.json`, `run-*.bat`, and `logs\` outside git** in `D:\workspace\github\devxplay-forks\Strata-data\{configs,logs}\` (`C:\Users\payne\github\` is only a junction to `D:\workspace\github\`).

---

## 1. Quick Re-Setup Commands

### Step 0: Mandatory OS Prerequisite — Virtual Memory (Pagefile)

On 32 GB RAM Windows, Strata needs `~55–65 GB` commit space to lock resident RAM expert complements; without it, Strata falls back to slow SSD mmap (`17–32 tok/s`).

1. Open `Win + R` → `sysdm.cpl` → **Advanced** → **Performance Settings** → **Advanced** → **Virtual memory → Change**.
2. Uncheck **Automatically manage paging file size for all drives**.
3. On your fastest NVMe SSD (`D:` or `C:`), set **Custom size**: Initial `32768` MB, Maximum `65536` MB → click **Set** → **OK** → reboot.

### Step 1: Model Assets & Packs

1. **`SC117 IQ2_XS` (`D:\workspace\github\devxplay-forks\Strata-data\`):** Place shards 1 & 2 (`68.47 GB`) + `mmproj-Qwen3.8-Flash-Next-BF16.gguf` in `models\sc117-IQ2_XS\`, pack with `terminal\tools\iq_pack.py` into `packs\sc117-iq2_xs\`, and keep `mtp\rt\` (`--native` = shard 1, `--ple-gguf` = shard 2).
2. **`Inkling 2 Mini Unbound v2` (`M:\Strata-data\`):** Place `Inkling-2-Mini-Unbound-v2-Q4_K_M.gguf` + `Inkling-2-Mini-Vision.strata` in `M:\Strata-data\models\inkling-2-mini-unbound-gguf\`, tokenizer in `M:\Strata-data\packs\inkling-2-mini-unbound\tokenizer\`, and cache in `D:\...\Strata-data\conversations\inkling\`.
3. **`SC117 Qwen4 UD-IQ4_XS` (`D:\workspace\github\devxplay-forks\Strata-data\`):** Split `SC117` abliterated shard 1 (`UD-IQ4_XS`) via `terminal\tools\qwen4_split_gguf.py` into `trunk40-UD-IQ4_XS.gguf`, pack standalone with `terminal\tools\iq_pack.py --compat-bf16` into `packs\sc117-qwen4-iq4_xs\`, and keep shared shard 2 (`UD-Q4_K_XL` PLE), `mmproj-BF16.gguf`, `mtp-rt`, and `expert-profile-40x256.bin` in `models\sc117-qwen4-iq4_xs\`.

### Step 2: Out-of-Git Config Invariants (`D:\workspace\github\devxplay-forks\Strata-data\configs\`)

All 5 configs set `"cwd": "D:\\workspace\\github\\devxplay-forks\\Strata"`, `"log": "D:\\workspace\\github\\devxplay-forks\\Strata-data\\logs\\<name>.log"`, `"host": "0.0.0.0"`, `"port": 8081`, and `"api_key": "sk-strata-local"`.

1. **`sc117-qwen3.8-iq2_xs.json` (`component:strata-engine` `0.1.73`):**
   - `model_name`: `sc117-qwen3.8-flash-next-iq2_xs`; `expert_profile_save`: `Strata-data\expert-profile-learned.bin` (`48×512`); `vision`: `engine\0.1.73-...\strata-vision.exe` (`gpu: false, elastic: true, threads: 12`).
   - `args`: `--max-context 262144 --kv k8v4 --prefill auto:16384 --vram-reserve-mib 1600 --resident-experts --mtp-q4 all --mtp-window 32768 --pcie-frac 0.90 --spec-min-p 0.30 --spec 4 --adapt-every 1 --adapt-swaps 160 --adapt-decay 0.97 --adapt-async 1 --host-core last --prompt-cache 8 --prompt-cache-tail --prompt-cache-spread --conversation-cache-mib 1536 --conversation-cache-park-gain 1024 --vision`.
   - `env`: `STRATA_RESIDENT_HEADROOM_GIB=4`, `STRATA_PF_FUSED=1`, `STRATA_SPEC_COUPLED=1`, `STRATA_SPEC_GUMBEL=1`, `STRATA_SPEC_COST=1`, `STRATA_PIN_BY_NEED=1`, `STRATA_PCIE_MIN1=1`, `STRATA_RAM_ADAPT=2`, `STRATA_RAM_ADAPT2=1`, `STRATA_DEQUANT_WIDE=1`, `STRATA_PROMPT_ATTN_IMMA=1`, `STRATA_ATTN_DAILY=1`, `STRATA_GU_SWIGLU=1`, `STRATA_GR_UP75=1`, `STRATA_QSA_ROWS=1`, `STRATA_SIDE_MIXER=2`, `STRATA_CACHE_MESSAGE_BOUNDARY=1`, `STRATA_KV_PREFETCH=1`, `STRATA_PREFILL_ROUTED_STREAM=1`, `STRATA_FUSE_HEAD_GR=1`.
2. **`inkling-2-mini-unbound.json` (`component:strata-inkling` `0.1.73`, `arch`: `inkling2_loop`):**
   - `model_name`: `inkling-2-mini-unbound-v2-q4_k_m`; `"drafting": "off"`; `"inkling_image_max_mp": 1.5`.
   - `args`: `--max-context 1048576 --kv k8v8 --kv-offload auto --chunk 1024 --threads 12 --vision-reader cpu --vision-idle-s 120 --slot-cache-mib 1024 --conversation-cache-dir D:\...\conversations\inkling --conversation-cache-gb 8`.
3. **`sc117-qwen4-iq4_xs-{max,mid,min}.json` (`component:strata-q4-lite` `0.1.75.1`, `arch`: `qwen4exp_q4_lite`):**
   - Shared: `--ple-io direct`, `--adapt-async 1 --host-core last --adapt-every 1 --adapt-decay 0.97`, `--prompt-cache 12 --prompt-cache-tail --prompt-cache-spread --conversation-cache-park-gain 1024 --vision`, isolated `expert_profile_save` (`models\sc117-qwen4-iq4_xs\expert-profile-learned.bin`, `40×256`), `vision`: `shapes\q4_lite\engine\0.1.75.1-...\strata-vision.exe` (`threads: 12`), base `env`: `STRATA_QFUSE=1`, `STRATA_SMALL_UNR=3`, `STRATA_CACHE_MESSAGE_BOUNDARY=1`, `STRATA_KV_PREFETCH=1`, `STRATA_DEQUANT_WIDE=1`, `STRATA_PREFILL_ROUTED_STREAM=1`, `STRATA_SUFFIX_CONS=1`, `STRATA_SUFFIX_DIGIT0=1`.
   - **`Max` (`sc117-qwen4-iq4_xs-max`):** `1M` (`1048576`), `--prefill 4096 --vram-reserve-mib 1600 --resident-experts --kv int8 --kv-resident 32768 --adapt-swaps 160`, `qwen4_mtp_mode: "auto"` (`--spec 3 --spec-min-p 0.5`), plus `STRATA_SPEC_COST=1`, `STRATA_SPEC_COUPLED=1`, `STRATA_SPEC_GUMBEL=1`.
   - **`Mid` (`sc117-qwen4-iq4_xs-mid`, Medium Gaming):** `512K` (`524288`), `--prefill 2048 --vram-reserve-mib 12288 --ram-experts-gb 9 --conversation-cache-mib 0 --kv k8v4 --kv-resident 20480 --adapt-swaps 160 --spec 4`, `qwen4_mtp_mode: "off"`, plus `STRATA_RAM_ADAPT=2`, `STRATA_RAM_ADAPT2=1`.
   - **`Min` (`sc117-qwen4-iq4_xs-min`, Heavy AAA Gaming):** `256K` (`262144`), `--prefill 2048 --vram-reserve-mib 15360 --ram-experts-gb 9 --conversation-cache-mib 0 --kv k8v4 --kv-resident 20480 --adapt-swaps 80 --pcie-frac 0.35 --pool-workers 5 --spec 4`, `qwen4_mtp_mode: "off"`, plus `STRATA_RAM_ADAPT=2`, `STRATA_RAM_ADAPT2=1`.

### Step 3: Hardware Calibration (Hybrid Profiles, When Idle with `>= 25.8 GiB` Free RAM)

```powershell
python -c "import copy, json, pathlib, sys; sys.path[:0] = [str(pathlib.Path('terminal').resolve()), str(pathlib.Path('terminal/tools').resolve())]; import calibrate as CAL; p = pathlib.Path(r'D:\workspace\github\devxplay-forks\Strata-data\configs\sc117-qwen3.8-iq2_xs.json'); cfg = copy.deepcopy(json.loads(p.read_text('utf-8-sig'))); cfg['args'] = CAL.apply(cfg['args'], {}); print(json.dumps(CAL.run(cfg), indent=1))"
```

> Resolve `"component:..."` `cfg["exe"]` via `serve.server._component_exe(cfg["exe"], cfg)` before calling `CAL.run(cfg)`, and gate `CAL.run` winners against live `:8081` baselines (`CAL.apply` resets existing `--adapt-*`/`--pcie-frac`/`--spec-min-p` to defaults before `MIN_GAIN = 3%`). `Inkling` is excluded (`100%` GPU0 experts, ignores `strata_tune`).

---

## 2. Daily Routine & Golden Health Checklist

Launch one server at a time on `0.0.0.0:8081` (`Ctrl+C` before switching):

```powershell
D:\workspace\github\devxplay-forks\Strata-data\configs\run-sc117-qwen4-iq4_xs-max.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-sc117-qwen4-iq4_xs-mid.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-sc117-qwen4-iq4_xs-min.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-sc117-qwen3.8-iq2_xs.bat
D:\workspace\github\devxplay-forks\Strata-data\configs\run-inkling-2-mini-unbound.bat
```

- **`Qwen4 Max` / `Mid` / `Min` (`logs\sc117-qwen4-iq4_xs-*.log`):** Confirms `session is up (engine 0.1.75.1)`, `PLE direct read probe`, `KV streaming`, `host thread on 14 (--host-core last)`, isolated `models\sc117-qwen4-iq4_xs\expert-profile-learned.bin`, and `/health` `"images": true, "loaded": true`.
- **`sc117` (`logs\sc117-qwen3.8-iq2_xs.log`):** Confirms `resident RAM mode: 20.0x–21.2x GiB`, `expert cache ~9,393 slots`, `host thread on 14`, `Strata-data\expert-profile-learned.bin`, and `/health` `"images": true, "loaded": true`.
- **`Inkling` (`logs\inkling-2-mini-unbound.log`):** Confirms `experts=3072 GPU0 + 0 GPU-1 / 0 host`, `Auto Host KV Offload (128,000 VRAM + 920,576 host = 1M)`, `[inkling2-vision] picture reader: CPU`, and `/health` `"family": "inkling2", "images": true, "loaded": true`.

---

## 3. What to NEVER Touch (Traps & Lossy Flags)

- ❌ **No `--kv-grow` on `Full` / `Half` / `Min` / `sc117`:** Hard-disabled by `engine/src/program/generate.cpp:8094` (`o.kv_resident <= 0 && !o.resident_cpu_experts`) and rejected by `strata-q4-lite`.
- ❌ **No `STRATA_FILE_RELEASE=1` on `Qwen4`:** `strata-q4-lite` does not link `FileExpertSource` (`engine/src/q4lite/CMakeLists.txt`).
- ❌ **No lossy quality shortcuts:** Never enable `STRATA_HC_Q8=1`, `STRATA_Q8_INPLACE=1`, `STRATA_ROUTE_RESIDENT=1`, `.strata` `Balanced`/`Compact` packs, `--ple-io ram`, or `--kv k8v4` on `Inkling`.
- ❌ **No `--kv-resident` or `--conversation-cache-mib > 0` on `sc117` (32 GB RAM):** Steals RAM from resident experts; conversation parking requires `1.0–3.1 GB` free above the `2,560 MiB` floor (needs 64 GB RAM).
- ❌ **No `--prefill auto:32768`, `--draft dflash2` on `sc117`, or `nvidia-smi -pl 510`:** 32K prefill chunks are ~3x slower on 32 GB RAM; `dflash2` trades ~1.2 GB VRAM slots against `78–88%` MTP acceptance; 510W power adds heat with zero decode gain.
- ❌ **No `UPDATE.bat` / `START-HERE.bat --update`:** Use **§7** (`strata.py update --no-control --yes`).

---

## 4. Key Tuning Rationale & Hardware Limits

- **CPU Vision (`12` threads, `elastic: true`):** Frees `~1.4 GB` VRAM for GPU expert cache slots on `4090`.
- **`--vram-reserve-mib 1600` (`Max`/`sc117`) / `12288` (`Mid`) / `15360` (`Min`):** Eliminates WDDM page-eviction cliffs (`1600`) or leaves fixed gaming VRAM headroom (`12.64 GiB` / `15.64 GiB` free with `--spec 4`).
- **`--ple-io direct` (`Qwen4`) + `--kv int8 --kv-resident 32768` (`Full`):** Keeps `11.52 GB` PLE on `D:` NVMe (`0` VRAM/RAM) and pins `1M` KV in host RAM (`10.31 GiB`), leaving `9,480` GPU expert slots (`99.4%–99.8%` cache hit).
- **`STRATA_SUFFIX_CONS=1` + `STRATA_SUFFIX_DIGIT0=1` (`Qwen4` `0.1.75.1`):** Zero VRAM/RAM cost on `Max` (`+34.8%` JSONL `351.6 → 474.0 tok/s`), and with `--spec 4` (`-24 MiB` VRAM) raised `Mid` (formerly `Half`, `+12.3%` warm `154.8 → 173.9 tok/s`, `+8.4%` JSONL `172.4 → 186.9 tok/s`) and `Min` (`+6.5%` JSONL `105.8 → 112.7 tok/s` alongside calibration).
- **32 GB RAM Ceiling & ReBAR:** `Gigabyte X570 AORUS ELITE` (`BIOS F32`) has `CSM Disabled`, `Above 4G Enabled`, `Re-Size BAR Auto` (`32,768 MiB` BAR1 active). Upgrading to `64 GB DDR4` is the only hardware change that removes DDR4/SSD tail reads on `sc117` (`> 120–150 tok/s`) and enables `PLE-Q8_0` on `Qwen4`.

---

## 5. Upgrading & Rollback Procedure

```powershell
# 0. Ensure no strata* process is running (update exits 7 while serving)
Get-Process strata* -ErrorAction SilentlyContinue

# 1. Update engine components via signed feed (keeps repo Control synced)
cd D:\workspace\github\devxplay-forks\Strata\terminal
python strata.py update --no-control --yes

# 2. Update vision.exe in Strata-data\configs\sc117-qwen4-iq4_xs*.json (or sc117-qwen3.8-iq2_xs.json) to the new folder
Get-ChildItem "$env:LOCALAPPDATA\Strata\components\shapes\q4_lite\engine" -Directory | Select-Object Name

# Rollback if a release regresses:
python strata.py components rollback
```

---

## 6. Version Log (Verified Runs)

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
