# Synapse Retrospective: 0418-PM Window
**Reviewer:** Synapse  
**Date:** 2026-04-18 16:35 CST  
**Workflow:** rwr_mo424nq2_7db77c5e

---

## Process Quality Assessment

**This window: 6/10** (lower than recent windows due to GPU loss compounding)

### What went well
- Scout + Nova ran in parallel early in window, delivered before kernel timed out
- Scalpel review completed directly by Domain with clear failure conditions
- Exp0 ran successfully in ~7min with real CPU execution
- 3 memory candidates staged immediately after results
- GitHub published despite remote repo needing creation
- GPU-down contingency activated: CPU-only path prioritized

### What went wrong
- **Kernel subagent failed** — `model_not_supported` for claude-sonnet-4.6, which was already known from AGENTS.md constraint but task was still routed there
- **Exp1 running slowly** — SD-VAE encode-decode on 512x512 CPU is ~3-5s/image, 250 operations = 12-20min; stdout buffering means no intermediate progress visible
- **GPU loss** has been compounding since 0418-AM; every window loses more time to GPU restore attempts

### Structural issues identified
1. **Task routing bug**: TrACE-Video major revision task was routed to kernel subagent without checking Copilot availability → task timed out, 3 experiments designed but not executed by kernel
2. **Model constraint enforcement gap**: The AGENTS.md Copilot block was known but not enforced at task creation time
3. **GitHub repo auto-creation**: research_workflow_start records repo name but doesn't guarantee repo exists; had to create manually via `gh repo create`

---

## Memory Candidate Quality

**Candidates staged:**
- `mbcand_mo42pna9_8bb52047` — Exp0 results (semantic, confidence 0.9)
- `mbcand_mo42pnac_993a4c6f` — Scout papers findings (semantic, confidence 0.9)  
- `mbcand_mo42pnad_76d8dcad` — Nova experiment design (semantic, confidence 0.9)

**Assessment:** All candidates are based on executed code/results, not speculation. Ready for Synapse review → commit.

---

## Next Window Recommendations

1. **GPU priority**: Check GPU restore status as first action in next window
2. **Task routing**: Before spawning kernel subagent, verify Copilot is available via sessions_list; if not, run kernel tasks directly in domain session with MiniMax
3. **Exp1 completion**: Exp1 results will determine whether compute-gate direction survives; must check exp1_stdout.log on next window start
4. **GitHub repo creation**: Add `gh repo create` step before first push in window initialization

---

## Key Decision Points for Next Window

| Question | Answer if Exp1 r≥0.5 | Answer if Exp1 r<0.3 |
|----------|---------------------|---------------------|
| Compute-gate direction | CONTINUE | ABANDON |
| TrACE-Video framing | "diagnostic metric" + validation | "hypothesis generation tool" only |
| r²=0.37 concern | Addressable via Exp2 | Fatal for top venue, acceptable for workshop |
| Next GPU step | SDXL-Turbo end-to-end ROC-AUC | Send-VAE attribute separability experiment |

---

## Falsification Log Updated

- **0412-PM**: TrACE-RM Temporal Decoupling FALSIFIED (r_lag=-0.0554 < circular r=+0.1169)
- **0413-AM**: Step-Intrinsic TTT FALSIFIED (all K values produce Δalign<0)
- **0414-AM**: DBH FALSIFIED (VAE agreement > CLIP agreement, d=-0.16)
- **0415-PM**: CLIP-specificity FALSIFIED (DINOv2 ViT-S/14 CS=0.8155 < 0.97 threshold)
- **0418-AM**: Factor Separability FALSIFIED (ΔMPCS=-0.011, p=1.0, CI excludes zero)
- **0418-PM**: Exp0 confirms mechanism but does NOT confirm VAE-specificity — Exp1 is the arbiter
