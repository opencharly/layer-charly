# AGENTS.md — layer-charly

Standalone candy repo for the `charly` layer — the full on-`$PATH` charly
toolchain. The candy lives in `charly.yml` at the repo root: the `charly:` candy
entity (composed `candy:` dependencies, the per-distro `package:`/`repo:` pins,
and the `plan:` checks) and the embedded `charly-skill:` entity that is
projected into the marketplace corpus as `/charly-tools:charly`. The native
package's metadata — including its `formats.archlinux.depends` contract — is
owned by the canonical source this layer consumes: `opencharly/charly`'s
`packaging/charly.yml`, published as the `charly-candy-charly.yml` release asset
and asserted by `charly/packaging_test.go`.

Canonical files:

- `charly.yml` — the `charly:` candy entity and the `charly-skill:` skill entity.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-tools:charly` — the owning skill. What the candy installs, the
  published per-distro package repos, the in-development `charly-dev` variant,
  and the on-demand copy path. Load before editing or troubleshooting the candy.
- `/charly-image:layer` — the candy authoring reference (`charly.yml` schema,
  `plan:` step verbs incl. `check:`, package sections, service declarations).
  Load before editing any entity field or plan step.

## Build / validate / test

- `charly box validate` at the repo root — the structural check: the manifest
  must parse and validate at the installed charly.
- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has no
  per-repo candy gate.
- The candy's `plan:` asserts `charly version` prints a CalVer stamp, the
  composed binaries exist (`gocryptfs`, `socat`, `virsh`, `qemu-system-x86_64`),
  `charly doctor` emits its `Summary:` line, and `command -v charly` resolves.

## Modify this repo

- Edit the `charly:` candy entity AND the `charly-skill:` skill entity in
  `charly.yml` together. The skill is the projected usage source, so an install
  or behaviour change not mirrored in the skill leaves the corpus stale.
- The per-distro `package:` lists hold package NAMES only (`charly`), never a
  version: each charly-* repo serves one rotating version, so a pinned version
  breaks every composing box at the next release (#15, #17, #28). An image freezes
  the charly its build installed; a newer charly is a rebuild. The packaging
  metadata itself belongs to `opencharly/charly`'s `packaging/charly.yml` (the
  `charly-candy-charly.yml` release asset), never to this repo.
- Behaviour claims go in `plan:` as observable `check:` steps.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge
  on PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
