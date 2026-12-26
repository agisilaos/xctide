# xctide

Preview, build and test Xcode projects from your terminal. Follow progress in a live dashboard or stream events to a script.

You’ll need macOS and Xcode. Running `xctide` by itself starts a build. Use `xctide plan` to see the command first.

[Install](#install) · [Quick start](#quick-start) · [Commands](#subcommands) · [Docs](#docs)

## Install

### Homebrew

```sh
brew install agisilaos/tap/xctide
xctide --version
```

<details>
<summary>Build from source with Go 1.25.5</summary>

### Local build

```sh
git clone https://github.com/agisilaos/xctide.git
cd xctide
go build -o ./xctide .
./xctide --version
XCTIDE="$PWD/xctide"
```

Keep this terminal open. After changing to your app’s directory, use `"$XCTIDE"` in place of `xctide` in the examples.

</details>

<details>
<summary>Upgrade an existing Homebrew installation</summary>

```bash
brew update
brew upgrade agisilaos/tap/xctide
```

</details>

## Usage

### Quick start

In the directory containing your app’s `.xcworkspace` or `.xcodeproj`, check Xcode, the available simulators and the project.

```sh
xctide doctor
```

Look for `Doctor Passed`. Warnings are allowed. If project discovery fails, confirm the directory or pass `--workspace` or `--project` with the path. See [Doctor and Plan](docs/doctor-and-plan.md) for the checks and exit codes.

### Preview a test run

```sh
xctide plan -- test
```

Check the scheme under `Resolved Configuration` and any destination you specified. The command under `Command Preview` should end in `test`. Planning may call Xcode to discover schemes. It does not build the project or run tests.

### Build or run tests

To start a build with the resolved configuration, run `xctide build`. To run the tests you just previewed, pass the same options and keep `test` after `--`.

```sh
xctide -- test
```

### Launch in a simulator

List the destinations for your project. Pass `--scheme` with your scheme name if needed.

```sh
xctide destinations --platform "iOS Simulator" --latest --limit 10
```

Replace `SIMULATOR_UDID` with a simulator ID from the list. This builds, installs and launches the app.

```sh
xctide run --destination "platform=iOS Simulator,id=SIMULATOR_UDID"
```

### Automation

Choose one output mode per run. Each example in this table runs tests.

| Goal | Command |
|---|---|
| Plain progress | `xctide --progress plain -- test` |
| One structured summary | `xctide --json -- test` |
| Progress events in one document | `xctide --progress json -- test` |
| One event per line | `xctide --progress ndjson -- test` |

See the [machine contract](docs/machine-contract.md) and [exit codes](#exit-codes) before relying on output in CI.

## Subcommands

- `build`: default behavior, runs `xcodebuild` with resolved config.
- `run`: build then launch app on simulator (requires simulator `id=` destination).
- `diagnose build`: run doctor + config resolution + command preview to check build readiness.
- `plan`: resolve config and print exact `xcodebuild` command without executing.
- `doctor`: validate local build prerequisites (`xcodebuild`, `xcrun`, simulators, project context).
- `destinations`: list valid `xcodebuild` destinations for the resolved scheme.
- `xcrun`: explicit passthrough to `xcrun` for simulator/runtime tooling flows, including `xctrace`.
- `xctest`: explicit passthrough to `xcrun xctest` for direct test runner use.

### More examples

| Goal | Command |
|---|---|
| Inspect build readiness | `xctide diagnose build` |
| Show build settings | `xctide --plain -- -showBuildSettings` |
| List available devices | `xctide xcrun simctl list devices available` |
| List Instruments templates | `xctide xcrun xctrace list templates` |
| Read test runner help | `xctide xctest -h` |

## Flags

- `--scheme` (auto-detected if omitted)
- `--workspace` / `--project` (auto-detected if omitted)
- `--configuration` (default: `Debug`)
- `--destination` (optional)

**Destination filters**

- `--platform` (destination filter for `xctide destinations`)
- `--name` (destination name contains filter for `xctide destinations`)
- `--os` (destination OS contains filter for `xctide destinations`)
- `--limit` (max destination rows to return for `xctide destinations`)
- `--latest` (keep latest OS per destination name for `xctide destinations`)
- `--simulator-only` / `--device-only` (destination filters for `xctide destinations`)

**Output and interaction**

- `--progress` (`auto|tui|plain|json|ndjson`; default `auto`)
- `--result-bundle` (optional)
- `--details` (expanded plain output sections)
- `--quiet` (passes `-quiet` to `xcodebuild`)
- `--verbose` (wrapper diagnostics to stderr)
- `--plain` (disable TUI, stream raw output)
- `--json` (print structured summary to stdout)
- `--no-input` (disable interactive selection prompts)
- `--no-color` (disable color output)
- `--version`

## Exit codes

- `0`: success
- `1`: runtime/internal failure
- `2`: invalid usage
- `3`: config resolution failure (project/workspace/scheme)
- `4`: build/test failure from `xcodebuild`
- `130`: interrupted

## Environment variables

- `XCTIDE_SCHEME`
- `XCTIDE_WORKSPACE`
- `XCTIDE_PROJECT`
- `XCTIDE_CONFIGURATION`
- `XCTIDE_DESTINATION`
- `XCTIDE_PROGRESS`
- `NO_COLOR`

Precedence: flags > env > auto-detect/defaults.

### Shell completion

Choose your shell. These examples write a completion file and replace any existing file at that path. For Bash, use your installation’s completion directory.

<details>
<summary>Bash, Zsh and Fish commands</summary>

**Bash**

```sh
xctide completion bash > /usr/local/etc/bash_completion.d/xctide
```

**Zsh**

```sh
mkdir -p ~/.zsh/completions
xctide completion zsh > ~/.zsh/completions/_xctide
```

**Fish**

```fish
mkdir -p ~/.config/fish/completions
xctide completion fish > ~/.config/fish/completions/xctide.fish
```

</details>

## Notes

- Pass additional `xcodebuild` args after `--`.
- When stdout/stderr is not a TTY, `xctide` automatically falls back to plain output.
- Plain progress mode starts with an `Invocation` block that shows the resolved `xcodebuild` command.
- Plain progress mode defaults to compact summaries; pass `--details` for expanded `Completed`/`Dependencies`/`Executed` sections.
- Compact plain summaries include a short preview of slow dependency targets when available.
- `xctide run` performs build + simulator launch + install + app launch (requires simulator destination with `id=`).

## Progress Event Model (v1)

<details>
<summary>Event types and summary fields</summary>

`xctide` emits one internal event stream used by all progress renderers (`tui`, `plain`, `json`):

- `run_started`
- `step_started`
- `step_finished` (`done`, `failed`, `skipped`)
- `diagnostic` (`warning`, `error`)
- `completed_item`
- `diagnostic_summary`
- `action_finished` / `action_failed`
- `run_finished`

In `--progress json`, events are returned in `events[]`, phase order in `phase_timeline`, completion rows in `completed[]`, execution rows in `executed[]`, and summary errors in `top_errors`.
In `--progress ndjson`, each event is emitted as one JSON object per line in real time (including `completed_item` and `diagnostic_summary`), with `run_finished` emitted last.
Machine payloads include `schema_version` and per-event `seq` for stable consumer parsing/replay.
Formal contract: [machine output](docs/machine-contract.md).

When available, plain output includes a `Dependencies` section with slow non-primary build targets (typically SPM/package targets), and JSON includes `dependency_targets[]`.

</details>

## Release

Run `make release-check-ci` on macOS to reproduce the GitHub check. It builds and verifies the version in the first changelog entry, even if that version is already tagged. A new release requires a matching, unused version.

Follow the [release readiness checklist](docs/release-readiness.md) from a clean checkout. Check the candidate and inspect the dry run before approving publication.

```sh
make release-check VERSION=vX.Y.Z
make release-dry-run VERSION=vX.Y.Z
```

Once approved, publish with `make release VERSION=vX.Y.Z`. The Make targets call `scripts/release-check.sh` and `scripts/release.sh`.

## Docs

| Guide | What you’ll find |
|---|---|
| [Doctor and Plan](docs/doctor-and-plan.md) | Check the toolchain and preview commands |
| [Diagnose](docs/diagnose.md) | Resolve build readiness problems |
| [Destinations](docs/destinations.md) | Select a simulator or device |
| [Tooling](docs/tooling-passthrough.md) | Pass arguments to xcrun and xctest |
| [Machine output](docs/machine-contract.md) | Parse events and summaries |
| [Validation matrix](docs/validation-matrix.md) | Review machine-specific checks |
| [Release validation](docs/release-validation.md) | Inspect previous dry-run results |
| [Release readiness](docs/release-readiness.md) | Prepare a release |
| [Architecture](docs/architecture.md) | Follow the implementation |
