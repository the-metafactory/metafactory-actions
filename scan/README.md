# Confidentiality scan engine

The shared, public-safe scan engine for the metafactory confidentiality program
(design doc §3/§4 L1, umbrella compass#81). **One engine, one denylist, many
consumers**: this engine is authored once here and driven by git hooks (L5), the
reusable CI gate (L1, PR 2), and future surface gates (L6).

> **Public-repo discipline is absolute.** This directory contains only generic
> shapes and the metafactory org's own PUBLIC brand domains. No client names, no
> real emails, no live platform IDs — in code, patterns, tests, or fixtures. A
> populated denylist is **never** committed here.

## What it detects

| Tier | Source | Catches |
|---|---|---|
| 1 | `gitleaks` (pinned binary, shelled out when present) | credential/secret shapes |
| 2 | `public-patterns.yaml` (this repo) | internal-domain emails, `STD-<ORG>-AI-###` compliance-code shape, 17–20-digit platform IDs, seed identities |
| 3 | salted-SHA-256 **hashed denylist** supplied at runtime | client/engagement terms (identifier-aware) |

Tier 2 shapes (public-safe by construction):

- **internal-domain email** — an address at a metafactory brand domain (`@meta-factory.{ai,dev,io}`). Sanctioned system addresses (`noreply@…`, `support@…`, GitHub noreply) are carved out.
- **compliance-code shape** — `STD-<ORG>-AI-###`. Sanctioned placeholders `STD-EX-AI-001` and `STD-EXAMPLE-AI-001` are carved out (and the carve-out is self-tested to actually match the detection shape).
- **platform ID** — a standalone 17–20-digit number. Test files **are** in scope. All-zero (`000000000000000000`) and all-same-digit placeholders are allowed.
- **seed identity** — a real-looking email in a seed/migration file (`**/migrations/**`, `**/seeds/**`, `*.sql`, `*seed*`). Only RFC-reserved placeholder domains (`example.com`, `.test`, …) pass.

## Output discipline — masked, no digests

Findings are **masked**: `file:line`, tier/rule-id, and a static shape descriptor
only. The engine **never** emits the matched literal, a hash of it, or any
reversible digest (design doc §4 L1: "no token digests of any kind in public
output" — closes the reversible-hash self-leak). Tier-3 findings print the
denylist **entry id + class** (e.g. `[tier3:client-0007] denylist:client-name`);
triage the id via the private compass denylist tool. Under GitHub Actions the
engine emits `::add-mask::` for every raw match **before** any finding line, so
even accidental downstream echoes are redacted by the runner.

## Usage

```bash
# changed lines of a PR / staged commit
bun scan/confidentiality-scan.ts diff --staged
bun scan/confidentiality-scan.ts diff --range origin/main...HEAD

# whole working tree (tracked + untracked, .gitignore honored)
bun scan/confidentiality-scan.ts tree

# every reachable blob (weekly history scan)
bun scan/confidentiality-scan.ts history

# an arbitrary STRING — stdin or --file (surface gates: a Discord message,
# composed release notes, a deploy file's content). Tiers 2+3 ONLY — see below.
echo "some message" | bun scan/confidentiality-scan.ts text
bun scan/confidentiality-scan.ts text --file path/to/release-notes.md

# JSON output (masked findings only)
bun scan/confidentiality-scan.ts diff --staged --json
```

Flags: `--staged`, `--range <A..B>`, `--denylist <path>`, `--patterns <path>`,
`--extra-text <str>` (repeatable — PR title/body/branch), `--file <path>`
(`text` mode only — read content from a file instead of stdin), `--no-gitleaks`,
`--fail-on-warn`, `--require-denylist`, `--json`, `--cwd <path>`.

### `text` mode — scanning a string, not a git range

`text` mode is the shared prerequisite for surface gates that don't have a git
range to scan — a Discord message about to be posted, composed release notes, a
deploy file set (compass#91/#92/#93). It reuses the exact same detection core as
every other mode (no new patterns, no new denylist logic) with one difference:
**tier 1 (`gitleaks`) never runs** — gitleaks is inherently git-only (it scans a
repo/range), so `text` mode runs **tiers 2 (shapes) + 3 (denylist) only**. This
is unconditional (not the same knob as `--no-gitleaks`, which still applies to
`diff`/`tree`/`history`).

Content source, in precedence order: `--file <path>` > stdin. Findings, masking,
`::add-mask::` emission, and the exit-code contract (`0`/`1`/`3`) are byte-identical
to the git modes.

```bash
# a Discord message about to be posted
echo "$MESSAGE" | bun scan/confidentiality-scan.ts text

# a specific file's content (deploy file set, composed release notes)
bun scan/confidentiality-scan.ts text --file release-notes.md
```

**Programmatic entry point.** A caller already living in this package (or a
future in-repo surface gate) can import `scanSurfaceText()` from
`scan/confidentiality-scan.ts` instead of shelling out — it returns the same
`ScanReport` shape as `runScan()`:

```ts
import { scanSurfaceText } from "./scan/confidentiality-scan.ts";

const report = await scanSurfaceText(message, { label: "discord-message" });
if (report.findings.some((f) => f.action === "block")) { /* block the post */ }
```

The **primary consumer path for cross-repo surface gates is still shelling to the
installed CLI's `text` mode** (mirroring how the git modes are consumed) — no
cross-repo import of this package. `scanSurfaceText()` is the same-process
convenience wrapper around `runScan({ mode: "text", ... })`.

`--require-denylist` (or env `MF_REQUIRE_DENYLIST=1`) enforces tier 3: an
absent/empty denylist **fails closed** (exit 3) instead of degrading silently.
Set it on the **trusted (non-fork) CI path** so a mis-wired org secret can't ship
a green check with tier 3 off. Leave it OFF for fork PRs (which legitimately run
degraded, tiers 1+2 only) — and for the **burn-in** same-repo path (below).

**CI classifier — `gate-policy.sh`.** The reusable gate workflow decides *whether*
to pass `--require-denylist` in one place: `scan/gate-policy.sh`. Given `IS_FORK`,
the `DENYLIST` payload, and the workflow's `require_denylist` input, it emits
`GATE_DECISION=full` (same-repo + valid denylist → require it) or `degraded` (fork,
or same-repo burn-in with `require_denylist=false` → tiers 1+2, tier 3 off), or
exits non-zero to fail closed (same-repo + absent/empty + enforce). The branch logic
lives in this single executed file so it can't drift from its test
(`gate-policy.test.ts`). The scan step then calls `gate-policy.sh assert-decision`
**before** it scans: if `GATE_DECISION` is not one of `full|degraded` (unset/empty/
unknown — the classifier didn't run first) it **fails closed**, so a future
step-order regression can't let a scan proceed with tier 3 silently off. The same
file defines the `full|degraded` vocabulary AND defends it. Burn-in-vs-enforce is
documented in the top-level README "Burn-in vs. enforce (`require_denylist` input)".

**Fail-closed discipline:** any underlying **git** command that errors (bad
range, non-git dir, shallow checkout where `origin/main` isn't fetched) exits `3`
— never a false "clean". So does a `gitleaks` that runs but gives no usable
report; a missing `gitleaks` is a visible skip. Files **> 1 MB** are not silently skipped: they surface
as an `oversize-unscanned` finding (`warn`, or `block` under a sensitive path)
plus a notice, so a large unscanned blob is always visible.

**Exit codes:** `0` clean · `1` one-or-more BLOCK findings (or a warn with
`--fail-on-warn`) · `3` engine/config error (fail-closed).

## The denylist is supplied at runtime — never committed

`denylist.hashed.json` in this repo is an **empty placeholder**; tier 3 is inert
while its salt is empty. A populated, salted-SHA-256 hashed denylist is delivered
at runtime and is never committed to this public repo:

- **CI:** the `MF_CONFIDENTIALITY_DENYLIST` org secret (visibility: selected
  public repos). Fork PRs run tiers 1+2 only (degraded, with a visible notice).
- **Hooks:** the private installed path
  `~/.config/metafactory/pkg/repos/compass/confidentiality/…`.

Precedence: `--denylist <path>` > `MF_CONFIDENTIALITY_DENYLIST` env > bundled
placeholder. Malformed denylist JSON **fails closed** (the engine refuses to run
tier 3 rather than silently skipping it).

The canonical **plaintext** denylist lives only in PRIVATE compass. Its salted
hashes are produced by the shared `buildHashedDenylist()` helper (same hashing
definition on the build side and the match side).

## Git hooks (L5)

```bash
# global install: sets core.hooksPath, bakes the engine path, chains to repo-local hooks,
# and detects/(with --unset)removes repo-local core.hooksPath overrides that would shadow it (G17)
bun scan/install-hooks.ts install --global --engine "$PWD/scan/confidentiality-scan.ts" --unset

# per-repo install (into .git/hooks)
bun scan/install-hooks.ts install --repo /path/to/repo --engine "$PWD/scan/confidentiality-scan.ts"

# verify the chain — FAILS LOUDLY (non-zero) on a broken/shadowed chain
bun scan/install-hooks.ts doctor

# remove
bun scan/install-hooks.ts uninstall --global
```

- **pre-commit** scans staged changes (`diff --staged`).
- **pre-push** scans the outgoing range per ref, gating on the actual push-remote
  URL (`$2`) with a per-range perf cap; it is the stale-clone re-leak control.
- Both **chain to any repo-local hook first** so existing hooks are not shadowed.
- **Bypass** (velocity by design — CI + push-alert are the backstops):
  `CONFIDENTIALITY_SKIP=1` or `git commit/push --no-verify`. Skip usage is tracked in retro.

## Tests

```bash
bun test scan/
```

Covers every pattern class (positive + negative) with **synthetic fixtures built
at runtime** (so the engine's own tree stays scan-clean), the compliance-code
carve-out self-test, masking (output never contains a matched literal), the
hashed-denylist tier + identifier-aware matching, unified-diff line accuracy, a
temp-git-repo integration test asserting correct `file:line`, and the installer's
`core.hooksPath`-shadowing detection.
