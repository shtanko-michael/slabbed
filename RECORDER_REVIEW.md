# Slabbed — Live Cursor Recorder Review (2026-07-03)

Review of the recorder against the same-day live test, to answer: what did it catch, what did it
**miss**, and how to improve it. Grounded in `live-cursor-recorder/` (2579 session rows, 354 action
rows, 8 mismatch rows, schemaVersion 5). Calibrated per VERIFICATION_PROTOCOL.md — claims tagged.

## What it caught (real, and correctly)
- **`same_cell_double_combine` ×2** and **`slabTopOnLoweredSupportDyLost` ×2** — both real placement-path
  defects on TS podzol_slab (the known `OPEN-MINUS1` −1.0 combine-vs-extend, plus a slab placed on a
  lowered non-slab support losing its lowered dy). These fired on BOTH client and server rows. Good.
- Health is clean: 0 ioErrors, 0 droppedRows, 0 summaryWriteFailures, 82 sequence backfills, 0
  uncorrelated frames. The capture pipeline itself is sound.

## What it MISSED (each cost a live bug this session)

### M1 — Ceiling-attached "smoosh" (the #1 live failure) — data present, NO detection rule
The recorder captured **every field needed** and flagged NONE of it:
```
pointed_dripstone  visualDy=0.500  above=birch_slab(aboveDy=-0.500)  suspect=false  ×25
iron_chain         visualDy=0.500  above=birch_slab                  suspect=false  ×3
lantern            visualDy=0.500  above=waxed_oxidized_copper…      suspect=true   ×2  (only flagged for an unrelated reason)
```
Meanwhile the ALWAYS-HUNG family under the same lowered slab reads flush:
```
hanging_roots      visualDy=0.000  above=birch_slab(aboveDy=-0.500)  suspect=false
crimson_hanging_sign visualDy=0.000 above=birch_slab(aboveDy=-0.500) suspect=false
```
So the bug (dripstone/chain/lantern get +0.5 raised under a lowered top slab; roots/sign get 0.0
flush) is a clean, machine-detectable split — and the `suspect` heuristic has no rule for it.
**Fix:** add a `ceilingAttachedRaisedUnderSlab` suspect rule — flag when `isCeilingAttached && visualDy>0
&& above is a slab/top-like surface`, and cross-check against the always-hung family's dy for the same
support. This one rule would have surfaced the entire class from the log alone.

### M2 — Particles: ZERO capture (the candle bug was invisible)
The recorder has no particle instrumentation at all, so "candle particles too high" produced no row,
no counter, nothing. Same blind spot for campfire/redstone-ore/torch emitters.
**Fix (harder, client hook):** sample a lowered emitter's `getVisualYOffset` vs the Y its
`randomDisplayTick` actually passes to `addParticleClient`; emit a `particleOffsetMismatch` row when
they differ. Until then, particle correctness is `UNVERIFIED` and must be labelled so.

### M3 — Transient / one-frame "snap" (the #2 live failure) — only final state is recorded
"Placing a block on TS snaps down into the lowered position for a split second" leaves NO trace: the
recorder logs the settled dy, not the placement-frame dy. A one-frame flash is exactly a
`(placementFrameDy != settledDy)` delta that the current schema cannot express.
**Fix:** capture the dy on the first render frame after a place action and diff it against the dy N
ticks later; emit `transientPlacementDyDelta` when they differ. This is the only way to make the
"snap is illegal" law auto-detectable.

### M4 — Overlay says `modelTrace=missing` on every frame, yet JSONL has `modelDy` populated (2606/2606)
Two different model signals that disagree: the passive on-screen overlay never arms `modelTrace`
(it is only armed by `/slabdy row`), so a live tester CANNOT see a model-vs-outline desync on screen
— the exact class that caused the fence bug. The JSONL `modelDy` is a separate (server-side)
computation, so the "model" the overlay shows and the "model" the log records are not the same thing.
**Fix:** arm the render-thread `modelTrace` passively on target-change (bounded, current cell only)
and add a `modelVsOutlineDesync` suspect rule (`|modelDy − outlineMinYbase| > eps`). Reconcile the
overlay `modelTrace` and the JSONL `modelDy` to one source.

## Data-integrity / hygiene findings
- **H1 (SECURITY):** `manifest.json` records the **full launch `javaCommand`, including the Microsoft
  `--accessToken` (a live JWT) and `--uuid`/`--xuid`**. That is a credential in a plaintext debug file
  that gets shared for analysis. **Redact `--accessToken`/`--clientId`/session tokens before writing
  the manifest.** (The token in this run should be treated as exposed — rotating it is prudent.)
- **H2:** `session.jsonl` spans **multiple runIds / jar versions** in one file (row 1 runId
  `a759c7f5` @ 2026-07-02, summary runId `1aa8654e` @ 2026-07-03). Analysis silently mixes pre-fix and
  post-fix frames (e.g. a `hanging_sign +0.5 under TS` row that a later jar fixed). **Stamp each row
  with `slabbedVersion`/jar hash and segment by run**, or roll a fresh file per jar swap.
- **H3:** `suspect=true` fired on 302/2606 frames but with no per-frame REASON code in the row — the
  analyst cannot tell WHY a frame is suspect without cross-referencing. **Add a `suspectReasons[]`
  field** so the log is self-describing.

## Priority for the recorder itself
1. **M1** (ceiling-attached suspect rule) — cheapest, would have caught the headline bug from the log.
2. **H1** (token redaction) — security, trivial.
3. **M4** (passive modelTrace + desync rule) — closes the model/outline blind spot on screen.
4. **H2/H3** (per-jar segmentation + suspectReasons) — makes the log trustworthy to analyze.
5. **M3, M2** (transient + particle capture) — highest value for the "snap" and particle laws, most work.

_All of the above is recorder instrumentation, separate from the block-behavior fixes the live test
surfaced (tracked in KNOWN_INCOMPLETE.md). The point of this review: the recorder should have told us
about M1 without a human noticing — the data was there._
