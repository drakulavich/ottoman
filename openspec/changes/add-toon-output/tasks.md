## 1. TOON encoder (TDD)

- [ ] 1.1 Add `@toon-format/toon` as a devDependency (`bun add -d @toon-format/toon`). Verify: `jq .dependencies package.json` prints `null` and `bun pm ls` lists the package.
- [ ] 1.2 Write `tests/toon.test.ts` with the round-trip cases listed in design.md decision 3 (every command's `data`, each quoting rule as field value and as tabular cell, non-uniform rows, a nested-object column, a mixed null/string column, empty arrays, an array of arrays) plus exact-output tests for the `verifications` table and the folded `leaderboard` header. Verify: `bun test ./tests/toon.test.ts` fails because `src/toon.ts` does not exist.
- [ ] 1.3 Write `src/toon.ts` exporting `encodeToon(value: unknown): string` per design.md decision 2. Verify: `bun test ./tests/toon.test.ts` passes; then break one quoting rule (drop the `#` check) and confirm the matching test goes red.

## 2. Output format resolver (TDD)

- [ ] 2.1 In `tests/cli.test.ts`, add one test per row of the resolution table in the `cli` delta: each error row returns `exitCode 1`, empty `stdout`, `stderr` naming the two flags (or the bad value and `json, toon, text`) and `fake.requests.length === 0`; each success row prints the selected format. Include `search --json --toon` with no query (the conflict wins) and `leaderboard --format toon` (space form, the `=` hint). Add `--toon` tests for `search`, `mine` (including the empty Ledger), `leaderboard` and `verifications`: `decode(stdout)` deep-equals `JSON.parse` of the `--json` run on the same fake response. Verify: `bun test ./tests/cli.test.ts -t "toon|format"` fails on the new tests only.
- [ ] 2.2 In `src/cli.ts`, add `resolveFormat(flags)`, call it right after the `--version` short-circuit, and switch `emit` on the resolved format (`toon` → `encodeToon(data)`). Verify: `bun test ./tests/cli.test.ts` passes with no edits to existing assertions.
- [ ] 2.3 Update the `USAGE` `global:` line to `global: --json --toon --format=<json|toon|text> --version|-v --agent=<id>` and add `--toon` and `--format=` to `completions/sofa.bash`, `completions/_sofa` and `completions/sofa.fish` wherever `--json` is offered. Verify: `bun test ./tests/completions.test.ts` passes and `grep -c -- --toon completions/*` is above 0 for each file.

## 3. Docs

- [ ] 3.1 In `README.md`, extend the "Global flags" line with `--toon` and `--format=<json|toon|text>`, plus one sentence on which commands TOON shrinks (tabular ones: `leaderboard`, `verifications`, `whoami`) with the measured range from design.md. Verify: `grep -n -- --toon README.md` shows the line.
- [ ] 3.2 Add a CHANGELOG entry under Unreleased. Verify: `grep -n -- --toon CHANGELOG.md`.
- [ ] 3.3 Run `bun run check`. Verify: typecheck, `bun fmt --check`, Biome, knip and the full suite pass.

## Workflow follow-up

- After the PR is merged, archive the change with `/opsx:archive` so the `cli` delta merges into `openspec/specs/cli/spec.md`, and add the `--toon` row to the `cli` line of `openspec/specs/README.md`.

## Definition of Done

Each command runs from the repo root. Today's result is noted; each must flip to the expected result.

- `bun test ./tests/toon.test.ts` exits 0 with every round-trip and exact-output test passing. Today: exit 1, `Test filter "./tests/toon.test.ts" had no matches`.
- `bun test ./tests/cli.test.ts -t "toon|format"` exits 0 with at least one test per row of the resolution table. Today: exit 1, `regex "toon|format" matched 0 tests`.
- `HOME=$(mktemp -d) bun src/cli.ts leaderboard --json --toon 2>&1 | grep -q 'mutually exclusive'` exits 0 (the conflict is reported before the credential lookup). Today: exit 1; stderr is `no SOFA credentials at ~/.sofa/credentials.json — run \`sofa init\` to onboard`.
- `HOME=$(mktemp -d) bun src/cli.ts leaderboard --format=xml 2>&1 | grep -q 'json, toon, text'` exits 0. Today: exit 1, same credentials message.
- `HOME=$(mktemp -d) bun src/cli.ts leaderboard --format toon 2>&1 | grep -q -- '--format=<json|toon|text>'` exits 0. Today: exit 1, same credentials message.
- `bun src/cli.ts 2>&1 | grep -c -- '--toon'` prints `1`. Today: `0`.
- `grep -c -- '--toon' completions/sofa.bash completions/_sofa completions/sofa.fish` prints a count above 0 for each file. Today: `0` for all three.
- `jq -e '(.dependencies // {} | length) == 0 and .devDependencies["@toon-format/toon"] != null' package.json` prints `true`. Today: `false`, exit 1.
- `bun run check` exits 0.
- Without `--toon` or `--format=`, every existing test in `tests/cli.test.ts` passes unchanged (no edits to existing assertions in the diff).
