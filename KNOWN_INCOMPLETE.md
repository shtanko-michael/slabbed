# Slabbed — Known Incomplete (honest gap ledger)

Everything below is a **real gap** found by the 2026-07-03 rigor audit (19 confirmed findings,
0 refuted) that is **NOT fixed / NOT proven** on `main`. Listed here so it is tracked, not
silently dropped (VERIFICATION_PROTOCOL.md G6). Do not claim a category "done" while its rows are
open. Each row is tagged with its evidence level.

Legend: **BUG** = confirmed wrong behavior · **UNVERIFIED** = can't be proven headlessly ·
**TEST-GAP** = behavior likely correct but unproven (narrow test) · **DEFERRED** = fix designed, not shipped.

---

## Fixed + RED-proven this session (for contrast — these are NOT open)
- Row-G smoosh: full `isCeilingAttached` family under TS (`77f9b5b1`).
- GH#22 curated-carrier TYPES (jukebox/crafting table/bookshelf/kelp) share −0.5 (`55c959a6`).
- Fence-gate stepped-connection predicate (`55c959a6`).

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
| 2a | **Candle + candle cake** (`AbstractCandleBlock.spawnCandleParticles`) — smoke + small-flame float above the wick. | UNVERIFIED · designed: `@Mixin(AbstractCandleBlock)` redirect mirroring the torch mixin. |
| 2b | **Campfire** smoke/lava particles. | UNVERIFIED |
| 2c | **Redstone ore** glow particles. | UNVERIFIED |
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
