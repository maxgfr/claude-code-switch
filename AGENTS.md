# AGENTS.md

**When changing commands, options, or behavior: always update AGENTS.md, README.md, `cmd_help()` in `ccs` and the agent skill `skills/claude-code-switch/SKILL.md` together. Run `./test.sh` to verify.**

## Project overview

`ccs` (Claude Code Switch) is a minimal POSIX sh script for switching Claude Code between AI providers — including a `[claude]` provider that switches to *nothing*, i.e. claude on its own login — for backing up the `~/.claude` config that makes a good install, and for keeping the machine awake while a session runs. It is a **sidecar tool** — `claude` always works as-is. Provider switching only injects env vars into the child process spawned when running `ccs` (defaults to launch); the four commands that do write to `~/.claude` are listed under Core principle below.

## Core principle

**`claude` must always work on its own.** `ccs` never modifies the user's shell, dotfiles, or Claude Code config. All state lives in `~/.claude-provider/` and env vars only exist inside the `ccs` subprocess (set in ccs's own environment, then `exec claude`).

**Four exceptions, all opt-in:**

1. `ccs notify on|off` edits `~/.claude/settings.json` (one `Notification` hook). Backed up to `~/.claude-provider/settings-backup.json`, fully reversed by `notify off`. Requires jq. It never sets `preferredNotifChannel`; it only gives back the value an older ccs had forced, when migrating that install.
2. `ccs pack on|off <pack>` sets/restores the keys of a named pack in `~/.claude/settings.json`, and for `guard` / `no-trace` attaches a `PreToolUse` hook, for `bypass` a `PermissionRequest` one (see Packs below). Previous values recorded in `~/.claude-provider/packs-state.json`. Requires jq.
3. `ccs sync pull|import` writes into `~/.claude`, restricted to `$SYNC_PATHS`; `ccs sync hooks on` adds `SessionStart`/`SessionEnd` entries to `~/.claude/settings.json`. Every write is preceded by a snapshot into `~/.claude-provider/sync-backup/<timestamp>/`. Requires git.
4. `ccs statusline on|off` sets/restores `statusLine` in `~/.claude/settings.json` (see Status line below). Previous value recorded in `~/.claude-provider/statusline-state.json`. Requires jq.

`purge` detaches both hook families and gives the previous status line back before deleting anything — but never lets that stop it. The
guard is a `grep` for the hook marker, so a hand-edited `settings.json` with a trailing comma still
reaches `jq`, which exits non-zero and used to kill `purge` under `set -e` before it removed a
thing. It now checks validity first and says what the user has to clean up by hand.

## Architecture

- **Single script**: `ccs` (~2500 lines of POSIX sh)
- **Config**: INI format at `~/.claude-provider/config`, parsed with shell builtins (`while read` +
  `case` + parameter expansions). The header arm matches on the opening bracket, not on the line
  ending in one: `[zai]  # main` used to match no arm at all and be dropped silently, leaving every
  key beneath it attributed to the previous section — a credential written into another vendor's
  provider, with `ccs status` reporting nothing wrong. Anything after `]` is a trailing comment, a
  header with no closing bracket warns, and a section repeated in the file is one provider. **No `sed`/`cut` in `parse_config`**: it runs on every launch and a
  fork per line cost ~400 ms on a 100-line config. Spaces around `=` are trimmed, same rule as
  `config_set`. `write_defaults` is one `awk` pass for the same reason
- **State**: `~/.claude-provider/active` stores the current provider and model, plus `NATIVE=` for
  the native login (removed by `ccs reset`). **Nothing else**: key, `base_url` and tier models are
  re-read from the config by `load_state` at every launch through `resolve_provider`, so editing
  the config is enough and no second copy of a key sits on disk. Files written by older versions
  still carry `API_KEY=`/`BASE_URL=`; `read_active` keeps reading them and they win only when the
  provider has since vanished from the config. A blanked key on the active provider is an error at
  launch (the provider was chosen explicitly), unlike the `[_defaults]` path which stays vanilla
- **Model cache**: `~/.claude-provider/models-cache` stores resolved context windows (survives
  `reset`, removed by `purge`). `model=auto` picks live in the same file under `<spec>#<tier>` keys
  with their own 24 h TTL (`MODELS_CACHE_AUTO_TTL`)
- **Sync state**: `~/.claude-provider/sync/` (git working copy), `sync-backup/<timestamp>/`
  (pre-restore snapshots), `sync-state` (last sync epoch + commit). All survive `reset`, all
  removed by `purge`
- **No language runtimes**: no python, no node. Four CLI dependencies, none fatal: `jq` (notify, statusline, ram, resume,
  and settings.json handling in sync), `llm-models` (context windows), `git` (sync), `gh` (only
  `sync init --gist-new` / `--repo-new`). All degrade gracefully at runtime so a manual `curl`
  install still works
- **Zero footprint**: `ccs reset` or `ccs purge` removes all traces

## Native login (`[claude]`, `native=true`)

- The default provider on a fresh install, and the one that configures **nothing**: no
  `ANTHROPIC_BASE_URL`, no key, no model, no window. `cmd_launch` gets a third branch that is pure
  `env -u ... $CAFFEINE_CMD claude "$@"`. Launching through `ccs` becomes indistinguishable from
  running `claude`, which is what makes keep-awake and sync usable on a Claude subscription
- **It is a config key, not a hardcoded section name.** `is_native()` reads `native=true`, so any
  section can be one and adding another stays "add a section". A native section ignores
  `base_url=`, `api_key=` and `model=` — there is nothing to inject
- `NATIVE=` is persisted in `~/.claude-provider/active` because the launch path reads that file and
  never parses the config. Files written before this exist and simply yield `ACTIVE_NATIVE=""`;
  `read_active` must initialise it or `set -u` fires
- **It is not `launch_vanilla()`.** That one is still the unconfigured-by-accident path (a
  `[_defaults]` pointing at a keyless provider) and still warns. Native mode is a deliberate choice
  and says so with a normal `info` line. Two `test.sh` sections now force
  `set_key _defaults provider anthropic` to keep reaching the fallback
- **The scrub is deliberate.** A pure passthrough would be marginally more "identical to claude",
  but a leftover `eval "$(ccs env)"` for zai would then silently win. Every `ANTHROPIC_*` /
  `CLAUDE_CODE_*` var ccs manages is `-u`'d, so `ccs use claude` always means the same thing
- `cmd_env` mirrors it: only `unset` lines, no exports. The trailing unconditional
  `export ANTHROPIC_MODEL` moved into the two non-native branches, and the caffeine stderr note
  became `caffeine_env_note()` so both paths share it
- `require_config` appends `[claude]\nnative=true` to any config that declares no `native=` key at
  all. Guarding on the key (not the section name) makes it idempotent and leaves a config that
  already has a native provider alone. It never rewrites an existing `[_defaults]`: an install in
  place keeps the provider it was on, and only new configs default to `claude`
- **Not another exception to the zero-interference principle**: it writes only to
  `~/.claude-provider/`, never to `~/.claude`

## Key design decisions

- POSIX sh compatible (no bash-isms: no `[[ ]]`, no arrays, no `${var//pattern}`)
- `local` keyword used despite not being strictly POSIX (supported everywhere in practice)
- Launch sites spell the environment as an `env -u NAME … NAME=value …` word list to scrub conflicting inherited vars. Native launch unsets third-party vars and vice versa; `cmd_env` native branch unsets the tier vars a third-party eval may have exported
- **That list is never run as a command.** `launch_run` applies it to ccs's own environment
  (`unset` / `export`, in order, no `eval`) and execs what follows. The words carry the API key,
  and an argv is world-readable through `ps`; with relaunch on a terminal they used to be the argv
  of `script(1)` and its `sh -c` for the whole session (#16). Only `-u NAME` and `NAME=value` are
  accepted: any other `env` option dies as an internal error rather than reaching `exec`
- `config_set` refuses a value containing a newline: one line per key is the file format, and a
  wrapped paste used to be cut at the first newline with the remainder left in the section as a
  stray line — live config if it contained an `=`
- `require_config` checks the section name as well as the `native=` key before appending `[claude]`.
  A config that already had a provider called `claude` (a corporate proxy, a reseller) otherwise
  gained a second one on the first command after upgrading, whose `native=true` won at parse time
  and silently discarded the configured endpoint
- **"Cannot be read" is never "empty".** `config_readable` (called in `main` before every command but
  help, version, completion, doctor and purge), `settings_readable` and `pack_check` stop a command
  before it writes or deletes: `grep` and `cat` fail on such a file the way they do on an empty one,
  so `pack on` once replaced an unreadable `settings.json` with `{}`. For the same reason every
  rewrite checks its `jq` or `awk` (`settings_rewrite`, `config_set`): under `||` or `if` a function
  runs without `set -e`, and an empty result would be renamed over the file
- `cmd_status` reports a state file that names no provider instead of exiting non-zero with no
  output: `read_active` accepts a file cut short by a full disk or a Ctrl-C, and `load_state` then
  returns non-zero into a bare call that `set -e` turned into a silent death
- `fmt_tokens` strips leading zeros before any arithmetic — `$(( 0100000 ))` is octal, so a pinned
  `context_tokens=0100000` displayed as 32K
- **`$CCS_SCRUB` is that list, written once.** Both the native launch and `launch_vanilla` claim to
  run claude as claude, so both scrub. `launch_vanilla` used not to, which meant a leftover
  `eval "$(ccs env)"` for another provider silently won: ccs announced "launching vanilla claude"
  while the session went to that provider's endpoint, on that provider's token. One list also
  removes the drift risk between two copies of eleven variable names
- **On a launch, stdout belongs to claude.** Everything ccs says on the way there — the
  "Launching claude …" banner, the relaunch lines, "Created config" (which runs before every
  command, `ccs env` included) — goes through `note()`, `info()` on stderr. The banner used to land
  on stdout and broke `ccs -p --output-format json … | jq`. `info()` itself stays on stdout: for
  `use`, `config set`, `sync` and the rest, that output is the command's answer
- `ccs -h|--help|-v|--version` are intercepted in `main()` BEFORE the generic `-*` claude passthrough — everything else starting with `-` goes to claude
- Unconfigured launch (no active provider + no default api_key) falls back to vanilla `claude` with a warning instead of dying (`launch_vanilla()`)
- `load_state()` is the single place that resolves active state or `[_defaults]`; `cmd_launch`,
  `cmd_env` and `cmd_models` all go through it (return 1 = no default provider, 2 = no api key)
- The two token-limit vars are appended to the env word list as unquoted words that expand to nothing when
  unknown — safe only because `is_uint` guarantees they are digits-only (`# shellcheck disable=SC2086`)
- Config values stored in `cfg_<section>_<key>` shell variables, built by `cfg_var()`, retrieved via
  `get_cfg()`. **The join is escaped, because it is otherwise ambiguous**: section names and keys
  share the alphabet `[A-Za-z0-9_]`, so `[zai_api] key=` and `[zai] api_key=` both landed in
  `cfg_zai_api_key` and one silently overwrote the other. Every `_` inside a name is doubled, which
  makes the single `_` between them the only odd-length run of underscores at the boundary.
  Hyphens are rejected in section names precisely because shell variable names have no spare
  character, so escaping is the only way out;
  `config_set()` writes one back (awk, creates the section when missing). **Values reach awk
  through `ENVIRON`, never `-v`**: a `-v` assignment gets escape processing, so a value containing
  `\n` was written as a real newline and split the `key=value` line in two, leaving a malformed
  config and a credential truncated at the first backslash. `write_defaults` follows the same rule.
  Section and key stay `-v` — they are regex operands, already restricted by `valid_ident`
- **Sections starting with `_` are reserved** (`[_defaults]`, `[_sync]`, `[_statusline]`, `[_ram]`): parsed into `cfg_*` like
  any other but never added to `$PROVIDERS`, so they stay out of `ccs list` and `ccs use`. Adding a
  new settings section means picking a `_` name, nothing else
- All writes to `~/.claude/settings.json` go through `settings_prepare` / `settings_attach_hook` /
  `settings_detach_hooks`. Detach is **scoped by event name**, which is what lets `notify` own
  `Notification` (and clean up the `Stop` entry older versions left) and `sync` own `SessionStart`/`SessionEnd` without either clobbering the
  other. Both also share `$HOOKS_DIR`, so neither may `rm -rf` it — only its own scripts, then
  `rmdir` if empty
- All providers must expose an **Anthropic Messages API** compatible endpoint — except a
  `native=true` section, which is not an endpoint at all (see Native login above)
- **The official endpoint is read as no endpoint.** An empty `base_url` selects the Anthropic
  branch (`ANTHROPIC_API_KEY`, no `ANTHROPIC_BASE_URL`, no window sized), and `get_base_url`
  returns empty for `https://api.anthropic.com` too, with or without a trailing `/`. Writing the
  URL out — which the template now does for `[anthropic]` — used to flip an `sk-ant-` key into a
  Bearer token on the third-party branch. Every read of `base_url` goes through `get_base_url`
  (`resolve_provider`, `cmd_list`, doctor); everything else follows `ACTIVE_BASE_URL`. Tied to the
  URL, not the section name, like `native=true`. The template ships `model=opus`, Claude Code's
  alias for the latest Opus, passed through untouched in `ANTHROPIC_MODEL`
- **`[anthropic]` is API billing, `[claude]` is the subscription.** Claude Code prefers
  `ANTHROPIC_API_KEY` over the login whenever it is set, `-p` included, so people who picked
  `anthropic` for their subscription were billed per token. `cmd_use` prints a dim line saying so
  whenever `ACTIVE_BASE_URL` is empty (the same test `launch_resolved` uses), and dies on a model
  argument starting with `-`: `ccs use anthropic -p` used to persist `MODEL=-p`
- Third-party providers use `ANTHROPIC_AUTH_TOKEN` (not `ANTHROPIC_API_KEY`) to avoid the "Detected a custom API key" interactive prompt
- Section names must be `[a-zA-Z0-9_]` only (no hyphens — invalid in shell variable names)
- Color variables use `$(printf '\033[...]')` to store real escape bytes (not literal strings)
- All `printf` calls pass color variables via `%s`, never in the format string

## File structure

```
ccs                 # Main script — all logic here
config.template     # Default config with all providers
test.sh             # Integration test suite (run in CI, hermetic: stubs llm-models)
skills/claude-code-switch/SKILL.md
                    # Agent skill, installed with `npx skills add maxgfr/claude-code-switch`
.releaserc          # semantic-release config
.version-hook.sh    # Injects version into ccs during release
.github/workflows/  # test.yml — one CI workflow: test.sh + shellcheck (ubuntu + macos),
                    # the real systemd-inhibit job, then semantic-release behind
                    # `needs` so a red suite cannot publish
```

## Commands

`ccs use|list|status|config|launch|with|env|models|notify|statusline|pack|caffeine|relaunch|ram|resume|sync|doctor|reset|purge|help|version|completion`

Four short aliases are dispatched too — `ls`, `st`, `cfg`, `run` — and they are part of
`$CCS_COMMANDS`, both completion heredocs and `cmd_help()`. They existed undocumented in all
three for a long time because the test that was supposed to catch exactly that retyped the
command list out of the source instead of deriving it from `main()`; it now reads `main()`'s
own case labels, so an addition that is not documented fails the suite.

`ccs completion bash|zsh` prints a **static** script (heredocs in `completion_bash` /
`completion_zsh`). Commands and subcommands are spelled out from `$CCS_COMMANDS`; provider names
are read from the config file by the script itself with `$CCS_SECTION_SED`, so completing never
runs ccs. That sed excludes `_`-prefixed sections, which are offered only where a section is
expected (`config get|set`). Both scripts skip leading launch flags before reading the command
word. **When a command or subcommand is added, update both heredocs and `$CCS_COMMANDS`** — the
test drives the bash function directly and checks every command word of `main()`.

Plus four launch flags consumed in `main()` before the generic `-*` passthrough: `--caffeine[=mode]`,
`--no-caffeine`, `--relaunch`, `--no-relaunch`.

`ccs with <provider>[/<model>] [args…]` is a one-off launch: `launch_prepare` (sync + caffeine,
shared with `cmd_launch`) then `parse_config` + `validate_provider` + `resolve_provider` +
`launch_resolved` — never `write_active`/`write_defaults`. The split is at the **first** `/` so a
model id with slashes (`openrouter/anthropic/claude-sonnet-4`) survives; everything after the
first word goes to claude untouched. `launch_resolved` is the tail of every launch (native branch
included) and is the only place that execs claude with `ACTIVE_*`.

`ccs config` alone opens `$EDITOR`; `config get <section> <key>` prints one value (empty and exit 0
when unset), `config set <section> <key> [value]` writes one through `config_set` (creating the
section), reading the value from stdin when omitted — with `stty -echo` when stdin is a terminal,
so a key never lands in shell history. Names are validated with the parser's alphabet
(`valid_ident`). A key set this way is live at the next launch because `load_state` re-reads the
config.

## Keep awake (`ccs caffeine`)

- The whole feature is **one command prefix** spliced into the launch's `exec`, between the env words and
  `claude`. `exec` is what makes it correct: the assertion is scoped to the claude process, it is
  released on exit/crash/signal, and claude's exit status still reaches the shell (verified:
  `caffeinate -i sh -c 'exit 3'` → 3). The `exec` itself now lives in `launch_run`, the single
  choke point every launch goes through (see Relaunch below); with relaunch off it is a plain `exec`
- `CAFFEINE_CMD` is spliced **unquoted**, same trick as `$ctx_env $out_env`. That is only safe
  because every word in it is space-free by construction — `--why=ccs-session`, never
  `--why="ccs session"`. Any future flag with a spaced value would silently word-split; put it in
  the `--k=v` form or don't add it
- Resolution happens **before `load_state`** in `cmd_launch`, so `launch_vanilla` is caffeinated
  too: keeping the machine awake is about the machine, not about which model answers
- `caffeine_mode` calls `parse_config` itself. It has to: `load_state` returns early without ever
  parsing the config whenever `~/.claude-provider/active` exists, which would make a configured
  `caffeine=` read as empty. There is a test for exactly this
- **Never fatal, and never silently useless.** No `caffeinate` / `systemd-inhibit` /
  `gnome-session-inhibit`, or an OS ccs doesn't know (Git Bash reports `MINGW64_NT-*`, Cygwin
  `CYGWIN_NT-*`, BSD its own) → `warn` once and launch anyway. Same contract as `llm-models`
- **Present is not permitted, so the wrapper is probed.** It becomes the `exec`ed program, so one
  that exits on a refused lock takes claude down with it — and a headless or container Linux box
  refuses every time, which made `caffeine on` mean "claude never runs". `caffeine_resolve` runs
  `$CAFFEINE_CMD sleep 0` once and drops the wrapper if that fails. `sleep 0` rather than `true`:
  the wrapper execs what it is given and a trimmed PATH may carry no `true` binary, which would
  read as a refusal. Return codes are now three-valued — 0 resolved, 1 nothing installed, 2 the
  branch already explained itself (WSL, or a refusal) — so callers never print a second,
  contradictory warning. `ccs doctor` reuses the same function and so stops reporting `ok` for a
  wrapper that cannot work
- **A refusal mid-wait must not kill a pending relaunch.** `relaunch_wait` falls back to a plain
  `sleep`; under `set -e` the wrapper's non-zero status used to end ccs silently, hours in
- **WSL is special-cased** because it is the one platform that would look like it worked: `uname -s`
  says `Linux` and `systemd-inhibit` may well exist, but a Linux VM has no reach into the Windows
  host's power management, so the host sleeps regardless. Detected via `microsoft` in
  `/proc/sys/kernel/osrelease` (both WSL1 and WSL2 match) → warn, no wrapper. `CCS_OSRELEASE`
  overrides that path **for the test suite only**, so the branch is covered on macOS and ubuntu
  runners alike; nothing else should ever set it
- Native Windows is out of scope: `ccs` is POSIX sh and cannot run there. claudfeine keeps its
  PowerShell wrapper (`SetThreadExecutionState`) for that case
- Two modes because keeping the display lit all night is rarely wanted: `system` (default,
  `caffeinate -ims` / `--what=sleep`) and `display` (`-dims` / `--what=sleep:idle`)
- State is `[_defaults] caffeine=` — a single key, not a new `_` section, since it sits next to
  `auto_context` as another launch-shaping default. Absent key = off, so old configs need no
  migration. With `include_ccs=true` it travels through `sync_merge_ccs_config` like any other
  non-`[_sync]` key, which is intended
- **This is not another exception to the zero-interference principle**: it writes only to
  `~/.claude-provider/config` and never touches `~/.claude`
- `ccs env` cannot carry it — a sleep assertion is a process, not a variable. It prints a note on
  **stderr** so `eval "$(ccs env)"` keeps a clean stdout
- Ported from [claudfeine](https://github.com/maxgfr/claudfeine), which stays the standalone
  wrapper for people not using ccs. Windows is out of scope here (ccs is POSIX sh)
- `test.sh` stubs the tool under **both** `caffeinate` and `systemd-inhibit` so the same assertions
  run on the macOS and ubuntu runners, and shadows `uname` to reach the WSL, Windows-shell and
  unknown-OS branches. Because every flag is `-x` or `--k=v`, the stub's
  `while case $1 in -*) shift` loop lands exactly on `claude`
- The `gnome-session-inhibit` fallback needs `systemd-inhibit` genuinely absent from `PATH`, so its
  test rebuilds `PATH` from symlinks to the binaries ccs needs — the same trick as
  `[sync: git absent]`. Without it that branch would be code that runs nowhere
- A stub proves the flags ccs passes, not that systemd accepts them, so the **`keepawake` CI job**
  runs the real `systemd-inhibit` on ubuntu and requires the lock to exist while the wrapped
  process is alive (`sleep` without `idle` in system mode, `sleep:idle` in display mode) and to be
  gone afterwards. It probes the runner's own ability to inhibit first, so a runner limitation
  never reads as a ccs pass

## Relaunch after the usage limit (`ccs relaunch`)

- **`launch_run` is the choke point.** The four `exec … claude` sites (vanilla, native, third-party,
  Anthropic) call `launch_run env <words…> [wrapper] claude <args…>` instead. The leading `env`
  words are consumed first and applied to ccs's own environment — `-u NAME` → `unset`,
  `NAME=value` → `export "NAME=value"`, left to right, stopping at the first other word — so
  what remains, and what any wrapper sees, is `[wrapper] claude <args…>`. **No secret may ever sit
  in an argv**: `script(1)` and the `sh -c` it starts live as long as the session, and their argv
  is readable by every local user. An environment is readable only by its owner. Then off means
  `exec "$@"`; on, `relaunch_loop` runs the command as a child, and only returns (to the `exec`)
  when a tty is needed and `script(1)` is missing. The vars also stay set for the rest of ccs (the
  wait, its `$CAFFEINE_CMD sleep`, `date`, `awk`): nothing in ccs reads them, and those children
  inherit them in their environment only. The `--continue` insertion still finds the `claude`
  word. `test.sh` `[regression: no key in any argv]` has a fake claude scan `ps -A -ww -o args=`
  while it runs, on the pipe path, with relaunch off, and on the `script(1)` path by running ccs
  under an outer `script` (skipped, not failed, when that yields no tty)
- **Recordings live in `~/.claude-provider/tmp/`, named `<what>.<pid>`, and every launch sweeps the
  ones whose pid is gone.** A trap cannot be the guarantee: it does not run on `SIGKILL`, and it
  does not run while the shell is still waiting on the recorded pipeline — which is exactly when a
  session gets interrupted. Verified: two files survive a `kill -9` and the next launch removes
  them. A pid that answers "operation not permitted" belongs to another user and is left alone.
  The traps stay as a second line, but the sweep is the one with a test
- **Recording**: on a terminal, `script(1)` gives the TUI a real pty — positional form on
  Darwin/BSD, `-c "<string>"` on util-linux/busybox with `SHELL=/bin/sh` pinned and every word
  through `sh_quote`. On a pipe, stdout and stderr each go through their own `tee` (fd 3/4
  juggling) so `-p` consumers still see them apart. Claude's exit status comes back through a file
  named by `CCS_RELAUNCH_STATUS`, because neither wrapper is trusted to relay it, and the pipe-side
  subshell runs `set +e` or a non-zero claude leaves before writing it. The log is a temp file
  removed right after it is read
- **Detection** (`relaunch_detect`): last line matching `limit.*reset` after stripping CR and ANSI,
  then only the text **after the last "reset"** is parsed — a "3pm" in the conversation must not win.
  `limit.*reset` alone is not enough: "your GitHub API rate limit resets at 3pm" ends a perfectly
  successful session and used to buy a 22-hour wait and a second, unwanted session. The line must
  also carry the shape of a message about the user's own allowance (`hit your … limit`,
  `usage limit`, `limit reached`) and must not be the `approaching` warning, which is mid-session.
  Returns 1 = no limit message (exit with claude's status), 2 = message but no readable time (warn,
  then exit with the status). Clock `H[:MM]am|pm`, optional `Mon D` (weekly wording), optional
  `(Area/City)` zone
- **Date maths** (`relaunch_target`): BSD forms first — `date -r`, `date -j -f` — GNU `-d` second,
  because GNU `-d` on BSD would try to set the kernel DST flag. Seconds are pinned to `:00`: BSD
  `-j` fills any field absent from the format with the current time (found the hard way).
  `env ${tz:+"TZ=$tz"}` because `TZ=""` means UTC, not local. **A past time usually means the
  message was read late, not that the reset is far away**: the recording is always parsed after the
  session ended, so the user quitting after the printed reset is the ordinary case. A dated reset
  in the past now relaunches immediately — the old +1 year turned an hour of lateness into 365 days
  of waiting — unless the same date next year is within `RELAUNCH_WEEKLY_WINDOW` (8 days), which is
  what "resets Jan 2" means on December 31. The other way round, "resets Dec 31" read on January 1
  was last night: a date further out than that window is compared with the same one last year, and
  the nearer of the two is meant. An immediate relaunch that hits the limit again waits
  `RELAUNCH_RETRY_AFTER` (60 s) before the next one, so no reading of the date can loop on API
  calls. A clock-only reset still rolls to tomorrow, since "resets 1am" said at 11pm really is
  tomorrow, but only while the roll lands within `RELAUNCH_STALE_AFTER` (6 h); the window it belongs
  to is a few hours wide, so anything further out is a stale message and relaunches now. `CCS_RELAUNCH_NOW` freezes "now" **for the test suite only**, same
  contract as `CCS_OSRELEASE`
- **Wait** (`relaunch_wait`): 30 s chunks, each one `$CAFFEINE_CMD sleep N` — the wait is exactly
  when the machine must not sleep, so it is wrapped like claude is. Off, ccs warns that the wait
  sleeps with the machine
- **Relaunch args**: `--continue` is inserted right after the first `claude` word by rotating `"$@"`
  (`set -- "$@" "$w"`), skipped when `-c|--continue|-r|--resume` already follows `claude`. The
  original arguments are kept, so a `-p "task"` is re-sent into the continued conversation
- Interactive claude does **not** exit on the limit: the user quits, ccs sees the message in the
  recording. `-p` is fully automatic
- `test.sh` covers the tee path only (no tty on CI): a shim that hits the limit once, both wordings,
  the after-"reset" rule, no duplicate `--continue`, status passthrough, stream separation, and the
  caffeinated wait. The `script(1)` path was checked by hand on macOS by running ccs under an outer
  `script` (the shim saw a tty and `RESUMED:--continue` came back)
- **Not another exception to the zero-interference principle**: it writes `[_defaults] relaunch=`
  only, never `~/.claude`
- **Nested launches skip it.** `relaunch_mode` is what a launch does and returns `off` when
  `is_nested` and `RELAUNCH_OVERRIDE` is empty (`--relaunch` still wins); `relaunch_setting` is the
  flag-or-config value, and it is what `relaunch_line` (status) and `doctor_relaunch` show — status
  must not report a nested default as the user's config. The line adds a dim note when the two differ

## Nested mode (ccs run by an agent session: Claude Code, Codex, OpenCode)

- Each agent marks the environment of the commands it runs. An agent driving ccs fans out
  `ccs with <p>[/<model>] -p … --output-format json`, often in parallel, and three defaults that
  suit a person at a terminal stall it. `is_nested` is the single test, and it is a call to
  `nested_detect`: `CCS_NESTED=0|off|false|no` never, `1|on|true|yes` always (scripts, CI),
  otherwise nested when **any** marker below is non-empty and not `0`. Nothing is persisted; it is
  read from the environment at every call
- Markers, measured in the environment of the commands each agent runs (issue #24):

  | agent | markers ccs reads | also present, ignored |
  |---|---|---|
  | Claude Code 2.1.332 | `CLAUDECODE=1`, `AI_AGENT=claude-code_2-1-332_agent` | |
  | OpenCode 2.4.2 | `OPENCODE=1`, `AI_AGENT=opencode` | `AGENT=1`, `OPENCODE_SESSION_ID` |
  | Codex CLI 0.172.0 | `CODEX_THREAD_ID`, `CODEX_CI=1` (no `AI_AGENT`) | `CODEX_SESSION_ID` |

  `AI_AGENT` is the shared convention, so an agent ccs does not know by name still counts.
  **Never `AGENT`**: OpenCode sets it, but the name is far too common for "set" to mean an agent
  started us. **Never `CI`**: a plain CI job is not an agent session, and it would switch relaunch
  and auto sync off under every CI-driven launch. Scripts that want nested mode in CI say
  `CCS_NESTED=1`
- **`nested_detect` sets two globals** — `NESTED_AGENT` (`Claude Code`, `OpenCode`, `Codex`,
  `an agent (AI_AGENT=<value>)` or `CCS_NESTED=<value>`) and `NESTED_MARKER` (`CLAUDECODE is set`,
  `AI_AGENT=<value>`…) — without a subshell, so `doctor_nested` reads both. `nested_agent` prints
  the first, for `relaunch_line` (`nested under OpenCode`). A known `AI_AGENT` prefix
  (`claude-code`, `opencode`, `codex`) maps to the agent's name; the dedicated variables are
  checked first. The `AI_AGENT` value is only ever compared in a `case` and printed through `%s`,
  never evaluated
- **Fast 429s.** `launch_prepare` sets `NESTED_RETRIES=$NESTED_MAX_RETRIES` (3) unless the caller's
  `CLAUDE_CODE_MAX_RETRIES` is non-empty, and the four launch sites (vanilla, native, third-party,
  Anthropic) append `${NESTED_RETRIES:+"CLAUDE_CODE_MAX_RETRIES=$NESTED_RETRIES"}` to their env
  list, after every `-u` (env stops reading options at the first `NAME=value`). A `NAME=value`
  word, not a change to `launch_run`, so it works whether `launch_run` execs `env` or applies the
  list itself. Z.AI answers 429 for "model not in plan" (`1311`) and "no balance" (`1113`); Claude
  Code's default backoff makes those look hung for minutes, 3 retries fail in ~6 s with the
  message. **`CLAUDE_CODE_MAX_RETRIES` is not in `$CCS_SCRUB`** and must not be: the native and
  vanilla launches would then drop a caller's own value
- **No relaunch** unless `--relaunch` (see Relaunch). **No auto launch sync** (see Config sync).
  Caffeine is unchanged: it is about the machine
- **`ccs env` is unchanged.** It is not a launch, and an `eval "$(ccs env)"` done from an agent
  shell must not leave a retry count behind in it
- **Quiet by design.** No extra stderr line: the launch banner, already on stderr, gains `nested`
  in its parenthesis (`(131K context, nested)`, `(native login, nested)`) and that is all. An
  agent reads stdout; a person reading its stderr still sees why the defaults differ.
  `doctor_nested` prints one `ok` line, only when nested, naming the agent and the marker
  (`nested launch (Codex: CODEX_THREAD_ID is set)`); `relaunch_line` names the agent when it
  reports a configured relaunch that this launch skips
- `test.sh` unsets every marker (`CLAUDECODE`, `OPENCODE`, `CODEX_THREAD_ID`, `CODEX_CI`,
  `AI_AGENT`), `CCS_NESTED` and `CLAUDE_CODE_MAX_RETRIES` at the top — the suite is routinely run
  from inside an agent, which would otherwise turn relaunch and auto sync off under the tests that
  check them. The `[nested mode: …]` sections set them per command, check each marker alone, that
  `OPENCODE=0` / `CODEX_CI=0` / `AGENT=1` / `CI=true` are not nested, and that `CCS_NESTED=0`
  beats every marker at once

## Config sync (`ccs sync`)

- `SYNC_PATHS` at the top of `ccs` is the **allow-list** of what leaves `~/.claude`. It is an
  allow-list on purpose: a real `~/.claude` is gigabytes of `projects/`, `jobs/` and
  `file-history/`. Never invert it into a deny-list
- `SYNC_SKIP` carves Claude Code's own folders out of it: `skills/synced` (claude.ai skills,
  re-downloaded per machine) and `skills/.trash`. `sync_stage` drops them from the staging tree;
  `sync_apply` drops them from the incoming tree (an older ccs may have pushed them) and, on a
  mirror restore, moves the local ones aside before `rm -rf skills` and back afterwards. Without
  that a pull deleted them, and a push published ~10 MB of someone else's skills
- **`sync_held_paths` is what a restore leaves alone**: `$SYNC_SKIP`, plus every entry of an
  allow-listed directory that is a symlink to an existing target. Pushed by content (`tar -ch`),
  such a skill used to come back as a frozen copy on the very machine it was linked on — at
  every pull, so a SessionStart pull hook detached every linked skill from its checkout. A link
  whose target is gone is not held: on a new machine the copy is the point. A top-level path that is
  itself a link (`CLAUDE.md`, `settings.json` from a dotfiles checkout) is held the same way, and so is
  a link to a directory deeper in a skill. `sync_apply` removes
  held paths from the incoming tree in both modes (bsdtar also refuses to extract into a linked
  directory) and moves the local ones aside around a mirror's `rm -rf`
- **Never `git add -f`: ignored files are left out, named and held.** Plain `git add -A` hid them
  without a word and the next mirror pull deleted them; `-f` published the `.env` a skill ignores
  on purpose. `sync_stage` removes them from the staged tree itself (`SYNC_IGNORED`), so what is
  scanned for secrets is exactly what is committed, and `sync_held_paths` keeps them through a
  restore, like a nested `.git` and `node_modules`. When the remote deleted the skill they belong
  to, they stay in the snapshot. The
  staged tree holds only the `.gitignore` files of the skills, so `sync_ignored` adds the rest: the one
  of `~/.claude` and those of a repository around it (`sync_ignored_here`), and the rules of every
  checkout below, linked at any depth or made in place (`sync_ignored_in_checkouts`,
  `.git/info/exclude` and a local `core.excludesFile` are in none of the copied files). When a
  checkout ignores the linked directory itself, only the rules that match the directory are set aside
  (`sync_ignored_below`). The list comes from `git status --ignored=matching`, not `check-ignore
  --stdin`, which misses accented names that `tar` wrote decomposed on macOS, nor `ls-files --directory`,
  which lists a folder that only happens to hold nothing but ignored files: a pull then left out what
  another machine had put there, and the next push deleted it
- **An ignored entry of `SYNC_PATHS` is neither published nor deleted.** Global rules often list
  `CLAUDE.md`, and `~/.claude/.gitignore` can exclude a folder (`sync_ignored_whole`); leaving it out of the staged tree removed it from the remote, then from every other
  machine. `sync_keep_top_level` puts `HEAD`'s version back in the staged tree, and the push, `sync
  status` and `doctor` say why the file is not synced
- **The automatic paths print nothing, so they leave files**: `sync-left-out` (the last list),
  `sync-kept` (its top-level entries, above) and `sync-exposed` (ignored files that any commit of the
  remote holds; by name, against today's rules, since the file may be gone from
  here; `refs/ccs/searched` is how far the search went, and `ccs.searched` in the working copy's git
  config the rules it went with), read by `sync status` and `doctor`. `sync init` clears them
- **One snapshot directory per restore.** `sync_backup_claude` stamps to the second and used to
  reuse the directory for two restores in the same second; the second extraction met the first
  one's files and tar's failure ended ccs mid-restore under `set -e`. It now suffixes `-2`, `-3`…
- One engine for both backends, because **a gist is a git repository**. `kind=gist` stores a
  flattened tree (`/` → `%2F`, `%` → `%25`, encode `%` first / decode it last) because GitHub's
  gist UI hides subdirectories; `kind=repo` stores the real tree. `.ccs-sync` records the kind so
  `import` decodes without configuration
- **The manifest carries no timestamp on purpose.** It has to be byte-identical when nothing
  changed, or every push would produce a commit — once per launch under `sync auto on`
- Three transforms make a restored config actually work, all applied to the *staging tree*, never
  by walking `~/.claude`: `tar -ch` dereferences symlinks (`skills/` is routinely links into
  another checkout), `sync_rewrite_home` swaps `$HOME` for `__CCS_HOME__` and back, and
  `sync_strip_ccs_hooks` / `sync_reattach_ccs_hooks` keep machine-local hook paths out of the remote
- **Dereferencing brings the nested `.git` with it.** A skill directory that is a checkout, or a
  link into one, used to be recorded by `git add -A` as a `160000` gitlink holding no file content:
  the push said "Backed up", the remote held nothing, and a restore left the directory empty.
  `sync_copy_tree` drops nested `.git` entries from the copy at `-mindepth 2`, which is what keeps
  ccs's own working copy at `$SYNC_DIR/.git`. Files are the thing being backed up; the nested
  repository's history is not
- **Files are stored byte for byte.** Every git call in the working copy goes through `sync_git`
  (clones through `sync_git_clone`, which defers the checkout), and both pass
  `-c core.autocrlf=false -c core.safecrlf=false` and pin `.git/info/attributes` to
  `* -text -eol -filter -ident -working-tree-encoding`. Without that, a global `core.autocrlf=true`
  printed "CRLF will be replaced by LF" on push and turned LF into CRLF on restore, and a skill's
  own `.gitattributes` could do the same. Both live inside `.git`, so the published tree and its
  allow-list are unchanged, and the next call fixes a working copy made by an older ccs
- **One path may refuse to extract.** `sync_apply`'s additive branch extracts over what is already
  there, and bsdtar will not extract through a directory symlink. Under `set -e` that ended the
  `SYNC_PATHS` loop midway — every later path skipped, hooks never reattached, temp tree leaked —
  so the failure is now reported per path and the loop continues
- **`HEAD` is not what `~/.claude` holds.** A push that folds in another machine's commit leaves
  `HEAD` ahead of the local files; staging over it read the missing files as deletions and the next
  push published them. `refs/ccs/local` (the commit in step with `~/.claude`) is where
  `sync_rewind` goes before every `sync_stage`; `refs/ccs/pushed` (the last such commit on the
  remote) is where `sync_fetch_rebase` starts replaying. Both are set by `sync_mark` only, are never
  pushed, and may be absent (older working copy: `HEAD`, as before). `sync_restore` is the one way
  from `HEAD` to `~/.claude`, and in the auto path it comes *before* the push, so a failed push
  leaves nothing ahead
- **A commit that never reached the remote is made again, not pushed.** A first push that was refused
  left a commit with a `.env`; ignored since, that file still went out with the next push, one commit
  down. `sync_rewind` goes back to the last published commit (`sync_published`) and what is here now is
  staged over it. `refs/ccs/sent` tells a push that was refused from one whose answer was lost: made
  again, that one conflicted with itself. `sync_unwind` keeps those edits for a pull to merge
- **A new machine is not a newer version.** `sync_never_synced` (no `sync-state` here) stops the automatic
  paths, on an empty remote too: publishing a config for the first time is a decision. The first launch with `auto on` used to publish a
  bare `~/.claude` as the deletion of everything. The explicit `sync push` still replaces the remote.
  `sync_clone` drops `sync-state` for the same reason: a new clone is in step with nothing here
- **Linked paths and the ccs config can be older than `HEAD`**, since an automatic restore leaves them
  alone, and so can what an additive one spares. `refs/ccs/leftovers` is a tree of just those
  (`sync_remember_leftovers`), and `sync_drop_unedited` finds the ones that still match it. Where
  `HEAD` has another version the automatic paths take that; without it the next launch pushed the older
  version over the other machine's edit. Where `HEAD` has none, another machine deleted it: no push
  brings it back, an explicit one names it. A leftover that was edited leaves the tree. The first run
  after 1.17.2 builds it from `refs/ccs/held`, a tree of everything, minus what was never on the remote
- **The SessionStart hook runs `sync pull` with `CCS_SYNC_BATCH=1`, which means `sync_auto_once`.** A
  plain mirror there threw away every edit made since the last push. Decided in `cmd_sync_pull`,
  not in the generated script, so hooks installed by an older ccs are fixed too
- **A conflict on `sync pull` resolves to the remote.** `push` sends people to `pull` on a conflict,
  and `pull` used to refuse for the same reason. The local version is in the snapshot
- **One sync at a time** (`sync_lock`, `$SYNC_LOCK_DIR`, a directory with the owner's pid): staging
  while another process restores would publish the half-written state. The auto path skips when it
  is taken, the commands wait 30 s, a lock whose owner is dead is taken over. A pid is given to
  another process later, so the lock also holds the owner's start time (`sync_process_start`: `/proc`
  ticks on Linux, where the `lstart` of `ps` can move by a second; `ps` elsewhere). When in doubt the
  owner is alive: never take the lock of a running sync
- `sync_scan_secrets` gates every push (`--force` overrides). It reads every byte (`grep -a`, C locale): `-I`
  skipped a file with a key for one Latin-1 letter. It prints the file, the line and 12
  characters: its output reaches terminals and agents, so it must not repeat the secret. In the auto path it returns 3 and the
  launch continues
  - A false alarm ends in `--force`, a miss in a leak, so both have tests. `sync_drop_placeholders` reads
    the value only, never the path or the name: `examples/` and `EXAMPLE_API_KEY` can hold a real key.
    `sync_scan_assigned` prints the name alone. Split sample tokens in two in `test.sh`: GitHub refuses
    a push that holds one
- **A remote names paths, not just files.** In gist mode `%2F` decodes to `/`, so an entry called
  `..%2F..%2F.bashrc` used to walk out of the staging tree and write there — before `sync import`
  had even asked. `sync_path_is_contained` refuses any decoded name that is absolute or contains a
  `..` component, and `sync_materialize` applies it to every listed file
- **What cannot be read, copied or parsed stops the sync before anything is pruned, overwritten or
  pushed**, names the file and exits non-zero. A file missing from a staged tree is a deletion to
  publish, and one missing from a restored tree a deletion to make: `sync_copy_tree`, `sync_stage`
  (`sync_unread`, `sync_closed`), `sync_materialize` and `sync_backup_claude` all compare what they
  copied with what is there. Ignored files are exempt, since nothing is done to them. Check every step
  by hand: `set -e` is off in a function called under `||` or `if`, which is how the automatic paths
  call theirs
- **A preview works on a copy** (`sync_preview_only`): `push --dry-run` finished an interrupted
  restore over the edits made since. On such a restore it stops instead
- **`git ls-files` must be asked for real names.** `core.quotePath` is on by default, so a path
  with any non-ASCII byte comes back as `"skills/caf\303\251/SKILL.md"`. `cp` then missed a file
  that was really there, the pull dropped it and the next push deleted it from the remote as well.
  `core.quotePath=false` still quotes a tab, a quote or a backslash, so names are read with `-z`. A
  name with a newline is not published (`sync_drop_multiline`): every list has one path per line
- **`sync_add`, never a bare `git add -A`.** Global rules also apply to the names of the working copy,
  and `/*.md` matches each flattened file of a gist: skipped without a word, then deleted by the next
  pull. It adds what `sync_stage` left without the global rules, and stops if anything is missing
- Mirror is the default (`prune=true`); `--additive` / `prune=false` deletes nothing and overwrites no
  edit. `sync_spare_edits` takes from the incoming tree what was edited here since the last sync
  (`sync_compare`: `~/.claude`, `HEAD` and `refs/ccs/local`), and updates the rest: a machine with
  `prune=false` that never got an update would publish its old versions. Where both changed a file and
  git can merge them, `sync_mark_merges` moves `refs/ccs/local` and `refs/ccs/pushed` to a commit that
  has the version the edit started from, so that the next push merges. `sync_apply`
  is the **only** function that writes into `~/.claude`, and `sync_backup_claude` always runs first
- `sync_stage` returns 1 (not `die`) when `~/.claude` has nothing to back up, so `sync status`
  works on a fresh machine
- **The budget must not cost files.** `sync_apply` moves an allow-listed path away before extracting
  it, so a watchdog `TERM` landing in that window leaves `~/.claude` without it, on an ordinary
  launch, reported only as "config sync timed out". A step that fails puts everything back
  (`sync_undo`). The marker is written only when all that can fail before the first change is done:
  an earlier one made the next sync finish a restore that had not begun, over the edits made since.
  Before that it says `snapshot`, which only asks the watchdog to wait. `sync_apply` writes
  the commit it restores to `$SYNC_CRITICAL_FILE` for the duration of the rewrite and
  `sync_run_bounded` waits rather than kills while it exists, up to a ceiling twelve times the
  budget. A marker left by a run that was killed anyway makes the next sync finish that restore
  (`sync_recover`) before it stages anything. `sync import` writes one too, with `import` for a
  commit: there is nothing to finish from, so the files missing from `~/.claude` come back from the
  snapshot, its second line
- **A restore merges the `.gitignore` files that keep something here** (`sync_save_rules`,
  `sync_merge_rules`). A mirror pull put the remote's version back, without the `.env` rule added since:
  the next push published the file, or the next pull deleted it. Three-way with `git merge-file
  --union`, base `refs/ccs/pushed`, so a rule that another machine removed stays removed, and
  `sync_warn_unignored` names what it uncovers. An import has no common base
- **What the snapshot could not read stops the restore**: deleted, it would be nowhere. An ignored
  file is held instead (`SYNC_UNSAVED`)
- The marker of a restore also has its mode, whether the ccs config was to be merged and what
  `~/.claude` was in step with, lines 3 to 5: finished as a mirror, an additive pull deleted what it
  had been asked to keep
- **An edit made between a cut and the end of that restore is kept** (`sync_keep_since`). It is told
  from the restore's own work by the snapshot in the marker and by `HEAD`: a file that is in neither
  was written since, unless it is the beginning of `HEAD`'s version, which is how a cut leaves one
- **What a restore sets aside is in `~/.claude/.ccs-restore`, with its list.** Links, `.git` folders
  and ignored files used to wait in a `mktemp -d` that nothing knew about after a kill. The list is
  written before the first move and followed by the next `sync_apply`: the `.gitignore` that would
  put a `.env` on it again may be gone. In `~/.claude` because a rename within one file system
  cannot be cut in two
- **Nested launches skip the auto sync.** `sync_auto_launch` returns at once when `is_nested`:
  the session that started ccs synced at its own launch, and parallel children raced on one
  working copy — the timeout branch's `rm -f .git/index.lock` could remove a sibling's live lock.
  Explicit `ccs sync push|pull` are not launches and are unaffected; neither are the
  `SessionStart`/`SessionEnd` hooks, which run `ccs sync` commands, not launches
- `sync auto on` runs inside `sync_run_bounded` (background job + `kill -0` watchdog — macOS has no
  `timeout(1)`) and **must never be fatal**: `cmd_launch` calls it before anything provider-related
  and ignores every failure. The watchdog ticks every 0.1 s (`sleep 0.1` is not POSIX but GNU,
  BSD/macOS and busybox take it; a refusal falls back to 1 s), so a 50 ms sync costs the launch
  50 ms, not a full second
- `include_ccs=true` publishes `~/.claude-provider/config` with every `api_key=` blanked — a
  commented-out one too — and the `[_sync]` section stripped. On the way back, `sync_merge_ccs_config` writes an `api_key` only when
  the local one is empty — a pull must never cost a key. Its headers are read like `parse_config`'s, and
  a comment after one is dropped on push: ccs 1.17.2 and older took `[zai] # work` for no header on
  a pull, and gave its keys to the section above. `sync import --with-ccs` passes `foreign`:
  the `base_url` of a provider with a local key is then kept, or an imported config could have that
  key sent to an endpoint of its choosing. `sync_materialize` skips symlinks for the same reason
- `test.sh` runs the whole sync suite against a `git init --bare` repo over `file://`: no network,
  no real `gh` — the two `gh`-backed inits are covered by a stub that returns a local bare repo, so
  the flags ccs passes (`--private`, and never `--public`) are asserted along with the
  gh-absent and gh-failing branches. Both `--dry-run` previews and the diverged/unreachable remote
  paths are covered the same way. ccs writes its own git identity into the working copy (`sync_git_identity`), which is
  what makes it pass on a CI runner with no global git config
  - The random histories require every sync to succeed that nothing stands in the way of: they used to
    log a failure and go on, and passed with a `ccs` whose every push and pull failed. When one fails,
    the seed is in its name and the history below it. Do not widen `may_fail` to make a seed pass
  - `[sync: with ccs 1.17.2 on another machine]` takes that script from the git history and syncs with
    it in both directions, hence `fetch-depth: 0` in CI. A clone without it skips the section, CI fails

## Doctor (`ccs doctor`)

- **Read-only, one network call.** One `doctor_*` function per area, each printing `ok` / `warn` / `fail`
  lines through the three `doctor_ok|warn|fail` helpers; only `doctor_fail` flips `DOCTOR_FAILED`,
  and that is the sole source of the exit status. A missing optional tool is a `warn` that names
  what it switches off — the same contract as the runtime degradation
- Reuses the real helpers rather than re-deriving anything: `have_git`, `have_llm_models`,
  `caffeine_mode` + `caffeine_resolve`, `read_active` + `has_provider`, `load_sync_cfg`, and jq
  for the hook scan (`.hooks[][].hooks[].command` filtered on `$CCS_HOOK_MARKER`, each checked with
  `-x`). Invalid section headers are found with a grep on the file, because `parse_config` only
  reports them on stderr
- **The sync remote is probed, because "configured" is not "there".** Doctor used to print
  `ok sync remote: <url>` and `All good.` for a repository that did not exist, while every launch
  warned `config sync failed`. `doctor_sync_reach` runs one `git ls-remote` through
  `sync_run_bounded "$SYNC_TIMEOUT"` (the auto sync's watchdog), with `GIT_TERMINAL_PROMPT=0`,
  `ssh -o BatchMode=yes` and stdin on `/dev/null`, so it can neither hang nor prompt. The watchdog
  discards the job's output, so `doctor_sync_probe` writes stderr to a temp file, under `LC_ALL=C`
  because git translates its messages. Three outcomes: "not found / does not appear to be a git
  repository" is a `fail` with the three fixes (create, `config set _sync remote`, `sync off`);
  a credential refusal is a `fail` pointing at `gh auth login`; anything else — DNS, refused
  connection, the budget running out — is a `warn` that says *could not reach*, never that the
  repository is missing. Skipped when git is absent. The launch warning now points at
  `ccs doctor` first
- `doctor_nested` adds one `ok` line when `is_nested` (why, retry count, what is skipped) and
  prints nothing otherwise
- `test.sh` covers it with the existing stubs plus a rebuilt bare `PATH` (same trick as
  `[sync: git absent]`) to reach every warn, and a hand-written `settings.json` for the orphan-hook
  and invalid-JSON fails

## Notifications (`ccs notify`)

- **It follows the official model** (code.claude.com/docs/en/terminal-config, settings
  `preferredNotifChannel`, hooks `Notification`). Claude Code's own channel, `auto` by default,
  already posts a desktop notification in Ghostty, Kitty and iTerm2 when the user seems away, and
  `agent_completed` only fires with the agent view open. `notify on` therefore **never writes
  `preferredNotifChannel`**: one `Notification` hook fills the gap in the terminals Claude Code
  does not notify in, and nothing else
- `notify on [terminal]` generates one POSIX sh script, `~/.claude-provider/hooks/notify.sh`
  (heredoc in `write_hook_script`), and attaches it to `Notification` through the shared
  `settings_*` helpers. `CCS_NOTIFY_METHOD` on its third line is the pinned terminal, which is what
  `notify status` reads
- **No `Stop` hook.** One per turn rang while the user was watching; a finished task reaches them
  through `idle_prompt` (~60 s, only when away), like the native behaviour
- The hook notifies only for what waits on the user: `permission_prompt`, `idle_prompt`,
  `elicitation_dialog`, `elicitation_url_dialog`, `agent_needs_input`, `quota_auto_resume_stale`,
  `quota_auto_resume_disabled`. Everything else exits 0 with no output. The body is `.message`
  (fixed label per type as fallback) with every control byte stripped — it lands inside an escape
  sequence — and `;` → `,` for OSC 777, whose fields are `;`-separated
- Detection (at hook runtime, `auto`) reads variables that survive tmux, where `TERM_PROGRAM` is
  `tmux`: `GHOSTTY_RESOURCES_DIR`, `KITTY_WINDOW_ID`, `LC_TERMINAL=iTerm2`, `WEZTERM_PANE`,
  `WT_SESSION`. Ghostty/Kitty/iTerm2 → **bare BEL only** (Claude Code posts the banner natively, the bell gives the dock badge); WezTerm, Windows Terminal → OSC 9;
  Warp → OSC 777; else Darwin + `osascript`, Linux + `notify-send` with a display, else BEL. Every
  emitted sequence ends with a bare BEL. All of it is on the `terminalSequence` allow-list —
  WezTerm is OSC 9 there, not 777
- `osascript` gets title and body as **argv** (`on run argv`), never spliced into the script: the
  body comes from `.message` and used to be an AppleScript injection
- `CCS_NOTIFY_TEST=1` makes the native terminals emit their sequence anyway (and adds `method` to
  the JSON), so `notify test` checks the terminal's own permissions. Claude Code never sets it
- **Migration** (`notify_cleanup_legacy`, run by both `on` and `off`): older versions installed a
  `Stop` hook, `notify-emit.sh` / `notify-stop.sh` / `notify-attention.sh`, and forced the channel
  to `notifications_disabled`, saving the old value in `~/.claude-provider/notify-state`. The
  cleanup detaches marker entries from `Stop` and `Notification`, removes the three scripts, and
  restores `PREV_CHANNEL` **only while the channel still reads `notifications_disabled`** — a
  value the user set since is theirs. Then the state file goes
- Install-time advice: iTerm2's two alert settings, a tmux without `allow-passthrough on|all`
  (`notify_tmux_check`, also in `status` and `test`), and a channel the user set to
  `notifications_disabled` themselves (warned, never changed)
- Idempotent merge: entries whose command contains `/.claude-provider/hooks/` (`$CCS_HOOK_MARKER`)
  are replaced, never duplicated; user's other settings are preserved
- `test.sh` runs the hook with every terminal variable `env -u`'d and an `osascript` /
  `notify-send` shim that journals its argv, so the macOS runner never shows anything; `uname` is
  shadowed to reach both desktop fallbacks on either runner

## Status line (`ccs statusline`)

- **The refresh is what costs, not ccs.** Claude Code runs the command at every message and mode
  change, and cancels it when the next one comes, so `on` generates a standalone
  `~/.claude-provider/hooks/statusline.sh` (heredoc in `statusline_script`): a refresh never parses
  `ccs`. The layout of `[_statusline]` is baked into its first lines, which is why a config change
  needs another `on`; `statusline_fresh` compares the installed file with what would be generated,
  and `doctor` / `status` say when they differ. Written next to itself and renamed: a shell reads
  its script as it runs it
- **Budget: every process under 10 MB, a refresh under ~60 ms, no runtime.** One `jq` does the sums
  and the rendering; `sh` finds the three fields it needs before that with parameter expansions (jq
  only for an escaped or indented value); then `date`, `dd`, `awk`, `mv`. Measure before adding a fork
- **`refreshInterval` is never set**, and a value already in stdin is never taken from the
  transcript. Format: code.claude.com/docs/en/statusline. Any field can be absent or `null`; one of
  the wrong type counts as absent
- **git**: `--no-optional-locks` and `diff.autoRefreshIndex=false` (a refresh must never hold
  `index.lock` while the agent commits, and `git diff` rewrites the index whatever the first says),
  no untracked files, no submodules, `core.fsmonitor=false` (a repository names that command) and
  `GIT_NO_LAZY_FETCH` (no network). The commands run side by side, at most every 5 s, and what
  they said is kept with the directory in the session's state file
- **State**: `~/.claude-provider/statusline/<session id>`, 600, five lines — version, `<offset> <cut>
  <mark>`, sums (JSON), `<epoch> <directory>`, git. Always written whole, temp + `mv`: position and
  sums can only change together, so a killed refresh changes nothing and an older state that comes
  back is only read forward again. A new session removes the files not touched for a week
- **Transcript**: `dd` from the 4 KB block before the offset, 768 KB at a time, at most 14 of them
  (~0.3 s, under Claude Code's own debounce); `awk` holds one line, never more than a window. It
  is a sieve: lines that may be a message go to `jq`, which decides on `type`, `isSidechain` and
  `model` (`<synthetic>` errors do not count); of user lines only the timestamp goes. `mark` is a
  checksum of the 40 bytes before the offset: a truncated or replaced file does not match, and is
  read from 0. A line longer than a window is stepped over with `cut=1`: no answer is that long. An
  unfinished last line is left for the next refresh; the `\001` printed after `dd` is what tells it
  from a finished one
- **A message is written on several lines** with the same id and growing or repeated counts:
  `message` keeps the last id and counts, and adds the difference
- **Speed** is output tokens over the time from the last user line (prompt or tool result) before a
  message, or the end of the message before, to its last line; main conversation on both sides.
  Never `cost.total_api_duration_ms`, which includes subagents. Over an hour is ignored
- `text` strips C0, DEL, C1 (as UTF-8 too), bidi and line separators from everything that comes
  from outside. git allows C1 in a branch name. Add a segment through `text`
- **The `provider` segment reads `CCS_PROVIDER`**, exported by the two provider launches and by
  `ccs env`: a section name, never a URL or a key. The native login sets nothing, so it is in
  `$CCS_SCRUB` and the segment stays empty
- **`off` restores `previous` only while `statusLine` still runs our script.** `sync` treats it like
  the hooks: `statusline_strip` publishes what `off` would leave, so a status line of the user's own
  keeps travelling; `statusline_reattach` puts ours back only when the restore left exactly that —
  anything else was chosen elsewhere and stays
- **`statusline segments add|remove|set`** changes `[_statusline]` and, when our line is the one
  installed, runs `statusline_on` again, so that config and script cannot drift. Names are checked
  before anything is written; `set` also repairs a line the config had wrong
- Adding a segment: `$STATUSLINE_SEGMENTS`, `statusline_about`, a branch of `segment` in the jq program, the table of
  the README, `cmd_help()`. No single quote inside the jq and awk programs, comments included
- `test.sh`: `sl` renders an input, and `sl_end` fails a section if anything reached stderr

## Memory of the sessions (`ccs ram`)

- **Read-only, for good**: no signal, no option to send one, nothing written. **Command lines are
  never asked from `ps`** (`comm`, not `args`), nor printed: they can hold a token. The `.key` files
  beside the session files hold one too, and are never opened
- `sessions_snapshot` prints the machine as tagged lines (one `ps`, the session files, on Linux the
  start ticks and folders of `/proc`, else one `lsof`), `$SESSIONS_JQ` turns them into `procs`,
  `folders` and `open`. **A session is open when the pid of its file is alive and started when the
  file says** (`procStart`: `ps -o lstart` in UTC on macOS, field 22 of `/proc/<pid>/stat` on Linux):
  a killed session leaves its file, and pids are reused. `pidDomain` from another machine or
  container makes it `null`, neither open nor dead
- A process named `claude` without a file is listed too, unless a `claude` is above it. Children are
  summed up to the nearest listed process, so a nested session is counted once
- `CCS_MEMINFO` stands in for `/proc/meminfo` in the suite, `ps` and `sysctl` are stubs

## Sessions that were cut off (`ccs resume`)

- **Never a guess.** `resume_scan` gives `running`, `ended`, `interrupted` or `unknown` with a `why`;
  a case that was not checked against the real program is `unknown`. What was observed with Claude
  Code 2.1.300 and 2.1.357: every exit it handles (`/exit`, Ctrl-C twice, SIGTERM, SIGHUP, the end
  of a `-p` run, `/clear` for the session it leaves) appends `cost-state` after the last message;
  SIGKILL cannot. 2.1.200 has no such line, hence `SESSIONS_SINCE`. The line can go away as it came: above
  `SESSIONS_CHECKED`, its absence means something only when a closed session of that version or a
  later one, same entrypoint, is among the transcripts read. The next `claude` to start
  deletes the session files of dead processes, so the file alone is not enough
- `cost-state` after a turn that is still open (last message: a prompt, a tool result, or an
  answer that called a tool) is listed too: a shutdown sends SIGTERM. Idle, it cannot be told from a
  closed terminal, and is not listed. `[Request interrupted by user]` closes a turn
- Entrypoints other than `cli` and `sdk-cli`, and sessions with a folder in `~/.claude/jobs`
  (background, `claude agents` manages them), are `unknown` unless their process is known to be gone
- **Transcripts are never read whole**: `resume_tails` runs one `tail -c` for all, `grep` keeps the
  few line types that matter, `jq` parses those. 64 KB, then 4 MB for the ones without a message.
  400 sessions, one of 210 MB: 1.3 s, no process above 10 MB
- **Sub-agents** (`resume_agents`): `finished` in `agent-*.meta.json` when there is one, else the last
  message of the agent. A notice (`<task-id>` with a `<status>`) or a tool result in the session
  later than that message means an earlier run left it behind. When the part of the transcript that
  was read starts after the agent stopped, or the agent was started by another agent, nothing proves
  it: `subagents_exact` is false and the text says `at least`
- The folder is the `cwd` that gives the name of the project directory: a session changes folder
- `resume-list` holds the ids behind the numbers last shown (mode 600), so that `ccs resume 2` opens
  what the user read, not what is second by now. It goes through `cmd_launch`

## Packs (`ccs pack`)

- **`$PACKS` is the whole catalogue**: one JSON object read by jq with `--argjson`. Per pack:
  `about`, `set` (`[path, value]` pairs), `add` (`[path, [items]]` appended to an array),
  `hook` (a tool matcher; the script is generated by `write_pack_hook`), `event` (that hook's
  event, `PreToolUse` when absent; `cmd_purge` lists the events it detaches), `needs`
  (packs turned on with it). `$PACK_NAMES` is the order, dependencies first. Adding a pack is adding
  an entry, a name, a README section — and `case` lines in `pack_on_one` only for its notes
- **No path in two packs.** `off` of one would restore a value the other still wants. `privacy`
  owns what goes to Anthropic, `no-trace` what goes to git/GitHub, so `attribution.sessionUrl` is
  `no-trace`'s. `guard` adds to `permissions.deny`, `bypass` sets `permissions.defaultMode`:
  same parent, different paths, and `prune` only drops a parent once it is empty. Both also
  `add` to `permissions.deny`: allowed, because `add` records and removes item by item
- **`needs` is a default, not a lock.** `off guard` used to die while `autonomous` or `bypass` was on, one
  name at a time, and the way out it gave turned off what the user wanted to keep. Asked for by name,
  it is done, with one `warn` that names `pack_dependents`. The first `on` of a pack turns its needs on;
  applying it again does not, or the `pack on` that doctor suggests would undo that choice
- **Two packs share a container** (`permissions.deny`), and whichever goes last removes it.
  `had` / `keep` of the entry that goes are handed to those that stay (`inherit` in `$JQ_PACK_KEEP`);
  `[pack off in any order]` checks it
- **`$PACK_EXPLICIT` is what `on all` skips.** `bypass` turns every permission prompt off
  (`permissions.defaultMode=bypassPermissions`, `skipDangerousModePermissionPrompt=true`, both
  checked against the binary) and denies `AskUserQuestion`, the multiple-choice prompt no
  permission mode covers, and `EnterPlanMode`, after which a session waits for a plan to be approved
  (the plan mode of Shift+Tab does not need that tool), so it has to be named. `pack_expand` drops those names on the
  `forward` order only: `off all` still reverts them. Like `autonomous`, it `needs` guard
- **`bypassPermissions` still prompts for an `rm` on a "critical path"** and for a command it cannot
  parse. Neither an allow rule nor a `PreToolUse` `allow` answers that; a `PermissionRequest` hook
  does. `CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS` would, but it is ignored in a settings
  `env` block and next to any Read/Edit/Bash deny rule, which is what `guard` adds. The hook stays
  silent out of `bypassPermissions`, and when `pack-guard.sh` is missing while guard is on: that is an
  accident. Guard turned off is a choice, so the script is then written without that check
  (`pack_refresh_dependents` rewrites it each time guard goes on or off). So whatever `guard` lets
  through is no longer asked about: its `check_rm` has to cover what that prompt did
- **An upgrade does not rewrite the scripts.** `pack_hook_fresh` compares them with what this ccs
  writes; `pack status` and doctor say so, and `pack on` of a pack rewrites those it needs too
- **The first `on` of an item records it, later ones do not.** An item that a newer ccs added to a pack
  already on is recorded by the next `on`; it used to be written without a trace, and `off` left it. `packs-state.json` holds, per pack, `set:
  [{path, value, had, prev, keep}]` and `add: [{path, items, had, keep}]` — `items` only the ones ccs actually
  added, so a deny rule the user already had is never removed. `had` tells "absent" from
  "explicitly null", so `off` deletes rather than writing `null`, then `prune`s the parents it
  emptied, down to `keep` — the levels that existed before, so an empty `"deny": []` or `"env": {}`
  of the user's comes back. Absent `keep` / `had` (state from an older ccs): the old behaviour
- **`off` restores only what still reads ccs's value**, the `PREV_CHANNEL` rule of notify
- **Names are validated in the main shell** (`pack_validate`) before `$(pack_expand …)`: a `die`
  inside command substitution only ends the subshell, which used to let `pack on privacy bogus`
  print success having done nothing. Nothing is written when one name is wrong
- **Every write to `settings.json` or the config goes through `replace_file`**: it follows symlinks
  (a plain `mv` replaced a dotfiles link with a copy), keeps the mode, and renames a complete file
  over the old one. `settings_blank` makes an empty file read as `{}`: `jq empty` accepts it, and
  every program run on it then wrote nothing while reporting success
- **`JQ_UNHOOK` removes hooks, not entries**: a user's own hook next to ours in one entry stays
- `settings_attach_hook` takes an optional matcher (third argument); empty keeps the old shape
- **Hooks exit 2 with the reason on stderr**, which blocks the tool call in every permission mode
  — verified live with `claude -p --permission-mode bypassPermissions`, as were the deny rules.
  They need no jq at runtime (raw JSON fallback), and run `set -u` without `-e` so a failing
  probe never reads as a refusal
- **guard and no-trace share `write_command_walker`.** `split_commands` (awk) cuts a command line as a shell
  does: quotes, `$(…)`, `${…}`, heredocs, comments, redirections. One simple command per line, words
  separated by `\036`; `walk` unwraps `sudo`, `env`, `xargs`, `sh -c`, `eval`, `ssh` and calls
  `judge_command`. Cutting at every `|` or `;`, quotes or not, made `grep 'a|env'` an `env`: of 440 commands
  refused in real sessions, 327 were text, a listing or a project file. A command whose quotes do not
  close, or a machine without awk or jq, gets `split_flat`, the old way: refuse too much, not too little.
  `text` and `line` are locals of `walk`, seen by what it calls: do not reuse the names in a hook.
  Check with dash, and with mawk and gawk as well as the awk of macOS
- **Naming a store is not reading it** (`check_store`): the programs that show no content are listed, stores
  count in a home directory only, and a redirection into one is refused whatever the program. Each case
  allowed in `[guard hook]` has its refused counterpart below it: add both
- **Both hooks match `Monitor` too**: it runs a shell, and `bypass` says yes to it. `check_rm` resolves each target with `full_path`, from the `cwd` of the hook input
  and the `cd`s before it. It is a guard rail, not a sandbox, and the README says so
- **no-trace only looks at what publishes** (`git commit|tag|notes|merge`, `gh|glab
  pr|issue|release` with a verb that writes, `api` with a field or a method, any `mcp__*` tool), and leaves
  out the words of `grep` and the like, so a search next to a commit still runs. It
  reads `-F` / `--file` / `--body-file` files too
- **Not `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`** in `privacy`: it also disables the
  auto-updater
- **`purge` keeps pack settings** (they reference nothing in `~/.claude-provider/`) and detaches
  `PreToolUse` and `PermissionRequest` ccs hooks with the others, since their scripts go with the directory
- `doctor_packs`: ok line with the packs on, a warn per pack that drifted, and a warn for
  `bypassPermissions` without `guard`
- Every setting name was checked against the `claude` binary (`grep -a`); the training opt-out is
  account-level and only pointed at (`$PRIVACY_TRAINING_URL`)
- `test.sh` drives both hooks directly with JSON on stdin — refused and allowed commands side by
  side — plus a jq-less `PATH` built from links (macOS ships `/usr/bin/jq`)

## Context window (`ccs models`)

- Claude Code assumes a 200k window for any model it doesn't ship in its own table. `ccs` sets
  `CLAUDE_CODE_MAX_CONTEXT_TOKENS` (and `CLAUDE_CODE_MAX_OUTPUT_TOKENS`) to the model's real limits,
  which both sizes auto-compact and silences the "not a model this version recognizes" warning
- Claude Code only honours `CLAUDE_CODE_MAX_CONTEXT_TOKENS` for model ids that do **not** start with
  `claude-`, so `ccs` sets it in the third-party branch only and `-u`-scrubs it in the native one.
  It is a single global value — sized from the main model, not per tier
- Values are plain integers. `200k` parses as `200`, so `is_uint` rejects anything non-numeric
- Metadata comes from `llm-models` (github.com/maxgfr/llm-models), a `depends_on` in the Homebrew
  formula. The script still degrades gracefully when it is absent (manual installs, broken PATH) →
  no window set, `ccs` behaves exactly as before. Do not make it fatal. `llm_lookup` prefers
  `llm-models resolve --endpoint <base_url> --field …` (>= 1.3, endpoint-scoped so a reseller entry
  can't win) and falls back to `info --json` + awk for older versions
- Answers are cached in `~/.claude-provider/models-cache` (`provider model ctx out epoch id`, one
  line each, 7-day TTL, `-` for unknown fields). A stale entry is still used when a lookup fails.
  `ccs purge` removes it with the rest of the dir; `ccs reset` deliberately does not. An auto pick
  is three lines in the same format, `model` being `auto#opus` / `auto#sonnet` / `auto#haiku` (or
  `auto:<filter>#…`), field 6 the full catalogue id (`zai/glm-5.3`)
- Resolution order in `load_limits`: `auto_context=false` → `context_tokens=`/`max_output_tokens=`
  in the provider section → fresh cache → llm-models → stale cache → unknown (env var not set)
- `test.sh` shadows `llm-models` with a stub on `PATH` for the whole suite (`FAKE_LLM_MODELS` holds
  the `resolve` answer, unset means no match; `FAKE_LLM_LATEST` the `latest` answer, defaulting to
  the tiers zai used to pin so the template's `model=auto` resolves everywhere; `FAKE_LLM_OLD`
  fakes a < 1.4 install; `FAKE_LLM_CALLS` journals every call) so CI never touches the network
- **Do not reach for `modelOverrides` to silence the leftover
  `[claude-code:unrecognized_model]` diagnostic.** Its schema is `Record<string,string>` mapping an
  Anthropic model id to a provider-specific one, so an entry makes Claude Code resolve the model to
  a `claude-*` id — which makes it *ignore* `CLAUDE_CODE_MAX_CONTEXT_TOKENS` and adopt that
  Anthropic model's window instead. It also lives in `~/.claude/settings.json`, off-limits outside
  `ccs notify`. Verified live: the context warning goes away, that one diagnostic line stays

## Automatic model choice (`model=auto`)

- **The spec is persisted, never the pick.** `cmd_use` writes `auto[:filter]` into `active` and
  `[_defaults] model=`; `load_state` hands it back to `resolve_provider` and the pick is made again
  at every launch. Persisting the pick would freeze a snapshot, which is the thing auto exists to
  avoid
- **`resolve_provider` is the single resolver.** Every path that turns a section into `ACTIVE_*`
  (`use`, `with`, `load_state` for launch/env/status/models) goes through it, so nobody else ever
  sees a literal `auto`. `ACTIVE_AUTO` holds the spec when the main model was auto, else empty
- **`latest` replaces `resolve` for the whole tier set.** One subprocess answers opus, sonnet and
  haiku with their windows; `load_limits` short-circuits on the `AUTO_*` slots before the cache
  chain, so the main model never reaches `llm_lookup` and `ccs models` shows the opus/haiku rows
  without a call. The window is the sonnet line's — the main model
- **The API id is the catalogue id minus its first segment** (`${id#*/}`), not its last:
  `openrouter/anthropic/claude-sonnet-5` must launch as `anthropic/claude-sonnet-5`
- **Explicit tiers win.** `opus_model=` / `haiku_model=` in the section override their auto pick;
  the main model is always the sonnet pick
- **Three cache lines per spec, `<spec>#<tier>`**, through the unchanged `cache_lookup` /
  `cache_store`. Freshness is the sonnet line's age against `MODELS_CACHE_AUTO_TTL` (24 h): a model
  choice should follow a release faster than a context window. Opus/haiku fall back on the sonnet
  line. The filter may not contain whitespace — it is a field in a space-split line — so
  `resolve_provider` dies on one. Note that `cache_lookup` passes the key through `awk -v`, which
  does escape processing: fine for `#` and `:`, as it already was for model ids
- **Stale is used with a warning; nothing cached dies.** `resolve_auto_models` never lets a launch
  go out with an empty `ANTHROPIC_MODEL`. The die is explicit because `resolve_provider` runs under
  `||` / `if` where `set -e` is off — same reason as its `|| exit 1`. The two messages name the
  version needed (llm-models >= 1.4) and the manual alternative (`ccs use <p> <model>`)
- **The launch does not probe.** It calls `latest` and treats a failure as "no answer", one
  subprocess. `ccs doctor` alone probes, offline, by grepping `latest` out of the command list of
  `llm-models --help` — **not** `llm-models latest --help`: Commander answers that with the global
  help and exit 0 on 1.3.1, which made doctor report `ok` against the very version it was meant
  to catch. It lives in `doctor_config` because the config has to be parsed first
- **No `base_url` means nothing pinned.** `[anthropic] model=auto` (opt-in; the template ships `opus`) sets `ACTIVE_MODEL=""` with no
  lookup; `launch_resolved` has `-u ANTHROPIC_MODEL` at the head of the Anthropic `env` list and
  passes `${ACTIVE_MODEL:+"ANTHROPIC_MODEL=$ACTIVE_MODEL"}` (the `${tz:+"TZ=$tz"}` idiom), so the
  variable is absent rather than empty; `cmd_env` prints `unset`. The third-party branch never
  sees an empty model: `resolve_auto_models` dies first
- **`cmd_list` reads the cache only.** It walks every provider, and N subprocesses is what the
  launch-path rule forbids: `auto → <pick>`, `auto (not resolved yet)`, or `auto (claude's default)`
- **`AUTO_REFRESH` is set before `load_state`** in `cmd_models refresh`: the resolution runs
  inside `load_state`, so a flag set afterwards would refresh nothing
- **A bare `models refresh` re-picks every auto section, not only the active one.** `ccs with
  <provider>` reads its pick from the same cache, and refreshing the active provider alone left a
  rejected pick in place for up to 24 h — even for the active provider's own section when the
  active state is pinned to something else (issue #22). After the active table, cmd_models calls
  `models_refresh_auto`, which walks `$PROVIDERS` and skips native sections, sections with no
  `base_url` (Anthropic auto pins nothing), **sections with no `api_key`** (resolve_provider
  refuses them before resolving, so their pick is never used, and the template ships five keyless
  auto sections — five calls for providers nobody launches), and the `(provider, spec)` pair the
  active refresh just asked for. One `latest` call per provider left. The active part no longer
  dies on an unusable default in refresh mode: the loop is still worth running
- **Each provider of that loop resolves in a `$(…)` subshell with `die` redefined as `warn` +
  `exit 1`.** `resolve_provider` fills the global `ACTIVE_*`/`AUTO_*` slots and dies when nothing
  is cached and llm-models has no answer; neither may reach the caller or end the loop. A
  provider kept on its stale pick already got `resolve_auto_models`' warning, so the loop prints a
  `Re-picked <p> / <model_label>` line only when `AUTO_SOURCE` is `llm-models`
- **`models refresh <provider>` is the section, not the active state** — what `ccs with
  <provider>` launches — whether or not it is the active one: `parse_config` +
  `validate_provider` + `validate_api_key` + `resolve_provider`, then the same table
  (`models_table`) a bare refresh prints for the active provider. A pinned section gets its window
  refreshed, which is all a refresh means for a pinned model; a native one prints the native note
- **A relaunch reuses the pick.** `relaunch_loop` re-executes the same argv hours later; the model
  resolved at the start is what `--continue` gets, which is also the only thing that makes sense
  mid-conversation
- `auto_context=false` switches the window off, not the pick: `resolve_provider` runs before
  `load_limits` looks at it
- Old `active` files cannot carry `auto` (it did not exist), but a hand-edited one whose provider
  vanished from the config is refused in `load_state`'s legacy branch rather than launched as
  `ANTHROPIC_MODEL=auto`
- Ordering of `ccs use` output: the pick is shown as `auto → <main> (opus <o>, haiku <h>)` by
  `model_label`, shared with `status`, the launch line (`short` form) and `doctor`

## Adding a new provider

1. Add `[provider_name]` section to `config.template` with `base_url`, `api_key`, `model` —
   `model=auto` when llm-models knows the endpoint (check with `llm-models latest --endpoint <url>`),
   an explicit id otherwise. Multi-vendor catalogues stay explicit; `auto:<filter>` is available
2. Add the same section to the inline fallback config in `require_config()` inside `ccs`
   (the two must stay byte-compatible — the inline heredoc is the manual-install path; a test
   diffs them, comments aside)
3. Update README.md providers table
4. The provider **must** support the Anthropic Messages API format

## Agent skill (`skills/claude-code-switch/`)

- Layout `skills/<name>/SKILL.md`, the one `npx skills add` discovers (same as maxgfr/scopelet).
  `npx skills add . --list` from the repo root lists it without installing anything
- **It does not restate the command list.** `ccs help` matches the installed version; a copy in
  the skill would drift. The skill holds what an agent cannot infer from the help: commands that
  block its own session (bare `ccs` / `launch` / `with` without `-p`, `ccs config` alone), key
  handling (stdin or the user's own terminal, never argv), the subscription vs API-billing trap,
  which commands need the user's go-ahead, and how to respond to a `guard` / `no-trace` refusal
- **Its fan-out recipe uses no arrays**, on purpose: an agent's shell may be zsh, where arrays
  start at 1, and two sessions out of two indexed from 0 and sent one call with an empty prompt
  (#20). A `for` over quoted words, one output file per call, `wait`, then jq on each file runs
  the same in sh, bash and zsh. Keep it that way when touching it
- `test.sh` `[agent skill]` checks the frontmatter (name = directory, description ≤ 1024
  chars, the Agent Skills limit), that the skill names every state-changing command and every
  pack in `$PACK_NAMES` (read from `ccs`, so a new pack fails until the skill covers it), and
  that what it tells agents to rely on holds (a key piped on stdin is stored, `status` masks it)
- Not shipped by the Homebrew formula and not versioned by `.version-hook.sh`: `npx skills
  update` follows the folder's content hash

## Release process

Automated via semantic-release on push to `main`, as the last job of the CI workflow:
1. `test` (both runners) and `keepawake` pass — `needs` makes this a gate, not a hope
2. Conventional commit → version bump
3. `.version-hook.sh` injects version into `ccs`
4. GitHub release created
5. `homebrew-tap` daily cron auto-updates the formula SHA256

Releasing used to be its own workflow on the same `push`, which is a race rather than a
stage: 1.8.0 and 1.8.1 both shipped from commits whose test suite was red.

## Conventions

- **Never `A && B || C`.** ShellCheck 0.9/0.10 (what the ubuntu runner ships) report SC2015 there
  and the CI step fails; 0.11 relaxed the heuristic, so a local run can pass while CI does not.
  Write `if ! A || ! B; then C; fi`. To check against the CI version:
  `docker run --rm -v "$PWD:/mnt" koalaman/shellcheck:v0.10.0 -s sh -e SC3043 ccs test.sh`
- The test matrix is `fail-fast` by default: a red shellcheck cancels the macOS job, which then
  reads as "failed" without having run. Check which step actually failed before hunting a
  macOS-specific bug
- **A test that launches for real must leave `caffeine=off`.** The ubuntu runner denies inhibitor
  locks to the `runner` user (no logind session, no polkit — the `keepawake` job says so), so
  `systemd-inhibit … claude` exits non-zero and `set -e` kills the suite. macOS `caffeinate` works,
  so this fails on CI only. Sections that turn caffeine on must turn it back off, or launch with
  `caffeine_shims` on `PATH`

- Conventional commits: `feat:`, `fix:`, `docs:`, `refactor:`
- `printf` instead of `echo -n` (portability)
- `set -eu` for safety
- Colors only when stdout is a terminal
- API keys masked in `ccs status` output
