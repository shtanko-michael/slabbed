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
- **Connecting block (fence/pane/wall/gate) beside a lowered connecting block froze flat/detached** — new WYSIWYG bug found via screenshot+overlay, RED-proven and fixed (`e540ddba`). `isAdjacentToLoweredFullBlock`→`isAdjacentToLoweredSupport`, widened to accept connecting-structural neighbors AND subjects. **Live-CONFIRMED on TEST 18** ("vanilla works normally now").
- **Block entity (hopper/chest) beside a lowered block entity placed upward at vanilla height** — same disease, one category over (`8b485767`, RED-proven). Widened the same subject-gate + `isAdjacentToLoweredSupport` neighbor filter to admit `BlockEntityProvider`; also fixed the parallel placement-time anchor-qualifier (`qualifiesForAdjacentLoweredFullBlockAnchor`) so the persisted anchor matches. **Live-verify next test.**
- **Up-face-edge slab remap silently combines an occupied neighbor** ("gap + ghost-face DODO depending on click angle") — root-caused against REAL vanilla bytecode (not memory) and fixed (`e0de19d4`, RED-proven). See L6 below for full scope + what's still unconfirmed.

## LIVE TEST 15 results (2026-07-03, second pass)
- **Hopper stagger — RESOLVED live** (Julia: "hopper fixed"). L2 closed.
- **Candle particles — still FAIL** (too high at the time; fixed same session, see §2a). L3-adjacent, now resolved.
- **Cantilever slab placement — BROKE / regressed live** (Julia). See L4 below (RESOLVED). **The
  reach-up deprecation (`a05c52f8`) is PROVEN INNOCENT:** (1) it changed only `isLoweringTopLikeCeiling`,
  whose sole callers are the 3 ceiling-attached dy walks — no slab/placement caller; (2) A/B test —
  slab-cantilever dy is byte-identical with the deprecation ON vs OFF. This is a pre-existing bug
  (the recorder flagged it as `slabTopOnLoweredSupportDyLost` in the earlier session too).

## LIVE TEST 18 results (2026-07-03, third pass)
- **Connecting-block cantilever fix (`e540ddba`) — CONFIRMED** ("Vanilla works normally now").
- **NEW: TS-slab cantilever placement** — "uses old broken logic, where placing another TS on top
  of the other one creates a gap and ghost face DODO depending on the angle you click, different
  angle will place the slab underneath that slab. Breaking causes popping upward." See L6.
- **NEW: hopper horizontal-chain** — "a lowered chest with lowered hoppers next to it, the next
  horizontally chained hopper places upward into vanilla." See L5 (RESOLVED, `8b485767`).

| # | Bug | Tag | Status |
|---|---|---|---|
| ~~L4~~ | ~~Cantilever slab freezes FLAT off a column/adjacency-lowered support~~ — **FIXED (`5282ebca`, RED-proven).** Julia confirmed the terrain is dirt-stacked-on-dirt (bottom on a slab); the upper dirt is lowered by ADJACENCY (air below, beside lowered neighbors — `getYOffsetInner:941`, renders −0.5 with `anchor=none`). `isLoweredSideSlabSource` now treats a support as lowered when its own recursion-safe dy is negative (anchor/column/direct-custom) OR it is adjacency-lowered. | **RESOLVED (headless); LIVE-VERIFIED** (TEST 18: "vanilla works normally now") | Reproduced headlessly via the adjacency path (`CantileverProbeTest.cantileverOffAdjacencyLoweredFullBlock`), RED without fix / green with. |
| ~~L5~~ | ~~Block entity (hopper) horizontally chained beside a lowered block entity places upward~~ — **FIXED (`8b485767`, RED-proven).** Same disease as L1/connecting-block, one category over: `getYOffsetInner`'s cantilever-adjacency lane structurally excluded `BlockEntityProvider` as BOTH subject and neighbor. | **RESOLVED (headless); LIVE-VERIFY** | `BlockEntityCantileverTest` — chest+hopper chain reproduced RED (`got 0.0`) without the fix. Bonus: `qualifiesForBlockEntityLoweredAnchor` delegates to the same fixed `getYOffset`, so the PERSISTED anchor is correct too, verified directly. |
| ~~L6a-i~~ | ~~"gap + ghost-face DODO depending on click angle" — occupied-neighbor trigger~~ — **FIXED (`e0de19d4`, RED-proven).** The up-face-edge slab remap infers a horizontal side from an edge click; when that side already holds a same-material slab, vanilla's `SlabBlock.getPlacementState` combined it UNCONDITIONALLY (confirmed via real bytecode). | **RESOLVED (this trigger only)** | ~~Live-confirmed~~ **CORRECTED:** this was declared resolved after Julia said "doesn't place under" — that was PREMATURE. TEST 20 showed the same visible symptom via a DIFFERENT trigger (L6a-ii). Lesson: "the reported symptom stopped" is not proof a mechanism has no other triggers. |
| ~~L6a-ii~~ | **NEW trigger for the SAME symptom, found live on TEST 20** ("placed under instead of on top", `FLAGS: DODO`): an up-face-edge click with an EMPTY inferred neighbor still combines the CLICKED slab itself in place, via vanilla's `ItemPlacementContext` resolving `canReplaceExisting=true` directly on the target — the occupied-neighbor guard (L6a-i) cannot see this, since there is no occupied neighbor. **FIXED (`6edc33cc`, RED-proven, isolated from L6a-i).** | **RESOLVED (headless); LIVE-VERIFY on TEST 21** | `UpFaceEdgeCombineGuardTest.upFaceEdgeClickWithEmptyNeighborDoesNotCombineClickedSlab` — neutering ONLY this guard reproduces the bug while every other test (incl. L6a-i's) stays green, confirming genuinely independent code paths. ~~The DODO flag is HYPOTHESIZED to be a downstream symptom of this same combine~~ **CORRECTED — see L7 below: DODO has its OWN, separate root cause and its own fix; do not assume this commit closes any DODO flag.** |
| ~~L6b~~ | ~~"breaking [the] middle slab pops the other one up"~~ — **FIXED (`ecdf8931`, RED-proven).** `getYOffset`'s top-level `shouldSkipOffset`-gate for TS slabs never consulted the persisted anchor (only a live BFS chain-check); breaking a chain link silently overrode the far slab's anchor. | **RESOLVED (headless); LIVE-VERIFY** | `TerrainSlabsChainAnchorTest` reproduces exactly — RED (`got 0.0`) without the fix. |

**On "is L6a-ii the last trigger":** a 4-lens adversarial workflow swept a massive live "goblin test" session (522 actions, 20 flagged combines) specifically hunting for a THIRD trigger. Result: **no third trigger found.** All 20 flagged combines resolve to one of: (a) pre-TEST-21 data for the two already-fixed triggers above (this whole session ran on an OLDER jar — confirmed by exact epoch math, the jar was built ~3 min AFTER the session ended), or (b) the recorder's own `same_cell_double_combine` detector over-flagging **ordinary, intentional vanilla slab-merging** that Slabbed's code never even touched (`remapped=false` in every one of these — proven by re-deriving each case's exact vanilla mechanics from real bytecode). One candidate (`a15`, a LITERAL — not up-face-edge-inferred — side click) looked structurally similar to the already-fixed disease and was investigated hardest; **confirmed NOT a bug**: the clicked block was plain dirt (not a slab), so `canReplaceExisting` and the routing destination are decided entirely by vanilla's own generic `canReplace`, independent of anything Slabbed's remap changes (the remap only shifts hit.y, which a non-slab block's canReplace never reads). Matches the existing `literalHorizontalClickStillCombinesNormally` regression test's intent exactly. **Action item (not yet done):** the recorder's `same_cell_double_combine` counter should be refined to only fire when Slabbed's OWN remap logic (`remapped=true`) caused the outcome — right now it also flags completely ordinary vanilla slab construction, which inflated one session's count to 40 and could mislead a future read of the metric.

## L7 — See-through world-hole ("DODO") mitigation was Terrain-Slabs-only, missed the mod's OWN core feature

The same goblin-test sweep found 140 `DODO` diagnostic hits; my working hypothesis ("every DODO is downstream of a wrongly-combined double slab, so fixing L6 clears them") was **actively tested and REFUTED**: only 57 of 140 correlate with a combined double slab. **83 are plain `minecraft:dirt`** — an ordinary anchored full block on a vanilla slab (this mod's own documented core feature, RULES.md §1), with **zero Terrain Slabs involvement**.

**FIXED (`dde03483`, RED-proven).** Root cause, independently re-verified by me (not just accepted from the workflow): `SlabSupport.isSlabHeightStepFace` — the mixin that stops the chunk mesher culling a lowered opaque cube's exposed step face — only recognized "lowered" via `isDirectCustomSlabSupportedObject` (resting directly on a *Terrain-Slabs-owned* surface). An ordinary full block anchored on a *vanilla* slab was never covered, because that's a completely different lowering mechanism (the anchor system). The method's own docblock explained this was a **deliberate performance choice** (avoid `getYOffset`'s deep column walk in this per-face hot render path) — not an oversight — so the fix had to preserve that same cheap profile rather than just widen to the full dy call. Solution: also recognize `state.isOpaqueFullCube() && SlabAnchorAttachment.isAnchored(pos)` — `isAnchored` is a cheap O(1) set lookup that already has a render-thread-safe (`ChunkRendererRegion`) fallback path, so no perf-regression risk of the kind that has bitten this project twice before.

| Tag | Detail |
|---|---|
| **RESOLVED (headless-provable logic); LIVE-VERIFY the pixels** | `isSlabHeightStepFace` is a pure function — RED-proven directly (`SlabHeightStepCullTest`, `got false` without the fix). But the ACTUAL rendered hole is a client/mesher concern this cannot prove headlessly. |
| **UNVERIFIED — Sodium specifically** | The patched mixin targets `net.fabricmc.fabric.impl.client.indigo.renderer.render.BlockRenderInfo` by class name. Julia's live setup runs **Sodium**, not vanilla Indigo. Sodium 0.6+ ships built-in FRAPI support and *may* provide its own class at that same fully-qualified name (Mixin would then still apply) — or it may not, in which case this fix is inert under her actual renderer and the hole would persist visually despite the logic being correct. **This was not checked and must be confirmed live** — if the hole is still visible on TEST 22 for a plain anchored dirt block (no Terrain Slabs), that means Sodium needs its own equivalent patch, a different and larger investigation. |
| **Known residual gap (not fixed)** | A block lowered ONLY by live adjacency/column and not yet anchored (a narrow, mostly-transient window) is still uncovered — closing it fully would need the deeper dy resolution this method deliberately avoids for performance. 4 of the 83 live instances were this case. |

## L8 — Slab resting vertically on a lowered slab support was never anchored ("pop upon breaking at the end")

Julia, live, on the same TEST 22 session: "Check recorder. I got a pop upon breaking at the end."
Recorder trace pinpointed a vertical stack of birch slabs: `(12,-56,10)` (ANCHORED, `vdy=-0.500`)
was broken; `(12,-55,10)` directly above it — `anchor=none` for its ENTIRE lifetime — popped from
`vdy=-0.500` to `vdy=0.000` in the very next sample, despite never being touched itself.

**FIXED (`6cfc1ccd`, RED-proven both directions).** Root cause: `getYOffsetInner`'s slab branch
already LIVE-derives −0.5 for a slab resting on a lowered TOP/DOUBLE support below
(`hasLoweredNonSlabTopSupport`/`hasLoweredTopLikeSlabSupport`, `SlabSupport.java:918-919`) — but
`isLoweredSideSlabVisual`, the ONLY function backing the persistent anchor qualifier
(`qualifiesForLoweredSideSlabAnchor`), checked just `isAnchored(self) || isAdjacentSideSlabLowered`
(HORIZONTAL neighbours only). The identical VERTICAL relationship was never wired into the anchor
system at all — every OTHER category (ordinary full blocks, connecting blocks, block entities) has
a vertical/column anchor lane; slabs never did. So a slab resting on a lowered support rendered
correctly at PLACEMENT purely via the live read, but nothing persisted it — break the support and
it has nothing to fall back on.

Fix: `isLoweredSideSlabVisual` now also delegates to `isVerticallyLoweredSlabSource` (the same
check `isLoweredSideSlabSource` already used to decide whether THIS slab is a valid lowering
*source* for horizontal neighbours) — one authority for "is this slab visually lowered," reused
both directions, matching this session's established pattern (`isLoweringTopLikeCeiling`,
`isConnectingStructural`).

**Bonus, PROVEN not assumed:** this also closes the separately-flagged `loweredDyLostAfterDoubleTarget`
recorder finding (actionIds a14/a15 — a Terrain-Slabs-owned slab placed on an anchored TS DOUBLE
slab rendered vanilla `dy=0.0`). Same missing-vertical-anchor-lane bug, just gated behind
`CompatHooks.shouldSkipOffset` until the anchor exists (the `ecdf8931` TS-chain-anchor fix already
lets an anchored TS slab bypass that gate). Verified by writing a dedicated headless
TS-flavored repro (`terrainSlabsOwnedSlabRestingOnAnchoredDoubleSupportAnchorsAndRenders`), NOT by
assuming the shared code path made it so.

| Tag | Detail |
|---|---|
| **RESOLVED (headless, RED-proven)** | `SlabOnSlabVerticalAnchorTest` — 4 methods: the break-pop repro (RED without the fix, exact expected assertion), a flat-on-flat regression guard, a BOTTOM-type-support regression guard (matches `hasLoweredTopLikeSlabSupport`'s own `isBottomSlab` exclusion — only TOP/DOUBLE supports propagate), and the TS-flavored a14/a15 repro. All 4 confirmed RED pre-fix / green post-fix via `git stash`. 141/141 suite green. |
| **LIVE-VERIFY** | Not yet confirmed against a real jar. Forward-looking only: `addAnchor` fires at `Block.onPlaced`, so this fixes NEW placements going forward — it does not retroactively anchor slabs already placed in an existing world/save before this fix ships (same limitation as every other anchor-widening fix this session). |
| **Untouched by this fix (by design)** | A slab resting on a BOTTOM-type support does not anchor vertically, matching `hasLoweredTopLikeSlabSupport`'s existing exclusion — a BOTTOM slab isn't itself "sunk," so nothing should propagate upward from it. Confirmed via a dedicated regression test, not just inferred. |

## LIVE TEST 24 results (2026-07-04) — "pretty thorough testing session," 4928-row recorder session

Julia: "See recorder for popping-upon-breaking items. Decorated pot particles when activating
object are in vanilla position 0.5+ when they should be lowered like the pot. Lowered brewing
stand's particles are also too high. can't place redstone repeater/comparator on TS. DODO in pic.
TS hanging lantern gap (not when chained though)."

### L9 — Redstone repeater/comparator could not be placed on a Terrain-Slabs-owned bottom slab

**FIXED (`46f2b0fa`, RED-proven).** Real bytecode (`javap`) confirmed `AbstractRedstoneGateBlock.
canPlaceAbove` checks `isSideSolid(UP, RIGID)` on the support block — NOT `isSideSolidFullSquare`.
`SlabSupportStateMixin` patches both vanilla methods for bottom slabs, but with two DIFFERENT
gates: the `isSideSolidFullSquare` patch already used `canTreatAsSolidTopFace` (correctly
recognises a TS-owned bottom slab), but the `isSideSolid` patch — the one this vanilla check
actually calls — used the narrower `isBottomSlab`, which explicitly excludes any TS-owned state.
Confirmed empirically via a throwaway probe before writing the fix:
`Blocks.REPEATER.getDefaultState().canPlaceAt(...)` was `true` above a vanilla bottom slab and
`false` above a TS-owned one, using only the headless shim (a namespace/mixin-gate bug, not a
custom-shape one, so the shim reproduces it faithfully). Fix: `slabbed$slabTopSolid` now uses
`canTreatAsSolidTopFace`, matching its sibling.

| Tag | Detail |
|---|---|
| **RESOLVED (headless, RED-proven, empirically confirmed); LIVE-CONFIRMED** | `RedstoneGateOnTerrainSlabsPlacementTest`. RED without the fix (assert `isSideSolid(UP, RIGID)` fails); 143/143 green with it. Julia, TEST 26: "comparator/repeater fixed." |
| **Broader than reported** | The fix patches the generic `isSideSolid` method, not something repeater/comparator-specific — any other block whose placement validity relies on this same vanilla check (buttons, pressure plates, rails, tripwire hooks, etc.) is fixed too, not just the two Julia named. |

### L10 — Decorative objects resting on a support had NO anchor coverage at all ("pop upon breaking at the end")

Recorder-traced two independent instances in this session: a candle on a plain bottom slab, and a
birch trapdoor on a lowered/anchored spruce fence — both `anchor=none` their entire lifetime, both
popping from `-0.500` to `0.000` the instant their support below was broken.

**FIXED (`1abe5406`, RED-proven both directions).** Broader than L8: candles, trapdoors, and every
other non-solid, non-connecting decorative object (buttons, rails, pressure plates, redstone
components, ...) are rejected by `isOrdinaryAnchorCandidate` and are not a `SlabBlock` or
`BlockEntityProvider`, so NONE of the existing anchor lanes covered them at all — their -0.5 was a
PURE live read via `shouldOffset`'s generic branch. New lane `qualifiesForDecorativeObjectAnchor`
mirrors `qualifiesForBlockEntityLoweredAnchor`'s pattern (not-already-covered subject, negative
live `getYOffset` → anchor), explicitly excluding ceiling-attached/always-follow decorations
(lanterns, chains, hanging signs), which must keep dynamically tracking their support rather than
freeze.

| Tag | Detail |
|---|---|
| **RESOLVED (headless, RED-proven)** | `DecorativeObjectSupportAnchorTest` — 4 methods: candle-on-slab repro, trapdoor-on-fence repro, flat-candle regression guard, hanging-lantern regression guard (proves the ceiling-attached exclusion doesn't silently no-op — the lantern's own dy is asserted -0.5 via a genuinely lowered support before checking it does NOT anchor). All RED pre-fix / green post-fix via `git stash`. 147/147 suite green. |
| **Systemic, not per-block** | The qualifier is generic (any uncovered subject with negative live dy), so it also covers buttons/rails/pressure plates/redstone components etc. without needing a dedicated test per block type — same reasoning already applies. |
| **LIVE-VERIFY — CONFIRMED as forward-looking-only, not a bug** | Julia reported "candles still pop" on TEST 26 — asked whether the candle was placed fresh on TEST 26 or was an existing one from an earlier session; confirmed it was an EXISTING/old candle, placed before this fix shipped. This is exactly the documented limitation (fixes new placements only, does not retroactively anchor existing world state), not a fix failure. No further action needed — will resolve once that candle is broken and re-placed. |

### Brewing stand particles too high — FIXED, same class as candle/redstone-torch

**FIXED (`88ee4aed`).** `BrewingStandBlock.randomDisplayTick` (real bytecode) spawns its ambient
smoke particle using `pos.getY()` directly, no dy awareness — identical disease to the already-
fixed candle and redstone-torch particle bugs. `BrewingStandParticleMixin` redirects the particle
spawn and adds `getVisualYOffset`, mirroring the existing mixins exactly.

| Tag | Detail |
|---|---|
| **RESOLVED (mixin-verified)** | `HEADLESS-ONLY` for the mixin-applies proof (147/147, server boot validates the exact target signature — would crash on a wrong intermediary name), same evidence level precedent as the candle fix. Rendered particle position is `UNVERIFIED` (client-only). |

### Decorated pot particles — FIXED (`5e5dd0ef`) once Julia named the trigger

Initial investigation checked `DecoratedPotBlock.onUse`/`onProjectileHit`, `DecoratedPotBlockEntity`
(`wobble`/`onSyncedBlockEvent`), and the client-only renderer — found no particle-spawning code in
any of them, because none of those are the right method. Asked Julia what specifically triggers
it; she answered "Particles generate when right clicking pot or stashing item" — the "stashing"
half pointed at `DecoratedPotBlock.onUseWithItem`, which I had read but stopped decompiling too
early (its bytecode continues past the `wobble()` call into a `ServerWorld.spawnParticles`
call I'd missed). Confirmed via `javap`: it spawns a `DUST_PLUME` burst at `pos.getY() + 1.2`,
grid height, no dy awareness — a genuinely different disease shape from the candle/redstone-torch/
brewing-stand fixes (a server-side interaction-triggered burst via `ServerWorld.spawnParticles`,
not a client-only `randomDisplayTick` ambient particle).

**Lesson:** exhausting the classes you can think of is not the same as exhausting the actual code
path — asking the one clarifying question ("what specifically triggers this") found the right
method in one pass where guessing hadn't. Right-click-to-eject (`onUse`) genuinely has no particle
of its own; only the insert path (`onUseWithItem`) does.

| Tag | Detail |
|---|---|
| **RESOLVED (mixin-verified)** | `HEADLESS-ONLY` for the mixin-applies proof (147/147, server boot validates the exact erased generic descriptor). Rendered/replicated particle position is `UNVERIFIED` (client-only), same evidence level as every other particle fix this session. |

### Hanging lantern "gap" — ROOT CAUSE NARROWED to a client-render cache/live mismatch, not yet fixed (needs live instrumentation)

First pass (TS-slab-ceiling lantern): recorder showed `visualDy=-0.500` but `outlineMinY=-0.438` —
re-derived and found this internally consistent (native hanging-lantern shape offset, not a bug).
**Superseded by a second, close-up screenshot Julia provided of a DIFFERENT, simpler structure**
(a 2-tall oak-log post + a hanging lantern, no Terrain Slabs involved at all — confirms this is not
TS-specific): the `/slabdy` readout for the SUPPORT block itself (the log the lantern hangs from)
showed an internal contradiction: `dy=-0.500` (text field) but `outline=[0.000,-1.000,0.000 ->
1.000,0.000,1.000]` (a full **-1.000** Y-shift, not -0.5) for the SAME block, at the SAME instant —
and the diagnostic overlay flagged that exact position `FLAGS: DODO`.

**This is a genuine, real bug** (not a units-comparison mistake like the first pass): the same
block's *reported* dy and its *actual rendered/outline* dy disagree by a full half-block. That
single fact explains both symptoms at once — the visible lantern gap (it correctly hangs -0.5
below whatever it reads from its support, but the support is actually rendered a further -0.5
lower than that reading), and the DODO flag (an internally-inconsistent lowered block is exactly
what that heuristic looks for).

**Most likely mechanism, not yet confirmed:** `SlabSupport.getVisualYOffset` maintains a
client-side cache (`CLIENT_VISUAL_Y_OFFSETS`) that the chunk-mesh render worker (running on
`ChunkRendererRegion`, not a `ClientWorld`) reads preferentially instead of recomputing — see the
method's own docblock and `SlabbedDependentRerenderMixin` ("Fix 3: break-jump... a stale baked
mesh"). If some event changes a block's true dy without triggering the dependent-rerender pass for
that exact position, the render worker can bake a stale value into the mesh while later live
queries (the `/slabdy` overlay, which runs on the real `ClientWorld` and recomputes fresh) report
the current, correct value — exactly the split observed.

**Could not reproduce headlessly, methodically, after 2 attempts:**
1. Cantilevered full block anchored beside a dirt-on-slab source, stacked log, hanging lantern —
   `getYOffset`/`getVisualYOffset` agreed at -0.5 everywhere, no bug.
2. Post standing directly on a bottom slab, stacked log, hanging lantern — same, no bug.

Julia confirmed the real structure was "built fresh in one go, nothing broken/replaced" — ruling
out a complex edit history as the trigger. **The structural reason headless reproduction keeps
failing: a server-side gametest's `getVisualYOffset` call never exercises the actual stale-cache
code path** (it takes neither the `ClientWorld` branch nor the `ChunkRendererRegion` cache-read
branch — a plain `ServerWorld` always falls through to a fresh compute). This bug class may be
**fundamentally impossible to reproduce or prove via `./gradlew runGameTest`** — it needs either a
live client-side debugging session (inspecting the actual cache contents at the moment the gap
appears) or a new, dedicated diagnostic tool built into the mod itself (e.g., a `/slabdy` variant
that prints the CACHED value alongside the fresh one for a targeted position, so a live tester can
directly observe the divergence Julia is seeing on screen).

**Not fixed. Not guessed at.** Matches this project's own established caution for the closely
related GH#22 compound-depth item (1a, below): "not a one-liner, deferred rather than guessed."

**CORRECTION (`0bf59d56`):** the oak-log "internally inconsistent block" evidence above (dy=-0.500
text vs outline=-1.000) was **NOT a real anchor/dy bug** — it was `SlabdyRowFormatter` (the
`/slabdy` overlay's own text formatter) double-applying the dy offset to its outline display.
`state.getOutlineShape(world, pos)` is already shifted by the mixin that makes the outline track
the model; the formatter shifted it a second time on top of that. **Fixed and RED-proven**
(reproduced the exact -1.000-instead-of--0.500 symptom headlessly, since the formatter is
deliberately client-type-free). The real game rendering (`OffsetBlockStateModel`) was never
affected — this was purely a lying debug readout. **This means the "client-render cache" theory
above, and the DODO flag on that specific oak log, may have been chasing a phantom** — the oak
log itself might have had a perfectly correct, single, consistent -0.5 the whole time; the tool
just couldn't be trusted to report it accurately. The client-side visual-dy cache mechanism
described above is still real and still worth understanding, but it is no longer confirmed to be
the cause of anything — that conclusion was built on the broken reading.

**The underlying visible gap Julia reported is UNCHANGED by this correction** — she saw an actual
gap on screen with her own eyes, not just a wrong debug number, and the later sign-vs-lantern
comparison (same support, different results) is unaffected by this specific formatter bug (both
readings would have been equally double-offset if either had a nonzero dy from that specific
code path, but the sign's 0.0 stays 0.0 regardless of a doubling bug). **Root cause of the actual
visible gap remains open.** Next step, per Julia's request: build a `/slabdy` extension showing
the CACHED vs FRESHLY-recomputed dy side by side for a targeted position, so the real divergence
(if the cache theory holds) can be directly observed live instead of inferred from a debug tool
that has now been shown to have its own bugs.
| UNVERIFIED (root cause narrowed, confirmed as real via a live reading, not yet reproducible headlessly) |

**Follow-up, decisive new evidence:** Julia found a second live structure showing the exact same
disease with a much cleaner signal — a 5-block support chain (slab > block > block > block >
cantilevered slab), with a lantern AND a hanging sign both hanging from the underside of the same
cantilevered slab. **The hanging sign correctly reads flush/vanilla (dy=0.0). The lantern
incorrectly reads lowered (dy=-0.5).** Same support, same position, two different subjects,
different (and only one correct) answer.

This is decisive: `ceilingHungDecorationDy` (the hanging sign's code path) and the lantern's
hanger-follow path (`isLoweredUndersideHangerOwner`) both call the exact same
`loweredSlabUndersideSupportDy(world, supportPos, above)` with the exact same arguments — a pure
function of current world state, so calling it twice with identical inputs cannot legitimately
produce two different answers. The only way two callers of the same pure function can disagree is
if they ran it **at different times** and something about the input changed in between (or, more
precisely here, if one of them is reading a **stale cached result** instead of calling it fresh).

Working theory, consistent with every fact gathered so far: the lantern was placed while the
cantilevered slab's true (flush) dy had not yet settled for the render worker — a transient
moment matching the ALREADY-DOCUMENTED, ALREADY-DEFERRED L3 "placement snap" bug (a block can
render at the wrong height for about one frame during/after placement). The lantern's client-side
visual-dy cache entry locked onto that transient wrong value and was never invalidated. The
hanging sign, placed afterward as a deliberate side-by-side comparison once the structure had
fully settled, got a fresh, correct read. Different block positions have independent cache
entries, so this is fully consistent with one being stuck and the other being correct.

**This reframes the bug from "mysterious/unclear" to "the same known disease (L3) manifesting as
a PERMANENTLY STUCK stale value instead of a one-frame flash that self-corrects."** L3 was already
flagged as needing real client-side placement-prediction work and was already deferred by Julia
earlier this session — this is very likely the same underlying gap, not a new one.

**Practical workaround, to be live-tested by Julia:** breaking and re-placing the stuck lantern
should force a fresh cache entry and immediately fix the visible symptom, without any code change
— the same "fixes new placements, doesn't retroactively correct existing state" pattern already
seen with the candle/L10 anchor fix earlier this session. **Result pending.** Julia chose to test
this workaround before deciding whether to fold this into L3 (deferred) or pursue a real fix
despite the difficulty.

### L11 — RESOLVED (`6c31edf1`): the lantern gap was NOT the cache/L3 theory — it was a real regression from THIS session's L8/L10

Every "cache/stale/L3" theory above is **SUPERSEDED and WRONG.** Julia's live `/slabdy` reading on
the new cache-vs-fresh diagnostic tool showed `cache=-0.500 fresh=-0.500` on the support — i.e.
**no staleness at all**; the live computation genuinely, consistently returns -0.5. That killed
the cache theory outright. A 7-agent adversarial workflow then root-caused the real bug:

- A hanging lantern under a cantilevered TS bottom slab lowers -0.5 via
  `isLoweredUndersideHangerOwner` → `loweredSlabUndersideSupportDy`, which returns -0.5 for any
  anchored slab **with no `shouldSkipOffset` guard.**
- TS renders its slabs FLUSH (it owns its own vertical offset via `shouldSkipOffset`), so the
  lantern drops -0.5 below the flush underside → the visible gap.
- The hanging SIGN stays flush because `ceilingHungDecorationDy` already wraps its identical
  lowering in `if (!CompatHooks.shouldSkipOffset(above))`. The sign was the correct reference all
  along; the lantern lane was simply missing that guard.
- **It only started happening this session because L8/L10 (`6cfc1ccd`/`1abe5406`) made
  cantilevered TS slabs ANCHORABLE for the first time.** Before, the TS slab was not anchored, so
  `loweredSlabUndersideSupportDy` returned 0.0 and the lantern stayed flush. This is a
  self-inflicted regression from this session's own anchor-widening.

**Fix: folded the invariant INTO the shared helper** `loweredSlabUndersideSupportDy` (return flush
for a `shouldSkipOffset` slab), BEFORE its cache short-circuit — not into the one caller the user
hit. The completeness critic confirmed a SECOND unguarded consumer (`getYOffsetInner`'s
object-standing-on-a-TOP/DOUBLE-slab lane, ~line 1180) calls the same helper; folding into the
helper fixes both and any future caller ([[slabbed-shared-predicate-half-fix-trap]]).

| Tag | Detail |
|---|---|
| **RESOLVED (headless, RED-proven, adversarially verified)** | `LanternUnderTerrainSlabsHangerTest` — RED (lantern got -0.5 pre-fix) → green (0.0). Anti-jam regression guard (lantern under a lowered VANILLA slab still follows to -0.5) preserved. 7-agent workflow: all 3 attack angles SAFE, `shouldSkipOffset` is a pure namespace check that is false for all vanilla/log supports so the anti-jam path is byte-identical. 153/153 suite green incl. L8 anchor + smoosh-under-TS + DySpec. |
| **LIVE-VERIFY** | Not yet confirmed against a real jar; forward-looking (fixes the dy computation, but a lantern placed on an older jar keeps its old rendered mesh until re-placed — same as every fix this session). |

### L11-broader — REAL, probe-confirmed, DEFERRED: anchored TS slabs also over-lower objects STANDING on them, via a separate path

The same L8/L10 anchor-widening leaks through a SECOND, broader code path that L11's fix does NOT
cover. A throwaway probe (removed) placed a standing lantern, a stone full cube, and an oak fence
on top of an anchored TS bottom slab and got **`standingLanternDy=-0.5 stoneDy=-0.5 fenceDy=-0.5`
— all lowered.** These go through `shouldOffset` → `hasSlabInColumn`/`slabColumnYOffset`, whose
`isAnchored(cursor)` checks now fire for an anchored TS slab (they never did before L8/L10). The
stone case is especially concerning: L7's whole point was that opaque full cubes stay FLUSH on TS
surfaces (world-hole prevention), and this re-lowers them.

**NOT fixed this pass, and deliberately so** — the correct fix is genuinely hard and entangled:
`directCustomSlabSupportDy` legitimately lowers objects that sit on a real TS BOTTOM_LIKE *combined*
surface (that is its whole job), so "objects on a TS slab" is NOT uniformly "should be flush." The
fix must distinguish "genuine TS combined lowered surface" (keep lowering) from "TS slab anchored
via L8/L10 adjacency" (should stay flush) inside `hasSlabInColumn`/`slabColumnYOffset` — and any
change there risks regressing L6b (TS-chain-anchor), L7 (world-hole), and the combined-slab
behavior. Needs its own RED repro + a full L6b/L7/L8/DySpec regression pass before shipping, per
VERIFICATION_PROTOCOL G3. **Real, scoped, deferred — not guessed at.** | BUG (probe-confirmed, deferred) |

### L12 — RESOLVED (GH#24): a slab's OWN face toward a lowered full block was never covered by the L7 step-cull mitigation

GitHub issue [#24](https://github.com/peetsamods/slabbed/issues/24), reported 2026-06-25, no
labels/tags, had a single comment from Julia (June 25) promising to look into it — otherwise
untouched until this pass. "Invisible side faces of top slabs when placed mid air next to a full
block that is placed on top of a bottom slab."

**Root cause, confirmed via two throwaway probes (both removed after use):** `isSlabHeightStepFace`
(L7's see-through-hole mitigation) gates its SUBJECT and NEIGHBOUR on `state.isOpaqueFullCube()`.
A DOUBLE slab satisfies this (probe: `doubleOpaqueFullCube=true`) but a BOTTOM or TOP slab never
does (probe: `bottomOpaqueFullCube=false topOpaqueFullCube=false`) — so a slab's own face toward a
lowered full-block neighbour was **never evaluated at all**; only the full block's face toward the
slab was. A second probe reproduced the exact reported symptom with a realistic build order (full
block placed and anchored first; a TOP slab placed beside it afterward, mid-air, with nothing below
it — matching "placed mid air next to a full block"): `fullBlockFaceRedrawn=true` (already correct)
but `topSlabFaceRedrawn=false` (the bug) — and confirmed the slab genuinely has **no persisted
anchor** in this build order (`SlabAnchorAttachment.isAnchored` false), consistent with the
project's own never-pop law (a block's anchor is decided once, at ITS OWN placement — a neighbour
becoming anchored later does not retroactively re-evaluate it).

**Fix (`SlabSupport.java`):** widened `isSlabHeightStepFace`'s subject/neighbour gate
(`isStepCullEligibleSubject`) to also accept any `SlabBlock` state, not just an opaque full cube;
widened `isLoweredOpaqueFullCubeForStepCull` to treat an anchored slab the same as an anchored
opaque full cube (still the same cheap `SlabAnchorAttachment.isAnchored` O(1) lookup L7 already
used — no new BFS/live-dy call added to this hot per-face path). RED-proven twice (once against
each build order): `SlabHeightStepCullTest.topSlabBesideLoweredFullBlockRedrawsSteppedFace` and
`.bottomSlabBesideLoweredFullBlockRedrawsSteppedFace`, plus two regression guards
(`twoFlushTopSlabsNeverRedraw`, `twoEquallyLoweredSlabsNeverRedraw`) proving the fix does not force
extra faces onto ordinary flush or equally-anchored slab terrain. 157/157 green.

**Deliberately NOT pursued further this pass:** whether a slab that IS live-lowered (via
`isLoweredSideSlabVisual`'s adjacency BFS, e.g. cantilevered beside an anchored full block placed
*after* the slab) but still lacks a persisted anchor also needs step-cull coverage — that would
require either a live-dy check (heavier, a BFS per face — the exact perf profile L7's own docblock
says this mitigation deliberately avoids) or a broader anchor-propagation fix (a neighbour's
placement retroactively re-evaluating adjacent slabs), which is a different, larger change than
this issue's confirmed repro needed. Not guessed at; not shipped blind.

### DODO flags recur in this session — investigated, evidence is ambiguous, NOT re-opened without more data

106 DODO diagnostic flags across 21 unique positions this session, ALL matching the exact shape
of the mod's own CORE feature (an anchored opaque full cube — dirt, crafting table, oak log,
waxed copper bulb — resting on a bottom-type slab, rendering flush with its top surface). Checked
every horizontal neighbour the recorder happened to also capture for these positions: in every
case, the neighbour was ALSO lowered to the SAME dy (no height step), meaning no genuine seam
should exist there per `isSlabHeightStepFace`'s own logic (L7). But the recorder is NOT
exhaustive — it only samples positions the player's cursor passed near, so an un-sampled
horizontal neighbour at a genuinely different height cannot be ruled out from this data alone.
Julia's screenshot ("DODO in pic") could not be conclusively matched to a specific hole from the
image alone. **Not claiming this is fixed OR newly broken — genuinely unresolved from available
evidence.** Needs either the exact coordinates of the visible hole, or confirmation of which
renderer Julia is running (the L7 ledger entry already flags Sodium's FRAPI-compat path as
UNVERIFIED for this exact mitigation — if that's the actual cause, this is a duplicate of that
already-known gap, not a new one). | UNVERIFIED (ambiguous evidence, needs more data) |

**Update, TEST 26:** Julia: "I don't see the dodo anymore." Informal/casual confirmation, not an
exhaustive re-sweep — treating as a good sign, not a closed item. Leaving this row's tag as-is
(ambiguous evidence) rather than upgrading to RESOLVED off a single casual observation.

**Update, same session, real DODO found:** the very next screenshot (an oak-log post) DID show a
`FLAGS: DODO` on a block with a confirmed real bug — see "Hanging lantern gap" above. That
specific DODO instance is NOT the L7 face-culling class this section was originally about; it's a
genuine dy-reporting inconsistency (text says -0.5, actual outline says -1.0) on an internally
contradictory block. So "DODO" as a flag can mean at least two different underlying diseases
(L7's culling gap, and this newly-found cache/live dy mismatch) — don't assume every future DODO
flag is the same root cause without checking its own text-vs-outline numbers first.

### Security fix, found while investigating this round — recorder manifest.json credential leak

While reading `RECORDER_REVIEW.md` for context on the placement-snap gap below, found that its
own **H1 finding (documented 2026-07-03) had never actually been fixed**: `manifest.json` wrote
`sun.java.command` (the full launcher command line) completely unredacted — for a real
Microsoft-authenticated client this includes `--accessToken` (a live JWT), `--uuid`, and `--xuid`
as plain launch arguments, sitting in the same directory as `session.jsonl`, which this entire
live-test loop has been sharing routinely. **FIXED (`17d6e480`).** `redactJavaCommand` replaces
the value following any sensitive launch flag before the manifest is written. RED-proven at
*compile time* (the test cannot compile without the method existing); 149/149 green. Julia may
want to consider rotating her Microsoft access token given prior manifest.json files may have
been exposed — her call, not something I can act on.

### TS-cantilever placement snap — CONFIRMED as a recurrence of already-known L3, not a new regression

Julia, TEST 26: "When placing a TS on a cantilevered lowered TS, I get the brief snapping down."
Cross-checked against the existing L3 row (top of this file, from the 2026-07-03 LIVE TEST 14
results): "Placement 'snap': a block placed on a TS surface renders at grid for ~1 frame, then
drops to the lowered position... Client placement-prediction gap... Not headless-detectable." This
is the SAME gap, encountered in a specific geometry (TS-on-cantilevered-TS), not something my
recent fixes touched or regressed — L3 was never fixed, only documented. Asked Julia whether to
attempt the harder client-side placement-prediction fix now; **she chose to leave it deferred.**
Still open, still needs "a client placement-prediction dy hook" per L3's original scope — not
touched this round.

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
| ~~2a~~ | ~~Candle + candle cake particles float~~ — **FIXED (`11574591`).** `AbstractCandleBlock` covers both `CandleBlock`/`CandleCakeBlock` (neither overrides `randomDisplayTick`). Redirects the `spawnCandleParticles` call from inside the real particle-spawning offset dispatcher (yarn: `method_31611`, which — unlike `spawnCandleParticles` itself — has the real `BlockPos` in scope), adding `getVisualYOffset` to Y. | **RESOLVED (mixin-verified)** · `HEADLESS-ONLY` for the mixin-applies proof (122/122, server boot validates the exact target signature/injection point — would crash on a wrong intermediary name). The RENDERED particle position is `UNVERIFIED` (client-only, no gametest can assert it) — needs one live look. |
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
