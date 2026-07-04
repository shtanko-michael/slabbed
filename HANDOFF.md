# Slabbed — Branch Handoff

> **Current state of THIS branch — overwrite freely.** This is "where things stand right now."
> Append-only *history* lives in [`SLABBED_SPINE.md`](SLABBED_SPINE.md). One `HANDOFF.md` per branch.

## Branch

- **Branch:** `main` (Julia's PRIMARY worktree — this checkout IS main)
- **Worktree:** `/Users/joolmac/CascadeProjects/Slabbed`
- **HEAD:** run `git rev-parse --short HEAD` for the exact tip (this doc was last written in the
  same commit batch as the L11 lantern-under-TS fix — see spine entry dated 2026-07-04,
  "Lantern-under-TS gap").
- **Minecraft:** 1.21.11 · **Loader:** Fabric · **Java:** 21
- **Version string in tree:** `mod_version=0.5.0-beta.1` (bumped from `0.3.0-beta.2` — see the
  "Cut 0.5.0-beta.1" spine entry for the full archaeology).
- **`origin/main` was pushed through `dc16b8ca`** (the 0.5.0-beta.1 release cut). Everything since
  (L9/L10/L11 fixes, particle fixes, /slabdy diagnostic + double-offset fix, recorder redaction,
  ledger/doc updates) is local-only — check `git log origin/main..HEAD` before trusting either
  state, don't assume.
- **Latest staged jar:** `SLABBED TEST 29 (v0.5.0-beta.1).jar` (Modrinth jar-swap profile, Slabbed
  + Terrain Slabs; older `SLABBED TEST N` jars disabled, not deleted). Carries the GH#24 (L12) fix
  on top of TEST 28. Not yet live-confirmed by Julia.

## Status: headless-green (157/157), needs live confirmation of the newest fixes

Full suite at HEAD: **157/157 gametests green** (`./gradlew runGameTest`, fresh, multiple runs).
Tree clean. Everything through `SLABBED TEST 22` has had at least one live Modrinth jar-swap pass.
**Live-confirmed this session:** L9 (redstone gate on TS) and the decorated-pot particle fix
(Julia, TEST 26); candles confirmed fixed (TEST 27, an old candle was the only apparent failure —
expected forward-looking-only limitation). **Headless-only / not yet live-confirmed:** L8, L10,
L11, L12 (GH#24), brewing-stand + candle-cake particles. **L11 (lantern-under-TS gap) is the
headline of the latest sub-arc** — a self-inflicted regression from L8/L10 (anchor-widening made TS
slabs anchorable, and the lantern's dy lane lacked the `shouldSkipOffset` guard the hanging-sign
lane already had). Root-caused by a 7-agent adversarial workflow, fixed by folding the guard into
the shared helper. **A related BROADER leak is DEFERRED (L11-broader):** objects/stone/fences
STANDING on an anchored TS slab also over-lower via a separate path — real (probe-confirmed) but
entangled with L6b/L7/combined-slab, so not fixed blind; see `KNOWN_INCOMPLETE.md`. **L12 (GH#24,
resolved this session):** a slab's own face toward a lowered full block was never covered by L7's
step-cull mitigation at all (gated on `isOpaqueFullCube()`, which no BOTTOM/TOP slab satisfies) —
widened to also cover slab subjects/neighbours, using the same cheap `isAnchored` check L7 already
used.

Suite count lineage: 59 (convergence close) → 95 (overnight cohesion) → 107 (dy spec + smoosh-TS)
→ 141 (TEST 14-23 arc) → 147 (+2 L9 redstone-gate-on-TS, +4 L10 decorative-object-anchor) →
153 (+2 L11 lantern-under-TS, +1 slabdy outline double-offset, +1 slabdy cache diagnostic, +2
recorder-manifest-redaction) → **157** (+4 L12 GH#24 slab step-cull).

## Session arc since HANDOFF was last accurate (`18e3d7ab..d16a5944`, 26 commits)

This covers a multi-round live-test feedback loop: Julia staged `SLABBED TEST 14` through
`SLABBED TEST 23` in sequence, reporting bugs from screenshots/video and a `/slabdy record`
recorder log after each round; each finding was root-caused from the recorder trace (not
guessed), fixed RED-first, and re-staged. **Full detail — including two "over-claimed fixed, a
second independent trigger existed" corrections and the exhaustive live-recorder sweep that
found nothing further — lives in [`KNOWN_INCOMPLETE.md`](KNOWN_INCOMPLETE.md) under L4-L8.**
Summary only, oldest first:

- `a05c52f8` deprecate the +0.5 ceiling reach-up — everything ceiling-hung now sits flush
  (Julia's live ruling on chain/lantern clipping).
- `5282ebca` **L4** — cantilever slab off a column/adjacency-lowered support no longer freezes
  FLAT at placement.
- `11574591` lowered candle/candle-cake particles now follow the model (were at grid height).
- `e540ddba` **connecting-block WYSIWYG fix** — a fence/wall/pane/gate placed beside an
  EXISTING lowered connecting block now inherits its dy instead of freezing flat/detached (this
  is the fix behind Julia's reported "glass pane placed against lowered glass pane went
  vanilla/detached" bug).
- `8b485767` **L5** — block entity (hopper/chest) horizontally chained beside a lowered block
  entity no longer places upward at vanilla height.
- `e0de19d4` **L6a-i** — up-face-edge slab remap no longer silently combines an OCCUPIED
  neighbor into a double.
- `ecdf8931` **L6b** — TS-slab anchor was never consulted by the top-level `shouldSkipOffset`
  gate; breaking one link of a lowered TS-slab chain no longer pops the far slab.
- `6edc33cc` **L6a-ii** — a SECOND, independent trigger for the same visible symptom (up-face-edge
  click with an EMPTY neighbor still combines the clicked slab itself, via vanilla's
  `ItemPlacementContext` resolving `canReplaceExisting` on the target). Found live on TEST 20
  AFTER L6a-i was declared fixed — see the ledger's explicit over-claim correction.
- `dde03483` **L7** — the see-through world-hole ("DODO") cull mitigation only recognized
  Terrain-Slabs-owned lowering; a live sweep found 83/140 DODO hits were plain anchored dirt on a
  VANILLA slab (this mod's own core feature) with zero TS involvement. Widened to also recognize
  a plain anchored opaque full cube, preserving the function's deliberate O(1) performance profile
  (an `isAnchored` set lookup, not a `getYOffset` column walk). **Flagged UNVERIFIED under
  Sodium specifically** — the mixin targets Indigo's render-info class by name; whether Sodium's
  FRAPI-compat path is hit by the same class name was not checked live.
- `6cfc1ccd` **L8** — a slab resting VERTICALLY on a lowered TOP/DOUBLE slab support was never
  anchored (only horizontal neighbor relationships had an anchor lane). Live-reported as "pop
  upon breaking at the end" on a vertical slab tower. Proven to also close the separately-flagged
  `loweredDyLostAfterDoubleTarget` recorder finding (a TS-owned slab placed on an anchored TS
  DOUBLE slab) — same root cause, verified with a dedicated TS-flavored test, not assumed.

**Also this arc:** built the permanent verification protocol Julia mandated after an "I've made a
LOT of critical failures" review — [`VERIFICATION_PROTOCOL.md`](VERIFICATION_PROTOCOL.md) + RULES
§21 (6 gates: enumerate the full domain, sweep every call site, no green trusted until seen RED,
adversarial pass by default, never over-claim, completeness critic). Applied retroactively to
every fix in this arc, which is why two of them (L6a-ii, L7) exist as corrections of earlier
"done" claims rather than being caught the first time.

## Prior session (2026-07-02 `/slabdy` revival + overnight cohesion, `da6b798e..571c1bcb`)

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
   `622bac6a`) or stay lean? **Narrowed:** diffed both real functional fixes on that branch
   (`42002295` DODO/world-hole, `85537dcd` powder-snow) against current `main` — both are already
   present independently. The Indium-recommendation removal (`622bac6a`) was ported directly
   (2026-07-04, no behavior change). What's left unmerged is only the richer
   `TerrainSlabsHotfixTest` fixture and dev-runtime `build.gradle` tweaks from `eab0d786`/`85537dcd`
   — low-value, main's own test coverage already exceeds it. Recommend: stay lean, close this item.
2. **~~Version string for the next main-cut release~~ — RESOLVED 2026-07-04.** Bumped to
   `0.5.0-beta.1` ("Beta 5" — skips the retracted/pulled `0.4.0-beta.3`). Full archaeology (why
   `0.4.0` doesn't count, and proof main isn't missing anything from that lineage) is in the spine
   entry "Cut `0.5.0-beta.1`."
3. **NEW — cowork cross-project audit findings not acted on (2026-07-04), need your call:**
   - **8 sibling Slabbed worktrees have July-2-session commits never pushed to GitHub**
     (`Slabbed-1211-slab-log-dodo-log-fix`, `Slabbed-countered-compat-latest`, `Slabbed-laghotfix`,
     `Slabbed-neoforge-1.21.1-port`, `Slabbed-phase19-clean-publish`, `Slabbed-phase19-integrate`,
     `Slabbed-port-26.1.2`, `Slabbed-port-26.2`). No data is broken, but none of it is backed up
     anywhere but this machine. Want these pushed as backup branches (not merged, just pushed)?
   - **`Slabbed-laghotfix`** has a file mid-edit the audit describes as explicitly marked "yours,
     do not touch" in that branch's own notes — needs your decision before it can move, not mine.
   - **Three branches aiming at the same 1.21.1 release goal** (`claude-1211port-candidate`,
     `phase19-clean-publish`, `phase19-integrate`) — the audit calls these "ripe for combining."
     Worth a dedicated consolidation pass, but that's a real decision (which branch is
     authoritative) not something to guess at.
   - None of the above touch `main` (this worktree) or block the `0.5.0-beta.1` cut above — they're
     listed here so they don't silently fall off the radar, per the standing "don't drop findings"
     rule.
4. **Stairs (class 12):** main lowers stairs visually (−0.5) with vanilla collision — a WYSIWYG
   mismatch. Port lowered-stair collision-follow (port262 `fcd8aba3`) or exclude stairs from
   visual lowering?
5. **Chains (class 11):** keep the reach-up (+0.5) ruling and scope future work to the separate
   lantern-clipping complaint only?
6. **Hanging signs** FOLLOW a lowered support above (via `15e35d91`). Keep, or scope-revert (drop
   `HangingSignBlock` from `isAlwaysCeilingHungDecoration`)? (Related to the smoosh-under-TS root
   cause above — the follow lane and the ceiling-hung dy share `ceilingHungDecorationDy`.)
7. **−1.0 combine-vs-extend fix mechanism** (see section above); then register `316720ea`.
8. **Overlay default on release jars:** keep the passive overlay ON on test builds and rely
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

## Live-test checklist for `SLABBED TEST 25.jar` (Modrinth jar-swap; REAL `terrain_slabs` 3.x)

**New this arc, not yet live-confirmed — priority for the next pass:**
1. **Redstone repeater/comparator on Terrain Slabs (L9):** place a repeater and a comparator
   directly on top of a Terrain-Slabs bottom slab — both must place successfully (previously
   failed every time). Also worth trying a button/pressure plate/rail on a TS slab — the fix is
   generic, not repeater/comparator-specific.
2. **Decorative-object anchor (L10):** place a candle on a bottom slab and a trapdoor on a lowered
   fence, THEN break the support out from under each — neither should pop back to flush. Also
   re-test buttons/rails/pressure plates on a lowered support the same way.
3. **Brewing stand particles:** put a brewing stand on a lowered support and brew something —
   ambient smoke particles should rise from the stand's rendered (lowered) height, not grid height.
4. **Vertical slab-on-slab anchor (`6cfc1ccd`, L8) — still not live-confirmed:** build a vertical
   tower of 2-3 slabs, each resting on a lowered/anchored slab below. Break the bottom or middle
   one — the slab(s) above must NOT pop back to flush. Only covers placements made AFTER the fix —
   re-place any tower built on an older test jar.
5. **DODO/world-hole cull fix (`dde03483`, L7) — investigation update:** TEST 24 flagged 106 DODO
   diagnostics again, all matching plain "anchored object on a bottom slab" geometry with no
   visible height-step among the neighbours the recorder captured — but the recorder isn't
   exhaustive. **If you can see an actual see-through hole, please note the EXACT block coordinates**
   (or get close and use `/slabdy`) — that's the one piece of evidence needed to root-cause this
   further. Still flagged UNVERIFIED under Sodium specifically.
6. **TS hanging lantern gap — investigation update:** re-derived the recorder's numbers and they
   look internally consistent (not an offset bug) — if you can still see a visible gap, a close-up
   screenshot of it (ideally same angle, not chained vs. chained side by side) would let this be
   root-caused; couldn't proceed further without one.
7. **Decorated pot particles — investigation update:** checked every vanilla class involved via
   real bytecode and found NO particle-spawning code at all in the decorated pot's own classes.
   **Need the exact action that triggers the particle** (inserting an item? breaking it? a
   projectile hit?) to know where to even look next.

**Carried forward (already live-confirmed at least once before TEST 24 — regression-watch only):**
8. Connecting-block WYSIWYG (`e540ddba`); block-entity horizontal chain (`8b485767`, L5); up-face-
   edge combine guards (`e0de19d4` + `6edc33cc`, L6a); TS-slab chain anchor (`ecdf8931`, L6b);
   candle particles (`11574591`); TS compat active under the modern id; powder snow flush; veg
   smoosh guard flush at −0.5; NEVER-POP flat; side-contagion clean; ceiling hangers stay flush;
   chains still reach up +0.5 by design; TOP slab on terrain still −1.0 flush after freeze;
   cantilever slab off a column/adjacency-lowered support (L4); hopper stagger (L2, historical).

**Known-BAD (documents the open −1.0 gap, `316720ea` — expected until fixed):** vanilla TOP slab
on a TS bottom (visual −1.0), side-click its visible geometry → COMBINES to a double AND the floor
pops +0.5. This is the known RED, not a regression.

**`/slabdy` while testing:** the passive UL overlay is ON — read the target dy live. Anything that
moves, `/slabdy record` names it in `session.jsonl` (`"suspect":"true"`) with far fewer false
positives after the detector cleanup.

## Build / test

- Gametests: `./gradlew runGameTest` → expect `All 141 required tests passed`.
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
