# Release history

Highlights from earlier releases. See [New in 0.11.0](https://protention.dev/#new-in-0-11-0)
for the latest release.

## New in 0.10.0

- **Compare any two runs.** [`compare RUN_A RUN_B`](https://protention.dev/cli/#two-specific-runs) works
  on runs already recorded, including retries. It reports the relationship, which
  labels changed, and whether the command, launch context, and verified output differ.
- **Observe project values.** After you review an `ocura-oss.toml` mapping,
  `run --observe` records values the program used, such as a flag, a configuration
  key, or what `argparse` returned. [`runs --observed`](https://protention.dev/cli/#runs-and-show) finds
  runs by them. See [observed values](https://protention.dev/state/#stored-information-observed-values).
- **Record less.** [`run --minimal`](https://protention.dev/cli/#run) keeps a run's outcome and timing and
  leaves out its arguments, labels, and output.
- **Record from an MCP client.** [`mcp --allow-run COMMAND`](https://protention.dev/cli/#mcp-let-a-client-record-runs)
  lets an agent client start the commands you name, then wait for or stop them.
- **Run commands from other packages.** [`ocura-oss ext NAME`](https://protention.dev/cli/#ext) runs a
  command that another installed package registers. Such a command can record
  outside facts with a run, such as the machine's hardware. Experimental.
- **New ledgers stay out of Git.** `init` and `demo` write `.ocura-oss/.gitignore`.

## New in 0.9.0

Version 0.9 read a ledger written by 0.8 and recorded into it without changing its
format, so both versions can use the same project. Moving a ledger to the new record
format is a choice: `ocura-oss settings upgrade=overwrite`. `verify` names records
and logs written by a later version and leaves them alone, where it used to report
damage. `run` shows output as the command writes it, and
`ocura-oss settings compress=on` compresses large logs for every run in a project.
See [ledgers written by 0.8](https://protention.dev/state/#format-compatibility-ledgers-written-by-0-8).

Version 0.9 also added [`ocura-oss mcp`](https://protention.dev/cli/#mcp), a Model Context
Protocol server. In that release an agent client could read the ledger through it and
keep a run's note and tags, but could not record or change a run.
[`note` and `tag`](https://protention.dev/cli/#note-and-tag) keep editable
text and tags beside a finished run, and `runs --tag` lists the runs carrying a tag.
`runs` and `show` keep an [index](https://protention.dev/state/#directory-layout-the-index) at
`.ocura-oss/index.sqlite`, so they open only the records they return. None of these
adds a dependency.

## New in 0.8.0

Version 0.8 adopted the names ledger, run, and branch point throughout, including
stored IDs, directories, and JSON keys, and removed the older names. It does not
read state written by 0.7 or earlier; the [naming guide](https://protention.dev/naming/) maps the old names.

## New in 0.7.0

Version 0.7 added `runs` and `show` for history
discovery, bounded verified log reads, opt-in [log compression](https://protention.dev/compression/), and
opt-in `--json-errors` for structured failures. It also added
`run --from ID --reason TEXT` to create and execute a variation in one call. The
[history example](https://github.com/Protention/ocura-oss/blob/e6195a9dac5f07d9e2d70a54635c15d554ed8b2b/examples/history/README.md) starts with only a project root, retains failed
retries and empty variations, and returns verified excerpts with stable references.

## New in 0.6.0

- **Apache-2.0 license.** Version 0.6.0 and later are released under the Apache
  License 2.0. Versions 0.5.0 and earlier remain under MPL-2.0.
- **IDs can be shortened.** `branch --from`, `compare --from`, and `run --pathway`
  accept the first four or more hexadecimal characters of an ID when they match
  one record.
- **A run on a branch records the branch's parameters.** The child `run` no longer
  repeats them. A `--param` on the run still replaces the value for its key.
- **Stopping the recorder stops the command.** `ocura-oss run` handles `SIGTERM`,
  `SIGHUP`, and Ctrl+Break like Ctrl+C and records the run as `interrupted`. If
  the recorder is killed outright, Windows and Linux end the command; on macOS it
  keeps running.
- **The first error says what to do.** A command run where there is no state names
  `ocura-oss init`, or the directory above that already holds state.

## New in 0.5.0

- **Unfinished runs stay visible.** Each run is journaled before its command starts.
  If the recording process is interrupted twice or killed, `ocura-oss attempts` shows
  the attempt and `ocura-oss recover` closes it as `abandoned` without inventing an outcome.
- **Several runs can share one root.** Concurrent `run` processes are supported, and
  `verify` and `compare` work while runs are in flight.
- **Sensitive values can stay out of records.** `run --no-capture` writes no output
  to disk, and `run --mask-arg` stores a placeholder for a chosen command token.
- **One declaration can label and configure a run.** `run --substitute` fills `{KEY}`
  in the command from the declared parameters and records what it used.
- **Launch context is available on request.** `run --context` records the platform and
  git revision; `--context-file` records a file's digest.
- **Later rewrites can be detected.** `ocura-oss manifest` prints checksums to keep
  elsewhere, and `verify --against` checks the state against them.
- **Verification is stricter.** Every run record must have exactly one branch point.

The core runtime still uses only the standard library. See
[state and verification](https://protention.dev/state/) for the format, attempts,
concurrent use, and the limits of each option.
