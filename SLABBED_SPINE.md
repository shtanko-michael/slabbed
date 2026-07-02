# SLABBED_SPINE — Running Log

> **APPEND-ONLY history.** Add a new entry at the **top** for each proof-confirmed or
> live-confirmed savepoint or milestone. **Never edit or delete prior entries** — they are
> the permanent record of how the project got here.
>
> ⚠️ Current state of a branch does **NOT** go here — it lives in that branch's
> [`HANDOFF.md`](HANDOFF.md). This file is *history*; `HANDOFF.md` is *now*. That split is
> what stops current-state data from clobbering the log.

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
