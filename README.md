# sFNX

## What We Cannot Say

- `certifies_zero_unknowns: false`. This fork and README do not prove universal correctness, do not guarantee hardware portability or production safety, do not reproduce upstream benchmarks on other machines, and do not certify absence of defects.
- **Fork origin and non-authorship:** `Atlas3DSS/sfnx` is a public fork of [`johnfink8/sfnx`](https://github.com/johnfink8/sfnx) (MIT License, Copyright (c) 2026 John Fink). All non-README code/assets match upstream commit `f942c6e0b90ff43962edd0073d9ec7f7e56bb5f3` (`0` non-README code commits ahead of `f942c6e0b90ff43962edd0073d9ec7f7e56bb5f3`); the sole Atlas3DSS addition is this README-only epistemic header. Atlas3DSS did not author the engine (`src/`), frontend (`front/`, derived from `Niko1221/Strata`), vision encoder (`vision/`), or upstream documentation.
- **Zero independent Atlas3DSS execution or audit:** Atlas3DSS has not independently built, executed, profiled, or reproduced any upstream benchmark (`382 tok/s` greedy code edit, `280–291 tok/s` 6-lane decode, `3,373 tok/s` 114k cold read, Q8_0 runs, or Strata/`llama.cpp` comparisons), exactness run (`docs/verification.md`), or test suite (`pytest front/`, CPU test binaries) in this fork. Every throughput number, KL divergence, and test pass count below is upstream-reported by `johnfink8/sfnx` on the upstream author's hardware.
- **Stale upstream snapshot:** The non-README tree in this fork is frozen at upstream commit `f942c6e0b90ff43962edd0073d9ec7f7e56bb5f3` (2026-10-27), which was 91 commits behind upstream `johnfink8/sfnx:main` (`4ffd528ea6d3f08ed51c832d9123357e94113444`, 2026-12-06) at the 2026-12-09 audit snapshot. Later upstream fixes, regressions, and interface changes are absent here.
- **Hardware, toolchain, and untracked-prerequisite limits:** We cannot say this code builds or runs on non-`sm_70` GPUs, CUDA 13+, systems lacking full-mesh CUDA P2P peer access and identity-domain IOMMU (`iommu=pt`), or without the external untracked prerequisites: `llama.cpp` at commit `a37cc46` (not included per `NOTICE`), external GGUF weights under `models/` (`UD-Q4_K_XL/`, `Q8_0/`, `mmproj-F16.gguf`), draft-layer runtime files under `data/mtp-rt/`, `ref/lgr/` CUDA logit references (only `ref/img/sphinx.lgr` is tracked), `g++-14`, CUDA 12.9, and Python `>=3.14` (`pyproject.toml`).
- **Untested card counts and known upstream numerical/debugging limits:** As upstream documents, 4-, 6-, and 8-card builds (`FNX_NCARD=4|6|8`) have never run on hardware; decode rings, attention merges, multi-hop fp16 rounding, P2P transport, and `FNX_PF_OVERLAP=1` timing remain unverified beyond 3 cards. On 2 cards, default fp16 ring sums exceed upstream's KL bar on `ref/code1` and `ref/edit1` (`FNX_RING_F32=1` is required). Upstream also documents an untraced `~1e-4` first-token KL drift when re-reading a prompt on a previously used lane, `--use_fast_math` kernels, and incompatibility with `compute-sanitizer` and `CUDA_LAUNCH_BLOCKING=1`.
- **Single-model and operational-security boundaries:** `Qwen3.8-Flash-Next` shapes are hardcoded in `src/model.hpp`; we cannot say this engine serves other model architectures or provides multi-tenant isolation. Upstream helpers (`run.sh`, `serve/run.sh`, `Makefile` `install`) invoke `sudo systemd-run` / `sudo systemctl` with `LimitMEMLOCK=infinity`, and `serve/sfnx.service.in` binds `0.0.0.0:8080`.

## What We Can Falsify

| Claim | Binary Kill Condition | Status |
| --- | --- | --- |
| All non-README code/assets in `Atlas3DSS/sfnx` match upstream `johnfink8/sfnx` commit `f942c6e0b90ff43962edd0073d9ec7f7e56bb5f3` (`0` non-README code commits ahead of `f942c6e0b90ff43962edd0073d9ec7f7e56bb5f3`); the sole Atlas3DSS addition is this README-only epistemic header. | `git diff --name-only f942c6e0b90ff43962edd0073d9ec7f7e56bb5f3..HEAD -- ':!README.md'` outputs any path. | not yet falsified |
| Upstream license and attribution files (`LICENSE` MIT John Fink, `front/LICENSE` MIT Strata/Niko1221, `NOTICE` citing Strata, Qwen Apache-2.0 tokenizer, and external `llama.cpp` `a37cc46`) are tracked in this fork, while external runtime dependencies (`llama.cpp/`, `models/`, `data/mtp-rt/`) are absent from git tracking. | Any of `LICENSE`, `front/LICENSE`, or `NOTICE` is missing or differs from `f942c6e0b90ff43962edd0073d9ec7f7e56bb5f3`, or `git ls-tree -r --name-only HEAD` contains `llama.cpp/`, `models/`, or `data/mtp-rt/`. | not yet falsified |
| `Makefile` restricts `FNX_NCARD` to `{2, 3, 4, 6, 8}` and compiles with `-arch=sm_70`, `--use_fast_math`, and `-ccbin g++-14`, while `src/model.hpp` and `src/card_split.hpp` hardcode `Qwen3.8-Flash-Next` shapes (`NL=48`, `NEXP=512`, `NQH=24`, `NVH=48`, `FF=640`) and `static_assert` `ncard_ok` for `{2, 3, 4, 6, 8}` and `!ncard_ok` for `{5, 7, 9}`. | Inspecting `Makefile`, `src/model.hpp`, and `src/card_split.hpp` contradicts the `FNX_NCARD` filter, compiler flags, hardcoded dimensions, or `static_assert` invariants. | not yet falsified |
| CPU-only C++ checks (`bin/pf_ring_plan_test`, `bin/batch_plan_test`, `bin/sfnx_input_test`, `bin/gguf_test`, `bin/stage_test`) and the frontend test suite (`.venv/bin/python -m pytest -q front/`, reported upstream as 591 passed / 3 skipped against fake engines) build and pass with `g++-14` and Python `>=3.14`. | Building and running the listed CPU test binaries or `pytest -q front/` exits non-zero or records any test failure. | untested |
| Upstream 3-card `sm_70` V100-32GB (`serve/sfnx.json`, `UD-Q4_K_XL`) throughput and exactness figures (`367–382 tok/s` greedy code edit, `280–291 tok/s` 6-lane decode, `3,373 tok/s` 114k cold read, and `tools/lab.sh exact` passing upstream's `kl_slack`/`TOP1_SLACK` bar against `llama.cpp` `a37cc46`) reproduce on matching 3× V100 PCIe Gen3 `iommu=pt` hardware with external weights and `data/mtp-rt/`. | Running `serve/solo_decode.sh`, `serve/long_prompt.py`, and `tools/lab.sh exact` on matching 3× V100 hardware falls outside upstream's reported ranges or fails any `tools/lab.sh exact` bar. | untested |
| Default 2-card builds (`FNX_NCARD=2`, default `FNX_RING_F32=0`) satisfy upstream's exactness KL bar (`1.25×` `llama.cpp` CPU-vs-CUDA KL) on `ref/code1` and `ref/edit1` without enabling fp32 ring sums. | Running `tools/lab.sh exact base` on 2× V100 with default fp16 ring sums yields KL mean above `6.06e-4` (`code1`) or `5.15e-6` (`edit1`) — already triggered by upstream's 2026-10-27 run in `docs/benchmarks.md` (`7.48e-4` on `code1`, `7.14e-6` on `edit1`; `FNX_RING_F32=1` is required; not re-run by Atlas3DSS). | falsified |
| Multi-card builds for `FNX_NCARD=4`, `6`, or `8` execute end-to-end decode, prompt prefill, attention merge, and `docs/verification.md#other-card-counts` steps 1–7 on 4, 6, or 8 `sm_70` GPUs. | Running steps 1–7 of `docs/verification.md#other-card-counts` on 4, 6, or 8 `sm_70` GPUs hangs, faults on P2P/IOMMU/ring sync, or fails `tools/lab.sh exact base` or `serve/api_smoke.py`. | untested |

## What We Cannot Falsify

The following are human normative, scope, design, and licensing commitments; they carry zero weight inside formal or empirical verdicts:

- **Licensing and upstream attribution:** Upstream release under the MIT License (`LICENSE`, Copyright (c) 2026 John Fink), derived `front/` and `vision/` code under MIT (`front/LICENSE`, Copyright (c) 2026 Niko1221 and the Strata contributors), vendored Qwen tokenizer files under Apache License 2.0 (`NOTICE`), and Atlas3DSS's preservation of upstream attribution and documentation verbatim below.
- **Fork maintenance scope:** Atlas3DSS's decision to retain this fork at upstream commit `f942c6e0b90ff43962edd0073d9ec7f7e56bb5f3` with a README-only epistemic header rather than rebasing onto newer `johnfink8/sfnx` commits or patching engine code.
- **Upstream architecture and default-precision choices:** Targeting a single model (`Qwen3.8-Flash-Next`), `sm_70` PCIe V100 cards without NVLink, `--use_fast_math` kernels, and default fp16 inter-card ring sums (requiring opt-in `FNX_RING_F32=1` for fp32 decode sums).
- **Upstream acceptance-bar definition:** Defining "within the exactness bar" (`docs/verification.md`) as `1.25×` `llama.cpp` CPU-vs-CUDA KL (`1.0×` on `long64`) and `TOP1_SLACK = 1.5` percentage points rather than zero divergence or another threshold.
- **Deployment and reporting conventions:** Pinning `requires-python = ">=3.14"` (`pyproject.toml`), installing a systemd unit bound to `0.0.0.0:8080` with `LimitMEMLOCK=infinity` (`serve/sfnx.service.in`, `run.sh`, `serve/run.sh`), and upstream's editorial decision not to publish third-party hardware comparison tables (`docs/benchmarks.md`).

---

## Upstream Documentation (`johnfink8/sfnx`)

> Upstream README from [`johnfink8/sfnx`](https://github.com/johnfink8/sfnx) at commit `f942c6e0b90ff43962edd0073d9ec7f7e56bb5f3` (MIT License, Copyright (c) 2026 John Fink), preserved verbatim below.

<p align="start"><img src="front/web/sphynx.svg" width="96" alt="sFNX"></p>

**Qwen3.8-Flash-Next at 382 tokens a second on a code edit, for $1,800 of used GPUs.**

Three Tesla V100-32GB cards at ~$600 each, on PCIe Gen3 with no NVLink. Six conversations at once, each holding the
full 262,144-token context, served by sFNX's own OpenAI chat and responses, Anthropic messages, tools and picture
front end (`front/`). Unsloth's UD-Q4_K_XL in prod; Q8_0 runs too with part of its experts in RAM.

**Every layer is split across all three cards**, so one request reads weights from all three cards' memory at the same
time. Splitting by layers — llama.cpp's default — passes one small activation per card boundary and works over any
link, but for one request the cards take turns: two of three idle. Splitting every layer buys all three cards'
bandwidth and costs a sum across them twice per layer, which NCCL cannot pay for over PCIe. So sFNX does the sums
itself: GPU threads storing into the next card's memory inside the window's CUDA graph, around a ring. Engines that
split tensors assume NVLink, and split attention by heads, which needs 2, 4 or 8 cards — not 3.

| What it splits | How |
| --- | --- |
| Experts (512 a layer) | a third of each expert's FF width per card |
| Recurrent (Gated DeltaNet) layers | 16 value heads per card |
| Attention K/V | by position: blocks of 4 dealt round-robin, partial results merged |
| Output head | a third of the vocabulary per card |
| Copied on every card | hyper-connection mixes, router, embeddings |

## Speed

UD-Q4_K_XL at prod's config (`serve/sfnx.json`), one request through `front/` unless the row says otherwise. Every run
behind these numbers, with its method: [docs/benchmarks.md](docs/benchmarks.md).

| Workload | |
| --- | --- |
| Code edit, greedy | 367–382 tok/s |
| New code, greedy | 200–229 tok/s |
| Prose sampled at temperature 1.0 | 139 tok/s |
| Six conversations decoding at once (1k-word prompts) | 280–291 tok/s combined, ~47 each |
| The same six with ~160k tokens of context each | 237.6 tok/s combined, ~40 each |
| 114k-token prompt, cold read | 3,373 tok/s |
| Warm turn (+2k on a 30k conversation), first token | 0.95 s median |

A range is the spread across runs, not a confidence interval; the 382 in the headline is the top of three greedy
code-edit runs. The gap between the first row and the third is the drafts: one verify window costs about the same
whether it accepts one token or sixteen, and code drafts where prose does not.

## Fewer cards

Three cards are what sFNX is made for. It also builds for **two** (`make FNX_NCARD=2`, `serve/sfnx-2card.json`): each
layer split in halves, a third of the experts in RAM, chosen by the engine at start. Ahead of Strata on the same two
cards, by less than on three. Its sums between the cards are fp16 by default, as on three, which leaves the code and
edit prompts slightly over the exactness bar (code KL 7.5e-4 against 6.1e-4, edit 7.1e-6 against 5.2e-6; the same top-1 as fp32) on two; `FNX_RING_F32=1` sends fp32, within the bar but with a ~30% penalty on
one request's decode:

| One request, two cards | sFNX (fp16 sums) | sFNX, fp32 sums | Strata |
| --- | --- | --- | --- |
| Code edit | 209–211 tok/s | 153–154 | 131–135 |
| New code | 137–163 tok/s | 107–112 | 94–99 |
| Prose, prod's sampling | 109–119 tok/s | 90–94 | 65–68 |
| 114k-token prompt, cold read | 42.1 s | 42.7 s | 53.7 s |

For **one** card, use Strata: it computes part of the experts a card cannot hold on the CPU, and was 2–3x sFNX's
decode and 4–5x its prompt reading there. Both, with the method: [docs/benchmarks.md](docs/benchmarks.md#two-cards-and-one-card).

## More cards (untested on hardware)

It also builds for **four, six or eight** cards (`make FNX_NCARD=4`; `serve/sfnx-4card.json` for four): every layer in
quarters, sixths or eighths by the same rule as two and three. Those are the counts the model's shapes allow: the
attention's 24 query heads and the 48 recurrent value heads divide evenly, every card keeps at least one 32-value block
of each expert's FF width, and every card can be a CUDA peer of every other (eight peers a card at most). Five and seven
are refused at build time; twelve would leave some cards a single FF block and needs more peers than CUDA gives;
twenty-four would leave some cards none.

**Nobody has run these counts.** They compile, and two checks run on the CPU: the split rule reproduces the two- and
three-card splits exactly and covers every head and FF block on every supported count (static checks in
`src/card_split.hpp`), and the prompt path's ring plan matches the two- and three-card step sequences and completes
consecutive sums on every supported count (`bin/pf_ring_plan_test`). Decode's sums go between cards as fp16 pairs on every count;
`FNX_RING_F32=1` sends fp32, more exact and ~30% slower on one request ([docs/config.md](docs/config.md#card-count)). How to validate a count:
[docs/verification.md](docs/verification.md#other-card-counts).

## Running it

Needs CUDA 12.9, g++-14, llama.cpp at a37cc46 checked out (or linked) as `llama.cpp/` (`make LLAMA=path` for
elsewhere), the front end's venv (`.venv`, from `pyproject.toml`; see [front/README.md](front/README.md)), the draft
layer's files in `data/mtp-rt/`, and a `models` link to the folder holding the GGUFs — `UD-Q4_K_XL/`, `Q8_0/` and
`mmproj-F16.gguf`.
Every path in the configs and scripts is relative to the checkout. The cards' IOMMU groups must be identity domains:
the ring writes between cards, and the engine refuses to start otherwise.

```bash
ln -s /path/to/Qwen3.8-Flash-Next models
python3.14 -m venv .venv && .venv/bin/pip install .   # the front end's packages (pyproject.toml)
make -j32                    # bin/sfnx and the picture encoder; ~2 min from scratch on this box
make install                 # the systemd unit for this checkout and user: port 8080, enabled at boot
sudo systemctl start sfnx    # ~80 s to load; the API is on port 8080
```

`serve/run.sh` runs the same config as a transient unit on port 8095; `serve/run.sh serve/sfnx-q8.json` the Q8_0
build. For two cards: `make FNX_NCARD=2 -j32 bin/sfnx`, then `serve/run.sh serve/sfnx-2card.json`; for four,
`FNX_NCARD=4` and `serve/sfnx-4card.json` (a build refuses to start on any other number of cards). Engine settings,
and the files they read: [docs/config.md](docs/config.md).

## Layout

| | |
| --- | --- |
| `src/` | the engine: kernels (`.cuh`), `engine.cu`, `prefill.cu`, `model.cpp`, `session.cpp`, `batch.cpp` |
| `tools/` | the engine process, the lab harness, the checks, probes and benchmarks |
| `front/` | the Python serving layer and web UI (from Strata's `serve/`, MIT) |
| `serve/` | configs, the systemd unit's template, run scripts, served tests |
| `vision/` | the picture encoder, on llama.cpp's mtmd |
| `ref/`, `data/` | reference prompts and llama.cpp's tools; tokenizer, draft vocabulary, routing profile |

## Limits

- One model, one box: three `sm_70` cards (or two; four, six or eight build but are untested), no FP8 and no
  CUDA 13 — the kernels are written for this generation.
- Not tied to one quantization, but a GGUF has to keep its embeddings, shared expert and draft-layer projections at
  Q8_0, and its routed experts in a type the kernels have ([docs/design.md](docs/design.md)); anything else throws at
  load. Both quants above are held to the same exactness bar ([docs/verification.md](docs/verification.md)).
- VRAM is essentially full at idle: 238 MiB free on cards 0 and 1, 2,492 MiB on card 2 beside the picture encoder.
- Prompts are read one at a time; the other lanes keep decoding between a read's chunks.
- Six lanes of temperature-1.0 prose decode ~5% under one-row-a-lane batching (`FNX_BATCH_DRAFTS=0`).
- A prompt re-read on a lane that held another conversation can differ in its last bits (~1e-4 first-token KL), and
  greedy text can part at a near-tie. Not traced; two fresh engines agree exactly.

## Docs

| | |
| --- | --- |
| [docs/design.md](docs/design.md) | the split, the ring, decode, the prompt path, the conversation cache, pictures |
| [docs/memory.md](docs/memory.md) | the K/V arena and experts in RAM, and what Q8_0 costs |
| [docs/benchmarks.md](docs/benchmarks.md) | every speed measurement, with its method |
| [docs/verification.md](docs/verification.md) | exactness against llama.cpp, the test inventory, the lab |
| [docs/config.md](docs/config.md) | engine settings, config files, where this API differs from Strata's |
