# Slabbed — Known Incomplete (honest gap ledger)

Everything below is a **real gap** found by the 2026-07-03 rigor audit (19 confirmed findings,
0 refuted) that is **NOT fixed / NOT proven** on `main`. Listed here so it is tracked, not
silently dropped (VERIFICATION_PROTOCOL.md G6). Do not claim a category "done" while its rows are
open. Each row is tagged with its evidence level.

Legend: **BUG** = confirmed wrong behavior · **UNVERIFIED** = can't be proven headlessly ·
**TEST-GAP** = behavior likely correct but unproven (narrow test) · **DEFERRED** = fix designed, not shipped.

---

## LIVE TEST 14 results (2026-07-03) — ground truth vs the headless audit

Julia live-tested `SLABBED TEST 14` with real Terrain Slabs 3.2.0. This RECONCILES the audit's
predictions with reality — two predicted bugs did NOT reproduce (I do NOT ship fixes for them):

| Audit said | Live result | Action |
|---|---|---|
| 1b fence-gate flush guard would pop | **PASS live** (gate does not pop) | Predicted bug REFUTED live — the deferred fix is NOT needed. Keep unshipped. Vindicates not shipping an unproven change. |
| 1c dirt→farmland jitters | **PASS live** (hoe-tilling holds) | Predicted bug REFUTED live — no fix needed. |
| 2a candle particles float | **FAIL live** (too high) | CONFIRMED — see §2a. |
| 2b campfire particles float | **PASS live** | Predicted bug REFUTED — campfire fine. Remove from §2. |

**NEW confirmed live bugs (were NOT in the headless audit — the recorder had data but no rule, see
`RECORDER_REVIEW.md`):**

| # | Bug | Tag | Notes |
|---|---|---|---|
| ~~L1~~ | ~~Ceiling-attached objects smoosh +0.5 under a vanilla top slab~~ — **FIXED (`isLoweringTopLikeCeiling` deprecated → false; everything hangs flush 0.0).** RED-proven (roots/lantern/dripstone/chain under a vanilla top slab all went from 0.5 → 0.0), suite 117/117. | **RESOLVED (provisional)** | Julia ruled deprecate the +0.5 reach; supersedes the old `slabbed-forge-1201-chain-reach-up-intentional` ruling. Julia: "subject to further review and may regress" — the single-point deprecation is trivially reversible. |
| L2 | **Hopper stack STAGGERS:** hoppers in one stack land at mixed heights — recorder shows the same stack with `anchor=ANCHORED vdy=-0.5`, `anchor=none vdy=-0.5`, AND `anchor=FROZEN-FLAT vdy=0.0` frames. The freeze-on-place captures inconsistent flat-vs-lowered states within a BE stack. | BUG | Needs investigation of the freeze/anchor decision for block entities stacked on each other. |
| L3 | **Placement "snap": a block placed on a TS surface renders at grid for ~1 frame, then drops to the lowered position.** "Snaps are illegal." Client placement-prediction gap. Recorder captured a related `slabTopOnLoweredSupportDyLost ×2` (a slab placed on a lowered support lost its lowered dy). | BUG (client) | Previously dismissed as "irreducible one-frame transient" — Julia rejects that framing. Needs a client placement-prediction dy hook. Not headless-detectable (see RECORDER_REVIEW M3). |

---

## Fixed + RED-proven this session (for contrast — these are NOT open)
- Row-G smoosh: full `isCeilingAttached` family under TS (`77f9b5b1`).
- GH#22 curated-carrier TYPES (jukebox/crafting table/bookshelf/kelp) share −0.5 (`55c959a6`).
- Fence-gate stepped-connection predicate (`55c959a6`).
- +0.5 ceiling reach-up DEPRECATED → everything hangs flush (`a05c52f8`, live-ruled). **Live-confirmed?** pending TEST 15 re-look.
- Cantilever slab off a column/adjacency-lowered support (`5282ebca`, live-confirmed as fixed).
- Candle/candle-cake particles follow the model (`11574591`, mixin-verified; rendered position still needs one live look).
- **Connecting block (fence/pane/wall/gate) beside a lowered connecting block froze flat/detached** — new WYSIWYG bug found via screenshot+overlay, RED-proven and fixed (`e540ddba`). `isAdjacentToLoweredFullBlock`→`isAdjacentToLoweredSupport`, widened to accept connecting-structural neighbors AND subjects. **Live-verify on TEST 18.**

## LIVE TEST 15 results (2026-07-03, second pass)
- **Hopper stagger — RESOLVED live** (Julia: "hopper fixed"). L2 closed.
- **Candle particles — still FAIL** (too high). Confirmed open (§2a). Not yet fixed.
- **Cantilever slab placement — BROKE / regressed live** (Julia). See L4 below. **The reach-up
  deprecation (`a05c52f8`) is PROVEN INNOCENT:** (1) it changed only `isLoweringTopLikeCeiling`,
  whose sole callers are the 3 ceiling-attached dy walks — no slab/placement caller; (2) A/B test —
  slab-cantilever dy is byte-identical with the deprecation ON vs OFF. This is a pre-existing bug
  (the recorder flagged it as `slabTopOnLoweredSupportDyLost` in the earlier session too).

| # | Bug | Tag | Status |
|---|---|---|---|
| ~~L4~~ | ~~Cantilever slab freezes FLAT off a column/adjacency-lowered support~~ — **FIXED (`5282ebca`, RED-proven).** Julia confirmed the terrain is dirt-stacked-on-dirt (bottom on a slab); the upper dirt is lowered by ADJACENCY (air below, beside lowered neighbors — `getYOffsetInner:941`, renders −0.5 with `anchor=none`). `isLoweredSideSlabSource` now treats a support as lowered when its own recursion-safe dy is negative (anchor/column/direct-custom) OR it is adjacency-lowered. | **RESOLVED (headless); LIVE-VERIFY** | Reproduced headlessly via the adjacency path (`CantileverProbeTest.cantileverOffAdjacencyLoweredFullBlock`), RED without fix / green with. The reach-up deprecation was PROVEN INNOCENT (A/B identical). Live-verify TEST 16: the exact terrain may combine lowering mechanisms — RED-proven for adjacency + extends to column/anchor, but confirm in-game. |

---

## 1. Real bugs — DEFERRED (designed, not shipped; need work or a valid fixture)

| # | Bug | Tag | Why deferred / fix design |
|---|---|---|---|
| 1a | **GH#22 compound depth:** a full cube on a carrier itself lowered **−1.0** (log/jukebox on a mixed TS+vanilla slab) still follows only −0.5 → half-block gap remains. Probe-confirmed (logDy −1.0, blockDy −0.5). | BUG | Needs the carrier's *actual* compound dy, resolved render-thread-safely (the obvious resolver `loweredFullBlockUndersideSupportDy` uses `isSolidBlock`, which diverges under `ChunkRendererRegion` — risks reopening world holes). Not a one-liner; deferred rather than guessed. |
| 1b | **Fence-gate flush guard:** a fence GATE flat on an anchor/adjacency-lowered full-block support gets dragged −0.5 while a fence in the same cell stays flush. | DEFERRED | Fix designed (fold `isConnectingStructural` into the flush guard at `SlabSupport.java:1043`, like `isSteppedConnectingNeighbor` now does). Could NOT construct a headless RED fixture this pass (the anchor-lowered-support-with-no-slab-in-column case did not reproduce; the attempted test was vacuous and removed). Needs a working fixture before shipping (G3). |
| 1c | **State-change / farmland:** hoe-tilling an anchored dirt (dirt→farmland), grass→dirt_path (shovel), and other shape-shrinking in-place transforms CLEAR the height-lock → the block un-lowers/jitters. `replacementPreservesAnchor` asks "would this be freshly anchor-eligible?" (farmland is 15/16 tall → `isSolidBlock` false → not eligible) instead of "did the same occupant stay?". | BUG | Rework `replacementPreservesAnchor` (SlabAnchorAttachment:526) to preserve on same-occupant transforms (non-air, non-fluid, shape-shrinking-solid or any qualifier lane incl. block entities). RED-first with dirt→farmland + grass→dirt_path. |
| 1d | **State-change / piston:** a pushed lowered block loses its anchor at the source and gains none at the destination. | BUG | Separate lane (moved==true): re-create the anchor at the destination via the piston-move/onBlockAdded path. |
| 1e | **State-change / NOTIFY flag:** a block-KIND change delivered with `NOTIFY_LISTENERS`-only (flag 2, no `NOTIFY_NEIGHBORS` bit) never fires `onStateReplaced` → anchor is silently never cleared (stale lock). | BUG (edge) | Verify real-world reachability, then clear the anchor on that path too. |
| 1f | **State-change / BE successor:** an in-place transform to a lowered-eligible block ENTITY is mis-gated (`isOrdinaryAnchorCandidate` rejects all `BlockEntityProvider`), so a legit BE successor loses the lock. | BUG (edge) | OR-in `qualifiesForBlockEntityLoweredAnchor` in the preserve gate. |
| 1g | **Connecting-block first-frame snap:** the live cantilever/adjacency read-back (`SlabSupport.java:~926`, gated on `isSolidBlock`) never fires for connecting blocks (not solid) → a fence lowered only by adjacency shows a one-frame full-height snap before its anchor syncs. | BUG (client transient) | Admit `isConnectingStructural` to the line-926 gate. |

## 2. Real bugs — UNVERIFIED (client-render; cannot be proven headlessly)

The "lowered emitter" particle class: a block's model is lowered by `getVisualYOffset` but its
particle spawn stays at grid height. Redstone torch (floor+wall) is fixed; these siblings are NOT:

| # | Emitter | Tag |
|---|---|---|
| ~~2a~~ | ~~Candle + candle cake particles float~~ — **FIXED (`CandleParticleMixin`, pending commit).** `AbstractCandleBlock` covers both `CandleBlock`/`CandleCakeBlock` (neither overrides `randomDisplayTick`). Redirects the `spawnCandleParticles` call from inside the real particle-spawning offset dispatcher (yarn: `method_31611`, which — unlike `spawnCandleParticles` itself — has the real `BlockPos` in scope), adding `getVisualYOffset` to Y. | **RESOLVED (mixin-verified)** · `HEADLESS-ONLY` for the mixin-applies proof (122/122, server boot validates the exact target signature/injection point — would crash on a wrong intermediary name). The RENDERED particle position is `UNVERIFIED` (client-only, no gametest can assert it) — needs one live look. |
| 2b | ~~Campfire smoke/lava particles~~ — **REFUTED live (PASS).** Not a bug; removed. | — |
| 2c | **Redstone ore** glow particles. | UNVERIFIED (not live-checked) |
| 2d | **Zero headless coverage for particle offsets** exists at all — the redstone-torch fix and every sibling are CI-invisible (mutation of the particle dy is caught by NO test). | TEST-GAP (structural) |

## 3. Test-coverage gaps (behavior likely correct; proof missing — narrow tests)

| # | Gap | Tag |
|---|---|---|
| 3a | GH#21 connection-break tested on **vanilla bottom slab only** — top-slab and TS-slab steps, and the fence-gate case, are not asserted (the gate predicate IS now fixed + tested, but the mixin-driven arm-break across a step is not asserted for gate). | TEST-GAP |
| 3b | Fence never-pop **connection-state-update** survival tested for `FenceBlock` only — wall/pane/gate not asserted through a connection update. | TEST-GAP |
| 3c | Never-pop for connecting blocks on a **Terrain Slabs surface** is entirely untested (all never-pop tests use a vanilla slab). | TEST-GAP |
| 3d | No never-pop **reload/persistence** round-trip test (place → save/reload → assert dy held). | TEST-GAP |
| 3e | State-change: only the grass→dirt preserve pair + grass→slab clear are tested; the `isConnectingStructural` preserve branch and every other transform are unexercised. | TEST-GAP |

---

## How this list shrinks
Pick a row, enumerate its full domain (G1), write a RED-first test (G3), fix, and MOVE the row out
of here into the "fixed + proven" list with its commit. Do not batch — one row, one proof. When a
row is UNVERIFIED (particles), the fix ships labelled UNVERIFIED with a live-test note, never as "done".
