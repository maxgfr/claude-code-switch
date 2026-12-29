# claude-code-switch

Minimal provider switching for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). One POSIX shell script to rule them all — no python, no node.

Switch between AI providers (Anthropic, OpenRouter, DeepSeek, Z.AI, Kimi, Qwen, MiniMax, Doubao, or any custom endpoint) with a single command, get each model's **real context window** instead of Claude Code's 200k guess, and keep the `~/.claude` config that makes a good install backed up on a gist or a private repo. **`claude` always works as-is** — running it never goes through `ccs`, and switching provider only injects env vars into the process `ccs` spawns.

Inspired by [foreveryh/claude-code-switch](https://github.com/foreveryh/claude-code-switch), stripped down to the essentials: **switch provider, set model, launch claude**.

## Features

- **9 built-in providers**: Anthropic, OpenRouter, DeepSeek, Z.AI, Kimi, Qwen, MiniMax, Doubao, Custom
- **Native login**: `ccs use claude` configures nothing at all — same account, same session as running `claude`, so keep-awake and sync work on your normal Claude subscription too
- **Default model**: configurable globally and per provider
- **Automatic model choice**: `model=auto` lets llm-models pick the newest flagship and its fast
  variant per tier for that endpoint, so a new generation needs no config edit
- **Right-sized context window**: detects each model's real window so auto-compact stops assuming 200k
- **Config backup & sync**: push `~/.claude` to a gist or private repo, restore it on any machine
- **Settings packs**: `ccs pack on privacy no-trace guard` — no telemetry, no Claude attribution in anything you publish, secrets and force pushes out of reach in `bypassPermissions`; `ccs pack off all` puts back exactly what was there
- **Light status line**: `ccs statusline on` — model, git, context and session tokens, without Node and under 10 MB a process; `off` puts back the one you had
- **Memory of your sessions**: `ccs ram` — what every open Claude Code session and its child processes hold, and what the machine has left; it only looks
- **Find what a crash cut off**: `ccs resume` — the sessions that never got to close, with the folder, your last message and the command that reopens each; `ccs resume 1` does it
- **Keep awake**: `ccs caffeine on` stops the machine sleeping mid-session, for exactly as long as claude runs
- **Agent-friendly**: run from inside Claude Code, Codex or OpenCode, `ccs with <provider> -p …` fails fast on a 429, never waits hours for a usage reset and skips the launch sync — see [Using ccs from an agent](#using-ccs-from-an-agent-claude-code-codex-opencode)
- **Tiny footprint**: pure POSIX sh — no python, no node; `jq`, `llm-models`, `git` and `gh` are all optional, and each feature degrades instead of breaking when one is missing
- **Zero interference**: switching provider never touches your shell, your dotfiles or your Claude Code config. Only `ccs notify`, `ccs statusline`, `ccs pack` and `ccs sync` write to `~/.claude` — all explicit opt-in, all reversible, all backed up first
- **Direct launch**: `ccs` starts Claude Code with the right env vars (scoped to that process)
- **Shell integration** (optional): `eval "$(ccs env)"` exports vars to your current session
- **API key validation**: clear errors when a provider is not configured
- **Masked secrets**: `ccs status` never leaks your full API key

## Installation

### Homebrew (recommended)

```sh
brew install maxgfr/tap/claude-code-switch
```

That also installs [`llm-models`](https://github.com/maxgfr/llm-models) (context-window sizing) and
`jq` (notifications, status line, `ccs ram`, `ccs resume`).

### Manual

```sh
# Download the script
curl -fsSL https://raw.githubusercontent.com/maxgfr/claude-code-switch/main/ccs -o /usr/local/bin/ccs
chmod +x /usr/local/bin/ccs

# First run creates ~/.claude-provider/config — add your API keys
ccs config
```

This path skips the dependencies Homebrew would have installed. `ccs` runs fine without them, but
add [`llm-models`](https://github.com/maxgfr/llm-models) for context-window sizing and `jq` for
`ccs notify` and `ccs statusline` when you want those.

`ccs sync` additionally needs `git` (and `gh`, only to create a gist or repo for you). Everything
else works without them.

### Agent skill

So that Claude Code, Codex, Cursor, OpenCode and the other agents can drive `ccs` for you —
switch a provider, apply a pack, set up sync, diagnose the install:

```sh
npx skills add maxgfr/claude-code-switch --skill claude-code-switch --global
```

Pick the agents in the prompt, or name them with `-a claude-code codex …` and `-y`. Update it
with `npx skills update claude-code-switch --global -y`.

The skill is [`skills/claude-code-switch/SKILL.md`](skills/claude-code-switch/SKILL.md). It
leaves the command list to `ccs help`, which always matches the installed version, and carries
what an agent cannot guess: which commands would block its own session (an interactive claude,
`$EDITOR`), how to handle an API key without leaking it, which commands publish or overwrite and
need the user's go-ahead (`sync init|push|pull|import`, `purge`, `autonomous`, `bypass`), and what to do
when `guard` or `no-trace` refuses a command. It does not install `ccs` itself — Homebrew does.

## Quick start

Out of the box `ccs` is the native login: it launches `claude` untouched, on whatever account
`claude` is already logged into — you just get keep-awake, sync and provider switching around it.

```sh
ccs --caffeine            # your usual Claude session, machine kept awake
```

To bring another provider in:

```sh
# 1. Add your API keys
ccs config

# 2. Switch to a provider
ccs use openrouter

# 3. Launch Claude Code
ccs
```

```
>>> Launching claude with zai / glm-5.3 (1.0M context)
```

And to stop rebuilding your Claude Code setup by hand on every new machine:

```sh
ccs sync init --gist-new   # 1. create a secret gist for it
ccs sync push              # 2. back up ~/.claude
ccs sync pull              # 3. …restore it anywhere else
```

## Usage

```
ccs [args...]               Launch claude with active provider (default)
ccs with <provider>[/<model>] [args...]
                            One launch with that provider, nothing saved
ccs <command> [arguments]

LAUNCH FLAGS
    --caffeine[=system|display] Keep the machine awake for this session only
    --no-caffeine               Let it sleep for this session only
    --relaunch / --no-relaunch  Relaunch when the usage limit resets, this session only
                                (must come first; everything else goes to claude)

COMMANDS
    use <provider> [model|auto] Switch to a provider (saves as default)
    list  (ls)                  List configured providers
    status  (st)                Show active provider and model
    config  (cfg)               Open config file in $EDITOR
    config get <section> <key>  Print one config value (empty if unset)
    config set <section> <key> [value]
                                Set one value; no value = read it from stdin,
                                hidden when that is a terminal
    launch  (run) [args...]     Launch claude with active provider env vars
    with <provider>[/<model>]   Launch once with another provider (see above)
    env                         Print export statements for current shell
    models [refresh|clear]      Show / refresh the context windows ccs will use;
                                refresh also re-picks every model=auto provider
    models refresh <provider>   Refresh one provider, active or not
    notify on|off|status|test   Desktop notifications when Claude needs you
    statusline on|off           A light status line for Claude Code
    statusline status|test      Its segments / a sample of it
    statusline segments [add|remove <segment>... | set 1|2 "<segments>"]
                                What it shows, for example: add limits
    pack [list]                 Reversible settings packs, and which are on
    pack on|off <pack>... | all privacy, no-trace, guard, quiet, autonomous, bypass
    pack status <pack>          Each setting of a pack, ok or not
    caffeine on|off|status      Keep the machine awake while claude runs
    relaunch on|off|status      Wait out the usage limit, then claude --continue
    ram [--json]                What each open Claude Code session weighs, read-only
    resume [--all] [--days <n>] [--json]
                                Sessions that a crash, a kill or a reboot cut off
    resume <n|session id>       Open one of them, in its folder
    sync <subcommand>           Back up ~/.claude to a gist or repo
    doctor                      Check the install: claude, tools, config, hooks
    reset                       Back to plain claude: forget what 'use' chose
    purge                       Remove all ccs data (~/.claude-provider/)
    help                        Show help
    version                     Show version
    completion bash|zsh         Print a completion script for your shell

SYNC SUBCOMMANDS
    sync init --gist-new        Create a secret gist and use it (needs gh)
    sync init --repo-new <name> Create a private repo and use it (needs gh)
    sync init --gist <id|url>   Use a gist you already have
    sync init --repo <url>      Use a repo you already have
    sync push [--force] [--dry-run]
                                Back up ~/.claude to the remote
    sync pull [--additive] [--dry-run]
                                Restore ~/.claude from the remote
    sync import <id|owner/repo|url> [--adopt] [--with-ccs] [--additive] [--yes]
                                Import someone else's config (asks first;
                                --yes is required when stdin is not a terminal)
    sync status                 Remote, scope, last sync, what would push
    sync auto on|off            Sync on every 'ccs' launch (default: off)
    sync hooks on|off           Sync on Claude Code session start/end
    sync off                    Forget the remote, touch no files
```

### Examples

```sh
# Switch provider
ccs use claude                        # Native login — exactly like running claude
ccs use anthropic                     # Anthropic API with your own key — latest Opus (model=opus)
ccs use anthropic sonnet              # Override model
ccs use openrouter openai/gpt-4o      # OpenRouter with specific model
ccs use deepseek deepseek-reasoner   # DeepSeek, one model pinned
ccs use zai                          # Z.AI — the latest GLM per tier, picked by llm-models
ccs use zai glm-5.1                  # ...or one pinned
ccs use openrouter auto:anthropic/   # OpenRouter — the latest Claude per tier
ccs use kimi                         # Kimi, latest
ccs use qwen                         # Qwen, latest
ccs use minimax                      # MiniMax, latest
ccs use doubao                       # Doubao Seed Code (ByteDance)

# Check state
ccs list                              # See all providers and their status
ccs status                            # See active provider, model, masked API key
ccs models                            # See the context window ccs will use, per tier

# Launch Claude Code
ccs                                   # Launch with active provider
ccs --print "hello world"             # Pass flags through to claude
ccs --caffeine -p "long refactor"     # ...and don't let the machine sleep
ccs --relaunch --caffeine -p "…"      # ...and pick up again when the usage limit resets
ccs -p --output-format json "…" | jq  # stdout is claude's alone — ccs's own lines go to stderr

# One launch with another provider — the default stays what it was
ccs with deepseek -p "review this"    # DeepSeek for this run only
ccs with openrouter/openai/gpt-4o     # provider/model, split at the first slash
ccs with claude                       # the native login, once

# Export to current shell
eval "$(ccs env)"                     # Export env vars to current session
```

## Providers

All providers expose an Anthropic-compatible Messages API endpoint, confirmed working with Claude Code.
`claude` is the exception and the default: it is not an endpoint at all, just claude as it already runs.

| Provider     | Base URL                                                  | Default Model                    |
|--------------|-----------------------------------------------------------|----------------------------------|
| `claude`     | *(nothing injected — claude's own login)*                 | *(claude's own default)*         |
| `anthropic`  | `https://api.anthropic.com` *(your API key)*              | `opus` *(Claude Code's alias)*   |
| `openrouter` | `https://openrouter.ai/api`                               | `anthropic/claude-sonnet-5.6`    |
| `deepseek`   | `https://api.deepseek.com/anthropic`                      | `auto`                           |
| `zai`        | `https://api.z.ai/api/anthropic`                          | `auto`                           |
| `kimi`       | `https://api.moonshot.ai/anthropic`                       | `auto`                           |
| `qwen`       | `https://dashscope-intl.aliyuncs.com/apps/anthropic`      | `auto`                           |
| `minimax`    | `https://api.minimax.io/anthropic`                        | `auto`                           |
| `doubao`     | `https://ark.cn-beijing.volces.com/api/coding`            | `doubao-seed-code-preview-latest`|
| `custom`     | *(user-defined)*                                          | *(user-defined)*                 |

`anthropic` bills your API key per token, `-p` included — Claude Code prefers `ANTHROPIC_API_KEY`
over your login whenever it is set. To run on your Claude subscription, use `claude`.

`auto` means [llm-models](https://github.com/maxgfr/llm-models) picks the newest models for that
endpoint at launch — the flagship for the opus tier, its fast variant for the main model — see
[Automatic model choice](#automatic-model-choice-modelauto). OpenRouter and Doubao stay pinned:
one is a multi-vendor catalogue where "newest" needs a filter (`auto:anthropic/`), the other is not
in the catalogue at all.

### Native login (`claude`)

`claude` is the default and the odd one out: it configures **nothing**. No base URL, no key, no
model, no context window — `ccs` exports not a single variable and simply runs `claude`, on
whatever account it is already logged into.

```sh
ccs use claude       # back to your normal Claude session
ccs --caffeine       # ...with the machine kept awake
```

That is the point: everything `ccs` wraps around the launch — keep awake, config sync, argument
passthrough — now works on a Claude subscription, not just on API keys. Switching to a provider and
back is one command each way.

It is stricter than plain `claude` on one point: the `ANTHROPIC_*` and `CLAUDE_CODE_*` variables
`ccs` manages are scrubbed from the environment first, so a stale `eval "$(ccs env)"` for another
provider cannot quietly survive into the session.

Don't confuse it with `anthropic`, which is the Anthropic endpoint **with your own API key**, billed
per token rather than on your subscription — `ccs use anthropic` says so when you switch.

Any section can be a native login — `native=true` makes every other key in it irrelevant:

```ini
[claude]
native=true
```

### Z.AI Coding Plan

[Z.AI](https://z.ai) offers a **Coding Plan** optimized for AI-powered coding tools like Claude Code:

- **Models**: GLM-5.3, GLM-5.3-Flash, GLM-5.1, GLM-4.7, …
- **Plans**: Coding Lite ($6/mo), Standard ($10/mo), Pro ($30/mo)
- **Get your API key**: [z.ai/manage-apikey](https://z.ai/manage-apikey/apikey-list)

```sh
ccs use zai            # model=auto: GLM-5.3 as opus, GLM-5.3-Flash as the main model
ccs use zai glm-5.1    # or pin one
ccs
```

### Doubao (ByteDance/Volcengine)

[Doubao](https://www.volcengine.com/product/doubao) is ByteDance's AI platform with coding-optimized models:

- **Models**: `doubao-seed-code-preview-latest` (256K context)
- **Free tier**: 50M tokens/day for new users
- **Get your API key**: [Volcengine ARK Console](https://console.volcengine.com/ark)

```sh
ccs use doubao
ccs
```

## Configuration

Located at `~/.claude-provider/config`. Simple INI format, editable by hand:

```ini
[_defaults]
provider=claude
model=
caffeine=off
relaunch=off

# Native login — nothing is injected, claude runs on its own account
[claude]
native=true

[anthropic]
base_url=https://api.anthropic.com
api_key=sk-ant-your-key-here
model=opus

[openrouter]
base_url=https://openrouter.ai/api
api_key=sk-or-v1-your-key-here
model=anthropic/claude-sonnet-5.6

[zai]
base_url=https://api.z.ai/api/anthropic
api_key=your-zai-key-here
model=auto

[kimi]
base_url=https://api.moonshot.ai/anthropic
api_key=your-kimi-key-here
model=auto
opus_model=kimi-k2.5    # an explicit tier still wins over its auto pick
```

- **`[_defaults]`** — global default provider and model
- **`api_key=`** — empty means not configured
- **`base_url=`** — the provider's endpoint. Empty, or the official `https://api.anthropic.com`
  (with or without a trailing `/`), means the Anthropic API itself: the key is sent as
  `ANTHROPIC_API_KEY`, no `ANTHROPIC_BASE_URL` and no context window are exported. Any section
  pointing there behaves that way; every other URL is a third-party endpoint (`ANTHROPIC_AUTH_TOKEN`)
- **`native=`** — `true` makes the section the native login: ccs exports nothing and every other key
  in that section is ignored. That is what `[claude]` is
- **`model=`** — main model (maps to sonnet/default tier in `/models`), or `auto` /
  `auto:<filter>` to let llm-models pick (see [Automatic model choice](#automatic-model-choice-modelauto))
- **`opus_model=`** — optional, for `/models` opus tier (falls back to `model`, or overrides the
  auto pick for that tier)
- **`haiku_model=`** — optional, for `/models` haiku tier + fast tasks (falls back to `model`, or
  overrides the auto pick for that tier)
- **`context_tokens=`** — optional, pins the context window (plain integer; empty means auto)
- **`max_output_tokens=`** — optional, pins the output limit (plain integer; empty means auto)
- **`auto_context=`** — in `[_defaults]`, set to `false` to disable the automatic lookup
- **`caffeine=`** — in `[_defaults]`, `off` (default), `system` or `display`; written by
  `ccs caffeine on|off` (see [Keep the machine awake](#keep-the-machine-awake))
- **`relaunch=`** — in `[_defaults]`, `off` (default) or `on`; written by `ccs relaunch on|off`
  (see [Relaunch when the usage limit resets](#relaunch-when-the-usage-limit-resets))

Sections whose name starts with `_` are **reserved**: they hold settings, never providers, so they
never show up in `ccs list`. Alongside `[_defaults]` there is `[_statusline]` (see [Status line](#status-line)), `[_ram]` (see
[Memory of the sessions](#memory-of-the-sessions)) and `[_sync]`, normally written by
`ccs sync init`:

```ini
[_sync]
remote=https://gist.github.com/<id>.git
kind=gist            # gist | repo
include_ccs=false    # also back up this file, with every api_key= blanked
auto_launch=false    # sync on every `ccs` launch
auto_hooks=false     # written by `ccs sync hooks on|off`
prune=true           # a pull mirrors the remote; false deletes nothing and keeps your edits
```

Values run to the end of the line, so no trailing comments. Spaces around `=` and around a
section header are ignored (`model = glm-5.1` works); a value keeps any further `=` it contains.

One value at a time, without opening the editor:

```sh
ccs config set zai api_key            # prompts for the value, hidden — no shell history
ccs config set zai api_key < key.txt  # or pipe it in
ccs config set _defaults caffeine display
ccs config get zai model              # prints the value, empty if unset
```

`config set` creates the section when it is missing. An `api_key=` changed this way is live at the
next launch: `ccs use` does not need to run again.

## Automatic model choice (`model=auto`)

Pinning a model id means editing the config at every new generation, and a shipped template that is
always one release behind. `model=auto` hands the choice to [llm-models](https://github.com/maxgfr/llm-models),
scoped to the endpoint in `base_url`:

```sh
ccs use zai
>>> Switched to zai / auto → glm-5.3-flash (opus glm-5.3, haiku glm-5.3-flash) (1.0M context)
```

`llm-models latest` looks at the catalogue for that endpoint, drops what Claude Code cannot use
(deprecated models, models without tool calling, previews, batch and free variants, vision / audio /
embedding specialists) and picks:

| Tier                         | Pick                                                        |
|------------------------------|-------------------------------------------------------------|
| opus                         | the newest flagship                                          |
| main model, sonnet, haiku    | its fast variant (`-flash`, `-turbo`, `-mini`, …) of the same generation, or the flagship itself when there is none |

Sonnet is what Claude Code runs by default, so the main model is the fast one; Opus is the strong
tier you reach for on purpose. `opus_model=` or `haiku_model=` set explicitly in the section still
win over their auto pick, so the two ways mix. `ccs use <provider> <model>` pins one; `ccs use
<provider> auto` goes back.

`auto:<filter>` keeps only the catalogue ids containing the filter (no spaces), which is what a
multi-vendor endpoint needs: `ccs use openrouter auto:anthropic/` picks the latest Claude of each
family. On `[anthropic]` itself, `auto` pins **nothing** — no `ANTHROPIC_MODEL` is exported at all
and claude keeps its own defaults.

The pick is cached for 24 hours in `~/.claude-provider/models-cache` (windows are cached 7 days;
a model choice should follow a release faster), so a launch costs no subprocess. `ccs models` shows
the pick and its source, `ccs models refresh` asks again — for the active provider and for every
other section on `auto` that has a key, since `ccs with <provider>` reads those picks from the same
cache. `ccs models refresh <provider>` asks for that one only, active or not. **After upgrading
llm-models, run `ccs models refresh`** so every auto provider follows the new catalogue at once
instead of whenever its 24 hours run out. When llm-models gives no answer the last
pick is kept with a warning (for one provider of a bare refresh, too: the others are still
re-picked); with nothing cached ccs refuses to launch rather than send an empty
model, and the error names the fix. What gets saved by `ccs use` is the spec, never the pick: a
relaunch a week later re-asks.

This needs llm-models **1.4 or later** (`brew upgrade llm-models`); `ccs doctor` says so when
yours is older. A pinned model needs nothing.

## Context window

Claude Code assumes a **200k** context window for any model it doesn't ship in its own table, so on
a 1M model auto-compact fires four times too early — and it says so on every launch:

```
"glm-5.3" is not a model this version of Claude Code recognizes, so auto-compact
will keep this session within 200k tokens (the context window it assumes)...
```

`ccs` looks the model up and sets `CLAUDE_CODE_MAX_CONTEXT_TOKENS` to its real window, which both
sizes auto-compact correctly and removes the warning:

```
>>> Launching claude with zai / glm-5.3 (1.0M context)
```

Inspect what it will use, per tier:

```sh
ccs models           # context + output limit + where each number came from
ccs models refresh   # re-resolve, ignoring the cache — and re-pick every model=auto provider
ccs models refresh zai   # just that provider, active or not
ccs models clear     # drop the cache
```

```
  Tier     Model           Context   Output    Source         Resolved as
  main     glm-5.3-flash   1.0M      131K      cache          zai/glm-5.3-flash
  opus     glm-5.3         1.0M      131K      cache          zai/glm-5.3
  sonnet   glm-5.3-flash   1.0M      131K      cache          zai/glm-5.3-flash
  haiku    glm-5.3-flash   1.0M      131K      cache          zai/glm-5.3-flash

  Picked by llm-models latest (model=auto, cache) — ccs models refresh re-asks, ccs use zai <model> pins one.
```

With `model=auto` the windows come from the same answer as the models, so the whole table costs one
call; a pinned model is looked up on its own.

The lookup uses [**llm-models**](https://github.com/maxgfr/llm-models), which Homebrew installs
alongside `ccs`. If you installed `ccs` by hand instead, add it:

```sh
brew install maxgfr/tap/llm-models
```

`ccs` still runs without it — you just get no window, exactly as before — so a broken or missing
install degrades rather than breaks. Answers are cached in `~/.claude-provider/models-cache` for 7
days (auto picks: 24 hours), so the launch path stays free of subprocesses, and a stale entry is still used when the lookup
fails (offline, say).

Because the same model id is published by many providers with different limits, the lookup is scoped
by the provider's `base_url` — `api.z.ai` resolves to Z.AI's own numbers, not a reseller's.

Override or opt out from the config:

```ini
[zai]
context_tokens=200000       # pin the window (plain integer — "200k" is not valid)
max_output_tokens=131072    # pin the output limit

[_defaults]
auto_context=false          # disable the lookup entirely
```

### Known limits

- `CLAUDE_CODE_MAX_CONTEXT_TOKENS` is a **single global value**, so it is sized from the *main*
  model even when the opus/haiku tiers have different windows. `ccs models` shows all four.
- Claude Code ignores it for model ids starting with `claude-`, which is why `ccs` sets it for
  third-party providers only and scrubs it for native Anthropic.
- It takes a **plain integer**. `200k` parses as `200`, so `ccs` rejects any non-numeric pin with a
  warning rather than passing it through.
- One line survives: Claude Code still emits the diagnostic
  `[claude-code:unrecognized_model] {"model":"glm-5.3",...}`. That one is only silenced by mapping
  the id in the `modelOverrides` setting — which would make Claude Code resolve your model to an
  Anthropic one and *ignore the window you just set*. `ccs` deliberately does not do that, and does
  not write to `~/.claude/settings.json` outside `ccs notify`, `ccs statusline`, `ccs pack` and `ccs sync`.
- A model missing from the catalogue (Doubao/Volcengine, for instance) simply gets no window, and
  `ccs` behaves as it did before. Pin it with `context_tokens=`.

## Desktop notifications

Claude Code already posts a desktop notification in Ghostty, Kitty and iTerm2 when it needs you and
you seem to be away (its `preferredNotifChannel`, `auto` by default). `ccs notify on` covers the
other terminals the way the [official docs](https://code.claude.com/docs/en/terminal-config)
recommend: with one `Notification` hook, only when Claude Code is waiting on **you**.

```sh
ccs notify on           # Auto-detect the terminal at each notification
ccs notify on wezterm   # Or pin: ghostty | iterm2 | kitty | wezterm | warp | macos | bell
ccs notify test         # Fire a test notification (also checks the terminal lets it through)
ccs notify status       # Hook state, preferredNotifChannel, tmux passthrough
ccs notify off          # Remove the hook
```

**Requires [jq](https://jqlang.org)** (`brew install jq`) — only for this command, the rest of `ccs` stays zero-dependency.

| Terminal | Who notifies | How |
|----------|--------------|-----|
| Ghostty, Kitty, iTerm2 | Claude Code itself (banner) + ccs (bell) | native banner, bare BEL from the hook |
| WezTerm, Windows Terminal | ccs | OSC 9 |
| Warp | ccs | OSC 777 |
| anything else on macOS (Terminal.app, VS Code…) | ccs | `osascript` |
| anything else on Linux with a display | ccs | `notify-send` |
| anything else | ccs | bell only |

Every ccs notification rings a bare BEL — in Ghostty, Kitty and iTerm2 too, where it is all the hook sends — which most terminals turn into a dock badge or bounce (Ghostty: `bell-features = attention`).

How it works:

- It notifies for what waits on you: `permission_prompt`, `idle_prompt` (the task is done and you
  have been away ~60 s), `elicitation_dialog`, `elicitation_url_dialog`, `agent_needs_input`,
  `quota_auto_resume_stale` (press Enter to resume) and `quota_auto_resume_disabled`. Everything
  else — `agent_completed` for each background task, `auth_success`… — stays silent.
- The text is Claude Code's own `message`, stripped of control characters.
- Detection reads variables that survive tmux (`GHOSTTY_RESOURCES_DIR`, `KITTY_WINDOW_ID`,
  `LC_TERMINAL`, `WEZTERM_PANE`, `WT_SESSION`), so it keeps working inside a tmux session.
- There is no `Stop` hook: a notification at the end of every turn, while you are watching, is
  noise. A finished task reaches you through `idle_prompt` once you have looked away.

Tips:

- **iTerm2**: Settings → Profiles → Terminal → enable "Notification Center Alerts", then Filter
  Alerts → "Send escape sequence-generated alerts".
- **tmux**: add `set -g allow-passthrough on` to `~/.tmux.conf`, or no notification gets out.
  `ccs notify on` and `status` warn when it is off.
- **macOS fallback**: banners come from Script Editor. If none shows, allow its notifications in
  System Settings → Notifications.
- If you set `preferredNotifChannel` to `notifications_disabled`, Ghostty, Kitty and iTerm2 stay
  silent — `ccs notify on` warns, and leaves it as you set it.

> **Note:** `ccs notify on` is one of the four exceptions to the zero-interference principle (the others are `ccs statusline`, `ccs pack` and `ccs sync`): it adds one `Notification` hook to `~/.claude/settings.json`. It is explicit opt-in, backs up your settings to `~/.claude-provider/settings-backup.json`, and `ccs notify off` removes the hook. The script lives in `~/.claude-provider/hooks/`. Upgrading from an older ccs, which forced `preferredNotifChannel` off and added a `Stop` hook, undoes both on the next `notify on` or `notify off`.

## Status line

A [status line](https://code.claude.com/docs/en/statusline) for Claude Code, as light as ccs could
make it:

```sh
ccs statusline on       # statusLine in ~/.claude/settings.json runs a small sh script
ccs statusline test     # Print a sample
ccs statusline status   # On or off, and which segments
ccs statusline segments add limits   # Show the 5-hour and 7-day limits too
ccs statusline off      # Put back the status line you had, or none
```

```
Model: Opus 5.6 | Thinking: high | Style: default | ~/code/app | ⎇ main | (+42,-10) | ↑1
Ctx: 23% | Tokens: 45.6k | In: 1.3k | Out: 94.2k | Cached: 4.1M | Speed: 78.3 t/s
```

**Requires [jq](https://jqlang.org)**, like `ccs notify`. Choose the segments of each line:

```sh
ccs statusline segments                            # The two lines, and every segment there is
ccs statusline segments add limits cost            # At the end of the second line
ccs statusline segments remove style
ccs statusline segments set 1 "model dir branch"   # A whole line, in that order
```

This writes the config and updates the installed script; an open session shows it at its next
refresh. After an edit of the config by hand, run `ccs statusline on` again:

```ini
[_statusline]
line1=model effort style dir branch changes ahead
line2=context tokens in out cached speed
padding=0
```

| Segment | Shows |
|---------|-------|
| `model` `effort` `style` | The model, its reasoning effort, the output style |
| `dir` | The working directory, your home as `~` |
| `branch` `changes` `ahead` | The branch (or commit), lines added and removed in tracked files since the last commit, commits ahead of and behind the upstream. Asked from git at most every 5 seconds |
| `context` | How full the context is, as Claude Code computes it: a share of the auto-compact window |
| `tokens` | The tokens in the context now |
| `in` `out` `cached` | Tokens of the session: input that was not cached, output, and cache reads plus writes. Main conversation only, without subagents |
| `speed` | Output tokens per second over the session, see below |
| `provider` | The provider `ccs` launched with; nothing on the native login or when `claude` was started without ccs |
| `cost` `duration` | Claude Code's estimate in dollars, and how long the session has been open |
| `limits` | The 5-hour and 7-day limits, with the time until each resets: `5h 24% (2h4m) 7d 41% (3d2h)`. Claude Code gives them to Pro, Max and Ultra subscribers, after the first answer of a session |
| `cache` | Prompt cache hit ratio, and whether the cache is warm |
| `pr` `session` `worktree` `vim` `agent` `fast` | The open pull request and its review, the session name, the worktree, the vim mode, the agent, fast mode |

- A segment without data is left out with its separator. One that does not fit the terminal is
  dropped whole, from the end of the line. `NO_COLOR` is respected.
- **`speed` is the output tokens of the answers divided by the time spent waiting for them.** For
  each answer that time runs from the message it replies to (your prompt, or the last tool result)
  to its last line, so it includes the time to the first token, not the time tools or you take. It
  counts the main conversation on both sides; Claude Code's own API duration also includes
  subagents, and is not used. An answer that took over an hour, such as over a closed lid, is ignored.
- **The transcript is not read again at every refresh.** Session totals are kept in
  `~/.claude-provider/statusline/`, one small file per session (numbers and the last message id,
  mode `600`), and each refresh reads only what was added. A long session that has not been counted
  yet is read about 10 MB at a time: the line says `Counting tokens` until the end is reached.
- Names that come from outside, such as a branch or a session name, are stripped of control
  characters, so they cannot drive your terminal.
- After an upgrade of ccs, `ccs doctor` tells when the script is older than ccs: run
  `ccs statusline on` again.

What a refresh costs, measured on an Apple silicon Mac: 13 to 25 ms when git was asked less than 5
seconds ago, 28 to 55 ms otherwise, depending on what else runs, with every process under 10 MB (git
needs more on a very large repository). The first refresh of a 300 MB transcript takes about 0.3 s, and it is counted after 30 of them.

> **Note:** `ccs statusline on` writes `statusLine` to `~/.claude/settings.json`, an opt-in exception
> to the zero-interference principle. The previous value is recorded first and `off` restores it,
> unless `statusLine` was changed since: then it is left alone. `ccs sync push` publishes the status
> line you had before, never the ccs one, whose script exists on this machine only.

## Memory of the sessions

```sh
ccs ram          # One line per open Claude Code session, largest first
ccs ram --json   # The same in bytes and seconds, with the session ids
```

```
      PID   SESSION  CHILDREN  AGE       FOLDER
    41207    612 MB    1.4 GB  5h 12m    ~/code/shop
    38114    388 MB     96 MB  1d 3h     ~/code/api
    52960    251 MB         -  8m        ~/notes

  3 sessions, 2.7 GB in all
  Machine: 1.6 GB free of 16.0 GB (10%), swap 4.2 GB used of 6.0 GB
  Free memory is low: 10%, below 15% ([_ram] warn_free)
```

- **It only reads.** `ccs ram` never stops a process and has no option for it. It does not show, nor
  read, command lines: they can hold a token.
- `SESSION` is the resident memory of the `claude` process, `CHILDREN` that of everything it
  started: MCP servers, dev servers, builds. A `claude` started by another session, such as
  `ccs with … -p`, has a line of its own and is not counted twice.
- Resident memory counts a page shared by several processes in each of them, and macOS leaves out
  what it compressed or swapped: a session that sat idle under pressure weighs more than its line.
- The free memory is `MemAvailable` on Linux, and on macOS the share `memory_pressure` reports.
- A session started with another `CLAUDE_CONFIG_DIR` has no file in `~/.claude`: it is listed with
  `(no session file)`.
- The last line appears below 15% of free memory. `ccs config set _ram warn_free 20` changes that, 0
  turns it off.

Requires [jq](https://jqlang.org), and `ps` as macOS and procps have it. macOS and Linux.

## Sessions that were cut off

After a crash, find what was running and pick it up again:

```sh
ccs resume                # The last 7 days, newest first
ccs resume 1              # Open the first one, in its folder
ccs resume 1 --model opus # What follows goes to claude
ccs resume --days 30      # Look further back
ccs resume --all          # With the `claude -p` runs, and no limit of 20
ccs resume --json         # For a script
```

```
   1  2026-12-23 14:02 (2h ago)  ~/code/shop
      Cut off in the middle of a turn, with 2 sub-agents at work
      "Fix the total of the cart when a coupon is applied twice"
      cd /home/me/code/shop && claude --resume 0f8e2c1a-5b7d-4a53-9c1e-2d6f7a8b9c0d

   2  2026-12-23 13:47 (2h ago)  ~/code/api
      Cut off between two turns
      "Now write the migration"
      cd /home/me/code/api && claude --resume 7c3d9e40-1f2a-4b6c-8d5e-9a0b1c2d3e4f

  4 claude -p runs left out: ccs resume --all
  Open one: ccs resume <n>
```

`ccs resume <n>` launches through ccs, so with the active provider; the number is the one the last
`ccs resume` showed, whatever ended since. The printed command is plain `claude`.

How a session ended is read from what Claude Code writes, checked with its versions 2.1.300 and
2.1.357:

| What the files say | Shown as |
|--------------------|----------|
| Its process is running | Not listed |
| The transcript ends on the line Claude Code writes on its way out: `/exit`, Ctrl-C, terminal closed, SIGTERM | Not listed |
| The same, but Claude had not finished its turn | Closed in the middle of a turn |
| No such line, or the session file of a process that is gone | Cut off |
| Claude Code older than 2.1.300, or newer than 2.1.357 while no other session shows that it still writes that line, a session opened by another program (editor extension, desktop app) or in the background, a folder shared with a container | Unknown, with the reason |

- **An orderly shutdown looks like closing the terminal.** A restart from the menu lets Claude Code
  end properly: a session that was waiting for you is then not listed, only one at work is.
- A sub-agent is counted when its own transcript stops halfway and nothing later says how it ended.
  When a transcript is too long to be sure of all of them, the line says `at least`.
- Only the end of each transcript is read: 64 KB, up to 4 MB when there is no message in it.
- These files are not a documented format, and a later Claude Code can change them. The picker of
  `claude --resume` lists sessions however they ended.

Requires [jq](https://jqlang.org).

## Packs

A pack is a named set of documented Claude Code settings that ccs writes into
`~/.claude/settings.json` — and takes back exactly.

```sh
ccs pack                       # Every pack: on, off or partial, with a one-line summary
ccs pack on privacy no-trace   # Turn some on (several at once is fine)
ccs pack on all                # Or every one (except bypass, which is named)
ccs pack status guard          # Each item of one pack, ok or not
ccs pack off guard             # Put back what was there before
```

**Requires [jq](https://jqlang.org)**, like `ccs notify`.

| Pack | What it does |
|------|--------------|
| `privacy` | Nothing reaches Anthropic beyond the conversation itself |
| `no-trace` | Nothing you publish names Claude Code |
| `guard` | Secrets, force pushes and wipes out of reach — in `bypassPermissions` too |
| `quiet` | No tips, prompt suggestions or plugin suggestions |
| `autonomous` | Long unattended runs that do not stall (turns `guard` on) |
| `bypass` | No prompts: commands and edits run without asking, Claude asks no questions (turns `guard` on) |

### privacy

| Setting | Stops |
|---------|-------|
| `env.DISABLE_TELEMETRY=1` | usage metrics |
| `env.DISABLE_ERROR_REPORTING=1` | crash and error reports |
| `env.DISABLE_BUG_COMMAND=1` | `/bug`, which uploads the session transcript |
| `env.CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1`, `feedbackSurveyRate=0` | the "how is Claude doing?" survey |
| `feedbackDrafts="off"` | model-drafted feedback |
| `autoUploadSessions=false` | mirroring local sessions to claude.ai |
| `disableRemoteControl=true`, `remoteControlAtStartup=false` | Remote Control, which relays sessions through claude.ai |
| `inputNeededNotifEnabled=false`, `agentPushNotifEnabled=false` | mobile push notifications, which carry what Claude asks |

- **The auto-updater stays on.** `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` would cover most of the
  table at once, but it also stops updates, and a missed security fix costs more than a version check.
- **Your conversation still reaches Anthropic**: prompts, code and tool results are how the model
  answers. Whether they train Claude is an account setting, at
  [claude.ai/settings/data-privacy-controls](https://claude.ai/settings/data-privacy-controls).
- claude.ai connectors (Gmail, Drive…) and synced claude.ai skills are left alone: they are things
  you chose to connect, not things Claude Code sends behind your back. `disableClaudeAiConnectors`
  and `syncClaudeAiSkills` turn them off by hand.

### no-trace

The settings are the reliable part — Claude Code then never writes an attribution in the first place:
`attribution.commit=""`, `attribution.pr=""`, `attribution.sessionUrl=false`, and the deprecated
`includeCoAuthoredBy=false` for older versions sharing the same file.

A `PreToolUse` hook is the safety net for everything the settings do not cover — a model that
writes one anyway, an instruction in a skill, a template. It refuses, before it runs:

- a `git commit|tag|notes|merge` or `gh|glab pr create|edit|comment…`, `issue`, `release`, `api -f`
  command, in `Bash` or `Monitor`, whose text — or the file it reads its message from (`-F`, `--file`,
  `--body-file`) — carries `Co-Authored-By: Claude`,
  `noreply@anthropic.com`, "Generated with Claude Code", a claude.ai session link or `Claude-Session:`;
- any MCP tool call (a GitHub or Gmail connector) whose input carries one.

Claude gets the reason and rewrites the text. Searching for those strings (`grep`, `git log`) is not
publishing and is never refused, not even next to a `gh pr list` or a `git commit` in the same command.

### guard

For `bypassPermissions`, where nothing asks first. Two layers, both checked in that mode — deny rules
and `PreToolUse` hooks apply in every permission mode:

- **Deny rules** for Claude's own file tools: `Read`/`Edit` of `~/.ssh`, `~/.aws`, `~/.gnupg`;
  `Read` of `~/.config/gh`, `~/.config/gcloud`, `~/.kube`, `~/.docker/config.json`, `~/.netrc`,
  `~/.npmrc`, `~/.pypirc`, `~/.claude/.credentials.json`, and every `.env` / `.env.*` (templates
  included — `cat .env.example` still works through Bash).
- **A hook on `Bash` and `Monitor`** that refuses: reading, copying or writing to those credential
  stores in a home folder, the macOS keychain (`security find-*-password`), printing every environment
  variable (`env`, `printenv`), reading a `.env` file, `git push --force` / `-f` / `--mirror` /
  `+refspec` (`--force-with-lease` is allowed), `curl … | sh` and `sh -c "$(curl …)"`, `--no-gpg-sign` /
  `commit.gpgsign=false`, and `rm -r` on what cannot be lost: `/` and any folder at its top, `~`,
  `~/Documents`, `~/Desktop`, `~/Downloads`, `~/Library`, `~/Pictures`, `~/Movies`, `~/Music`,
  `~/Videos`, the folder the session is in and those above it, and `"$DIR"/*`, which is `/*` when
  `DIR` is empty (`"${DIR:?}"/*` is allowed). It follows `cd`, and looks inside `bash -c '…'`,
  `eval`, `ssh host '…'` and `$(…)`.

The hook cuts a command the way a shell does, so what is only text is never refused: a commit message or
a `grep` pattern that mentions `rm -rf ~`, `env` or `~/.ssh`. Neither is what shows no secret:

- `ls ~/.ssh`, `test -f ~/.npmrc`, `ssh -i ~/.ssh/key`, `~/.ssh/config`, `known_hosts` and `*.pub`, or the
  `.npmrc` of a project;
- the names without the values (`env | cut -d= -f1`, `cut -d= -f1 .env`), a count (`grep -c TOKEN .env`),
  an edit in place (`sed -i`), a template (`.env.example`, `.env.selfhost.example`);
- an unsigned commit in a repository that the same command creates with `git init`: a test fixture.

The hook is a script written by `ccs pack on`, so a new version of ccs does not change it by itself:
`ccs doctor` says when it is not the one of your ccs, and `ccs pack on guard` rewrites it.

A hook is a guard rail against accidents, not a sandbox against an adversary: a command built to
dodge a pattern can. For hard isolation, Claude Code's own `sandbox` settings are the tool.

### quiet

`spinnerTipsEnabled=false`, `promptSuggestionEnabled=false`, and the built-in plugin-suggestion
plugin (`cc-plugin-you-should-know@builtin`) off.

### autonomous

`autoContinueAtUsageLimit=true` (wait for the limit to reset, then continue), `autoCompactEnabled`,
`switchModelsOnFlag=true` (keep going on another model rather than pause), `askUserQuestionTimeout="10m"`
(a question left unanswered goes on with what was selected) and `fileCheckpointingEnabled` (so
`/rewind` can undo). Nobody is watching, so `pack on autonomous` **turns `guard` on**. Overnight, add
`ccs caffeine on`.

### bypass

Claude stops asking before it runs a command or edits a file: `permissions.defaultMode="bypassPermissions"`
makes every session start in that mode, and `skipDangerousModePermissionPrompt=true` skips the
confirmation Claude Code shows when it does.

That mode still asks about one thing: an `rm` it takes for dangerous (`rm -rf logs/*/`), or a command it
cannot parse well enough to rule one out. No allow rule answers that prompt, so a `PermissionRequest`
hook does, for `Bash` and `Monitor`, in `bypassPermissions` only — any other mode still asks, and so
does the approval of a plan. What `guard` refuses never gets that far. An `rm -rf` it does not refuse
runs unasked: keep a backup. (Claude Code's own `CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS`
has no effect next to the deny rules of `guard`.)

Two deny rules remove the other things that wait on you, which no permission mode covers: `AskUserQuestion`,
the multiple-choice question Claude asks mid-task, and `EnterPlanMode`, with which it stops for you to
approve a plan. Claude picks for itself and goes on; the plan mode you choose with `Shift+Tab` still works.
Nothing asks any more, so `pack on bypass` **turns `guard` on**, like `autonomous`: the deny rules and the
hook still refuse secrets, force pushes and wipes in that mode. `Shift+Tab` still switches one session back
to a mode that asks.

It is **never part of `pack on all`** — skipping every confirmation has to be asked for by name.
`pack off all` does turn it off, and gives back the mode you had before.

### Without guard

`ccs pack off guard` turns it off even when `autonomous` or `bypass` is on, and names the ones that counted
on it. They stay on, and turning them on again later leaves `guard` off, until `ccs pack on guard`. With
`bypass` on and `guard` off **nothing asks and nothing is refused**: the `rm` prompt that Claude Code keeps
in `bypassPermissions` is answered yes too. `ccs doctor` keeps a warning about it.

```sh
ccs pack on autonomous bypass && ccs pack off guard   # leave, and let it work
```

### How it stays reversible

- The first `ccs pack on <name>` records the previous value of every item in
  `~/.claude-provider/packs-state.json`; turning it on again re-applies without re-recording, except an
  item that a newer ccs added to the pack.
- Files are written in place of the old one, never half-written, with the mode they had. A
  `settings.json` that is a symlink (dotfiles) stays one; so does `~/.claude-provider/config`.
- `ccs pack off <name>` restores each value — **except one you changed since**, which is yours. A
  deny rule you already had before `guard` is never removed; neither is a hook of yours.
- No setting belongs to two packs, so turning one off never undoes another, in any order.
- `ccs doctor` lists the packs that are on, warns when one has drifted, and warns when
  `bypassPermissions` runs without `guard`.
- `ccs purge` keeps the settings — they depend on nothing ccs owns, and purging ccs should not
  quietly turn telemetry back on — but detaches the hooks, whose scripts it deletes. `ccs pack off
  all` first reverts everything.
- Hook scripts live in `~/.claude-provider/hooks/pack-<name>.sh`; `ccs sync` strips and reattaches
  them like the notify and sync hooks.

## Keep the machine awake

A long agent run and a laptop that sleeps at 15 minutes do not mix. `ccs caffeine on` holds an OS
sleep assertion for **exactly** as long as the claude process lives, then lets normal sleep
behaviour return on its own — whether the session exits, crashes or you Ctrl-C it. No permanent
system setting is changed.

```sh
ccs caffeine on              # Every session from now on
ccs caffeine on display      # ...and keep the screen lit too
ccs caffeine status          # Show the state and the exact wrapper
ccs caffeine off             # Back to normal sleep

ccs --caffeine               # Just this session
ccs --caffeine=display -p "long refactor"
ccs --no-caffeine            # Let this one sleep, whatever the config says
```

Two modes, because keeping the screen lit all night is rarely what you want:

| Mode | macOS | Linux (systemd) | Effect |
|---|---|---|---|
| `system` (default) | `caffeinate -ims` | `--what=sleep` | Machine stays awake, screen may sleep |
| `display` | `caffeinate -dims` | `--what=sleep:idle` | Screen stays lit too |

Linux falls back to `gnome-session-inhibit` when `systemd-inhibit` is absent.

**Platform support**, in full:

| Platform | Keep-awake |
|---|---|
| macOS | ✅ `caffeinate` |
| Linux (systemd) | ✅ `systemd-inhibit` |
| Linux (GNOME, no systemd) | ✅ `gnome-session-inhibit` |
| Linux, neither present | ⚠️ warns, launches normally |
| WSL | ⚠️ warns — a Linux VM cannot keep the Windows host awake, set it in Windows' power settings |
| Git Bash / MSYS / Cygwin | ⚠️ warns, launches normally |
| anything else (BSD…) | ⚠️ warns, launches normally |

There is no native Windows support: `ccs` is a POSIX shell script and cannot run there. In every
⚠️ case the session launches exactly as it would have — a missing keep-awake tool is never fatal,
and never silently pretends to have worked.

Two things worth knowing:

- A sleep assertion is a running process, not an environment variable, so `eval "$(ccs env)"`
  cannot carry it. Launch through `ccs` to get it (`ccs env` says so on stderr when caffeine is on).
- It prevents sleep, not a power cut. Commit your progress on long tasks.

The state lives in `[_defaults] caffeine=` in `~/.claude-provider/config` — nothing outside
`~/.claude-provider/` is touched, so this is *not* an exception to the zero-interference principle.

Not using `ccs`, or on native Windows? [claudfeine](https://github.com/maxgfr/claudfeine) is the
same idea as a standalone wrapper around `claude` (and `codex`), and ships a PowerShell wrapper
built on `SetThreadExecutionState` for Windows.

## Relaunch when the usage limit resets

```sh
ccs relaunch on                    # from now on
ccs --relaunch -p "finish the migration"   # this session only; --no-relaunch turns it off once
```

Claude Code stops on `You've hit your session limit · resets 1:10am (Europe/Berlin)`. With
relaunch on, ccs stays as claude's parent instead of `exec`ing it, reads that line when the session
ends on it, waits until the reset — keeping the machine awake if caffeine is on — then runs
`claude --continue` with the same provider and arguments, so the conversation picks up where it
stopped.

- **Interactive** — claude does not exit on the limit. Quit it after the message (Ctrl-C twice or
  `/exit`) and ccs takes over: it prints when it will be back and waits.
- **`-p` / piped** — automatic: claude exits with the message, ccs waits and reruns it. Give the
  prompt as an argument rather than on stdin, since stdin is gone by the second run.
- The relaunch is `claude --continue …`, the most recent conversation in the current directory. A
  `--continue` / `--resume` already in the arguments is respected, not duplicated.
- On a terminal the output is recorded through `script(1)` (macOS, util-linux, busybox) so the TUI
  keeps a real tty; on a pipe, through `tee`, stdout and stderr kept apart. The recording is a temp
  file removed as soon as the session ends — nothing is stored. Without `script`, ccs warns and runs
  claude as usual.
- The session wording (`resets 1:10am`) and the weekly one (`resets Sep 5 at 9am`) are both read,
  with the time zone in parentheses. If the reset time cannot be read, ccs says so and exits with
  claude's status.
- Ctrl-C during the wait gives up. For an overnight run combine it with caffeine:
  `ccs --relaunch --caffeine -p "…"`. `ccs env` cannot carry it, like caffeine.
- Launches started by an agent session (Claude Code, Codex, OpenCode) skip it unless
  `--relaunch` is given — a child waiting hours for a reset would block the agent that called it.
  `ccs status` keeps showing the configured value. See
  [Using ccs from an agent](#using-ccs-from-an-agent-claude-code-codex-opencode).

## Using ccs from an agent (Claude Code, Codex, OpenCode)

An agent working in a Claude Code, Codex or OpenCode session can run other models through ccs
itself, headless:

```sh
ccs with deepseek -p "review this diff" --output-format json
ccs with zai/glm-5.1 -p "summarise the failing tests" --output-format json
```

- stdout is claude's alone (every ccs line goes to stderr), so the JSON pipes straight into `jq`.
- No `< /dev/null` needed, and several calls can run in parallel — `ccs with` saves nothing, so
  concurrent launches on different providers do not step on each other.

Each agent marks the environment of the commands it runs. When ccs sees any of these markers set
(and not `0`), the launch is *nested*:

| Agent | Marker |
|-------|--------|
| Claude Code | `CLAUDECODE=1` (also `AI_AGENT=claude-code_<version>_agent`) |
| OpenCode | `OPENCODE=1` (also `AI_AGENT=opencode`) |
| Codex CLI | `CODEX_THREAD_ID` or `CODEX_CI=1` (Codex sets no `AI_AGENT`) |
| Any other agent | `AI_AGENT`, the shared convention — ccs names it by its value |

`AGENT` (also set by OpenCode) and `CI` are deliberately ignored: the first is too common a name
to mean an agent, and a plain CI job is not an agent session.

A nested launch (`ccs`, `ccs launch`, `ccs with`) changes three defaults so a child never stalls
its caller:

| Default | Why |
|---------|-----|
| `CLAUDE_CODE_MAX_RETRIES=3` is passed to claude, unless you set your own | Some providers answer HTTP 429 for errors no retry fixes — Z.AI for a model outside the plan (`1311`) or no balance (`1113`). Claude Code's default backoff makes that look like a hang for minutes; with 3 retries it fails in seconds with the provider's message |
| Relaunch is off (`--relaunch` still turns it on) | A child that hits the usage limit would otherwise wait for the reset, possibly hours |
| The auto launch sync is skipped | Parallel children would race on one working copy, and a child is a one-off call, not the start of a session worth syncing for. Explicit `ccs sync push/pull` still run |

Caffeine is unchanged, and so is `ccs env` (it is not a launch). The launch line on stderr ends in
`nested` when these defaults apply; nothing else is printed. `ccs doctor` adds one line naming the
agent and the marker it saw, and `ccs status` names the agent when it skips a configured relaunch.

`CCS_NESTED=0` turns the detection off whatever the markers say; `CCS_NESTED=1` turns nested mode
on without any marker, for scripts and CI that drive ccs the same way.

## Config backup & sync

Reinstalling Claude Code means rebuilding your global `CLAUDE.md`, your settings, your skills and
your commands by hand. `ccs sync` backs up **the part of `~/.claude` that makes a good install** to
a GitHub gist or a private repo, and puts it back on any other machine.

```sh
ccs sync init --gist-new       # create a secret gist (or --repo-new <name>)
ccs sync push                  # back up ~/.claude
ccs sync status                # remote, scope, last sync, what would push

# on the new machine
ccs sync init --gist <id>
ccs sync pull                  # restore

# somebody else's setup, without adopting their remote
ccs sync import <gist-url>
```

### What is backed up

An **allow-list**, never a deny-list — a lived-in `~/.claude` runs to gigabytes of transcripts and
job state, none of which helps you reinstall:

| Backed up | Never leaves the machine |
|-----------|--------------------------|
| `CLAUDE.md` | `projects/`, `jobs/`, `transcripts/`, `plans/` |
| `settings.json` | `history.jsonl`, `shell-snapshots/`, `file-history/` |
| `agents/`, `commands/`, `skills/`, `output-styles/`, `hooks/` | `.credentials.json`, `~/.claude.json` |
| `plugins/installed_plugins.json`, `plugins/known_marketplaces.json` | `settings.local.json`, every cache |
| | `skills/synced/` and `skills/.trash/` — Claude Code's own, synced from claude.ai |

`skills/synced/` is downloaded again by Claude Code on every machine signed in to the account, so it
is never pushed; a mirror pull leaves the local copy (and the trash) in place rather than deleting
it with the rest of `skills/`.

Three things happen on the way out, so the config actually works when it lands:

- **Symlinks are dereferenced.** A `skills/` directory full of links into another checkout is
  copied by content — otherwise the other machine gets dangling links. On the way back, a link
  whose target exists is **left a link**: that checkout is the skill's source of truth, and a pull
  never freezes it into a copy. The same goes for a `CLAUDE.md` or `settings.json` linked from
  your dotfiles. Only where the target is missing — a new machine — does the
  backed-up copy take its place.
- **`$HOME` is replaced by a placeholder** in every text file, and restored on pull. A `statusLine`
  command or a hook path survives a move to a machine with a different home directory.
- **ccs's own hook entries are stripped** from `settings.json` and re-attached from local state on
  pull, so you never inherit hooks pointing at scripts your machine does not have.

**What a `.gitignore` excludes stays on this machine.** A skill's own rules, those in
`~/.claude/.gitignore`, those of the checkout it is in or linked from (`.git/info/exclude` and a
`core.excludesFile` of its own included) and your global ones all count: a `.env`, a data folder or a virtualenv is never
published, and a pull never deletes it. A linked skill that its checkout ignores as a whole is still
published, without what the checkout's other rules exclude. `ccs sync push` lists what it left out; `ccs sync status` and
`ccs doctor` show it too, for the automatic syncs. The cost: an ignored `dist/` does not reach your
other machines either. If you want one to, un-ignore it in that skill's `.gitignore`
(`!dist/`). A `.git` or `node_modules` directory is never published, whatever the rules say,
and neither is a file whose name holds a newline.

When your global rules, or `~/.claude/.gitignore`, exclude `CLAUDE.md`, `settings.json` or a whole folder such as `commands/`,
ccs does not publish it from this machine and does not delete it either: the remote and your other
machines keep the version they have, and the push says which rule file to change.

If any earlier sync had published an ignored file, even one that you deleted since, the next push
removes it from the current version and says so — but **the history of the gist or repo keeps it**. Change every secret in it,
and to erase it delete that remote and `ccs sync init` a new one.

**Update ccs on every machine that shares the remote.** With 1.17.1 or older, and
after a downgrade to one, a pull deletes the ignored files from `~/.claude`, since the remote does not
have them: they are then only in the snapshot that the pull took first. A machine on 1.17.2 reads what
newer versions push, and they read what it pushes, but until you update it, it still publishes the deletion of a file
that it cannot read, and brings back a linked skill that another machine deleted.

A **secret scan** runs before every push and refuses to publish anything shaped like a credential
(`sk-ant-…` and other `sk-…` keys, GitHub, GitLab, HuggingFace, Slack, npm, Google and AWS tokens, private key blocks, an `apiKey`
field, a URL with a password such as `postgres://app:…@db.internal`, and a value of 12 characters or
more, letters and digits, given to a name such as `DB_PASSWORD`, `GITHUB_TOKEN` or `API_KEY`).
Variables, placeholders such as `YOUR_API_KEY` and local or `example.com` addresses pass. It names the file and line, not the secret. `--force` overrides it.

### Gist or repo

Both are git remotes, so it is one engine. The difference is cosmetic: GitHub's gist UI hides
subdirectories, so a gist stores a flat tree with `/` percent-encoded
(`skills%2Fmy-skill%2FSKILL.md`) and a repo stores the real one. `ccs sync pull` and
`ccs sync import` rebuild the tree either way.

`git` is required. `gh` only for `--gist-new` / `--repo-new` — otherwise pass a URL you already
have. Pushing uses your existing git credentials (SSH key or the `gh` credential helper).

### Restoring, and what a pull can cost you

A pull **mirrors** the remote: a file deleted there is deleted here, and what you edited or added here
since the last push is replaced or removed (it stays in the snapshot below). With `--additive` (or `prune=false`) a pull **deletes nothing and overwrites
no edit**: it adds the files that are missing here and updates those you did not change since the last
sync. What it leaves although the remote has another version, it names; the next push merges your
version into the remote's, or replaces it where both changed the same lines.
`sync import --additive` has no earlier sync to compare with, so every file that is here stays.

Either way `~/.claude` is snapshotted into
`~/.claude-provider/sync-backup/<timestamp>/` before a single byte is written, and
`--dry-run` shows the change first and writes nothing. If a restore is killed halfway, the next sync
completes it before anything else and keeps what you changed in between; a preview says so and stops.

**A file that ccs cannot read, copy or write stops the sync**, with its name and a non-zero exit code:
nothing is pushed or restored, and `~/.claude` stays or is put back as it was. The same goes for a
`settings.json` that is not valid JSON, here or in the backup. A file that a `.gitignore` excludes
stops nothing.

A rule you added to a `.gitignore` and did not push yet is kept,
added to the remote's version: without it the files it keeps here would go out with the next push.

Two machines can push in turn: a push folds the other one's changes in and never undoes them. When
both changed the same lines, `push` refuses; `ccs sync pull` then takes the remote's version and
leaves yours in the snapshot. `sync import` treats what it reads as someone else's: symlinks in it
are ignored, and `--with-ccs` never changes the endpoint of a provider you have a key for.

### Automatic sync

**Manual by default.** Two opt-in triggers:

```sh
ccs sync auto on      # sync at the start of every `ccs` launch
ccs sync hooks on     # sync on Claude Code session start / end
```

Both wait for a first sync by hand, on an empty remote too: run `ccs sync push` or `ccs sync pull`
once (the same after a new `ccs sync init`). After that they sync **both ways**: what you changed here is pushed, what another machine pushed is restored,
so an edit made between two sessions is never lost. Only one sync runs at a time. No pull writes through a link (`CLAUDE.md` in your dotfiles, a
linked skill), and only `ccs sync pull` merges the ccs config. When another machine changes one of
these, the automatic sync leaves its version on the remote until you edit yours. When another machine
deletes a linked skill, your link stays and no push publishes it again, until you edit the skill;
`ccs sync push` names it.

`auto on` gets a five-second budget and can never stop Claude Code from starting: an unreachable
remote, a conflicting history or a detected secret produces a warning and the launch continues.
`hooks on` installs `SessionStart`/`SessionEnd` hooks alongside the notification ones — the two
families are independent, so `ccs notify off` does not unhook sync.

A launch run from inside an agent session (Claude Code, Codex, OpenCode) skips the `auto` sync:
the session that started it already had its chance to sync, and parallel children would race on
one working copy. `CCS_NESTED=0` brings it back — see
[Using ccs from an agent](#using-ccs-from-an-agent-claude-code-codex-opencode).

### Syncing the ccs config too

Off by default. Turn it on to carry your providers, models and context pins across machines:

```ini
[_sync]
include_ccs=true
```

Every `api_key=` — commented out or not — is blanked before the file leaves the machine, and the `[_sync]` section itself is
stripped so nobody importing your config ends up pointing at your remote. On the way back in, a key
is only ever written when the local one is empty — **a pull can never cost you an API key**. An
additive pull also keeps every value you changed since the last sync.

> **Note:** `ccs sync` is another exception to the zero-interference principle: `pull` and
> `import` write into `~/.claude`. Both are explicit commands, both snapshot first, and nothing
> outside the allow-list above is ever read or written. `ccs sync off` forgets the remote and
> leaves every file alone.

## Check your install

```sh
ccs doctor
```

One line per check, read-only. `ok` / `warn` / `fail`; the exit status is 1 only when something is
actually broken. Its only network call is a `git ls-remote` on the sync remote, when one is set,
bounded by the same 5 s budget as the auto sync and never prompting for a password:

- **fail** — `claude` missing from `PATH`; the active provider has no key or is gone from the
  config; that config, `~/.claude/settings.json` or the state of the packs cannot be read; `~/.claude/settings.json` is not valid JSON; a ccs hook in it points to a script that no
  longer exists (regenerate with `ccs notify on` / `ccs statusline on` / `ccs sync hooks on`, or detach with `off`); the
  sync remote does not exist or refuses git's credentials — with the fix: create it
  (`ccs sync init --repo-new <name>`), correct the URL (`ccs config set _sync remote <url>`), or
  turn sync off (`ccs sync off`)
- **warn** — an optional tool is missing (`jq`, `git`, `llm-models`) with what that switches off;
  `model=auto` is configured but llm-models is missing or older than 1.4 (no `latest` command);
  caffeine is on but no keep-awake tool works here (WSL included); a config section the parser
  skips; the status line script was written by another ccs version or before the last change of
  `[_statusline]` (`ccs statusline on` renews it); permissions looser than `700` on `~/.claude-provider` or `600` on `config` / `active`;
  the sync remote could not be reached at all (offline, DNS, timeout — not claimed missing)
- **info as ok** — the active provider, the sync remote (reachable) and whether its working copy
  exists; a status line that starts Node or Bun at every refresh; when run from inside an agent,
  which agent and the nested defaults its launches get

## Shell integration

Add to `~/.zshrc` or `~/.bashrc` so `ccs use` automatically exports env vars to your current shell:

```sh
ccs() {
    if [ "${1:-}" = "use" ]; then
        command ccs "$@" && eval "$(command ccs env)"
    else
        command ccs "$@"
    fi
}
```

Tab completion for commands, subcommands and the providers in your config:

```sh
eval "$(ccs completion zsh)"     # ~/.zshrc, after compinit
eval "$(ccs completion bash)"    # ~/.bashrc
```

The script is static: it reads provider names straight from `~/.claude-provider/config` and never
runs `ccs` while you type. It completes the `ccs()` function above too, since it carries the same
name.

## How it works

`ccs` sets the provider's env vars in its own process, then `exec`s `claude` — they only exist in that process and what it starts. Your shell and `claude` are never affected. The key is passed in the environment only, never on a command line: an argv is readable by every local user (`ps`), an environment only by you.

```
claude          → normal Claude Code, no ccs involvement
ccs             → Claude Code with provider env vars (scoped to that process)
ccs use claude  → ...and with no env vars at all: normal Claude Code, wrapped
```

`ccs` also **scrubs conflicting inherited vars** (unsets them) before launching: a stale `ANTHROPIC_BASE_URL` or tier model left in your shell by a previous `eval "$(ccs env)"` for another provider can't leak into the launch. Likewise, `eval "$(ccs env)"` for native Anthropic unsets the third-party tier vars it may have exported before.

If **no provider is configured at all** (no active provider, no API key in the defaults), `ccs` warns and launches vanilla `claude` instead of failing.

With `ccs caffeine` on, the keep-awake tool is spliced into that same `exec`, in front of `claude` — `exec caffeinate -ims claude ...` — so the sleep assertion is scoped to the claude process exactly like the env vars are, and claude's exit status still reaches your shell.

On the native login (`ccs use claude`) every variable in the table below is **unset**, not set:
that branch unsets them and `exec`s nothing but `claude`, plus the keep-awake wrapper.

| Variable                      | When                                                 |
|-------------------------------|------------------------------------------------------|
| `ANTHROPIC_BASE_URL`            | Third-party providers only (unset for native)      |
| `ANTHROPIC_AUTH_TOKEN`          | Third-party providers only (avoids API key prompt) |
| `ANTHROPIC_API_KEY`             | Native Anthropic only                              |
| `ANTHROPIC_MODEL`               | Always — except `[anthropic]` with `model=auto` (unset) |
| `ANTHROPIC_DEFAULT_OPUS_MODEL`  | Third-party — maps to `opus_model` in config       |
| `ANTHROPIC_DEFAULT_SONNET_MODEL`| Third-party — maps to `model` in config            |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Third-party — maps to `haiku_model` in config      |
| `CLAUDE_CODE_SUBAGENT_MODEL`    | Third-party — uses `model`                         |
| `ANTHROPIC_SMALL_FAST_MODEL`    | Third-party — uses `haiku_model`                   |
| `CCS_PROVIDER`                  | Any provider but the native login — its name, for the status line |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS`| Third-party — the model's real context window      |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | Third-party — the model's real output limit        |

The provider and model chosen with `ccs use` are persisted in `~/.claude-provider/active` so `ccs`
works across shell sessions. The key, endpoint and tier models are read from the config at every
launch, so editing `api_key=` is enough — no need to run `ccs use` again. With `model=auto` it is
the spec that is persisted, and the pick is resolved again at every launch (from the 24-hour cache
when it is fresh). Run `ccs reset` to go
back to plain `claude` (keys stay in the config), or `ccs purge` to remove all ccs data.

Everything ccs owns lives in `~/.claude-provider/`: `config`, `active`, `models-cache`,
`hooks/` (notify, status line, sync, packs), `statusline-state.json` (the status line you had before) and
`statusline/` (its position in the transcript of recent sessions), `resume-list` (the session ids `ccs resume` last numbered), `packs-state.json`, `sync/` (the git working copy) and `sync-backup/` (the snapshots taken
before a restore). `ccs reset` clears `active` and the default that `ccs use` saved with it (one you set by hand to another provider stays); `ccs purge` removes the lot.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
