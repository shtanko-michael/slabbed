# Slabbed — Cross-Version Fix Matrix

**Purpose.** The same bug classes keep getting independently rediscovered on every
loader/version fork. This is the permanent cross-branch map: which recurring fixes are
present, absent, partial, or regressed on each active port line — so propagation is a
lookup, not a re-investigation.

**Companion:** [`DY_SPEC.md`](DY_SPEC.md) specifies the *correct* dy for each case
(version-invariant) and `DySpecificationTest` enforces it. This matrix answers "which branch
has which fix"; the spec answers "what is the fix supposed to produce". A port is correct
(for the covered domain) iff it makes the spec test green — prove that headlessly before any
live testing.

**How to keep this current.** When you land a fix for one of the rows below on ANY branch,
update that branch's column here (in the copy of this file on `main` — this file lives only
on `main`; other branches don't need their own copy). When you survey a branch for a NEW
regression class, add a row. Re-survey (fan out read-only agents per branch, same checklist)
before any release wave or whenever this file feels stale.

**Survey basis:** 2026-07-02/03, read-only agents against each branch's actual source
(grep + read, no execution). `main` verified directly. Evidence is file:line at time of
survey — branches move, so treat a row as a snapshot, not a live guarantee; re-grep before
acting on an old row.

---

## Legend

- ✅ **PRESENT** — fix/behavior confirmed in source, same intent as main's shipped version.
- ⚠️ **PARTIAL** — fix exists but doesn't cover the full case (e.g. floor torch only, not wall).
- ❌ **ABSENT** — never implemented on this branch.
- 🔴 **REGRESSED** — implemented, but broken, or present-in-source-yet-not-shipped (dead code /
  excluded from build). The worst status: looks done, isn't.
- ➖ **N/A** — concept doesn't apply / not yet built as a feature on that branch.

## Branches surveyed

| # | Branch | Worktree | MC | Loader | Version | Note |
|---|---|---|---|---|---|---|
| 1 | `main` | `Slabbed/` | 1.21.11 | Fabric | 0.3.0-beta.2 | **canonical dev line** |
| 2 | `compat/mc1211-terrain-slabs-named-surface-support` | `Slabbed-countered-compat-latest/` | 1.21.11 | Fabric | 0.4.0-beta.4 | TS-compat line |
| 3 | `codex/mc1211-042-beta2-clean-publish` | `Slabbed-phase19-clean-publish/` | 1.21.1 | Fabric | 0.4.2-beta.2 | **canonical 1.21.1 Fabric tip** |
| 4 | `claude/lag-hotfix-perf` | `Slabbed-laghotfix/` | 1.21.1 | Fabric | 0.4.2-beta.1 | **STALE** — superseded by #3, predates most of this matrix |
| 5 | `port/neoforge-1.21.1` | `Slabbed-neoforge-1.21.1-port/` | 1.21.1 | NeoForge | 0.4.2-beta.2 | |
| 6 | `codex/forge-1.20.1-backport-from-neoforge-042-beta2` | `Slabbed-phase19-integrate/` | 1.20.1 | Forge | 0.4.2-beta.2 | mixin layer partially disabled |
| 7 | `port/mc-26.1.2` | `Slabbed-port-26.1.2/` | 26.1.2 | Fabric | 0.4.2-beta.2 | hybrid collision model (own choice, not a gap) |
| 8 | `port/mc-26.2` | `Slabbed-port-26.2/` | 26.2 | Fabric | 0.4.2-beta.2 | forked from #7 — only 10 files differ |

---

## The matrix

| Row | main | TS-compat (2) | clean-publish (3) | lag-hotfix (4, stale) | NeoForge (5) | Forge 1.20.1 (6) | 26.1.2 (7) | 26.2 (8) |
|---|---|---|---|---|---|---|---|---|
| **A. never-pop: connecting blocks** (fence/wall/pane/gate height-locked) | ✅ `1dc94f31` | ❌ | ✅ | ❌ | ⚠️ (gate excluded) | ⚠️ (gate excluded) | ✅ | ✅ |
| **B. never-pop: block entities** (hopper/chest/furnace height-locked) | ✅ `7f213cb1` | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ |
| **C. freeze-on-place law** (`FROZEN_FLAT`) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **D. state-change jitter guard** (in-place transform keeps lock) | ✅ `78ec0aa4` | ❌ | ❌ | 🔴 (unconditional clear) | ❌ | ✅ (relies on vanilla onRemove semantics) | ✅ | ✅ |
| **E. triad: fence/wall/pane outline+raycast follow model** | ✅ `a76791e6` | ✅ | ✅ | ➖ (never lowers connection blocks visually at all — consistent, not broken) | ✅ | 🔴 (raycast=mixin, outline=event-hack, **collision stays vanilla always** — open design ruling, not shipped) | ✅ | ✅ |
| **F. redstone-torch particles follow model (floor + WALL)** | ✅ **both** `a414ad3d` | ✅ both | ⚠️ neither (torch family mixins don't target redstone at all) | ⚠️ neither | ⚠️ floor only, wall unfixed | ❌ (mixins written, **not compiled** — see 🔴 below) | ⚠️ floor only, wall unfixed | ⚠️ floor only, wall unfixed |
| **G. smoosh-under-TS: ceiling-attached blocks return flush, not +0.5** | ✅ `3d9be2e8`+`77f9b5b1` (full `isCeilingAttached` family; see ⚠️G below) | ⚠️? | ⚠️? | ➖ (TS-object-lowering not built on this branch yet) | ⚠️? | ⚠️? (in code; unverified — no TS build for this MC version) | ⚠️? | ⚠️? |
| **H. DODO / world-hole guard (dual mod-id + opaque-cube)** | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ (only a PowderSnow carve-out, not a generic opaque-cube guard; not TS-routed) | ✅ | ✅ |
| **I. `/slabdy`-equivalent tooling actually reachable in-game** | ✅ always-ships, ON by default | ✅ (named differently) | ✅ | ✅ | 🔴 **written, never wired — `TargetDyOverlay.init()` is dead code** | ✅ (richest tooling lane per spine, but see build-exclusion note) | ✅ (`/slabdev debug on`) | ✅ (`/slabdev debug on`) |
| **J. Named AUTO regression suite** (`RELEASE_REGRESSION_TRIGGERS.md` + `NeverPopMatrixTest`/`StateChangeAnchorTest`/`BlockEntityNeverPopTest`) | ✅ | ❌ | ⚠️ (coverage exists, not under these names/as a doc) | ❌ | ❌ | ❌ (own differently-shaped risk-checklist doc; no matching tests) | ⚠️ (strong folded-in coverage, no dedicated doc) | ⚠️ (strong folded-in coverage, no dedicated doc) |

---

## Four failure modes — not just "never ported"

The survey surfaced four genuinely different ways a fix goes missing (a fourth added
2026-07-04, see below). Only the first is what "port debt" usually means; the other three are
worse because they pass a casual glance.

1. **Never ported.** The ordinary case — a fix lands on one branch, is never forward/back-
   ported to a sibling. Rows A/B/D on the 1.21.11-TS-compat and 1.21.1 lines; row F
   (wall-redstone-particle) on every branch except `main`; row G on `main` itself (see below).

2. **Written but never wired.** NeoForge (`port/neoforge-1.21.1`): `TargetDyOverlay.java` is a
   complete, correct `/slabdy` implementation — but `SlabbedClient.java` never calls its
   `init()`. It compiles, ships in the jar, and does absolutely nothing. `git log`/`grep`
   both say "done"; the running game says otherwise.

3. **Written but excluded from the build.** Forge 1.20.1: 21 of 24 gametest files (including
   where most never-pop fixtures live) are absent from `build.gradle`'s gametest include-list
   and never run. Separately, `RedstoneTorchParticleMixin`, `WallTorchParticleMixin`, and the
   fence/wall/pane outline+raycast shape mixin (`SlabSupportStateMixin`) are fully written and
   correct but excluded from the shipped mixin config — so this branch's real behavior is
   collision-never-offset + raycast-via-mixin + outline-via-event-hack, with the *shape* mixin
   sitting inert in source. A code reviewer reading the `.java` files alone would conclude the
   opposite of what ships.

**Prevention implication:** a survey/audit must always check what's *compiled and registered*,
not just what exists in `src/`. Add this as an explicit release-gate step (see Recommendations).

4. **`shouldSkipOffset` guard present on ONE code path, missing on a sibling/shared-helper path.**
   Confirmed TWICE now, same shape both times: a reference implementation correctly guards its
   Terrain-Slabs lowering with `!CompatHooks.shouldSkipOffset(...)`, but a SIBLING function (same
   category of object, same "am I lowered by my support" question) or a SHARED HELPER both
   functions call does not — so TS gets mishandled through the ungated path while the gated one
   looks fine and a code reviewer skimming the gated function concludes the whole area is safe.
   - **First instance (row G, `2026-07-03`):** `ceilingHungDecorationDy`'s first branch correctly
     guards; its OWN fallthrough cursor loop 12 lines later does not, and pushes a hanger +0.5
     into a TS block it should have left alone.
   - **Second instance (L11, `2026-07-04`, see `KNOWN_INCOMPLETE.md`):** `ceilingHungDecorationDy`
     (hanging signs) correctly guards; the SIBLING lantern lane
     (`isLoweredUndersideHangerOwner` → `loweredSlabUndersideSupportDy`) does not, and a
     newly-anchorable TS slab (this session's own L8/L10 widening) makes a hanging lantern drop
     -0.5 below a slab TS renders flush. Fixed by folding the guard into the shared helper
     (`loweredSlabUndersideSupportDy`) — the same pattern the row-G port-back fix below already
     established (guard the fallthrough/shared code, not just the first-checked branch) — because
     a SECOND unguarded consumer of that same helper existed (object-standing-on-slab lane) and a
     single-caller fix would have repeated the trap one level down.
   - **Prevention implication, the actionable one:** **whenever ANY code widens what counts as
     "anchored"/"lowered"/"a valid support" (the anchor system, `hasSlabInColumn`,
     `slabColumnYOffset`, or any new qualifier), grep every consumer of the widened predicate for
     a matching `!CompatHooks.shouldSkipOffset(...)` guard before shipping — not just the one
     consumer the live report happened to surface.** A known REAL, currently-DEFERRED instance of
     exactly this gap (found by that grep, not guessed): `hasSlabInColumn`/`slabColumnYOffset`
     ALSO lack the guard, so standing objects/full blocks/fences on an anchored TS slab
     over-lower too (`KNOWN_INCOMPLETE.md` "L11-broader"). This applies to `main` right now AND to
     every other branch the moment it ports L8/L10/L11 forward — check for it there too, don't
     assume porting the lantern fix alone closes the class.

---

## The one inversion: main was behind its own ports on row G — NOW FIXED (`3d9be2e8`)

Every other surveyed branch (TS-compat, clean-publish, NeoForge, 26.1.2, 26.2, and Forge
1.20.1 in-code) independently arrived at "under a Terrain Slabs support, return flush" for
ceiling-hung decorations, but `main` had not shipped it. **Fixed this session** — and, crucially,
the reason it was held before ("the gametest TS shim can't verify real-TS behavior headlessly")
turned out to be wrong: the existing `TerrainSlabsTestShim` registers real `terrain_slabs:*`
blocks, so the fix is now RED/GREEN-pinned headlessly through the actual `TerrainSlabsCompat`
classification (`SmooshUnderTerrainSlabsTest`, spec row `CH-TS` in [DY_SPEC.md](DY_SPEC.md)).

The confirmed root cause, with line numbers:

- `SlabSupport.java:805-833` (`ceilingHungDecorationDy`) — the first branch (line 808,
  `!CompatHooks.shouldSkipOffset(above)`) correctly SKIPS the lowered-support lanes under a TS
  block. But the fallthrough cursor loop (lines 820-828) calls `isTopLikeCeilingSurface(cur)`
  with **no `shouldSkipOffset` guard**, and `isTopLikeCeilingSurface` (line 1401-1408)
  classifies a TS surface as `TOP_LIKE` via `CompatHooks.customSlabSurfaceKind(state)` — so the
  loop's first iteration matches immediately and returns `0.5`, pushing the hanger UP into the
  TS block.
- **The fix other branches independently converged on:** guard the cursor loop itself — check
  `!CompatHooks.shouldSkipOffset(cur)` before testing `isTopLikeCeilingSurface(cur)` /
  `isCeilingAttached(cur)` each iteration (see NeoForge `SlabSupport.java:669`, 26.2
  `SlabSupport.java` lines ~2037-2044 for the exact shape). This is a small, surgical,
  low-risk change — the cheapest concrete port-back candidate this survey found.

### ⚠️G — the fix was HALF-complete on main, and the other branches are UNVERIFIED for the same trap

An adversarial review of main's first fix (`3d9be2e8`) found it guarded only ONE of the three
dy-computing ceiling walks — `ceilingHungDecorationDy`, reached solely by the "always-hung"
family (roots/blossom/sign/moss). Hanging **lanterns, Y-axis chains, pointed dripstone, cave
vines, top-half trapdoors, bells/levers/buttons** route through `getYOffsetInner`'s two OTHER
ceiling walks, which were still unguarded — so they kept smooshing, while the hanging-roots-only
test stayed green. Completed on main by `77f9b5b1` (single `isLoweringTopLikeCeiling` invariant at
all three walks; `SmooshUnderTerrainSlabsTest` now covers lantern/chain/dripstone under TS TOP+DOUBLE).

**Cross-branch implication (why every other G cell is now `⚠️?`):** the earlier survey marked those
branches `✅` for G by finding the guard on their `ceilingHungDecorationDy`-equivalent walk. It did
NOT verify their `getYOffsetInner` ceiling walks. If those branches copied the same one-walk shape,
they have the identical half-fix — lanterns/chains/dripstone still smoosh under TS. **Re-survey the
`getYOffsetInner` ceiling walks (not just the always-hung walk) on every branch before trusting the
G column.** This is itself an instance of failure mode #1 propagating with a blind spot baked in.

---

## Recommendations, ranked by leverage/cost

**Tier 1 — cheap, mechanical, same fix shape everywhere (do first):**
1. Port the row-G loop guard onto `main` (the fix design above — small, precise, headless
   RED-first provable up to the shim's limits).
2. Port row F's wall-redstone-torch-particle mixin (`main`'s exact two-mixin pattern) to all 7
   other branches — copy-shape fix, no design decision needed.
3. Fix the two "written but dead" cases: wire `TargetDyOverlay.init()` on NeoForge; re-include
   the excluded gametest files + particle/shape mixins in Forge 1.20.1's `build.gradle` (re-run
   the suite after — dormant code may have bit-rotted against current mappings).

**Tier 2 — structural behavior ports, RED-first per branch:**
4. Rows A/B/D (never-pop hardening) onto TS-compat (1.21.11) and clean-publish (1.21.1) —
   same shape as this session's main fixes, re-applied against each branch's diverged
   `SlabAnchorAttachment`. Skip `lag-hotfix` (stale, superseded).
5. NeoForge rows A (fence-gate specifically) and B (block entities) — the anchor lane exists,
   just needs the same admission-lane extension main got.

**Tier 3 — the prevention infrastructure itself:**
6. Propagate `RELEASE_REGRESSION_TRIGGERS.md` + the 4 named AUTO gametests
   (`NeverPopMatrixTest`, `StateChangeAnchorTest`, `BlockEntityNeverPopTest`,
   `AnchoredSlabTriadTest`) to every branch under the *same names* — this is what makes row J
   a portable contract instead of a main-only artifact, and what a future CI step (Tier 4)
   actually runs.
7. Add a "what's compiled, not just what's written" check to the release gate (RULES.md §19)
   — grep `build.gradle` include-lists / mixins.json registration, not just `src/`.
8. **New (2026-07-04), failure mode 4:** whenever an anchor/lowering-qualification system is
   widened on ANY branch, grep every consumer of the widened predicate for a
   `!CompatHooks.shouldSkipOffset(...)` guard (or that branch's equivalent TS-compat gate) before
   calling the fix done — see the failure-mode-4 writeup above. Apply this retroactively to L8/L10
   before they are ported anywhere else, and to L11-broader (`hasSlabInColumn`/
   `slabColumnYOffset`, currently deferred on `main`) before it's fixed there too.

**Tier 4 — the actual enforcement (highest long-term leverage, needs Tier 3 first):**
8. Wire CI (GitHub Actions) to run `./gradlew runGameTest` per branch on every PR, gating
   merge on green. This is what stops a regression from *shipping* rather than relying on
   someone remembering to check this matrix.

---

_This file lives only on `main`. Re-run the 7-branch survey (or add new branches) whenever a
release wave is coming up, or when this file starts to feel more than a few weeks stale._
