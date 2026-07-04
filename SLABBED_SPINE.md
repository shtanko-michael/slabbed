# SLABBED_SPINE — Running Log

> **APPEND-ONLY history.** Add a new entry at the **top** for each proof-confirmed or
> live-confirmed savepoint or milestone. **Never edit or delete prior entries** — they are
> the permanent record of how the project got here.
>
> ⚠️ Current state of a branch does **NOT** go here — it lives in that branch's
> [`HANDOFF.md`](HANDOFF.md). This file is *history*; `HANDOFF.md` is *now*. That split is
> what stops current-state data from clobbering the log.

---

## 2026-07-04 — GH#24 fixed: a slab's own face beside a lowered full block was never covered by L7's step-cull (L12, 157/157)

- **Branch:** `main` · **base:** L11 lantern-under-TS fix (`6c31edf1`) · **MC:** 1.21.11.
- Surveyed all open GitHub issues via `gh issue list`/`gh issue view` to check what's left for the
  "Beta 5" (0.5.0-beta.1) line. Issue [#24](https://github.com/peetsamods/slabbed/issues/24) had no
  labels/tags and only Julia's own June 25 comment — a genuinely open, unactioned gap.
- **Root cause, confirmed via two throwaway probes (both removed after use, tree clean):**
  `SlabSupport.isSlabHeightStepFace` (L7's see-through-hole mitigation) gates on
  `state.isOpaqueFullCube()` — true for a DOUBLE slab but never for BOTTOM/TOP — so a slab's OWN
  face toward a lowered full-block neighbour was never evaluated at all; only the full block's face
  toward the slab was. A second probe reproduced the exact reported build order (full block lowered
  and anchored first; a TOP slab placed beside it afterward, mid-air) and confirmed the slab
  genuinely has no persisted anchor in that order (per the never-pop law: anchor status is decided
  once, at a block's OWN placement, and does not retroactively re-evaluate when a neighbour anchors
  later) — `fullBlockFaceRedrawn=true` (already correct) but `topSlabFaceRedrawn=false` (the bug).
- **Fix:** widened `isSlabHeightStepFace`'s subject/neighbour gate to also accept slab states, and
  widened `isLoweredOpaqueFullCubeForStepCull` to treat an anchored slab the same as an anchored
  opaque full cube — same cheap `SlabAnchorAttachment.isAnchored` O(1) lookup L7 already used, no
  new BFS/live-dy call added to this per-face hot path.
- Deliberately did NOT pursue the further case of a slab that is live-lowered (via
  `isLoweredSideSlabVisual`'s adjacency BFS) but still unanchored — that needs either a live-dy
  check in a hot path L7's own docblock says to avoid, or a broader anchor-propagation change; a
  different, larger fix than this issue's confirmed repro needed. Logged in `KNOWN_INCOMPLETE.md`
  under L12, not guessed at.
- **Proof:** RED confirmed twice via `git stash` (once against the original test premise, once
  against the corrected one) — both new tests failed with the exact expected message before the
  fix, both plus 2 regression guards (flush-terrace, equally-anchored-terrace) pass after.
  `./gradlew runGameTest` — 157/157 green (up from 153: +4 GH#24 slab step-cull tests).

---

## 2026-07-04 — Lantern-under-TS gap: cache theory refuted, real L8/L10 regression found + fixed (L11), broader leak deferred (153/153)

- **Branch:** `main` · **base:** `cd564fb7` (0.5.0-beta.1 release) · **MC:** 1.21.11 · **staged
  jar:** `SLABBED TEST 28 (v0.5.0-beta.1).jar`.
- Multi-round live investigation of a hanging-lantern gap under a Terrain Slabs slab that resisted
  several theories. The arc, honestly:
  1. First theory (client-render cache staleness, folded into the deferred L3 "placement snap"):
     **refuted** once the new cache-vs-fresh `/slabdy` diagnostic (built at Julia's request, commit
     `aff8db80`) showed `cache=-0.500 fresh=-0.500` live — no staleness at all.
  2. Along the way, found and fixed a REAL but separate bug in the debug tool itself: `/slabdy`'s
     outline display double-applied the dy offset (`0bf59d56`), which explains the earlier
     "internally inconsistent oak log" finding — that was the tool lying, not a real dy bug. Ledger
     corrected.
  3. Real root cause (L11, `6c31edf1`), found by a 7-agent adversarial workflow: a hanging lantern
     under a cantilevered TS slab lowered -0.5 via `loweredSlabUndersideSupportDy`, which had no
     `shouldSkipOffset` guard — while the hanging SIGN stayed flush because `ceilingHungDecorationDy`
     already has that guard. **A self-inflicted regression from THIS session's own L8/L10
     anchor-widening**, which made cantilevered TS slabs anchorable for the first time (before,
     the helper returned 0.0 for the un-anchored TS slab and the lantern stayed flush). TS renders
     its slabs flush, so following the anchor to -0.5 opened the gap.
- **Fix folded the invariant INTO the shared helper** (not the one caller), because the
  completeness critic found a second unguarded consumer (object-standing-on-a-TOP/DOUBLE-slab
  lane) — the shared-predicate half-fix lesson ([[slabbed-shared-predicate-half-fix-trap]]) applied
  again. All 3 workflow attack angles came back SAFE (the `shouldSkipOffset` namespace check is
  false for every vanilla/log support, so the anti-jam path is byte-identical).
- **L11-broader, deferred honestly:** a probe confirmed a SECOND leak of the same L8/L10 root
  cause — standing objects, stone cubes, and fences on an anchored TS slab ALSO over-lower via
  `hasSlabInColumn`/`slabColumnYOffset` (the stone case re-opens L7's world-hole concern). NOT
  fixed this pass: the correct fix must distinguish a genuine TS combined-lowered surface (keep
  lowering — `directCustomSlabSupportDy`'s job) from an L8/L10-adjacency-anchored TS slab (stay
  flush), and touching `hasSlabInColumn` risks regressing L6b/L7/combined-slab. Logged as a real,
  scoped, deferred bug per VERIFICATION_PROTOCOL G3.
- **Process note:** ultracode was engaged for this arc; the Workflow tool's 3-phase
  (trace → adversarial attack → completeness critic) structure directly caught the half-fix trap
  that a solo fix would have shipped. Value delivered exactly where the standing directive predicts.
- **Proof:** `./gradlew runGameTest` — 153/153 green throughout (up from 149: +2 lantern-under-TS,
  +1 slabdy outline double-offset, +1 slabdy cache diagnostic, +2 recorder redaction — net across
  the sub-arc). Every fix RED-first proven.

---

## 2026-07-04 — TEST 24 live-test round: L9/L10 fixes, 3 open findings surfaced honestly (147/147)

- **Branch:** `main` · **base:** `dc16b8ca` (0.5.0-beta.1 release cut) · **MC:** 1.21.11 ·
  **staged jar:** `SLABBED TEST 25 (v0.5.0-beta.1).jar`.
- Julia ran "a pretty thorough testing session" on `SLABBED TEST 24` (0.5.0-beta.1) — a 4928-row
  recorder session — and reported 5 findings in one message: pop-upon-breaking items, decorated
  pot particles too high, brewing stand particles too high, can't place redstone repeater/
  comparator on Terrain Slabs, and a TS hanging lantern gap (not when chained), plus "DODO in pic."
- **L9 (`46f2b0fa`) — FIXED, empirically confirmed before writing the fix.** Real bytecode
  (`javap`) showed `AbstractRedstoneGateBlock.canPlaceAbove` checks `isSideSolid(UP, RIGID)`, not
  `isSideSolidFullSquare`. `SlabSupportStateMixin` patched the FULL_SQUARE check for TS-owned
  bottom slabs correctly (`canTreatAsSolidTopFace`) but the plain `isSideSolid` patch — the one
  this vanilla check actually calls — used the narrower `isBottomSlab`, which excludes any
  TS-owned state. A throwaway probe test proved `Blocks.REPEATER.canPlaceAt(...)` was `true` above
  vanilla and `false` above TS before the fix, `true`/`true` after. Widening one line to match its
  sibling's gate fixed it — a general fix (any RIGID-gated block, not just repeater/comparator).
- **L10 (`1abe5406`) — FIXED, RED-proven both directions.** Broader than the SAME-DAY L8 fix:
  candles and trapdoors resting on a support had ZERO anchor coverage at all (not just the
  slab-on-slab case L8 covered) — rejected by `isOrdinaryAnchorCandidate` (not solid), not a
  `SlabBlock` or `BlockEntityProvider`, so no existing lane applied. New
  `qualifiesForDecorativeObjectAnchor` lane (mirrors the block-entity lane's pattern), explicitly
  excluding ceiling-attached/always-follow decorations. Generic, so it also covers buttons/rails/
  pressure plates/redstone components without per-block tests.
- **Brewing stand particles (`88ee4aed`) — FIXED, same disease as candle/redstone-torch.** Real
  bytecode confirmed `BrewingStandBlock.randomDisplayTick` uses `pos.getY()` with no dy awareness;
  fixed with the same redirect-and-add-dy mixin pattern already used twice this session.
- **Three findings surfaced HONESTLY as unresolved, not guess-fixed or silently dropped:**
  decorated pot particles (checked every vanilla class involved via real bytecode — found NO
  particle-spawning code path anywhere in `DecoratedPotBlock`/`DecoratedPotBlockEntity`/its
  renderer; genuinely don't know the mechanism yet), the TS hanging lantern "gap" (re-derived the
  recorder's model/outline numbers and found them internally consistent — the -0.438 vs -0.500
  discrepancy that looked like a bug is actually just the lantern's own native hanging shape, not
  an offset error), and the recurring DODO flags (all 21 positions match the mod's own core
  feature with no visible height-step among the neighbours the recorder happened to capture, but
  the recorder isn't exhaustive so a real hole can't be ruled out). All three need either a
  screenshot of the exact visual artifact or specific coordinates before they can be root-caused —
  per [[slabbed-verification-protocol-mandatory]] G5, reported as genuinely unresolved rather than
  assumed fixed or fabricated.
- **Proof:** RED-first for L9 and L10 (confirmed via `git stash` neuter-and-restore, both fail at
  the exact expected assertion without the fix). `./gradlew runGameTest` — 147/147 green
  throughout (up from 141 at the last savepoint: +2 L9, +4 L10).

---

## 2026-07-04 — Cut `0.5.0-beta.1`: cowork cross-project audit review + version-number archaeology + release cut

- **Branch:** `main` · **base:** `d16a5944` (prior HANDOFF/SPINE refresh) · **MC:** 1.21.11 ·
  **staged jar:** `SLABBED TEST 24 (v0.5.0-beta.1).jar`.
- Julia had a separate "cowork" agent produce a cross-project audit
  (`~/CascadeProjects/Project-Audit-Report-2026-07-04.html`) covering the whole `CascadeProjects`
  folder (Latitude + Slabbed + Altitude + lilt-voice) and asked to apply the Slabbed-relevant
  findings, then cut one consolidated version for this session's whole fix arc — her proposed name
  was "Slabbed 0.5.0-beta.1 ('Slabbed Beta 5')," with an explicit "or 6, I lost track."
- **Version-number archaeology (the actual point of doing this instead of guessing):** `main`'s
  `gradle.properties` has said `mod_version=0.3.0-beta.2` throughout this whole session. Checking
  git tags/branches directly (not memory) found why: `release/mc1.21.11-0.4.0-beta.3` is a
  **sibling branch**, not an ancestor of `main` (common ancestor `6da1643e`, 2026-06-07) — and its
  own tip commit says, verbatim, *"holed 0.4.0-beta.3 pulled from Modrinth/CF; 0.3.0 now latest,
  next release cuts from 42002295."* 0.4.0-beta.3 was a real published-then-retracted release after
  a critical world-hole bug; the project's own decision at the time was to stop counting it. Diffed
  the two real functional fixes on that abandoned branch (`42002295` DODO/world-hole, `85537dcd`
  powder-snow) against `main`'s current code line-by-line — **both are already present on `main`
  via independent commits**, so nothing was silently missing. Confirms Julia's own guess: skipping
  0.4.0 (tainted/retracted, and also already spent on OTHER ports' `[0.4.0]`/`[0.4.2]` CHANGELOG
  entries) and cutting `0.5.0-beta.1` is correct — **"Beta 5," not 6.**
- **One real, tiny gap found by that same diff, fixed:** the abandoned branch had already dropped
  the stale `indium` recommendation (`622bac6a`, "Sodium 0.6+ ships FRAPI") from `fabric.mod.json`
  and a doc comment in `OffsetBlockStateModel.java`; that cleanup never made it back to `main`.
  Ported both edits directly (no code-behavior change, 141/141 still green).
- **Adversarial pass on the CHANGELOG before renaming `[Unreleased]` → `[0.5.0-beta.1]`:** cross-
  checked every "Fixed" bullet against `KNOWN_INCOMPLETE.md`'s own live-verification tags rather
  than assume the batch was uniformly solid. Found the CHANGELOG would have silently dropped the
  "not yet live-confirmed" caveat for 5 items (candle particle rendering, the hopper/chest chain
  fix, the TS chain-anchor break-pop fix, the Sodium-unverified see-through-seam cull fix, and
  today's brand-new L8 vertical-anchor fix) the moment the section stopped being called
  "Unreleased." Added an explicit "### Pending live confirmation" subsection naming all five,
  rather than either blocking the release on them or quietly overclaiming. This is the same
  discipline as [[slabbed-verification-protocol-mandatory]] G5, applied to a release note instead
  of a code fix.
- **Explicitly NOT done, and why:** the cowork audit also flagged (a) 8 sibling Slabbed worktrees
  with July-2-session commits never pushed to GitHub (data-loss risk if this machine were lost),
  (b) a `Slabbed-laghotfix` file mid-edit explicitly marked "Julia's, do not touch" awaiting her
  decision, and (c) three branches (`claude-1211port-candidate`, `phase19-clean-publish`,
  `phase19-integrate`) all aiming at the same 1.21.1 release goal, "ripe for combining." None of
  these were acted on — pushing to a remote and merging/consolidating branches are both
  hard-to-reverse, judgment-call actions outside this session's scope (this session only ever
  touched the `main` 1.21.11 Fabric worktree). Surfaced to Julia as decisions needed, not resolved
  silently one way or the other.
- **Proof:** `./gradlew runGameTest` — 141/141 green, unchanged by this phase's edits (version
  string, CHANGELOG, manifest cleanup only — zero `SlabSupport`/mixin changes). Build succeeds,
  jar staged.
- **Lesson for next time:** the multi-port shared CHANGELOG.md already had `[0.4.0]`/`[0.4.2]`
  headers for OTHER ports' releases before `main` ever reached them — a shared changelog across
  diverged version lines can make a branch's own next-version number non-obvious from the file
  alone. When in doubt about a version number in this repo, check tag ancestry
  (`git merge-base --is-ancestor`) against the actual working branch, not just the highest number
  seen anywhere in tags/branches/changelogs — several of those may belong to abandoned or sibling
  lines.

---

## 2026-07-04 — Live-test feedback loop (TEST 14→23) + mandatory verification protocol on `main` (26 commits, 141/141)

- **Branch:** `main` · **HEAD:** `d16a5944` · **base:** `18e3d7ab` · **MC:** 1.21.11 · pushed to
  `origin/main` (see push/tag note below — if absent, this session's push had not landed yet)
  · **staged jar:** `SLABBED TEST 23.jar`.
- A multi-round live-test loop: Julia staged jars `SLABBED TEST 14` through `23` in sequence,
  reporting bugs from screenshots/video plus a `/slabdy record` recorder log
  (`live-cursor-recorder/session.jsonl`) after each round. Every finding was root-caused from the
  actual recorder trace or real vanilla bytecode (never guessed), fixed RED-first, and re-staged.
  Full per-bug detail lives in `KNOWN_INCOMPLETE.md` L4-L8; this entry is the summary.
- **Fixes, in order:** deprecated the +0.5 ceiling reach-up (`a05c52f8`, chains/lanterns hang
  flush by Julia's live ruling); cantilever slab off a column/adjacency-lowered support no longer
  freezes flat (`5282ebca`, L4); candle/candle-cake particles follow the model (`11574591`); a
  connecting block (fence/wall/pane/gate) placed beside an EXISTING lowered one now inherits its
  dy instead of going flat/detached (`e540ddba` — the reported "glass pane WYSIWYG violation");
  a block entity horizontally chained beside a lowered block entity no longer places upward at
  vanilla height (`8b485767`, L5 — the reported hopper-chain bug); the up-face-edge slab-placement
  remap no longer silently combines an occupied neighbor (`e0de19d4`, L6a-i) — and, found live on
  a LATER jar after that was declared fixed, a SECOND independent trigger for the identical visible
  symptom via vanilla's own `canReplaceExisting` resolution on an empty neighbor (`6edc33cc`,
  L6a-ii); a TS-owned slab's persisted anchor was never consulted by the top-level skip-offset
  gate, so breaking one link of a lowered TS-slab chain popped the far slab (`ecdf8931`, L6b — the
  reported "breaking middle slab pops the other one up"); the see-through world-hole ("DODO") cull
  mitigation only recognized Terrain-Slabs-owned lowering, missing the mod's own core feature
  (plain anchored full block on a vanilla slab) — widened while preserving its deliberate O(1)
  performance profile (`dde03483`, L7, **flagged UNVERIFIED under Sodium specifically**); and a
  slab resting VERTICALLY on a lowered TOP/DOUBLE slab support was never anchored — only
  horizontal neighbor relationships had an anchor lane — fixed by unifying the anchor-eligibility
  check with the existing live-lowering-source check (`6cfc1ccd`, L8, reported as "pop upon
  breaking at the end"; proven — not assumed — to also close a separately-flagged
  `loweredDyLostAfterDoubleTarget` recorder finding for TS-owned slabs).
- **Process failure and correction, mid-arc:** Julia, after two "declared fixed, still broken"
  rounds, gave an explicit, emphatic directive: over-claiming is unacceptable, adopt skepticism at
  all times. Built [`VERIFICATION_PROTOCOL.md`](VERIFICATION_PROTOCOL.md) + RULES §21 in response
  — 6 mandatory gates (enumerate the full domain, sweep every shared-predicate call site, no green
  trusted until seen RED, adversarial pass by default, never over-claim / tag every claim's scope,
  end with a completeness critic) — then retroactively re-audited every fix so far assuming each
  was half-done. L6a-ii and L7 exist BECAUSE of that re-audit (L6a-ii was found by a live
  recorder sweep hunting for a third combine trigger; L7 was found by testing — and refuting —
  the assumption that all DODO hits were downstream of the L6 combine bug).
- **Proof:** `./gradlew runGameTest` — 141/141 green at HEAD. Every fix in this arc has a RED-first
  gametest proving the exact pre-fix failure (via `git stash` neuter-and-restore), except the
  particle fix (mixin-wiring proof only, rendered position is client-only) and the L7 Sodium
  question (logic proven, pixels not). Live confirmation: L1-L7 have at least one live round on a
  real jar; **L8 does not yet** — it shipped at the end of this arc as `SLABBED TEST 23.jar`.
- **Context, for whoever reads this later:** this was a hard session. Julia lost confidence in the
  project's overall state mid-arc, partly from unrelated evidence (the 1.20.1 Forge port and this
  1.21.11 line both showing real breakage on live testing after being claimed close to done
  elsewhere). That is a fair reaction to the over-claiming failures this entry documents — take it
  as a standing reason to keep every claim in this repo calibrated, not as something to argue past.

---

## 2026-07-02 — `/slabdy` always-ship revival + overnight cohesion pass on `main`: never-pop matrix + 5 WYSIWYG fixes (21 local commits, 95/95)

- **Branch:** `main` · **HEAD:** `571c1bcb` · **base:** `da6b798e` (convergence-session close) · **MC:** 1.21.11 · **31 commits ahead of origin, NOTHING pushed** · **staged jar:** `SLABBED TEST 13.jar`.
- Continuation of the same 2026-07-02 day: after the convergence closeout, Julia live-tested the staged jars, sent video + screenshots, and asked for a cohesive pass ("do the most you can to make this all cohesive"). This entry records that pass.
- **Debug-tooling policy REVERSED (deliberate):** the convergence close left main "release-stripped, no `/slabdy`". Julia's feedback ("it should be a passive reading at the UL corner… I should not have to invoke the command") reversed that. `/slabdy` now **ships in every jar, never compiled out**, with a passive UL-corner target-dy overlay **ON by default** (`slabbed.targetDyOverlay` defaults `"true"`; bare `/slabdy` toggles; `-Dslabbed.targetDyOverlay=false` for a clean release cut). `27b6a9a6`/`361ebdee`/`f2fe3ffd`/`3172014d`/`4a1023f8`. The overlay had never rendered because `HudRenderCallback` is dead in fabric-rendering-v1 16.x → migrated to `HudElementRegistry.addLast`.
- **GitHub issues:** `c5f01bfd` GH #22 (full block shares a lowered log-carrier's dy); `75ffcb5d` GH #21 fence/wall/pane render flush; `a76791e6` GH #21 **completion** — outline + raycast follow the lowered model (the first #21 fix lowered only the model, and a false-green test had ASSERTED the bug).
- **Overnight WYSIWYG / never-pop fixes** (each RED-first, headless-proven; particle + smoosh work is client/TS-render so the math is proven but the rendered result is LIVE-only):
  - `1dc94f31` fences/walls/panes/gates obey never-pop — they failed the `isSolidBlock` gate in `isOrdinaryAnchorCandidate` so were never height-locked → popped on any neighbor change.
  - `78ec0aa4` keep the height-lock through an in-place transform (grass→dirt jitter); `replacementPreservesAnchor` gates the `onStateReplaced` clear. **Gametest lesson:** `setBlockState` with `NOTIFY_LISTENERS` does NOT fire `onStateReplaced` in 1.21.11 — my first test false-greened; `NOTIFY_ALL` went RED and confirmed the strip.
  - `7f213cb1` height-lock lowered block entities (hopper/chest/furnace snap); new `qualifiesForBlockEntityLoweredAnchor` lane (ceiling-hung EXCLUDED → hanging signs still follow).
  - `a414ad3d` lowered redstone-torch particles follow the model — `RedstoneTorchBlock`/`WallRedstoneTorchBlock` are SIBLINGS of `TorchBlock` (not subclasses), so the old particle mixin never covered them; two new `@Redirect` mixins add dy to the dust Y (vanilla jitter preserved).
- **AUTO regression matrix** (Julia's "I want a permanent record that these things should all be tested before releases" + "how do we make this more efficient"): `RELEASE_REGRESSION_TRIGGERS.md` (`4fad05db`, permanent per-release checklist tagging each trigger AUTO vs LIVE) + `NeverPopMatrixTest` (`381e3f2d`), `StateChangeAnchorTest` (`cb8acdc6`), `BlockEntityNeverPopTest`, `AnchoredSlabTriadTest`. `571c1bcb` folded the overnight fixes into the checklist as AUTO rows and recorded the smoosh-TS root cause.
- **Recorder enrichment + detector cleanup:** `f39ebed7`/`121139b8` enriched the live recorder (triad/DODO/smoosh/gap/mismatch) and stopped the render-trace field lying about fences. `606cc5c5`/`d56c092e`/`be19f96f` fixed `SlabbedDiagnostics.triadMismatch` false-positives (beds/chains via collision-baseline math, then top slabs via a base-0 assumption) → whitelist is now base-0 blocks only. The "anchored slab bug" Julia flagged was proven a lowered-TOP-slab false positive (`AnchoredSlabTriadTest`), not a mod bug.
- **Root-caused, NOT shipped (live-dependent):** smoosh-under-TS — `SlabSupport.ceilingHungDecorationDy` falls through to the +0.5 ceiling chain-walk under a TS support instead of returning flush; fix design recorded in `RELEASE_REGRESSION_TRIGGERS.md` §3 but not shipped (gametest TS shim is a vanilla slab; TS-compat path is live-confirmed history). Dripstone smoosh, redstone propagation, one-frame client placement flash: LIVE-only, logged.
- **Evidence level: headless-green (95/95), needs live confirmation — NO exception.** The `−1.0` combine-vs-extend RED (`316720ea`) is still open and unregistered by design. Open Julia decisions carried forward + one new (overlay default on release jars) live in `HANDOFF.md`.
- **Proof:** `./gradlew runGameTest` at HEAD `571c1bcb`: "All 95 required tests passed", BUILD SUCCESSFUL (multiple fresh runs).

---

## 2026-07-02 — Convergence-session closeout on `main`: TS-compat revival + never-pop + ceiling-hung dy + useOn placement-path pins (9 local commits, 59/59)

- **Branch:** `main` · **HEAD:** `0d992984` · **base:** `77a625ff` · **MC:** 1.21.11 · **9 commits ahead of origin, NOTHING pushed**
- **Behavior fixes** (each an atomic commit, each proven by a fresh full suite at its HEAD):
  - `b9d4c693` modern `terrain_slabs` mod-id detection (TS compat was inert vs TS 3.x) — cherry-pick of `00b6a7c4`; 54/54.
  - `135d125f` never offset powder snow + dev TS runtime — cherry-pick of `85537dcd`; 54/54 (also fixed the stale-processedMods env break that crashed runGameTest at base).
  - `8d1b42ef` TS world-hole "DODO" fix — cherry-pick of `42002295`; main-context proof 54/54 (see the companion correction-of-record entry below for the donor claims in its body).
  - `33f31996` veg smoosh guard — don't double-offset models TS already owns (behavior port of compat `6f0c73e6`); 54/54.
  - `b7e95519` NEVER-POP freeze-on-place law, `FROZEN_FLAT` chunk attachment (behavior port of compat `8aafd1ff`; donor's unchecked-anchor-for-lowered lane deliberately NOT ported); 56/56 (+2 real-onPlaced tests).
  - `15e35d91` ceiling-hung decorations take dy from the support ABOVE only (behavior port of compat `2a50335e` / 1.21.1 `434e7c41`; chains + speleothems excluded per Julia's rulings); RED-first, then 57/57.
- **Test/diagnostic commits:** `f0e21532` first-ever real-useOn placement-path pins (control + −0.5 lane; every prior test built fixtures via `setBlockState`); 59/59. `316720ea` RED diagnostic, deliberately UNREGISTERED: a −1.0-lowered slab reaches vanilla `canReplace` unremapped (intent-mixin gate is `== -0.5d` exactly) → side click COMBINES to a double AND the floor visually pops +0.5; RED run-proven, gate stays 59/59 with it unregistered. `0d992984` docs-only spine correction (entry below).
- **Evidence level: headless-green, needs live confirmation — NO exception.** Nothing from this session was live-confirmed; donor-line live tags (compat `8aafd1ff`, `42002295`) are donor evidence only. Independently re-verified: two wrap passes + a Phase G adversarial skeptic each re-ran the suite fresh at/near HEAD (59/59, `--rerun-tasks`).
- **Open Julia decisions** (details + live-test checklist in `HANDOFF.md`): release-line residue (`eab0d786`/`622bac6a`) merge-vs-lean; version string for the next cut (tree says 0.3.0-beta.2, release line reached 0.4.0-beta.3); stairs class-12 ruling (visual −0.5 with vanilla collision); chains class-11 scope; hanging-sign follow keep/revert; −1.0 combine-vs-extend fix mechanism (canBeReplaced-dy mixin donor forge1201 `e9a6f45d` vs widening the intent-mixin remap), then register the `316720ea` RED test.

---

## 2026-07-02 — Provenance correction of record for cherry-pick `8d1b42ef` (TS world-hole "DODO" fix)

- **Branch:** `main` · **applies to commit:** `8d1b42ef` (cherry-pick of compat `42002295`) · **MC:** 1.21.11
- `8d1b42ef` landed on `main` carrying the donor commit's verbatim body. Two claims in that
  body are evidence from the DONOR `42002295` on the TS-compat/release line only — they do
  **not** describe this cherry-pick into `main`'s diverged `SlabSupport` shape:
  - **"58/58 gametests pass"** — donor-line count. In `main` context, the suite at `8d1b42ef`
    was re-verified 54/54 (Phase G stage-1 verification), and the full suite at the current
    HEAD containing this commit is a fresh 59/59 green.
  - **"LIVE-CONFIRMED by Julia"** — that live confirmation was of the compat/release-line jar.
    No live tag points at `8d1b42ef` on `main` (`git tag --points-at 8d1b42ef` is empty).
    On `main`, this cherry-pick is **headless-green, needs live confirmation**.
- History is deliberately NOT rewritten: `8d1b42ef` stands as-is; this entry is the
  correction of record for anyone reading `git log` on `main`. The commit's code was
  independently audited sound in Phase G and is covered by the current green suite.
- **Proof:** `./gradlew runGameTest --rerun-tasks` at this tree (docs-only change over
  `316720ea`): "All 59 required tests passed", BUILD SUCCESSFUL.

---

## 2026-06-07 — `0.3.0-beta.1` released: Terrain Slabs compatibility

- **Branch:** `claude/terrain-targeting-overhaul-20260606` · **HEAD:** `9f85d8b6` · **MC:** 1.21.11
- Shipped **Countered's Terrain Slabs compatibility** (the much-requested feature) on top of the targeting overhaul: objects, blocks, and vanilla slabs lower flush on Terrain Slabs surfaces to form combined slabs. Optional + runtime-gated.
- Mixed-slab lowering fixed: lantern/full-block on a mixed slab → −1.0 flush (`55bba392`, `01cf6d4f`); vanilla TOP-slab-on-terrain + vanilla-slab-stacked-on-mixed chain → −1.0 (`b9f5325c`); "doom-infinity-window" cull fix (`ec6c7024`).
- Added the combined-slab chaining matrix guard `CombinedSlabChainingMatrixTest` (`a8bdadf2`).
- Pre-release hygiene + version bump `0.2.0-beta.5` → `0.3.0-beta.1`, license → GPL-3.0-only (`9f85d8b6`).
- **Proof:** 52/52 gametests green; jar `slabbed-0.3.0-beta.1.jar`. Lantern flush + crafting-table no-pop live-confirmed by Julia.
- **Decision log:** deep 3+ combined-slab towers cap at −1.0 (protects the pick-raycast window); custom-slab-onto-vanilla mixing left deferred (terrain-render risk).
- **Convention change (this entry):** spine is now this append-only running log; per-branch current state moved to `HANDOFF.md`.

---

<!--
Pre-running-log spine snapshots still live as current-state docs in the other worktree
roots' SLABBED_SPINE.md files (e.g. the 1.21.1 port: branch port/mc-1.21.1 @ 94a5643e in
Slabbed-phase19-integrate; the 26.1.2 ports under Slabbed-port-26.1.2*). Migrate those to
the running-log + HANDOFF.md convention when each root is next touched — do not bulk-rewrite.
-->
