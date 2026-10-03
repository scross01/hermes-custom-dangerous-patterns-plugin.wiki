# Architecture

## How It Works

The plugin registers on Hermes startup via `register(ctx)`. During registration, it:

1. Resolves the config path (`HERMES_CUSTOM_PATTERNS_PATH`, else `~/.hermes/custom-dangerous-patterns/` directory or a single `.yaml` file)
2. Reads and validates the YAML, running integrity checks (config SHA-256 hash, protected pattern verification)
3. Compiles the block and deny regex patterns
4. Emits a CRITICAL log if retired `allow_patterns` are present, and a WARNING for each block pattern that overlaps a built-in
5. Registers exactly **one** `pre_tool_call` hook, which enforces every pattern
6. Registers the `custom-dangerous-patterns` CLI command group

**It modifies no Hermes internal.** No pattern table is written and no core
function is rebound. Enforcement happens entirely through the public hook
contract. Versions up to 0.4.x did inject into Hermes tables and rebind
`tools.approval` functions; that was removed in 0.5.0 — see
[Migrating to 0.5.0](Migrating-to-0.5.0) for why.

### Startup Sequence

```
Hermes startup:
  1. cli.py / run_agent.py starts
  2. Plugin discovery → register(ctx) runs
     → resolves the config path (env var → directory → single file)
     → reads and validates config (SHA-256 integrity, protected patterns)
     → compiles block and deny patterns
     → warns about retired allow patterns and built-in overlap
     → registers ONE pre_tool_call hook
     → registers the CLI command group
  3. Agent runs → a terminal tool call arrives
  4. Hermes invokes the pre_tool_call hook with (tool_name, args)
  5. The hook matches deny patterns, then block patterns, against the same
     normalized command variants Hermes uses for its own patterns
  6. The hook returns {"action": "block"} or {"action": "approve", "rule_key": ...}
  7. Hermes's own approval gate handles once/session/always/deny and persists
     the decision

Note what is absent: there is no import-order dependency. Under 0.4.x the plugin
had to register before `tools.approval` was imported, because it was mutating a
table that module builds at import time. A hook has no such constraint.

### What It Looks Like in Practice

#### CLI: Block Pattern Triggers Approval

```
$ hermes chat
> List my Vultr instances

⚠️ Dangerous command detected: Vultr destructive instance/snapshot command
    vultr instance list

  [o]nce    — allow this one time
  [s]ession — allow for this session
  [a]lways  — always allow this pattern
  [d]eny    — block (default)

> s
✓ Approved for this session.
```

The same command later in the session runs automatically — no prompt.

#### Gateway (Telegram): Async Approval

```
User: List my Vultr instances
🤖 This command requires approval:
⚠️ Vultr destructive instance/snapshot command
Command: vultr instance list
Reply with /approve or /deny

User: /approve
✓ Approved for this session.
```

#### Allow Pattern: Read-Only Commands Bypass Approval

```
$ hermes chat
> Show my Vultr account info
(vultr account info — runs immediately, no prompt)
```

## Evaluation Order

The plugin's hook evaluates in this order on every `terminal` call:

| # | Check | Result |
|---|-------|--------|
| 1 | **Deny patterns** (custom) | `{"action": "block"}` — blocked immediately, no prompt |
| 2 | **Block patterns** (custom), no built-in overlap | `{"action": "approve", "rule_key": ...}` — escalates to the approval gate |
| 3 | **Block patterns**, also matching a built-in | nothing — deferred, so the built-in gate prompts once rather than twice |
| 4 | No match | nothing — the command proceeds to Hermes's own guards |

Deny is checked first because it is unconditional and promptless.

### Key rules

- **Deny wins over block.** Deny is step 1, before block patterns are consulted.
- **Deny bypasses yolo.** `{"action": "block"}` returns before the approval gate
  is reached, so `--yolo` and `approvals.mode: off` do not bypass it. Block
  patterns *are* bypassed by both, exactly as built-in patterns are.
- **Overlapping block patterns defer rather than double-prompt.** Hermes presents
  custom and built-in findings as a single prompt; escalating separately would
  prompt twice, and `[o]nce` on the first would not satisfy the second. The cost
  is that the built-in description is shown and granting `[a]lways` on it stops
  the custom rule firing for that command class, so a required startup warning
  discloses every overlap. See
  [Migrating to 0.5.0](Migrating-to-0.5.0#behaviour-change-block-patterns-overlapping-built-ins).

Once the hook returns `approve`, Hermes's built-in pipeline continues unchanged:
hardline check, sudo-stdin guard, yolo / mode=off bypass, built-in pattern
detection, and the Tirith security scan.

## Plugin Structure

```
hermes-custom-dangerous-patterns-plugin/
├── plugin.yaml          # Hermes plugin manifest
├── __init__.py          # register(ctx) — the single pre_tool_call enforcement hook
├── config.py            # YAML loading, validation, caching
├── patterns.py          # Pattern compilation and matching (read-only Hermes access)
├── cli.py               # All `hermes custom-dangerous-patterns` subcommands
├── display.py           # Rich/console rendering helpers
├── logfile.py           # JSONL match log
├── logs.py              # The `logs` subcommand
├── examples/
│   ├── 00-test.yaml              # Safe test patterns (all disabled)
│   ├── 01-cloud.yaml             # Cloud CLI tools (aws, az, gcloud, vultr)
│   ├── 02-infra.yaml             # Infrastructure as Code (opentofu, docker, podman)
│   ├── 03-tools.yaml             # Backup, sync, network scanning, secrets
│   ├── 04-package-managers.yaml  # Package managers (brew, npm, pip, cargo, uv)
│   ├── 05-git-write.yaml               # Git write operations (deny patterns)
│   ├── 06-shell-repo-destruction.yaml  # Shell repo destruction (deny patterns)
│   ├── 07-bypass-attempts.yaml         # Guard-bypass attempts (deny patterns)
│   └── 08-force-push-and-destruction-explicit.yaml  # Force push, explicit
├── README.md            # User-facing highlights
├── CHANGELOG.md         # Release history
├── AGENTS.md            # Developer guide
├── LICENSE              # MIT
└── .gitignore
```

### Module Responsibilities

| Module | Responsibility |
|--------|---------------|
| `__init__.py` | Plugin entry point. Builds one `pre_tool_call` hook enforcing deny and block patterns, plus the CLI registration. Imports no Hermes module at module scope. |
| `config.py` | Loads and validates config from `~/.hermes/custom-dangerous-patterns.yaml` or falls back to `~/.hermes/custom-dangerous-patterns/` directory. Supports `HERMES_CUSTOM_PATTERNS_PATH` env var override. Caches result per-process. Runs integrity checks (SHA-256 hash, protected patterns) at load. |
| `cli.py` | Builds the argparse tree for `register_cli()` and implements every `cmd_*` handler. `_get_builtin_patterns()` returns `list | None`, where `None` means Hermes's table was unreadable -- not the same as an empty list. |
| `display.py` | Console rendering helpers shared by the CLI commands. |
| `logfile.py` | Writes and rotates the JSONL match log. Each entry carries `command`, `match_type`, `pattern_description`, `pattern_regex`, and `deferred`. |
| `logs.py` | Implements the `logs` subcommand: level/date filtering, limit, follow. |
| `patterns.py` | Compiles raw config patterns into `(compiled_regex, description)` tuples. `find_block_match()` / `find_deny_match()` match against Hermes's own normalized command variants, so user rules are as evasion-resistant as built-in ones. Reads Hermes tables **read-only** for the overlap report and for the CLI's built-ins view. |

## Key Design Decisions

### 1. Relative Imports (Required)

```python
from .config import load_config   # correct
from config import load_config    # fails — Python can't find top-level module
```

Hermes loads plugins as `hermes_plugins.<slug>` packages. Absolute imports against plugin-local modules will raise `ModuleNotFoundError`.

### 2. One hook for everything

Deny patterns previously needed the `pre_tool_call` hook because they had to
short-circuit *before* the terminal tool ran — otherwise the agent treated the
denial as a regular tool error and the TUI hung. Block patterns went the other
way, through the injected pattern tables, so they could reach the approval
prompt.

0.5.0 puts both in the same hook. Deny returns `block`, block returns `approve`.
One registration, one code path, no import-order dependency, and no Hermes
internals touched.

The hook fires only for the `terminal` tool; every other tool returns `None`
after two cheap checks.

### 3. Allow patterns were removed, not reimplemented

No supported Hermes surface can express "do not apply a gate" — `pre_tool_call`
only adds gates, the approval hooks are observer-only, and `command_allowlist`
matches exact text or globs rather than regex. Supporting exemptions would have
required keeping the monkey-patch forever, so the feature was removed rather than
kept on a forbidden surface. The full reasoning, the migration steps, and the
`command_allowlist` replacement are in
[Migrating to 0.5.0](Migrating-to-0.5.0#why-allow-patterns-were-removed-rather-than-deferred).

### 4. Graceful Degradation

`patterns.py` tries to import `tools.ansi_strip.strip_ansi` for ANSI normalization, falling back to a regex if running outside Hermes. `config.py` tries `hermes_constants.get_hermes_home()`, falling back to `Path.home() / ".hermes"`.

The plugin **never crashes the agent** on bad config.

### 5. Config Caching

The module-level `_config_cache` in `config.py` avoids re-reading and re-validating the YAML on repeated calls. The `force=True` parameter exists only for testing — mid-session config edits are silently ignored.

## Approval Mechanism (Code-Level Detail)

Custom block patterns participate in Hermes's existing approval system. There is no custom persistence logic — it's all handled by `tools/approval.py`:

### Session Storage

`_session_approved: dict[str, set]`:
- Keyed by `session_key` (derived from gateway session or CLI process)
- Each key maps to a `set` of `pattern_key` strings
- Populated by `approve_session()` when user chooses `[s]ession`
- Lives only in process memory — cleared when the session ends
- Thread-safe via `_lock`

### Permanent Allowlist

`_permanent_approved: set`:
- Process-global `set` of `pattern_key` strings
- Populated by `approve_permanent()` when user chooses `[a]lways`
- Persisted to `~/.hermes/config.yaml` under `command_allowlist: [...]`
- Reloaded at startup
- Survives restarts; entries are keyed by `pattern_key`

### Pattern Key Mechanics

```python
# A custom block pattern escalated by the plugin:
#   rule_key   = "cdp:<sha256(pattern)[:12]>"      # from the REGEX, not the label
#   pattern_key = f"plugin_rule:{rule_key}"        # namespaced by Hermes
# Stored in _session_approved[session_key] and/or _permanent_approved, and
# persisted to command_allowlist as "plugin_rule:cdp:<hash>" on [a]lways.
```

The key is derived from the regex because the two obvious alternatives are both
broken: omitting it collapses every custom rule on the `terminal` tool into
`plugin_rule:terminal`, and deriving it from the description means editing a
label in YAML silently discards the user's permanent approval. See
[Migrating to 0.5.0](Migrating-to-0.5.0#behaviour-change-approval-keys-are-derived-from-the-regex).

### Plugin Hooks

The approval system also exposes:
- `pre_approval_request(command, description, pattern_key, pattern_keys, session_key, surface)` — fired when an approval is first requested
- `post_approval_response(..., choice)` — fired after user responds with `once/session/always/deny/timeout`

These are observer-only — return values are ignored; plugins cannot veto.

## Testing

### Unit Tests

| Test | What It Covers |
|------|---------------|
| Config loading | Valid YAML, invalid YAML, missing file, wrong types |
| Pattern compilation | Valid regex, invalid regex (logged and skipped), edge cases |
| Normalization parity | User rules match shell-spliced forms the built-in gate catches |
| Rule-key stability | A description edit does not change the approval key |
| Overlap detection | A block pattern matching a built-in defers to the built-in gate |

### Integration Tests

| Test | What It Covers |
|------|---------------|
| Hook contract | The registered hook returns `block` / `approve` / `None` as specified |
| Non-terminal tools | The hook returns `None` and does no work |
| Malformed args | Empty, missing, and non-string `command` return `None` rather than raising |
| Core-surface guard | `tests/test_core_surface.py` fails on table writes and rebinds |

The last row matters most. `hermes plugins validate` detects core **rebinds** but
not core **table writes** — a probe plugin doing
`DANGEROUS_PATTERNS.append(...)` passes with zero findings — so the repository
carries its own AST scan with meta-tests proving the scan fires on known-bad
snippets. See [Migrating to 0.5.0](Migrating-to-0.5.0#why-it-had-to-change).

### Manual Test Procedure

1. Install plugin, create config with a `vultr` block pattern
2. `hermes custom-dangerous-patterns test 'vultr instance delete'` → reports the matching block pattern through the same matcher the hook uses
3. `hermes chat` → ask to run `vultr instance delete` → should prompt for approval
4. Approve with "session" → run again → should be auto-approved
5. Test gateway: send command via Telegram → should get `/approve` prompt

### Test Pattern Collection

The plugin ships with safe test patterns in `examples/00-test.yaml` (all `enabled: false`, `group: testing`):

```yaml
- pattern: '\becho\s+["\']this\s+is\s+dangerous["\']'
  description: '[TEST] Echo with danger text'
  enabled: false
  group: testing

- pattern: '\brm\s+-rf\s+/tmp/test_\w+\b'
  description: '[TEST] Scoped rm in /tmp'
  enabled: false
  group: testing

- pattern: '\bDROP\s+TABLE\s+test_\w+\b'
  description: '[TEST] Scoped DROP on test tables'
  enabled: false
  group: testing
```

These are deliberately safe: file operations scoped to `/tmp/`, database operations on `test_` prefixed tables only. Use them to exercise the approval prompt without real dangerous commands.

## Edge Cases

| Scenario | Behavior |
|----------|----------|
| Config file missing | Plugin loads silently, no patterns enforced, log message at INFO |
| Config file invalid YAML | Log WARNING, plugin loads with empty pattern list |
| Invalid regex in pattern | Log WARNING for that pattern, skip it, load valid ones |
| Config changed since last session | WARNING logged with old/new pattern counts |
| Protected pattern missing/modified | CRITICAL warning logged at startup |
| Retired `allow_patterns` present | CRITICAL warning logged; entries reported as inert by `list`/`info`/`validate` |
| Block pattern overlaps a built-in | WARNING naming both descriptions; matches defer to the built-in gate |
| Bare headless run (no unattended marker set) | Custom block patterns are blocked; built-in patterns auto-approve. Every other context behaves identically to built-ins. |
| `--yolo` mode | Block patterns (custom + built-in) bypassed. Deny patterns still block — caught by `pre_tool_call` hook before terminal tool executes. |
| `approvals.mode: off` | Block patterns bypassed. Deny patterns still block — caught by `pre_tool_call` hook before terminal tool executes. |
| `approvals.mode: smart` | Custom patterns assessed by auxiliary LLM |
| Cron session + `cron_mode: deny` | Custom patterns blocked in cron |
| Container backend (docker, etc.) | All approval checks skipped (container is sandboxed) |
| `command_allowlist` "always" choice | Persisted to config.yaml — survives restarts |
| Deny pattern + TUI | The hook blocks before the terminal tool executes — agent handles cleanly |
| Deny pattern + gateway | The hook blocks — gateway returns the block message to the chat platform |
