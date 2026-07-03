# Slabbed — Branch Handoff

> **Current state of THIS branch — overwrite freely.** This is "where things stand right now."
> Append-only *history* lives in [`SLABBED_SPINE.md`](SLABBED_SPINE.md). One `HANDOFF.md` per branch.

## Branch

- **Branch:** `main` (Julia's PRIMARY worktree — this checkout IS main)
- **Worktree:** `/Users/joolmac/CascadeProjects/Slabbed`
- **HEAD:** `18e3d7ab` = last code/behavior commit (dy spec test); docs commits sit on top
  (run `git rev-parse --short HEAD` for the exact tip).
- **Minecraft:** 1.21.11 · **Loader:** Fabric · **Java:** 21
- **Version string in tree:** `mod_version=0.3.0-beta.2` (unchanged — see Julia decision Q2)
- **36 commits ahead of `origin/main`. NOTHING PUSHED** — every commit is LOCAL ONLY.
- **Latest staged jar:** `SLABBED TEST 13.jar` (Modrinth jar-swap profile, Slabbed + Terrain
  Slabs; older `SLABBED TEST N` jars disabled, not deleted). NOTE: TEST 13 predates the row-G
  smoosh fix + the dy spec — re-stage before the next live pass if smoosh-under-TS is on the list.

## Status: headless-green (107/107), needs live confirmation

Full suite at HEAD: **107/107 gametests green** (`./gradlew runGameTest`, fresh, multiple runs).
Tree clean. **No commit from this session is live-confirmed** — every behavior fix is
headless-green and needs Julia's Modrinth jar-swap pass. Particle work is client-render (headless
proves the math, the rendered result needs Julia's eyes). Smoosh-under-TS is **no longer in that
bucket** — it is headless-pinned through the real TS classification (see below).

Suite count lineage: 59 (convergence close, `0d992984`) → 95 (overnight cohesion) → **107**
(this turn: +4 `SmooshUnderTerrainSlabsTest`, +8 `DySpecificationTest`).

## This session's commits (2026-07-02 `/slabdy` revival + overnight cohesion, `da6b798e..571c1bcb`)

Grouped (21 commits). Each fix is an atomic commit, RED-first where a behavior changed, each
proven by a fresh full suite at its HEAD.

**GitHub issues**
- `c5f01bfd` GH #22 — full block on a lowered log-family carrier shares its dy (slab-log DODO).
- `75ffcb5d` GH #21 — fence/wall/pane on a vanilla slab renders flush (model).
- `a76791e6` GH #21 completion — fence/wall/pane **outline + raycast** follow the lowered model
  (my earlier #21 fix lowered only the model; a false-green test had asserted the bug).

**`/slabdy` debug tooling — now SHIPS IN EVERY JAR (reverses the old "release-stripped" stance)**
- `27b6a9a6` always-ship debug tooling (never compiled out) + `/slabdy row`.
- `361ebdee` re-derive `/slabdy` from Forge 1.20.1's `TargetDyOverlay` (the rich version).
- `f2fe3ffd` wire `/slabdy record` to the EXISTING `LiveCursorIntentRecorder` (not a Forge port).
- `3172014d` `/slabdy` overlay is a **passive UL-corner reading, ON by default** (Julia: "I
  should not have to invoke the command").
- `4a1023f8` overlay never rendered — `HudRenderCallback` is `@Deprecated`/dead in
  fabric-rendering-v1 16.x; migrated to `HudElementRegistry.addLast`.

**Recorder enrichment**
- `f39ebed7` enrich the recorder — visual triad, DODOs, smoosh, gaps, mismatches.
- `121139b8` stop the render-trace `excludedByWrapper` field lying about fences.

**Triad detector false-positive cleanup** (`SlabbedDiagnostics.triadMismatch`)
- `606cc5c5` heuristic false-positived on beds/lanterns/chains (collision-baseline math).
- `d56c092e` whitelist base-0 blocks (chains, base ~0.41, still false-flagged).
- `be19f96f` the "anchored slab bug" Julia flagged was a lowered TOP slab (base 0.5) — a false
  positive, proven via `AnchoredSlabTriadTest`, not a mod bug.

**Overnight fixes (WYSIWYG / never-pop)**
- `1dc94f31` fences/walls/panes/gates obey the never-pop law — they failed the `isSolidBlock`
  gate in `isOrdinaryAnchorCandidate` so were never height-locked → popped on neighbor change.
- `78ec0aa4` keep the height-lock through an in-place block transform (grass→dirt jitter);
  `replacementPreservesAnchor` gates the `onStateReplaced` clear.
- `7f213cb1` height-lock lowered block entities (hopper/chest/furnace snap); new
  `qualifiesForBlockEntityLoweredAnchor` lane (ceiling-hung still excluded → they follow).
- `a414ad3d` lowered redstone-torch particles follow the model (`RedstoneTorchBlock` is a
  **sibling** of `TorchBlock`, not a subclass — the old particle mixin never covered it).

**AUTO regression matrix + docs** (the "test before releases / stop grinding per port" ask)
- `4fad05db` permanent release-regression trigger checklist (`RELEASE_REGRESSION_TRIGGERS.md`).
- `cb8acdc6` pin state-change anchor behavior (grass→dirt keeps dy; break clears).
- `381e3f2d` AUTO never-pop matrix over block categories.
- `571c1bcb` checklist update — overnight fixes now AUTO; smoosh-TS root cause recorded.

## Debug tooling status (REVERSED from the convergence-session stance)

The prior HANDOFF said "main is release-stripped BY DESIGN: no `/slabdy`." **That is no longer
true and was a deliberate reversal this session**, per Julia's screenshot feedback ("it should
be a passive reading at the UL corner… I should not have to invoke the command").

- `/slabdy` tooling **ships in every jar** and is **never compiled out**
  ([[slabbed-debug-tooling-always-present-off-by-default]]).
- The passive target-dy overlay (UL corner) is **ON by default** on these debug/test builds
  (`slabbed.targetDyOverlay` defaults to `"true"`). Bare `/slabdy` toggles it off/on.
- **For a clean release cut, force it off** with `-Dslabbed.targetDyOverlay=false` (no source
  change, no re-strip). `/slabdy record`, `row`, `use` only run when invoked → no ambient cost.
- The overlay draws through `HudElementRegistry.addLast` (NOT `HudRenderCallback`, which is dead
  in fabric-rendering-v1 16.x — that was why it never showed).

## Smoosh-under-TS — FIXED + headless-pinned (`3d9be2e8`)

- **Was** the one inversion in `PORT_FIX_MATRIX.md` (5 other branches had it, main didn't).
  `SlabSupport.ceilingHungDecorationDy`'s cursor walk called `isTopLikeCeilingSurface(cur)`
  unguarded; a TS surface classifies TOP_LIKE, so the walk returned +0.5 and smooshed the hanger
  UP into the TS. Fixed by guarding the walk with `!CompatHooks.shouldSkipOffset(cur)` (spec row
  `CH-TS` in `DY_SPEC.md`).
- **The "can't headless-verify — shim is a vanilla slab" belief was wrong.** `TerrainSlabsTestShim`
  registers real `terrain_slabs:*` blocks, so `SmooshUnderTerrainSlabsTest` RED/GREEN-pins it
  through the actual `TerrainSlabsCompat` classification. This unblocks headless proof for the
  other TS rows too.

## Still live-dependent

- **Dripstone smoosh, redstone propagation, one-frame client placement flash:** LIVE-only, logged
  in the checklist. The placement "flash" is an irreducible client-prediction gap — the server dy
  is now correct and locked.

## The open −1.0 combine-vs-extend gap (RED on HEAD, `316720ea`)

Unchanged from the convergence session. `BlockItemPlacementIntentMixin`'s remap gate is
`getVisualYOffset == -0.5d` **exactly**; a −1.0-lowered slab (vanilla TOP slab on a TS bottom)
reaches vanilla `SlabBlock.canReplace` UNREMAPPED → an honest side click COMBINES to a double
instead of extending, AND the misdecided double POPS the surface +0.5.
`UseOnMinusOneLoweredCombineVsExtendRedTest` is committed but deliberately NOT registered
(RED-cell discipline); register it once the fix mechanism is chosen (Q6). Donor mechanisms:
forge1201 `e9a6f45d` `SlabCanBeReplacedDyMixin` (dy-corrected fraction, any dy) OR widen the
intent-mixin remap to any lowered dy. `UseOnCombineVsExtendPlacementTest` must stay green.

## Open Julia decisions

1. **Release-line residue:** merge the rest of `release/mc1.21.11-0.4.0-beta.3` (`eab0d786`,
   `622bac6a`) or stay lean? (Note: `eab0d786`'s `/slabdy` restore is now effectively SUPERSEDED
   — this session re-derived a richer, always-shipped `/slabdy`. The residue that remains is the
   ~123 SlabSupport lines + richer TerrainSlabsHotfixTest + Indium-recommendation removal.)
2. **Version string for the next main-cut release:** tree says `0.3.0-beta.2`; the release line
   reached `0.4.0-beta.3`; main now has that line's fixes PLUS this session's never-pop matrix,
   BE height-lock, state-change guard, redstone-torch particles, and always-shipped `/slabdy`.
3. **Stairs (class 12):** main lowers stairs visually (−0.5) with vanilla collision — a WYSIWYG
   mismatch. Port lowered-stair collision-follow (port262 `fcd8aba3`) or exclude stairs from
   visual lowering?
4. **Chains (class 11):** keep the reach-up (+0.5) ruling and scope future work to the separate
   lantern-clipping complaint only?
5. **Hanging signs** FOLLOW a lowered support above (via `15e35d91`). Keep, or scope-revert (drop
   `HangingSignBlock` from `isAlwaysCeilingHungDecoration`)? (Related to the smoosh-under-TS root
   cause above — the follow lane and the ceiling-hung dy share `ceilingHungDecorationDy`.)
6. **−1.0 combine-vs-extend fix mechanism** (see section above); then register `316720ea`.
7. **NEW — overlay default on release jars:** keep the passive overlay ON on test builds and rely
   on `-Dslabbed.targetDyOverlay=false` for a clean release cut, or flip the compiled default to
   off? (Current: ON by default per Julia's "shouldn't have to invoke it" feedback.)

## Deferred / open items (with next steps)

1. **Lowered-placement freeze gap:** lowered placements OUTSIDE the qualifier anchor lanes (e.g.
   a vanilla slab placed onto a lowered TOP/DOUBLE stack) can still pop on neighbor break. The
   never-pop matrix (`NeverPopMatrixTest`) now covers full/fence/wall/pane/gate + block entities;
   the compound-slab-on-lowered-stack lane is the remaining gap.
2. **Frozen-flat mirror-bridging caveat:** the 4 recursion-safe mirrors don't consult
   `isFrozenFlat` — a later adjacent/stacked placement can compute a lowered dy "through" a
   flat-rendering frozen piece. Donor-identical shape (live-confirmed on compat). Next: Julia live
   look; if it shows, guard the 4 mirrors in one commit.
3. **Recorder gap-closers** (`RELEASE_REGRESSION_TRIGGERS.md` "Recorder coverage gaps"): passive
   model-height capture (would auto-catch the "same dy, different rendered height" fence-gate
   class), snap detection (placement-frame vs settled dy), particle-emit capture. Proposed, not
   built — the passive render-trace arm is a hot-path change (do it RED-first with an allocation
   assertion).
4. **Perf hygiene worklist** (Phase C audit, still open): f1 `OffsetBlockStateModel` trace-gate
   reorder (NEVER cache the property — gametests setProperty it at runtime); f4 `BlockItemPlacementIntentMixin`
   boxing head-guard; f5 recorder-mixin gate-after-work wrap; f6 fastutil swap `SlabSupport:588`;
   f7 hoist `CompatHooks` `isModLoaded` to a static `TS_LOADED` (MUST cover `MOD_ID || LEGACY_MOD_ID`);
   f8 absent-marker cache in `SlabbedAuditBridge`.

## Live-test checklist for `SLABBED TEST 13.jar` (Modrinth jar-swap; REAL `terrain_slabs` 3.x)

**New this session (the overnight fixes — rebuild the video fixtures):**
1. **Fence/wall/gate never-pop** (`1dc94f31`): place a fence/gate lowered on a slab, change a
   neighbor → it must STAY, no pop between −0.5 and 0.0. Place one FLAT → a slab added under/beside
   can't pull it down.
2. **Fence outline + raycast follow the model** (`a76791e6`): the selection box and where the
   crosshair actually targets sit at the SAME lowered height as the rendered fence.
3. **Grass→dirt jitter** (`78ec0aa4`): grow a grass tower, let it convert to dirt → no dy jitter
   on the conversion.
4. **Hopper/chest/furnace snap** (`7f213cb1`): place a hopper lowered on a slab, edit the column
   below → it must NOT snap. Hanging signs still FOLLOW (excluded from the lock).
5. **Redstone-torch particles** (`a414ad3d`): look at a lowered redstone torch → the dust
   particles sit on the head, not at grid height.

**Carried forward (convergence-session behaviors, still needing a live look):**
6. TS compat active under the modern id; no world-hole DODOs; powder snow flush; veg smoosh guard
   flush at −0.5; NEVER-POP flat (log/stone placed flat stays flat under a later slab);
   side-contagion clean; ceiling hangers stay flush; chains still reach up +0.5 by design; TOP
   slab on terrain still −1.0 flush after freeze.

**Known-BAD (documents the open −1.0 gap, `316720ea` — expected until fixed):** vanilla TOP slab
on a TS bottom (visual −1.0), side-click its visible geometry → COMBINES to a double AND the floor
pops +0.5. This is the known RED, not a regression.

**`/slabdy` while testing:** the passive UL overlay is ON — read the target dy live. Anything that
moves, `/slabdy record` names it in `session.jsonl` (`"suspect":"true"`) with far fewer false
positives after the detector cleanup.

## Build / test

- Gametests: `./gradlew runGameTest` → expect `All 95 required tests passed`.
- The RED diagnostic `UseOnMinusOneLoweredCombineVsExtendRedTest` compiles with the suite but is
  NOT in the fabric-gametest entrypoints — registering it on current HEAD FAILS by design.
- Dev client: `./gradlew runClient` (staged TS jar in `run/mods/` is LEGACY 2.2.5 — modern-id
  behavior is NOT exercised there; the live jar-swap uses real TS 3.x).
- Clean release cut: build with `-Dslabbed.targetDyOverlay=false` to ship the passive overlay off.

## Gotchas / key facts

- **Gametest state-change trap:** `setBlockState` with `Block.NOTIFY_LISTENERS` does NOT fire
  `onStateReplaced` in 1.21.11 — use `NOTIFY_ALL` for transforms and `breakBlock()` for breaks, or
  the test false-greens (this bit `StateChangeAnchorTest` — see `78ec0aa4`).
- `RedstoneTorchBlock` / `WallRedstoneTorchBlock` are SIBLINGS of `TorchBlock`, not subclasses —
  particle/model mixins must target them explicitly (two mixins, `randomDisplayTick`).
- `FROZEN_FLAT_TYPE` (`slabbed:frozen_flat`) and the anchor attachments are persistent+synced
  chunk attachments — include in any save-format/world-compat audit.
- `qualifiesForBlockEntityLoweredAnchor` admits block entities to the height-lock but EXCLUDES
  ceiling-hung ones (hanging signs) so they keep following — do not broaden it to all BEs.
- `SlabbedDiagnostics.triadMismatch` whitelist = base-0 blocks only (full cube, BOTTOM slab,
  fence/wall/pane/gate/bed). Top slabs (base 0.5), stairs, chains (~0.41), lanterns (~0.06) have
  non-zero base shapes and are NOT triad-mismatches at those offsets ([[slabbed-dy-triad-must-be-verified-together]]).
- `CompatHooks` gates on `MOD_ID || LEGACY_MOD_ID` — any hoist/caching (f7) must cover BOTH.
- Deep 3+ combined-slab towers cap at −1.0 — deliberate, LOAD-BEARING with the ±1 pick-raycast
  window; widen the raycast window first if this ever changes.
- The gated `TRACE`/recorder machinery is intentional and off by default; the `/slabdy` overlay is
  ON by default on debug builds (force off via sysprop for release). Leave both (see perf f4/f5/f8).
