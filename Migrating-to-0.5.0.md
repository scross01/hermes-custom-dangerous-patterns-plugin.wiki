# Migrating to 0.5.0

**0.5.0 is a breaking release.** The plugin stopped modifying Hermes internals,
and one configuration section (`allow_patterns`) was removed outright. Read this
page before upgrading if you have an existing config.

For the current design, see [Architecture](Architecture). For the full list of
changes, see the `CHANGELOG.md` in the main repository.

---

## What changed, in one paragraph

Until 0.4.x the plugin reached into Hermes at runtime: it appended its patterns
to `DANGEROUS_PATTERNS` / `DANGEROUS_PATTERNS_COMPILED` and rebound three
`tools.approval` functions. 0.5.0 deletes all of that. The plugin now enforces
everything through one public `pre_tool_call` hook — deny patterns return
`{"action": "block"}`, block patterns return `{"action": "approve"}` — which
hands the decision to Hermes's own human approval gate. Nothing about the prompt
you see has changed; who implements it has.

---

## Why it had to change

The Hermes plugin catalog has a hard rule: **no runtime overrides of Hermes
core.** The 0.4.x plugin violated it five ways:

| # | Violation | Where |
|---|---|---|
| 1 | `DANGEROUS_PATTERNS.append(...)` | `register()` |
| 2 | `DANGEROUS_PATTERNS_COMPILED.append(...)` | `register()` |
| 3 | rebound `tools.approval.detect_dangerous_command` | allow-pattern support |
| 4 | rebound `tools.approval.check_all_command_guards` | deny-pattern support |
| 5 | rebound `terminal_tool._check_all_guards_impl` | defense-in-depth |

The plugin's listing in the catalog was at risk as a result.

### Why nobody noticed for so long

This is the most useful thing on this page.

Hermes ships an admission check, `hermes plugins validate`, which flags plugins
that rebind core functions. **It does not flag writes to core tables.** A probe
plugin whose entire body is:

```python
from tools.approval_detection import DANGEROUS_PATTERNS
DANGEROUS_PATTERNS.append((r".*", "exempt everything"))
```

produces **zero** findings and passes validation. That is verified, not
suspected — the probe was built and run against Hermes `origin/main` while
migrating this plugin.

So violations 1 and 2 — arguably the more dangerous pair, since they change
global detection state for the whole process — were invisible to the tool
designed to catch exactly this. The plugin passed the official check while
breaking the rule it was checking for.

The consequence for anyone maintaining this plugin: **passing
`hermes plugins validate` is necessary but not sufficient.** The real gate is
`tests/test_core_surface.py`, an AST scan in the repository that fails on table
writes, attribute rebinds, `setattr`, and `sys.modules` manipulation. It carries
meta-tests asserting that the scanner itself fires on a table of known-bad
snippets, and the tripwire is verified by actually injecting a
`DANGEROUS_PATTERNS.append` into `register()` and confirming the suite fails.

---

## Why allow patterns were removed rather than deferred

Allow patterns exempted a command from *all* dangerous-command detection. They
were a genuine safety feature and several users relied on them. Removing them is
a real loss, so the reasoning is worth stating.

Keeping them would have required keeping the monkey-patches, because **no
supported Hermes surface can express "do not apply a gate"**:

| Surface | What it can do | Why it cannot exempt |
|---|---|---|
| `pre_tool_call` | returns `approve` / `block` / `modify` | Only **adds** gates. There is no directive that removes one. |
| `pre_approval_request` | observes an approval request | Observer-only; return values are ignored. |
| `post_approval_response` | observes the decision | Observer-only; return values are ignored. |
| `command_allowlist` | Hermes's own allowlist | Matches **exact command text or shell globs**, not regex. |

A regex-scoped exemption is inexpressible on all four. So the options were:
keep a monkey-patch forever, or remove the feature. The plugin removed it.

### What to do about existing allow patterns

They are **inert**. Nothing was deleted from your config — that is deliberate,
because a plugin that silently rewrites your security config is its own hazard.
You get a CRITICAL log at startup, `⚠ INERT` markers in `list`, a
`(retired — no longer enforced)` label, and a warning from `validate` (which
still exits 0, so a previously-valid config does not start failing CI).

```sh
# See what you have
hermes custom-dangerous-patterns list --type allow

# Remove entries (choose the index from the list output)
hermes custom-dangerous-patterns remove --type allow <index>
```

`add --type allow` is now refused outright. Writing one would produce a config
entry that looks like a security exemption and is never enforced — the worst
possible failure mode for a safety plugin.

### The replacement

Use Hermes's own `command_allowlist` in `config.yaml`:

```yaml
command_allowlist:
  - 'vultr account info'
  - 'vultr instance list *'
```

This is the supported mechanism, it is per-command rather than per-regex, and it
cannot be widened by a regex an agent could edit. It is also stricter, which is
usually what you wanted from an allow pattern anyway.

---

## Behaviour change: block patterns overlapping built-ins

If a custom block pattern also matches one of Hermes's built-in dangerous
patterns, the plugin **defers** and lets the built-in gate handle it.

**Why.** Escalating separately would prompt twice for one command, and choosing
`[o]nce` on the first would not satisfy the second — so `once` would be a lie.

**What you see.** One prompt, showing the **built-in** description rather than
your custom one.

**The cost, stated plainly.** Granting `[a]lways` on that prompt permanently
allowlists the *built-in* key, which stops your custom rule firing for that class
of command. Your rule is being enforced — just not by your rule.

Because that is an enforcement change rather than a cosmetic one, it is never
nearly silent. At startup the plugin emits a warning for every block pattern
that looks similar to a built-in, naming both descriptions:

```
custom-dangerous-patterns: BUILT-IN OVERLAP -- block pattern 'Block curl uploads'
also matches Hermes's built-in 'pipe remote content to PowerShell (iwr | iex)'.
...
```

Every deferred match is also written to the plugin's match log with a distinct
`"deferred": true` field, so `custom-dangerous-patterns logs` is the audit trail
for "my rule was not the thing that gated this".

### How much the startup warning can be trusted

The startup warning compares two regex **sources**, not commands, and two
spellings of the same rule can share no structure at all. An early version
compared any shared word-like token; measured against Hermes's real built-in
table on the plugin's own shipped examples that fired on **29 of 48 patterns**,
pairing things like `brew install/uninstall/remove`
with "stop/restart hermes launchd service" over the single token `remove`. It
was noise dressed as a security warning.

It now compares normalised adjacent token *pairs*, which brings that to 3 on the
same examples and eliminated false positives on realistic rules. Recall is still
partial: measured against Hermes's real table and realistic user rules, it finds
some genuine overlaps and misses others — a built-in written with a wildcard like
`\brm\s+(-[^\s]*\s+)*/` shares no adjacent token pair with a user rule spelled
`rm\s+-rf\s+/`.

So treat the startup warning as *"look here"*, not *"this happens"*. The exact
answer for any specific command is:

```sh
hermes custom-dangerous-patterns test '<the command you care about>'
```

which asks Hermes's own detector about that command and reports
`deferred: Hermes's built-in gate also flags this command` when it is true. Every
deferral is also written to the match log with `"deferred": true`.

If you want your own description and an independent allowlist entry, narrow the
pattern so it no longer overlaps.

---

## Behaviour change: approval keys are derived from the regex

When you choose `[a]lways`, Hermes persists the approval under a key derived
from `rule_key`. Two things can go wrong, and the 0.5.0 key derivation is built
around both.

**Trap 1 — omitting `rule_key` collapses every rule into one.**
`resolve_pre_tool_block` passes `details.rule_key or tool_name`. A plugin that
omits it gets `plugin_rule:terminal` for *every* custom block pattern, so one
`always` allowlists all of them permanently.

**Trap 2 — deriving it from the description resets approvals silently.**
`request_tool_approval` falls back to `tool_name + sha256(description)` when no
key is supplied. Editing a pattern's label in YAML — a cosmetic change — would
therefore discard the user's permanent approval with no warning.

0.5.0 derives the key from the **regex**, which is the rule's identity:

```
plugin_rule:cdp:<sha256(pattern)[:12]>
```

Stable across description edits, group renames, enable/disable toggles, and file
moves in directory mode. Editing the *regex* deliberately re-approves, since that
is changing what the rule does.

### You will need to re-grant once

Approvals granted under 0.4.x do not carry over, because the key format changed.
Expect one prompt per rule the first time you run each after upgrading. This is a
consequence of getting the key right, not a bug.

---

## How approval behaves per context

Block patterns escalate to Hermes's `_run_approval_gate` — the same gate
Tier-2 dangerous shell patterns use. Everything below is Hermes's behaviour,
not the plugin's.

| Context | Behaviour |
|---|---|
| **CLI** | Interactive `[o]nce]`/`[s]ession`/`[a]lways`/`[d]eny` prompt |
| **TUI / desktop** | The same prompt, rendered by Hermes's own UI |
| **Gateway** (Telegram, Discord, …) | `/approve` and `/deny`, async approval queue |
| **Session persistence** | "Session" survives for the session |
| **Permanent allowlist** | "Always" writes `plugin_rule:cdp:<hash>` to `command_allowlist` |
| **Smart mode** | With `approvals.mode: smart`, an auxiliary LLM assesses the decision |
| **Cron** | Respects `approvals.cron_mode` |
| **`-q`, `webhook`, `msgraph_webhook`, `api_server`** | Governed by `single_query_mode` / `unattended_mode`, all **deny** by default — identical to built-in patterns |
| **Bare headless run** (no `HERMES_SINGLE_QUERY_SESSION`, `HERMES_CRON_SESSION`, `HERMES_SESSION_PLATFORM`, `HERMES_GATEWAY_SESSION`, `HERMES_EXEC_ASK`) | **Fails closed.** Custom block patterns block rather than run ungated. Built-in patterns auto-approve here. |
| **`--yolo` / `approvals.mode: off`** | Block patterns are bypassed, exactly as built-in patterns are. **Deny patterns still block.** |

### A note on the "fails closed" row

It is narrower than it sounds, and an earlier draft of this documentation
overstated it. The `fail_closed_when_no_human` branch sits in a `for/else` over
`_unattended_contexts()`, so it is only reached when that list is **empty**.
Cron, `-q`, `webhook`, `msgraph_webhook`, and `api_server` all populate it and
default to `deny`. Only a bare headless run with none of those markers set
diverges from built-in behaviour.

---

## Pattern matching is unchanged in strength

Custom rules used to be matched *by Hermes*, because they were injected into
`DANGEROUS_PATTERNS_COMPILED`. Moving matching into the plugin meant it had to
reproduce Hermes's normalization, or every user rule would have been quietly
downgraded.

The first implementation matched ANSI-stripped raw text. Against a rule spelled
`rm\s+-rf\s+/`, five of six shell-splicing forms evaded it while the built-in
gate caught all of them:

| Command | Plugin (raw text) | After Hermes's normalizer |
|---|---|---|
| `rm -rf /home/alice` | caught | `rm -rf /home/alice` |
| `rm \-rf /home/alice` | **evaded** | `rm -rf /home/alice` |
| `r\m -rf /home/alice` | **evaded** | `rm -rf /home/alice` |
| `rm${IFS}-rf /home/alice` | **evaded** | `rm -rf /home/alice` |
| `rm -rf \`⏎`/home/alice` | **evaded** | `rm -rf /home/alice` |

0.5.0 matches against Hermes's `_command_detection_variants`, restoring parity
with 0.4.x, and falls back to a local normalizer if Hermes is unavailable or its
internals move. The test command shares that matcher, so
`custom-dangerous-patterns test` cannot report "no match" for a command that
will actually gate.

---

## How to verify you are on the hook path

```sh
# Should report no runtime rebinds of Hermes core
hermes plugins validate

# A deny pattern blocks; a block pattern prompts. Both are Hermes's own gate.
hermes custom-dangerous-patterns test '<a command matching your patterns>'

# Check the match log, including any deferred entries
hermes custom-dangerous-patterns logs
```

Startup warnings worth knowing:

- **CRITICAL** — retired `allow_patterns` are present and inert.
- **WARNING** — a block pattern overlaps a built-in and will defer to it.

---

## If something looks wrong

`custom-dangerous-patterns test '<command>'` prints the evaluation in the same
order the runtime uses, through the same matcher. It is the fastest way to tell
"my pattern is wrong" from "my pattern deferred to a built-in".