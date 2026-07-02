# SLABBED_SPINE — Running Log

> **APPEND-ONLY history.** Add a new entry at the **top** for each proof-confirmed or
> live-confirmed savepoint or milestone. **Never edit or delete prior entries** — they are
> the permanent record of how the project got here.
>
> ⚠️ Current state of a branch does **NOT** go here — it lives in that branch's
> [`HANDOFF.md`](HANDOFF.md). This file is *history*; `HANDOFF.md` is *now*. That split is
> what stops current-state data from clobbering the log.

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
