# Configuration

## Config Location

**Directory (preferred):**

```
~/.hermes/custom-dangerous-patterns/
```

All `*.yaml` files in the directory are loaded and merged alphabetically.
Most CLI write commands (`enable`, `disable`, `add` without `--target`)
write delta entries to `99-custom.yaml` — user-created files are never
modified.

Two exceptions:
- **`remove`** deletes entries directly from source YAML files
- **`add --target <filename>`** writes to the specified file

**Single file (fallback):**

```
~/.hermes/custom-dangerous-patterns.yaml
```

**Combined mode:** When both the directory and the sibling `.yaml` file
exist, both are loaded and merged (directory files take precedence via
dedup).

Override with env var:

```bash
export HERMES_CUSTOM_PATTERNS_PATH=/path/to/config.yaml

# Or point to a directory:
export HERMES_CUSTOM_PATTERNS_PATH=/path/to/config-directory/
```

## CLI Management

The `hermes custom-dangerous-patterns` CLI allows managing patterns without editing YAML directly:

- **`list`** — List all patterns with filtering by type, group, search, status
- **`test <cmd>`** — Test a command against all pattern types without running it
- **`init`** — Bootstrap a config directory (`--with-examples` for demo patterns)
- **`enable / disable`** — Toggle patterns by index, description, or group (auto-interactive when no target or group)
- **`add`** — Add a pattern interactively or via CLI flags (supports `--glob` for glob-to-regex, `--target` for direct file writes)
- **`remove`** — Remove a pattern (truly deletes from source YAML; use `--force` to skip confirmation)
- **`validate`** — Check config syntax and regex validity (supports `--quiet` for CI)
- **`info`** — Dashboard: pattern counts, integrity status, group breakdown
- **`logs`** — Extract plugin log entries from Hermes logs

See [[CLI-Reference]] for full command details and glob syntax reference.

## Block Patterns

These commands trigger the approval prompt:

```yaml
patterns:
  - pattern: '\bvultr\b'
    description: 'Vultr CLI command'
    enabled: true
    group: cloud
    protected: false
    examples:
      - 'vultr account info'
      - 'vultr instance list'
```

| Field | Required | Description |
|-------|----------|-------------|
| `pattern` | Yes* | Python regex (matched with `re.IGNORECASE \| re.DOTALL`). Can be omitted if `glob` is provided — the regex is auto-generated from the glob on config load. |
| `description` | Yes | Human-readable label shown in the approval prompt |
| `examples` | No | Documentation-only list of example commands |
| `enabled` | No | Boolean (default `true`). Set `false` to temporarily disable |
| `group` | No | Optional string tag for categorization (e.g., `cloud`, `database`) |
| `protected` | No | Boolean (default `false`). If `true`, integrity-checked across sessions |
| `glob` | No | Original glob pattern. If `pattern` is absent, the glob is auto-converted to regex on config load. |

> **\* `pattern` or `glob` required.** At least one must be present. If both are provided, `pattern` is used as-is. If only `glob` is present, the regex is auto-generated during config validation.

## Allow Patterns (removed in 0.5.0)

Allow patterns exempted a command from **all** dangerous-command detection. They
were removed because no supported Hermes surface can express "do not apply a
gate":

- `pre_tool_call` can only **add** a gate (`approve` / `block` / `modify`)
- `pre_approval_request` and `post_approval_response` are observer-only; their
  return values are ignored
- Hermes's `command_allowlist` matches exact command text or shell globs, not
  regex

Any `allow_patterns` still in your config are **inert**. They load, so `list`,
`info`, and `validate` can report and delete them, but nothing is enforced.
Nothing is auto-deleted from your config.

```sh
# See them
hermes custom-dangerous-patterns list --type allow

# Remove them (choose from the list output)
hermes custom-dangerous-patterns remove --type allow <index>
```

For a command that should never prompt, use Hermes's own `command_allowlist` in
`config.yaml` — exact command text, or a shell glob:

```yaml
command_allowlist:
  - 'vultr account info'
  - 'vultr instance list *'
```

That is the supported mechanism. It is per-command rather than per-regex, and it
cannot be widened by a regex an agent could edit.

See [Migrating to 0.5.0](Migrating-to-0.5.0#why-allow-patterns-were-removed-rather-than-deferred)
for the full reasoning.

## Deny Patterns

Commands matching deny patterns are **blocked immediately without an approval prompt**. They are checked **before** allow and block patterns — deny wraps the original guard function and intercepts first. Useful for commands that should *never* be run without manual config changes.

```yaml
deny_patterns:
  - pattern: '\bgit\s+push\s+--force\b'
    description: 'Force git push'
    enabled: true
    group: git
    examples:
      - 'git push --force origin main'
```

| Field | Required | Description |
|-------|----------|-------------|
| `pattern` | Yes* | Python regex (same flags as block patterns). Can be omitted if `glob` is provided — auto-generated from glob. |
| `description` | Yes | Human-readable label shown in the block message |
| `examples` | No | Documentation-only list of example commands |
| `enabled` | No | Boolean (default `true`). Set `false` to temporarily disable |
| `group` | No | Optional string tag for categorization |
| `protected` | No | Boolean (default `false`). If `true`, integrity-checked across sessions |
| `glob` | No | Original glob pattern. If `pattern` is absent, auto-converted to regex on load. |

> **\* `pattern` or `glob` required.** At least one must be present. If both are provided, `pattern` is used as-is.

**Known limitation:** Deny patterns intercept before `--yolo`/`mode=off` checks inside the original guard function, so `--yolo` does **not** bypass deny patterns. This will be addressed in a future Hermes core integration (v0.5.0).

## Additional Pattern Fields

All pattern types (block, allow, deny) support optional `enabled`, `group`, `protected`, and `glob` fields.

- **`enabled`** (bool, default `true`) — Set `false` to temporarily disable a pattern without removing it
- **`group`** (string) — Optional tag for categorization (e.g., `cloud`, `database`, `testing`)
- **`protected`** (bool, default `false`) — If `true`, the pattern regex is integrity-checked across sessions
- **`glob`** (string) — Original glob pattern, saved automatically when the pattern was created via `--glob`. If `pattern` is not present, the glob is converted to regex on config load.

See each pattern type's field table above for full details. See [[CLI-Reference#Glob-Syntax]] for glob-to-regex conversion rules.

## Directory Config Loading

Instead of a single file, you can use a **directory**. The plugin loads all `*.yaml` files in alphabetical order and merges them:

- Lists (`patterns`, `allow_patterns`, `deny_patterns`) are **extended** (appended).
  `allow_patterns` is retired: it still loads so `list`/`remove`/`enable` can
  report and delete it, but nothing is enforced.
- Scalars override previous values

This is useful for splitting configs by tool or team:

```
~/.hermes/custom-dangerous-patterns/
├── 10-cloud.yaml       # cloud CLI patterns
├── 20-database.yaml     # database patterns
└── 30-deployment.yaml   # deploy tool patterns
```

Use `hermes custom-dangerous-patterns init` to create a config directory
with starter files, or set the directory path via `$HERMES_CUSTOM_PATTERNS_PATH`.

### CLI Write Behavior in Directory Mode

When the config path is a directory, CLI write commands behave differently:

- **`enable` / `disable`** and **`add` (without `--target`)** write only the changed entries (delta) to `99-custom.yaml`, which sorts last in the merge order (highest precedence). User-created files (`10-cloud.yaml`, `20-database.yaml`) are never touched.
- **`add --target <filename>`** writes directly to the specified file (skips the delta system). The file must have a `.yaml` extension and no path separators.
- **`remove`** behavior depends on config mode:
  - **Single-file mode:** calls `remove_entry_from_file()` to scan all YAML files and delete matching pattern entries at the YAML level. Lines are removed — no disabled remnant is left behind.
  - **Directory mode:** removes the entry from the in-memory config and `save_config()` writes `enabled: false` to `99-custom.yaml` (delta). User-created source files are not modified.
- To reset CLI-managed patterns, delete `99-custom.yaml` and restart Hermes.

## Config Integrity

The plugin tracks configuration integrity across sessions:

- A **SHA-256 hash** of the full config YAML is stored in `~/.hermes/.custom-patterns-hash`. If the config changes between sessions, a `WARNING` is logged with old and new pattern counts.
- **Protected patterns** (`protected: true`) have their individual regex hashed and tracked. If a protected pattern is **modified** or **removed**, a `CRITICAL` warning is logged at startup.
- **Built-in overlap disclosure** warns at startup for each block pattern that also matches a built-in dangerous pattern, since those matches defer to the built-in gate.

These checks are **detective, not preventive** — they log changes but do not prevent them.

## A Note on `\b` (Word Boundaries)

Patterns use `\b` to match whole words only. This prevents false positives:

| Pattern | Matches | Doesn't match |
|---------|---------|---------------|
| `\bvultr\b` | `vultr instance list` | `echo vultr_test`, `my-vultr-server` |
| `\baws\s+ec2\b` | `aws ec2 describe-instances` | `aws-ec2-tool`, `paws ec2` |
| `\bterraform destroy\b` | `terraform destroy -auto-approve` | `echo "terraform destroy"` in a script |

Without `\b`, `\bvultr` would match any string containing "vultr" — including hostnames, variable names, or unrelated commands.

**Tip:** Use single-quoted YAML strings for patterns — backslashes pass through literally (`'\bvultr\b'`), avoiding the double-escaping needed with double quotes (`"\\bvultr\\b"`).

## Evaluation Order

> **Note:** Deny patterns are checked by the plugin's own hook, before Hermes's
> recoverable approval layer, which is where the yolo / `mode=off` bypass lives.
> That is why `--yolo` and `approvals.mode: off` do not bypass a deny match.

Each check is tagged with its source:
- `[Plugin]` — this plugin's custom checks
- `[Hermes]` — Hermes Agent's built-in checks

The plugin's hook evaluates on every `terminal` call, then Hermes's own
pipeline continues unchanged:

```
 1. [Plugin]  Deny patterns (custom)        → BLOCKED immediately, no prompt
 2. [Plugin]  Block patterns (custom)       → [o]nce/[s]ession/[a]lways/[d]eny
 3. [Plugin]  Block pattern also matching   → deferred to the built-in gate,
               a built-in                      so only one prompt appears
 4. [Plugin]  No match                      → command proceeds

 — Hermes's own pipeline then runs in its normal order: hardline check,
   sudo-stdin guard, yolo / mode=off bypass, built-in pattern detection,
   and the Tirith security scan.
```

**Key rules:**
- **Deny wins over block.** Deny is checked first; a match is blocked before block patterns are consulted.
- **There is no allow tier.** `allow_patterns` was removed in 0.5.0; nothing in this config can exempt a command.
- **Deny is immediate-block; block is approval-prompt.** Block patterns escalate to Hermes's own approval gate. Deny patterns skip it entirely.
- **Deny bypasses yolo.** A deny match returns `{"action": "block"}` before the approval gate is reached, so `--yolo` and `approvals.mode: off` do not bypass it. Block patterns *are* bypassed by both, exactly as built-in patterns are.
- **Overlapping block patterns defer.** If a block pattern also matches a built-in, the built-in gate prompts instead. The built-in description is shown, and granting `always` on it stops the custom rule firing for that command class. A startup warning discloses every overlap.

## Full Example

```yaml
# ~/.hermes/custom-dangerous-patterns.yaml
#
# TIP: Use single-quoted strings for patterns — backslashes pass through
# literally:  '\bvultr\b'  not  "\\bvultr\\b"

patterns:
  # ── Cloud CLI tools (destructive) ────────────────────────────────
  - pattern: '\bvultr\s+(instance\s+create|instance\s+delete|snapshot\s+create|snapshot\s+delete)\b'
    description: 'Vultr destructive instance/snapshot command'
    examples:
      - 'vultr instance delete --instance-id cb670a12-e4f5-6d78-ab90-1234567890ab'
      - 'vultr snapshot delete --snapshot-id 5a3b2c1d'

  - pattern: '\bterraform\s+(destroy|apply)\b'
    description: 'Terraform destroy/apply (infrastructure mutation)'
    examples:
      - 'terraform destroy -auto-approve'
      - 'terraform apply -auto-approve'

  - pattern: '\baws\s+(ec2|s3|rds|iam|lambda|cloudformation)\b'
    description: 'AWS CLI mutating service command'
    examples:
      - 'aws ec2 terminate-instances --instance-ids i-12345'
      - 'aws s3 rb s://my-bucket --force'
      - 'aws rds delete-db-instance --db-instance-identifier mydb'

  - pattern: '\bgcloud\s+(compute\s+instances\s+delete|projects\s+delete)\b'
    description: 'GCP destructive command'
    examples:
      - 'gcloud compute instances delete my-vm --zone=us-central1-a'

  - pattern: '\boci\s+(compute\s+instance\s+terminate|database\s+db\s+system\s+delete|network\s+vcn\s+delete)\b'
    description: 'Oracle Cloud destructive command'
    examples:
      - 'oci compute instance terminate --instance-id ocid1.instance.oc1..aaaaaaaa'
      - 'oci database db-system delete --db-system-id ocid1.dbsystem.oc1..aaaaaaaa'

  - pattern: '\bdoctl\s+(compute\s+droplet\s+delete|kubernetes\s+cluster\s+delete|databases\s+delete)\b'
    description: 'DigitalOcean destructive command'
    examples:
      - 'doctl compute droplet delete 12345678'
      - 'doctl kubernetes cluster delete my-cluster'

  - pattern: '\bkubectl\s+delete\s+namespace\b'
    description: 'Kubernetes namespace deletion'
    examples:
      - 'kubectl delete namespace staging'

  # ── Deployment tools ─────────────────────────────────────────────
  - pattern: '\bcap\s+\w+\s+deploy\b'
    description: 'Capistrano production deploy'
    examples:
      - 'cap production deploy'

  - pattern: '\bfab\s+\w*\s*deploy\b'
    description: 'Fabric deploy'
    examples:
      - 'fab deploy production'

  # ── Database operations ──────────────────────────────────────────
  - pattern: '\bDROP\s+(TABLE|DATABASE)\b'
    description: 'SQL DROP statement'
    examples:
      - 'DROP TABLE users'
      - 'DROP DATABASE production'

  - pattern: '\bmongodump\b.*--drop\b'
    description: 'MongoDB dump with --drop (overwrites existing data)'
    examples:
      - 'mongodump --drop --db production'

# ── Allow patterns ────────────────────────────────────────────────
# REMOVED in 0.5.0 — nothing below can exempt a command any more.
# Existing entries still load and are reported as inert so you can
# review and delete them:
#   hermes custom-dangerous-patterns list --type allow
#   hermes custom-dangerous-patterns remove --type allow <index>
#
# Commands that should never prompt belong in Hermes's own
# command_allowlist in config.yaml, e.g.:
#   command_allowlist:
#     - 'vultr account info'
#     - 'vultr instance list *'
```

## Edge Cases

| Scenario | Behavior |
|----------|----------|
| Config file missing | Plugin loads silently, no patterns injected |
| Config file invalid YAML | Log WARNING, plugin loads with empty pattern list |
| Invalid regex in pattern | Log WARNING for that pattern, skip it, load valid ones |
| Retired `allow_patterns` present | Reported as inert by `list`/`info`/`validate`; CRITICAL log at startup. `validate` still exits 0. |
| Block pattern also matches a built-in | Deferred to the built-in gate so one prompt appears; disclosed by a startup warning |
| Deny pattern matches (and allow also matches) | Deny wins — blocked immediately (deny checked first) |
| Glob with no pattern | Auto-converted to regex on config load |
| Glob and pattern disagree | Warning emitted by `validate` command |
| Config changed since last session | WARNING logged with old/new pattern counts |
| Protected pattern missing/modified | CRITICAL warning logged |
| Allow pattern shadows built-in pattern | WARNING logged with details |
| `--yolo` mode | Block patterns (custom + built-in) bypassed. Deny patterns still block — checked outside the original guard function. |
| `approvals.mode: off` | Block patterns bypassed. Deny patterns still block — checked outside the original guard function. |
| `approvals.mode: smart` | Custom patterns assessed by auxiliary LLM |
| Cron session + `cron_mode: deny` | Custom patterns blocked in cron |
| Container backend (docker, etc.) | All approval checks skipped (sandboxed) |
| `command_allowlist` "always" choice | Persisted to config.yaml — survives restarts |
