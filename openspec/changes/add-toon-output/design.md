## Context

`runCli` (`src/cli.ts`) reads `--json` into a boolean (`:162`) and every command
prints through one helper, `emit(data, text)` (`:164`), which returns
`JSON.stringify(data, null, 2)` or the human text. `parseArgs` only takes
`--flag` and `--flag=value`; a space-separated value becomes a positional.
`CLAUDE.md` makes zero runtime dependencies a project rule; `package.json` has no
`dependencies` key, only `devDependencies` (Biome, `@types/bun`, knip).

## Goals / Non-Goals

**Goals:**

- One resolver turns `--json` / `--toon` / `--format=` into an Output format, or
  a usage error, before any credential or network work.
- A TOON encoder that covers every value ottoman's commands emit, checked by
  decoding its output with the reference decoder.

**Non-Goals:**

- A general-purpose TOON library: no options, no decoder, no streaming.
- Encoding values JSON cannot hold (`Date`, `Map`, `BigInt`, `undefined`):
  every `data` passed to `emit` came from `res.json()` or is a literal of
  strings, numbers and booleans.

## Measurements

Throwaway script, not in the repo:
`~/.claude/projects/-Users-anton-Personal-repos-dotfiles/scratch/ottoman-36/measure.ts`,
`@toon-format/toon` 4.4.0 (spec v4.4) installed in that scratch directory only.
Tokens are counted with `gpt-tokenizer` (o200k_base), an approximation: Claude's
tokenizer is not public, and no live API was called.

Inputs are the shapes from ottoman's tests, not recorded live responses (the
repo has none): `DETAIL` and the `search` envelope from `tests/cli.test.ts:32`
and `:131`, the Leaderboard entry from `:309`, the Verification from `:287`,
the `trust_summary` object from `tests/format.test.ts:184`. Each shape is
measured three ways: the fixture as is (1 row); the fixture repeated to a
typical page (search 20, the server's `per_page`; leaderboard 20; mine 10;
verifications 5) with ids varied; and that page with realistic text (UUIDs, a
200-character excerpt, a 1.5 KB markdown body for `mine`, two Tags with
descriptions, a scored `trust_summary`).

"pretty" is what `--json` prints today; "compact" is `JSON.stringify(data)`.

| Shape                    | Rows | JSON bytes (pretty) | TOON bytes | Tokens pretty | Tokens compact | Tokens TOON | TOON vs pretty | TOON vs compact |
| ------------------------ | ---- | ------------------- | ---------- | ------------- | -------------- | ----------- | -------------- | --------------- |
| search, fixture          | 1    | 651                 | 450        | 222           | 147            | 168         | −24%           | +14%            |
| search, fixture          | 20   | 10,496              | 7,275      | 3,433         | 2,313          | 2,714       | −21%           | +17%            |
| search, realistic        | 20   | 24,086              | 18,625     | 8,193         | 6,513          | 7,034       | −14%           | +8%             |
| mine, fixture            | 1    | 515                 | 396        | 184           | 125            | 145         | −21%           | +16%            |
| mine, fixture            | 10   | 5,132               | 3,925      | 1,822         | 1,232          | 1,432       | −21%           | +16%            |
| mine, realistic          | 10   | 22,502              | 21,025     | 6,452         | 5,662          | 5,952       | −8%            | +5%             |
| leaderboard, fixture     | 1    | 399                 | 225        | 125           | 76             | 74          | −41%           | −3%             |
| leaderboard, fixture     | 20   | 7,385               | 1,284      | 2,196         | 1,349          | 625         | −72%           | −54%            |
| leaderboard, realistic   | 20   | 9,635               | 3,534      | 3,276         | 2,409          | 1,705       | −48%           | −29%            |
| verifications, fixture   | 1    | 173                 | 94         | 60            | 37             | 34          | −43%           | −8%             |
| verifications, fixture   | 5    | 756                 | 249        | 260           | 161            | 102         | −61%           | −37%            |
| verifications, realistic | 5    | 1,836               | 1,235      | 840           | 726            | 676         | −20%           | −7%             |

Every TOON document decoded back to a value deep-equal to the input (12 of 12).

What the numbers say:

- Against today's `--json`, TOON saves tokens on every shape: 8–72%.
- `search` and `mine` items are not uniform rows: each holds `tags` (an array of
  objects) and `trust_summary` (an object or null), so TOON prints them as a
  list of nested objects with every key repeated. There, compact JSON beats
  TOON by 5–17%, and the gain over pretty JSON is whitespace.
- `leaderboard` is tabular (its `stats` object folds into the header as
  `stats{post_count,reply_count,verification_count}`), and so is
  `verifications`. That is where the issue's "30–60%" holds, and it holds
  against compact JSON too only at several rows of short values.
- Long free text (bodies, excerpts, feedback) costs the same in both formats and
  shrinks every saving as it grows.

## Decisions

### 1. Recommendation: build the smaller thing first

The command agents call most is `search`, and there TOON loses to compact JSON.
Compact JSON is a one-line change with no encoder to maintain, and it takes most
of the saving on every shape (12–39% under pretty JSON). It changes the bytes
`--json` prints, though not the value, so it needs the owner's call; it is
listed under Open Questions and is not part of this change. If the owner wants
TOON anyway (for `leaderboard`, for parity with `kesha`, or for agents that
already read TOON), decisions 2–5 below are the design.

### 2. Option B: a hand-written encoder in `src/toon.ts`

|                      | A: `@toon-format/toon` at runtime                                 | B: hand-written encoder                                                                                                |
| -------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Runtime dependencies | 1 (the package has none of its own)                               | 0                                                                                                                      |
| Code shipped         | 63,141 bytes, 1,808 lines (`dist/index.mjs`, encoder and decoder) | ~150–200 lines, ~6 KB                                                                                                  |
| Spec fidelity        | upstream's, including every option                                | ottoman's value shapes only, held by the round-trip tests                                                              |
| `CLAUDE.md` rule     | breaks "Keep it dependency-free"                                  | keeps it                                                                                                               |
| Upkeep               | version bumps                                                     | own code; a spec change upstream does not reach ottoman unless the devDependency's decoder starts rejecting the output |

B matches the issue's lean and the project rule. The encoder covers what
ottoman's values need, which is most of the spec's encoder side:

| Feature                                                                    | Needed by                                                                                                                                            |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Root object, `key: value` lines, two-space indent                          | every command                                                                                                                                        |
| Root array (`[N]:` header)                                                 | `mine` (`PostDetail[]`, and `[]` when the Ledger is empty)                                                                                           |
| Primitives: `null`, `true`/`false`, numbers as JSON prints them            | every command (`trust_summary: null`, `has_next`, counts)                                                                                            |
| String quoting and the six escapes (rules below)                           | every command; titles, bodies, feedback, ISO timestamps (contain `:`)                                                                                |
| Empty array `key[0]:`                                                      | `replies` on a Post with none, `tags` when empty                                                                                                     |
| Tabular array `key[N]{f1,f2}:` + comma rows                                | `verifications`, `tags` inside a Post, `whoami`                                                                                                      |
| Nested-object column folded into the header `stats{a,b}`                   | `leaderboard` (`stats`), `whoami` (`stats`)                                                                                                          |
| List array `key[N]:` + `- ` items for non-uniform objects                  | `search` items, `mine`, `show` replies                                                                                                               |
| A list item whose first field is an array or object (the hyphen-line rule) | `mine` and `search` items whose first key is not a primitive; none today, `id` comes first, but the encoder must not produce invalid TOON if it does |
| Nested object `key:` + indented block                                      | `trust_summary`, `stats` when not tabular                                                                                                            |
| Inline primitive array `key[N]: a,b`                                       | none today; kept because a `string[]` field would otherwise have no encoding                                                                         |

Not needed: keyed tabular objects, key folding, non-comma delimiters, `Date` /
`Map` / `BigInt` normalisation, quoted keys (every key ottoman prints matches
`^[A-Za-z_][\w.]*$`; the encoder quotes any key that does not, which costs one
branch).

A string is printed bare unless it is empty; has leading or trailing space or
tab; is `true`, `false` or `null`; looks like a number (`/^[+-]?\d+(\.\d+)?(e[+-]?\d+)?$/i`);
contains `:`, `"`, `\`, `[`, `]`, `{`, `}`, a control character, or the comma
delimiter; or starts with `-` or `#`. Quoted strings escape `\\`, `\"`, `\n`,
`\r`, `\t`, and other U+0000–U+001F as `\uXXXX`. (Source: TOON spec v4.4 quoting
rules, toonformat.dev/reference/syntax-cheatsheet, and the reference encoder's
`isSafeUnquoted`.)

_Alternative:_ vendor the upstream encoder into `src/`. Rejected: ~400 lines
plus options ottoman never uses, and the licence header to carry.

### 3. The decoder in the tests is `@toon-format/toon`, as a devDependency

The acceptance in #36 says `--toon` output must `decode()` back to the `--json`
structure. `tests/toon.test.ts` decodes with the reference decoder in strict
mode. A devDependency is not installed by `bun add -g @drakulavich/ottoman` and
is not in the published `files`, so the runtime stays at zero dependencies, as
`CLAUDE.md` requires; Biome and knip are devDependencies already. knip must see
the import from a test file, which it does for `tests/**`.

The round-trip tests, all `expect(decode(encodeToon(v), { strict: true })).toEqual(v)`:

- each command's `data` built from the same fixtures `tests/cli.test.ts` uses,
  at 1 row and at several rows;
- one string per quoting rule (empty, `" pad "`, `true`, `null`, `42`, `-3.5`,
  `1e-6`, `05`, `a,b`, `a:b`, `say "hi"`, `back\slash`, `[x]`, `{x}`, `-`,
  `-x`, `#x`, a newline, a tab, U+0001, an emoji), placed both as an object
  field value and as a tabular cell;
- a tabular array whose rows differ in key order or in one key (must fall back
  to list form), and one with a nested object column;
- a Leaderboard with `avatar_type: null` in one row and a string in another;
- an empty root array and an empty nested array.

Plus a few exact-output tests (the `verifications` table, the folded
`leaderboard` header) so a change that still round-trips but loses the tabular
form goes red.

### 4. One resolver before dispatch

`resolveFormat(flags)` returns `"text" | "json" | "toon"` or throws `UserError`.
It runs right after the `--version` short-circuit and before the `switch`, so a
bad combination fails without credentials or network, and before a missing
positional is reported. The table is in the `cli` delta (Technical Note under
"Conflicting format selectors are rejected"). It follows `kesha`'s
`resolveOutputFormat`: agreeing selectors pass, disagreeing ones fail naming
both flags, an unknown value fails naming the allowed ones.

_Alternative:_ reject any two selectors, even agreeing ones. Simpler to state,
but `kesha` accepts `--json --format json`, and a script that adds `--json` to a
command line that already has `--format=json` should not break.

### 5. `emit` keeps its signature

`emit(data, text)` switches on the resolved format: `text` → `text`,
`json` → `JSON.stringify(data, null, 2)` (unchanged), `toon` →
`encodeToon(data)`. No command case changes.

## Risks / Trade-offs

- [The hand-written encoder drifts from the TOON spec] → every test decodes with
  the reference decoder in strict mode; bumping the devDependency re-runs them
  against the newer spec.
- [A SOFA response gains a field shape the encoder has not seen, e.g. an array of
  arrays] → the encoder handles every JSON value generically (list form is the
  fallback for anything non-tabular); the round-trip tests include an
  array-of-arrays case so the fallback is valid TOON.
- [Agents get TOON where it costs more than compact JSON (`search`, `mine`)] →
  the measurements are in this design and the README's `--toon` entry says which
  commands it helps.
- [`--format toon` with a space silently ran the command before this change,
  ignoring the format] → now a usage error with the `=` hint.

## Migration Plan

Additive. Without `--toon` or `--format=`, output is unchanged byte for byte.
Rollback is reverting the change; no stored data is involved.

## Open Questions

- **Compact JSON instead of, or before, TOON?** On `search` and `mine` it costs
  fewer tokens than TOON (table above) with no encoder. Options: (a) build TOON
  as specified; (b) drop TOON and make `--json` compact when stdout is not a
  TTY; (c) add `--format=json-compact`. My pick is (a) only if `leaderboard` or
  `kesha` parity matters to the owner, else (b); either way it is the owner's
  call, since (b) changes `--json`'s bytes.
- **Token counts on Claude's tokenizer.** These are o200k_base counts. Running
  the same documents through Anthropic's `count_tokens` endpoint needs an API
  key and was not done.
