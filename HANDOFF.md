# Slabbed — Branch Handoff

> **Current state of THIS branch — overwrite freely.** This is "where things stand right now."
> Append-only *history* lives in [`SLABBED_SPINE.md`](SLABBED_SPINE.md). One `HANDOFF.md` per branch.

## Branch

- **Branch:** `main` (Julia's PRIMARY worktree — this checkout IS main; the 2026-06-07
  targeting-overhaul commits are part of its history)
- **Worktree:** `/Users/joolmac/CascadeProjects/Slabbed`
- **HEAD:** `0d992984` (run `git rev-parse --short HEAD` to confirm)
- **Minecraft:** 1.21.11 · **Loader:** Fabric · **Java:** 21
- **Version string in tree:** `mod_version=0.3.0-beta.2` (see Julia decision Q2 below)
- **9 commits ahead of `origin/main`** (session base `77a625ff`, tag
  `save/main-docs-readme-changelog-refresh`). **NOTHING PUSHED** — all 9 commits and both
  session save tags (`save/main-ts-dual-id-family-plus-model-ownership-guard` → `33f31996`,
  `save/main-neverpop-flat-freeze-plus-ceiling-hung-dy` → `15e35d91`) are LOCAL ONLY.

## Status: headless-green, needs live confirmation

Full suite at HEAD: **59/59 gametests green** (`./gradlew runGameTest --rerun-tasks`, fresh —
multiple independent runs at/around HEAD, incl. two independent wrap passes and the Phase G
skeptic). Tree clean. **NO commit from this session is live-confirmed** — every behavior fix
below is headless-green and needs Julia's Modrinth jar-swap pass (checklist inlined below).
Donor-line live confirmations (compat `8aafd1ff`/`42002295` etc.) are donor evidence only.

Suite count lineage: 52 (base `77a625ff`) → 54 (+2, `b9d4c693`) → 56 (+2, `b7e95519`) →
57 (+1, `15e35d91`) → 59 (+2, `f0e21532`).

## Session commits (2026-07-01/02 convergence session, `77a625ff..0d992984`)

| sha | subject | proof | label |
|---|---|---|---|
| `b9d4c693` | detect modern `terrain_slabs` mod id (TS compat was inert vs TS 3.x) — cherry-pick of `00b6a7c4` | runGameTest 54/54 (baseline 52/52); modern-id path exercised only via gametest shim (staged dev jar is legacy 2.2.5) | headless-green, needs live confirmation |
| `135d125f` | never offset powder snow + dev TS runtime — cherry-pick of `85537dcd` (kept main's `mod_version`, took loader 0.19.2) | runGameTest 54/54, no manual classpath staging; also fixed the stale-processedMods env break | headless-green, needs live confirmation |
| `8d1b42ef` | stop the TS world-hole "DODO" (terrain lowered onto TS surfaces) — cherry-pick of `42002295` | commit body is the DONOR's verbatim ("58/58", "LIVE-CONFIRMED") — donor-line evidence only; main-context proof = 54/54 at that HEAD. **See spine entry 2026-07-02 (correction of record, `0d992984`)** | headless-green, needs live confirmation |
| `33f31996` | don't double-offset models Terrain Slabs already owns (veg smoosh guard) — behavior port of compat `6f0c73e6` | runGameTest 54/54 + compileClientJava clean; guardrail caveat (class-name+package match — TS exposes no role marker) documented in body | headless-green, needs live confirmation |
| `b7e95519` | NEVER-POP freeze-on-place law (`FROZEN_FLAT`) — behavior port of compat `8aafd1ff`; donor's unchecked-anchor-for-lowered lane deliberately NOT ported | runGameTest 56/56 (+2 real-onPlaced tests incl. non-vacuousness control) | headless-green, needs live confirmation |
| `15e35d91` | ceiling-hung decorations take dy from the support ABOVE only — behavior port of compat `2a50335e` / 1.21.1 `434e7c41`; chains + speleothems excluded per Julia's rulings | RED first (`hangingRootsUnderFlushSlabStayFlush` failed pre-fix), then 57/57 | headless-green, needs live confirmation |
| `f0e21532` | real-useOn combine-vs-extend placement-path pins (control + −0.5 lowered TOP slab) — first coverage of the REAL `useOnBlock → canReplace` chain (all prior tests build via `setBlockState`) | runGameTest 59/59 (+2) | headless-green (test-only) |
| `316720ea` | RED diagnostic, **UNREGISTERED**: −1.0-lowered slab combine-vs-extend misdecision on the real useOn path | RED run proven (temporarily registered: exactly this 1 cell failed of 60); final gate 59/59 with it unregistered | diagnostic-only, headless evidence |
| `0d992984` | docs(spine): correction of record for `8d1b42ef`'s inherited donor claims | runGameTest --rerun-tasks 59/59 (docs-only) | docs-only |

## The open −1.0 combine-vs-extend gap (RED on HEAD, `316720ea`)

`BlockItemPlacementIntentMixin`'s remap gate is `getVisualYOffset == -0.5d` **exactly**; no
canBeReplaced dy-correction mixin exists on main. A −1.0-lowered slab (vanilla TOP slab on a
Terrain Slabs bottom) reaches vanilla `SlabBlock.canReplace` UNREMAPPED → an honest side click
on its visible geometry COMBINES to a double instead of extending. **Severity kicker:** the
misdecided DOUBLE also POPS the visual surface +0.5 (dy −1.0 → −0.5, double-on-terrain-bottom
flush law) — the player loses the extend AND the floor visually jumps half a block.
`UseOnMinusOneLoweredCombineVsExtendRedTest` is committed but deliberately NOT in the
fabric-gametest entrypoints (RED-cell discipline); register it once the fix mechanism is
chosen (Julia decision Q6). Donor mechanisms: forge1201 `e9a6f45d` `SlabCanBeReplacedDyMixin`
(dy-corrected fraction, works at ANY dy, RED/GREEN-pinned there) OR widen the intent-mixin
remap to any lowered dy. Either way `UseOnCombineVsExtendPlacementTest` must stay green.

## Open Julia decisions

1. **Release-line residue:** merge the rest of `release/mc1.21.11-0.4.0-beta.3` —
   `eab0d786` (/slabdy TargetDyOverlay restore + ~123 SlabSupport lines + richer
   TerrainSlabsHotfixTest) and `622bac6a` (Indium-recommendation removal) — or stay lean?
   (The session cherry-picks are suite-proven; this is about the residue only.)
2. **Version string for the next main-cut release:** main says `0.3.0-beta.2`; the release
   line reached `0.4.0-beta.3` — main now has that line's DODO fix + double-offset guard +
   never-pop + ceiling-hung dy.
3. **Stairs (class 12):** main lowers stairs visually (−0.5) with vanilla collision — a real
   WYSIWYG mismatch. (a) port lowered-stair collision-follow (port262 `fcd8aba3` family) or
   (b) exclude stairs from visual lowering (forge1201/laghotfix pattern)?
4. **Chains (class 11):** confirm keeping the reach-up (+0.5) ruling and scoping future work
   to the separate lantern-clipping complaint only?
5. **Hanging signs** now FOLLOW a lowered support above (new via `15e35d91`, matches
   compat/dodofix live-confirmed behavior). Keep, or one-line scope revert (drop
   `HangingSignBlock` from `isAlwaysCeilingHungDecoration`)?
6. **−1.0 combine-vs-extend fix mechanism** (see section above): dedicated
   canBeReplaced-dy mixin (forge1201 donor) vs widening the intent-mixin remap; then register
   the `316720ea` RED test.

## Deferred / open items (with next steps)

1. **Lowered-placement freeze gap** (residual of the never-pop slice): lowered placements
   OUTSIDE the five qualifier anchor lanes (e.g. vanilla slab placed onto a lowered
   TOP/DOUBLE stack) can still pop on neighbor break. Next: one slice — (a) compound-aware
   slab anchor read in `getYOffsetInner`'s slab branch, (b) extend `freezeLoweredOnPlace`'s
   dy<0 lane to record the anchor unconditionally, (c) onPlaced-path gametest: TOP slab on TS
   surface stays −1.0 after freeze AND after neighbor break.
2. **Frozen-flat mirror-bridging caveat:** the 4 recursion-safe mirrors
   (`hasLoweredNonSlabTopSupport`, `isAdjacentToLoweredFullBlock`, `isLoweredSideSlabSource`,
   `loweredFullBlockUndersideSupportDy`) don't consult `isFrozenFlat` — a subsequent
   adjacent/stacked placement can compute a lowered dy "through" a flat-rendering frozen
   piece. Donor-identical shape (live-confirmed on compat). Next: Julia live look; if it
   shows, guard the 4 mirrors in one commit with a matrix-style gametest.
3. **runClientGameTest** (3 registered real-client tests): needs a display — fold into the
   live Modrinth pass or run on a display session.
4. **Perf hygiene worklist** (Phase C audit, all still open on main): **f1** reorder
   `OffsetBlockStateModel` trace gate to `pos.equals(tracePos) && Boolean.getBoolean(...)` —
   hottest single reorder; NEVER cache the property (gametests setProperty it at runtime);
   **f4** one-line head guard in `BlockItemPlacementIntentMixin:96` boxing;
   **f5** gate-after-work wrap + hoist `Class[]` literals in the 4 recorder mixins;
   **f6** fastutil swap in `SlabSupport:588`; **f7** hoist `CompatHooks` per-call
   `isModLoaded` into a static `TS_LOADED` — UNBLOCKED since `8d1b42ef`; MUST cover BOTH ids
   (`MOD_ID || LEGACY_MOD_ID`); **f8** absent-marker cache in `SlabbedAuditBridge` (laghotfix
   ABSENT_CLASSES pattern); **f9** `BlockItemPlaceDebugMixin` dead-even-in-dev, doc-only.
5. ~~8d1b42ef message hygiene~~ — RESOLVED docs-only by `0d992984` (spine correction of
   record; history not rewritten).

## Debug tooling / fingerprint status (Phase B unified spec)

main is **release-stripped BY DESIGN**: no `/slabdy` client tooling, no debug HUD, no
`RuntimeDiagnostics` class (deleted); only Model-A server dev commands
(`Slabbed.java` → `SlabbedDevCommands`). The unified debug-tooling spec proposes exactly ONE
addition for this branch: a headless dy-fingerprint gametest + committed
`src/gametest/resources/dy-baseline.txt` (gametests don't ship in the jar, so stripping is
preserved), adopted from the TS-compat branch once its untracked fingerprint WIP is committed
(spec Q2), with `/slabdy` on main only if Julia explicitly asks (spec Q3 — pending). **None of
this was implemented this session** — no tooling or fingerprint commits landed on main.
**dy-baseline status: not-implemented-see-spec** (`src/gametest/resources/` holds only
`fabric.mod.json`; no `dy-baseline.txt`, no `DyFingerprint` test class).

## Live-test checklist for Julia (Modrinth jar-swap; REAL `terrain_slabs` 3.x, e.g. 3.2.0 — the modern-id path CANNOT be proven headless: staged dev jar is legacy 2.2.5, the gametest shim only fakes the namespace)

1. **TS compat active under the modern id** (`b9d4c693`): with terrain_slabs 3.x loaded, TS
   slabs are classified; objects/blocks lower and combine. Expected: compat is ACTIVE, not
   inert.
2. **No world-hole DODOs** (`8d1b42ef`): TS stone hillsides — natural stone/dirt stays FLUSH
   on TS surfaces; no see-through holes.
3. **Powder snow flush** (`135d125f`): powder snow never offset; snowy hillside looks right
   (gametest covers flush; the visual needs a live look).
4. **Veg smoosh guard** (`33f31996`): short grass / fern / tall grass ON a TS surface sit
   flush at −0.5 — NOT invisible, NOT sunk a full block.
5. **Regression eyeball:** compound stacks + curated objects + ceiling hangers unaffected.
6. **NEVER-POP flat** (`b7e95519`): place a log/stone flat, then a bottom slab directly under
   it → it must STAY flat (spruce-log repro).
7. **Side-contagion** (`b7e95519`): place a slab flat, then make a neighbor lowered → the
   placed slab must NOT inherit −0.5.
8. **Freeze clears on replace** (`b7e95519`): break the slab under a frozen piece and
   re-place → re-evaluates from scratch (marker clears on block replace).
9. **Ceiling hangers** (`15e35d91`): hanging roots / spore blossom / hanging sign / pale
   hanging moss under a FLUSH slab (vanilla or TS) with a lantern or block-column beneath →
   stay flush, no −0.5 droop, no pop on neighbor break.
10. **NEW BEHAVIOR** (`15e35d91`): hanging signs follow a lowered support above — eyeball
    under a lowered full block/slab (Julia decision Q5 decides keep/revert).
11. **Regression eyeball:** standing lanterns; chains still reach up +0.5 (unchanged by
    design); dripstone untouched; RIGHT-CLICK TOP-slab-on-terrain still −1.0 flush after the
    freeze (the exact case the main-shape never-pop decision protects).
12. **Optional (documents the open −1.0 gap, `316720ea` — expected BAD until fixed):**
    vanilla TOP slab on a TS bottom slab (visual −1.0), side-click its visible geometry →
    currently COMBINES to a double AND the floor pops +0.5. This is the known RED, not a
    regression.

## Build / test

- Gametests: `./gradlew runGameTest` → expect `All 59 required tests passed`
- The RED diagnostic `UseOnMinusOneLoweredCombineVsExtendRedTest` compiles with the suite but
  is NOT in the fabric-gametest entrypoints — registering it on current HEAD FAILS by design.
- Dev client: `./gradlew runClient` (staged TS jar in `run/mods/` is LEGACY 2.2.5 — modern-id
  behavior is NOT exercised there).

## Gotchas / key facts

- `FROZEN_FLAT_TYPE` = new persistent+synced chunk attachment `slabbed:frozen_flat` — include
  in any save-format/world-compat audit.
- `freezeLoweredOnPlace` on main INTENTIONALLY diverges from compat's (no unchecked anchor for
  lowered placements) — do not claim main==compat never-pop parity without reading the
  `b7e95519` body + deferred items 1–2.
- `isLoweredUndersideHangerOwner`'s roots/spore/moss entries are shadowed by the early
  `ceilingHungDecorationDy` dispatch; lanterns are that lane's only remaining consumers.
- `CombinedSlabChainingMatrixTest` et al. build via `setBlockState` (never onPlaced) —
  unaffected by the freeze law by construction; any FUTURE gametest using real placement WILL
  engage freeze markers. The `UseOn*` tests are the only real-placement-path coverage.
- `CompatHooks` gates on `MOD_ID || LEGACY_MOD_ID` — any hoist/caching (f7) must cover BOTH.
- `YOffsetEmitter` no longer intercepts `pos()` — any future port of the compat branch's
  clearCullFace lane must come from the compat tip shape.
- Deep 3+ combined-slab towers still cap at −1.0 — deliberate, LOAD-BEARING with the ±1
  pick-raycast window; widen the raycast window first if this ever changes.
- The gated `TRACE`/recorder machinery is intentional, off by default, and excluded from the
  release jar — leave it (but see perf worklist f4/f5/f8).
