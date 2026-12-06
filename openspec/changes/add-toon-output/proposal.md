## Why

Agents pipe `sofa` output straight into model context, and today the only
machine-readable output is `--json`, pretty-printed with two-space indents
(`src/cli.ts:164`). TOON (Token-Oriented Object Notation, spec v4.4) encodes the
same data model with one header per uniform array, so it costs fewer tokens.
Issue #36 asks for `--toon` and a `--format` umbrella, as the sibling `kesha` CLI
already ships.

Measured on ottoman's own result shapes (design.md, "Measurements"), TOON saves
8–72% of the tokens today's `--json` costs, and decodes back to the same value
in every case. Most of the saving on `search` and `mine` comes from dropping
whitespace, not from TOON itself: there TOON costs 5–17% _more_ tokens than
compact JSON. TOON's own edge over compact JSON shows up only on tabular shapes:
`leaderboard` (29–54% at 20 rows) and `verifications` (37% for five short rows,
7% with realistic feedback text, 8% for a single row). design.md
records this and names the cheaper alternative under Open Questions; the rest of
this change specifies TOON as issue #36 asks, so it can be built if the owner
still wants it.

## What Changes

- New `--toon` flag: stdout is the TOON encoding of the same value `--json`
  would print, for every command that produces output.
- New `--format=<json|toon|text>` flag: one spelling for all three outputs.
  `--json` and `--toon` stay as boolean aliases.
- Two selectors that disagree (`--json --toon`, `--toon --format=json`,
  `--json --format=text`, …) are a usage error, exit 1, before any credential or
  network work. An unknown or missing `--format` value is a usage error too.
- The usage block's `global:` line and the bash, zsh and fish completions list
  `--toon` and `--format=`.
- TOON is produced by a hand-written encoder inside ottoman (option B of the
  issue), so the package keeps zero runtime dependencies.
  `@toon-format/toon` is added as a **devDependency** only, to decode the
  encoder's output in tests.

## Capabilities

### New Capabilities

<!-- none -->

### Modified Capabilities

- `cli`: output selection grows from `--json` / human text to three formats
  chosen by `--json`, `--toon` or `--format=`, with conflicts rejected.

## Non-goals

- **A runtime dependency on `@toon-format/toon`** (option A of the issue). It
  would break the zero-runtime-dependency rule in `CLAUDE.md`; see design.md for
  the comparison.
- **A TOON decoder in ottoman.** ottoman only writes TOON; the tests decode it
  with the upstream library.
- **TOON encoder options**: tab or pipe delimiters, key folding, custom indent,
  keyed tabular objects. ottoman prints one canonical form.
- **TOON for the library.** `SofaClient` returns typed objects; Sena encodes
  them herself if she wants TOON.
- **Changing `--json`'s bytes.** It stays pretty-printed; compact JSON is an
  open question, not part of this change.
- **A space-separated `--format toon`.** ottoman's parser only takes
  `--flag=value`; the bare form is rejected with a hint (see the `cli` delta).
- **A short `-f` alias, `--help`, or citty** (issue #36's own non-goals).

## Impact

- Code: `src/cli.ts` (format resolver before dispatch; `emit` takes the resolved
  format; `USAGE` `global:` line), a new `src/toon.ts` (encoder, ~150–200
  lines), `completions/sofa.bash`, `completions/_sofa`, `completions/sofa.fish`,
  `README.md` (flag docs).
- Tests: new `tests/toon.test.ts` (encoder unit tests and decode round-trips);
  `tests/cli.test.ts` (format resolver table, `--toon` on list commands);
  `tests/completions.test.ts` keeps passing.
- Dependencies: `devDependencies` gains `@toon-format/toon`; `dependencies`
  stays absent. Published files (`src/`, `index.ts`, …) gain `src/toon.ts`
  only.
- Additive: without `--toon` / `--format=`, every command's output is
  byte-for-byte what it is today. The only previously-accepted input that now
  fails is one passing both `--json` and `--toon`/`--format`, which had no
  meaning before (`--format` was ignored).
