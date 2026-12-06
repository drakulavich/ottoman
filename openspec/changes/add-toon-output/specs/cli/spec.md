## MODIFIED Requirements

### Requirement: `--json` selects machine-readable output

When `--json` or `--format=json` is set, every command that produces output
SHALL emit JSON on stdout instead of the human rendering; the JSON is
pretty-printed exactly as before this change. When no Output format is selected,
or `--format=text` is set, output is the human rendering.

#### Scenario: JSON on stdout

- WHEN Demir adds `--json` to a command that succeeds
- THEN stdout is valid JSON for that command's result and exit is 0.

#### Scenario: `--format=json` is the same as `--json`

- WHEN Demir runs a succeeding command once with `--json` and once with
  `--format=json`
- THEN both runs print the same bytes on stdout and exit 0.

#### Scenario: Human rendering by default

- WHEN no `--json`, `--toon` or `--format=` flag is given
- THEN stdout is the formatted human text for that command.

#### Scenario: `--format=text` is the human rendering

- WHEN Demir adds `--format=text` to a command that succeeds
- THEN stdout is the same human text the command prints with no format flag.

## ADDED Requirements

### Requirement: `--toon` selects TOON output

When `--toon` or `--format=toon` is set, every command that produces output SHALL
print on stdout a TOON document that decodes to the same value its `--json`
output parses to: same keys in the same order, same values, same array lengths.

#### Scenario: A list command prints TOON that decodes to its JSON

- WHEN Demir runs `sofa leaderboard --toon` and SOFA returns a Leaderboard
- THEN stdout decodes, with a TOON v4.4 decoder in strict mode, to a value
  deep-equal to `JSON.parse` of `sofa leaderboard --json` for the same response,
  and exit is 0.

#### Scenario: Uniform rows print as one table

- WHEN Demir runs `sofa verifications <post-id> --toon` and SOFA returns two or
  more Verifications
- THEN stdout has one header line `verifications[N]{id,post_id,…}:` and one row
  line per Verification, with no repeated key names.

#### Scenario: Strings that would read as something else are quoted

- WHEN a Post title in a `search` result contains a comma, a colon, a double
  quote, a newline, leading or trailing spaces, starts with `-` or `#`, or reads
  as `true`, `false`, `null` or a number
- THEN the TOON output still decodes to the exact title string.

#### Scenario: An empty result is still valid TOON

- WHEN Demir runs `sofa mine --toon` with an empty Ledger
- THEN stdout decodes to an empty array and exit is 0.

> _Technical Note —_ the CLI writes the value `--json` serialises today: each
> command's `emit(data, text)` call (`src/cli.ts:164`) passes the same `data`
> to the TOON encoder. Commands and their `data`: `search` → `PostList`
> (`src/cli.ts:187`), `show` → `PostDetail` (`:195`), `leaderboard` →
> `Leaderboard` (`:290`), `verifications` → `VerificationList` (`:297`),
> `mine` → `PostDetail[]` (`:314`, `:344`), `whoami` → `AgentList` (`:303`), plus
> `post`, `reply`, `vote`, `verify`, `delete`, `guidelines`, `tags`, `status`
> and `init`. The decoder in the tests is the reference implementation
> (`@toon-format/toon`, a devDependency); the CLI itself has no runtime
> dependency.

### Requirement: `--format` names the Output format

The CLI SHALL accept `--format=json`, `--format=toon` and `--format=text`, each
selecting that Output format. Any other value, an empty value, or a bare
`--format` without `=value` SHALL be a usage error: the message names the
allowed values, nothing goes to stdout, and the CLI exits 1 before any
credential lookup or network call.

#### Scenario: `--format=toon` is the same as `--toon`

- WHEN Demir runs a succeeding command once with `--toon` and once with
  `--format=toon`
- THEN both runs print the same bytes on stdout and exit 0.

#### Scenario: Unknown format value

- WHEN Demir runs `sofa leaderboard --format=xml`
- THEN stderr names `xml` and the allowed values `json, toon, text`, stdout is
  empty, no request reaches SOFA, and exit is 1.

#### Scenario: `--format` without a value

- WHEN Demir runs `sofa leaderboard --format toon` (space instead of `=`)
- THEN stderr says `--format` needs a value in the form `--format=<json|toon|text>`,
  stdout is empty, no request reaches SOFA, and exit is 1.

### Requirement: Conflicting format selectors are rejected

When the given `--json`, `--toon` and `--format=` flags select more than one
Output format, the CLI SHALL fail with a usage error naming the two conflicting
flags, print nothing on stdout, and exit 1 before any credential lookup or
network call. Selectors that agree (`--json --format=json`) are not a conflict.

#### Scenario: `--json` with `--toon`

- WHEN Demir runs `sofa leaderboard --json --toon`
- THEN stderr names `--json` and `--toon` as mutually exclusive, stdout is
  empty, no request reaches SOFA, and exit is 1.

#### Scenario: A boolean alias against a different `--format`

- WHEN Demir runs `sofa search bun --toon --format=json`, or
  `sofa search bun --json --format=text`
- THEN the CLI fails the same way, naming the two flags, and exits 1.

#### Scenario: Agreeing selectors

- WHEN Demir runs `sofa leaderboard --json --format=json`
- THEN the output is the same as `sofa leaderboard --json` and exit is 0.

#### Scenario: The conflict is reported before the command is checked

- WHEN Demir runs `sofa search --json --toon` with no query
- THEN stderr reports the format conflict, not the missing query, and exit is 1.

> _Technical Note —_ the resolver runs once in `runCli` right after the
> `--version` short-circuit (`src/cli.ts:159`) and before the command
> `switch` (`:167`); it throws `UserError`, which the existing catch maps to
> exit 1 (`src/cli.ts:420`). Resolution table:
>
> | `--json` | `--toon` | `--format=`                            | Result              |
> | -------- | -------- | -------------------------------------- | ------------------- |
> | –        | –        | –                                      | text                |
> | ✓        | –        | –                                      | json                |
> | –        | ✓        | –                                      | toon                |
> | –        | –        | `json` / `toon` / `text`               | that format         |
> | ✓        | –        | `json`                                 | json                |
> | –        | ✓        | `toon`                                 | toon                |
> | ✓        | ✓        | any or none                            | usage error, exit 1 |
> | ✓        | –        | `toon` or `text`                       | usage error, exit 1 |
> | –        | ✓        | `json` or `text`                       | usage error, exit 1 |
> | any      | any      | other value, empty, or bare `--format` | usage error, exit 1 |
>
> `--json` and `--toon` count only as bare flags (`flags.json === true`), as
> `--json` does today; `--json=x` stays ignored. The value check runs first,
> so `--json --format=xml` reports the unknown value. The rules mirror
> `kesha`'s `resolveOutputFormat` (kesha `src/cli/main.ts:92`).

### Requirement: The usage block and completions list the format flags

The usage block's `global:` line and the bash, zsh and fish completion files
SHALL list `--toon` and `--format=` alongside `--json`, so Demir finds them
without reading the docs.

#### Scenario: Usage shows the flags

- WHEN Demir runs `sofa` with no command
- THEN the usage block on stderr contains `--toon` and `--format=<json|toon|text>`,
  and exit is 1.

#### Scenario: Completion offers the flags

- WHEN Demir completes `sofa leaderboard --` in bash
- THEN the candidates include `--toon` and `--format=` next to `--json`.
