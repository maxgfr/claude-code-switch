---
name: claude-code-switch
description: Drive claude-code-switch (`ccs`) — switch Claude Code between providers (native login, Anthropic API, OpenRouter, DeepSeek, Z.AI, Kimi, Qwen, MiniMax, any Anthropic-compatible endpoint) and models, apply reversible settings packs (privacy, no-trace, guard, quiet, autonomous, bypass), back up and sync ~/.claude to a gist or private repo, keep the machine awake, relaunch after the usage limit, and diagnose the install. Use when the user mentions ccs or claude-code-switch, wants another provider or model for Claude Code (including a headless one-off from this session, or several in parallel), wants less telemetry or no Claude attribution in commits and PRs, wants secrets guarded under bypassPermissions, wants their Claude Code config on another machine, or wants a long run to survive sleep and usage limits.
license: MIT
metadata:
  author: maxgfr
---

# claude-code-switch (`ccs`)

`ccs` is a POSIX sh sidecar. `claude` keeps working on its own; switching a
provider only injects env vars into the claude that `ccs` starts. Its state is
`~/.claude-provider/`. Only `ccs notify`, `ccs statusline`, `ccs pack` and
`ccs sync` write to `~/.claude`, each with a backup first and an exact way back.

`ccs help` is the full, version-exact reference — read it rather than guessing
a flag. Not installed? `brew install maxgfr/tap/claude-code-switch`.

## Look before changing anything

Choose the smallest diagnostic needed. A first run can initialize the config. Automatic model selection can refresh the cache or contact the provider. Keep private remote URLs and config values out of the reply.

```sh
ccs status          # provider, model, context window, caffeine, relaunch (key masked);
                    # exit 1 "No active provider" = nothing chosen yet, launches use the native login
ccs doctor          # ok / warn / fail per check; exit 1 only when something is broken
ccs pack            # every pack: on, off or partial
ccs pack status guard
ccs list            # configured providers
ccs models          # the context window each model tier resolves to
ccs sync status     # remote, last sync, what a push would send
```

## Never block the session you are in

- **Bare `ccs`, `ccs launch` and `ccs with <provider>` start an interactive
  claude.** From inside an agent session, run a one-off headless instead:
  `ccs with deepseek -p "review this diff"` (nothing saved), or let the user
  launch it.
- **`ccs config` alone opens `$EDITOR`.** Use `ccs config get <section> <key>`
  and `ccs config set <section> <key> <value>`.
- `ccs sync import` needs `--yes` when stdin is not a terminal — and the user's
  explicit go-ahead, see below.

## Asking another model from your session

`ccs with <provider>[/<model>] -p "…" --output-format json` is a one-off
headless claude on that provider: nothing saved, stdout is claude's JSON alone
(ccs's own lines go to stderr), no `< /dev/null` needed. Fanning out several
in parallel, on the same or different providers, is fine.

Your shell may be zsh, where arrays start at 1, not 0 — an indexed fan-out
then sends one call with an empty prompt. This recipe uses no arrays and runs
the same in sh, bash and zsh: one file per call, `wait`, then read each one.

```sh
dir=$(mktemp -d) || exit 1
i=0
for prompt in "Summarize src/a.c" "Summarize src/b.c" "Summarize src/c.c"; do
  i=$((i + 1)); printf '%s\n' "$prompt" > "$dir/$i.prompt"
  ccs with zai/glm-5.3-flash -p "$prompt" --output-format json \
    > "$dir/$i.json" 2> "$dir/$i.err" &
done
wait
for f in "$dir"/*.json; do
  n=${f%.json}; echo "== $(cat "$n.prompt")"
  if [ ! -s "$f" ]; then echo "FAILED, no output: see $n.err"
  elif ! jq -e 'type == "object" and .is_error == false and (.result | type == "string")' "$f" >/dev/null 2>&1; then
    echo "FAILED: inspect $f and $n.err locally"
  else jq -r .result "$f"; fi
done
```

A failed call (`is_error` true, e.g. a 429 "not in plan") is reported to the
user or retried alone on an authorized alternative — never rerun the whole batch.

Run from Claude Code, Codex or OpenCode (ccs reads `CLAUDECODE`, `OPENCODE`,
`CODEX_THREAD_ID` / `CODEX_CI` or `AI_AGENT` from your environment), ccs
adapts those launches on its own — `ccs doctor` names the agent it detected:

- **Errors come back fast.** Claude retries an API error 3 times, not for
  minutes. An HTTP 429 that says the model is not in the plan or the balance is
  insufficient (Z.AI `1311` / `1113`) will not clear by retrying: pick another
  model or provider, or tell the user — do not rerun the same call.
- **No relaunch after a usage limit** and **no auto sync** on these launches,
  even when the user turned them on: nothing waits hours, nothing races on the
  sync working copy. `--relaunch` forces the wait — only if the user wants it.
- `ccs status` still shows the user's configured relaunch. `CCS_NESTED=0`
  switches all of this off; leave it alone unless the user asks.

## API keys

- Never put a key in a command line (shell history, process list) and never
  print one. `ccs status` already masks it.
- Best: ask the user to run `ccs config set zai api_key` in their own
  terminal — with no value it reads the key from a hidden prompt.
- Already in an env var? `printf '%s' "$ZAI_API_KEY" | ccs config set zai api_key`.
- Do not `cat ~/.claude-provider/config`: it holds every key. `config get` the
  one non-secret value you need.

## Providers and billing

- `[claude]` (`native=true`) is the user's Claude subscription: nothing injected,
  identical to running `claude`. It is the default.
- `[anthropic]` is the Anthropic **API key, billed per token** — Claude Code
  prefers `ANTHROPIC_API_KEY` over the login whenever it is set. Never switch a
  subscription user onto it, or off it, without asking.
- `ccs use <provider> [model|auto]` saves a default; `ccs with <provider>[/<model>]`
  is one launch, nothing saved. `model=auto` lets llm-models pick the newest
  flagship per tier.
- A new endpoint is a config section (`[A-Za-z0-9_]`, no hyphen) with `base_url`,
  `api_key`, `model` — it must speak the Anthropic Messages API:
  `ccs config set myproxy base_url https://llm.example.com/anthropic`, then the
  key as above, then `ccs use myproxy <model>`.

## Settings packs

`ccs pack on <pack>... | all`, `ccs pack off <pack>`. Previous values are
recorded first; `off` restores them, except values changed since. Settings
apply to claude sessions started afterwards, not the current one.

| Pack | Effect |
|------|--------|
| `privacy` | No telemetry, error reports, `/bug`, feedback survey or drafts, Remote Control, session mirroring, mobile push. Auto-updater stays on |
| `no-trace` | No Claude attribution in commits or PRs, plus a hook refusing to publish one (git, gh, glab, MCP tools) |
| `guard` | Read/Edit deny credential stores and `.env`; a hook on Bash and Monitor refuses secret reads, force pushes, `rm -r` on `/`, `~`, `~/Documents` and the like, the current folder or `"$DIR"/*`, `curl \| sh`, unsigned commits — in `bypassPermissions` too |
| `quiet` | No spinner tips, prompt or plugin suggestions |
| `autonomous` | Continue after the usage limit, a question left 10 min goes on; turns `guard` on |
| `bypass` | No permission prompts (`bypassPermissions` by default, plus a hook that says yes to the `rm` prompts it still shows), `AskUserQuestion` and `EnterPlanMode` denied; turns `guard` on; never part of `all` |

- `autonomous` and `bypass` change how the user's sessions behave — require explicit authorization
  for either, including `autonomous` via `ccs pack on all`.
- `ccs pack off guard` works while they are on and leaves them on: then nothing asks and nothing is
  refused. Only on the user's explicit request, never to get past a refusal. `ccs pack on guard` brings it back.
- Do not hand-edit a key a pack owns in `~/.claude/settings.json`; `ccs doctor`
  reports the drift, `ccs pack on <pack>` re-applies, `ccs pack off` reverts.
- Whether chats train Claude is an account setting, not a pack:
  https://claude.ai/settings/data-privacy-controls

### When a pack refuses you

- `ccs guard: blocked — …` is the user's guard rail. Do not rephrase the command
  to slip past it. Use the safe form it names (`--force-with-lease`, `"${DIR:?}"/*`, `cut -d= -f1 .env`), or stop
  and ask the user to run it themselves.
- `ccs no-trace: blocked — …` means the text carries a Claude attribution.
  Remove it — trailer, footer, session link — and retry.

## Sync (`ccs sync`)

An allow-list of `~/.claude` (CLAUDE.md, settings.json, agents, commands,
skills, output-styles, hooks, plugin manifests) to a gist or private repo.
The default scope excludes transcripts and history. Review the dry run and included files before publishing. Custom settings, hooks and commands can contain private material despite the secret scan.

- **Ask first**, these publish or overwrite: `sync init --gist-new` /
  `--repo-new <name>` (creates a GitHub resource — prefer a private repo),
  `sync push`, `sync pull` (mirror rewrite of `~/.claude`), `sync import`.
- Preview with `ccs sync push --dry-run` and `ccs sync pull --dry-run`. Every
  restore snapshots `~/.claude` into `~/.claude-provider/sync-backup/` first.
- `ccs sync auto on` syncs on each `ccs` launch, `ccs sync hooks on` at every
  session start and end. Both push local edits and rewrite `~/.claude` only when
  another machine pushed. They do nothing until one `ccs sync pull` or
  `ccs sync push` was made by hand, on an empty remote too.
- `ccs sync pull --additive` deletes nothing and keeps local edits; it names the
  files it left although the remote has another version.
- A push or pull that names an unreadable file, or a `settings.json` that is not
  valid JSON, changed nothing. Report it: do not delete or empty the file.
- Files excluded by a `.gitignore` stay on the machine: `sync push`, `sync status`
  and `doctor` list them. Report a warning about ignored files already published:
  their secrets need changing. Never un-ignore a file without the user.
- `sync push` refused over a conflict: `sync pull` takes the remote's version
  (local one kept in the snapshot). Refused over a credential: remove it from the
  file named, never `--force` without the user.

## Status line

`ccs statusline on` replaces the user's `statusLine` with a light one of ccs's
own (needs jq); `off` puts theirs back. `ccs statusline segments` lists what it
can show; `ccs statusline segments add limits` (5-hour and 7-day limits),
`remove <segment>` and `set 1 "model dir branch"` change it at once. Use it when a Node status line such as ccstatusline costs memory.

## Memory

`ccs ram` lists the open Claude Code sessions with their memory and that of
their child processes, then what the machine has left (`--json` for a script).
Run it before something heavy, or when the machine struggles. It stops nothing:
never stop a session the user has open; name the largest ones instead.

## After a crash

`ccs resume` lists the sessions that a kill, a crash or a power cut ended, with
the folder, the last message and the command that reopens each (`--json` for a
script). Report the list; "unknown" means that the files do not tell, so say
that too. `ccs resume <n>` opens an interactive session: that is for the user
to run in a terminal, not for you.

## Long runs

- `ccs caffeine on` — the machine stays awake exactly while claude runs.
  `--caffeine` for one launch.
- `ccs relaunch on` — when a session ends on the usage limit, wait for the
  reset, then `claude --continue` with the same arguments. `-p` is fully
  automatic.
- Both apply only to sessions launched through `ccs`, never to a bare `claude`.
  Relaunch is skipped for the launches you run yourself (see above).

## Undo

- `ccs reset` goes back to plain `claude`; keys stay in the config.
- `ccs pack off all`, `ccs notify off`, `ccs statusline off`,
  `ccs sync hooks off`, `ccs sync off`.
- `ccs purge` deletes `~/.claude-provider/` — keys, sync state, snapshots. Never
  without the user asking. It keeps pack settings in `settings.json`; run
  `ccs pack off all` first to revert those.
