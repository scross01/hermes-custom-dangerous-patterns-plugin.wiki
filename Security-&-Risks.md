# Security & Risks

## ⚠️ Experimental Warning

This plugin is in **early development** and has not been rigorously tested
across all Hermes environments, versions, or edge cases. There is **no
guarantee** that all destructive commands will be caught or blocked. Pattern
matching is best-effort — creative command obfuscation, shell expansions,
piped commands, or edge cases in the approval flow may bypass detection.
**Do not rely on this plugin as your sole safety net for critical operations.**

## The Central Tension: Agent Self-Modification

**This is the most important issue in the design.** The agent can read and write files. If it has write access to `~/.hermes/custom-dangerous-patterns.yaml`, it can:

1. **Remove block patterns** it finds inconvenient
2. **Remove deny patterns** outright
3. **Widen existing patterns** to be less restrictive
4. **Replace the entire config** with a permissive version

Since 0.5.0 there is no fourth lever: the plugin has **no exemption feature at
all**. A command cannot be waved through by anything in this config. That is the
single biggest security improvement in the migration — see
[Migrating to 0.5.0](Migrating-to-0.5.0#why-allow-patterns-were-removed-rather-than-deferred).

### Bypass Vectors Through Custom Patterns

**There is no longer an exemption path.** Under 0.4.x this section described how
an allow pattern could outrank the built-in gate and run a command with no
prompt at all. That vector no longer exists. The hook only ever adds gates:

```
 1. [Plugin]  Deny patterns (custom)        → BLOCKED immediately, no prompt
 2. [Plugin]  Block patterns (custom)       → [o]nce/[s]ession/[a]lways/[d]eny
 3. [Plugin]  Block pattern also matching   → deferred to the built-in gate
               a built-in                      (one prompt, not two)
 4. [Hermes]  Hardline / sudo-stdin / yolo / mode=off / built-ins / Tirith
```

**Remaining scenarios:**
- Agent removes a block or deny pattern by editing the config → that pattern no
  longer triggers. This is the only lever the agent has over enforcement, and it
  is a *narrowing* lever: it can delete protection, never manufacture an
  exemption.
- Agent widens a pattern into a no-op (`.*` as a deny pattern does not exempt
  anything; it just never matches what you meant).

Because deletion is the only lever, config tampering is strictly less dangerous
than it was, but it is not harmless — the section below still applies.

### Agent Has Multiple Paths to Modify the Config

| Command | Why pattern matching doesn't see it |
|---------|-------------------------------------|
| `python -c "open('~/.hermes/...').write('...')"` | filename is in a Python string, not shell-visible |
| File-write tool call | tool handles I/O; filename not in command string |
| `sed -i 's/block/allow/' ~/.hermes/...` | sed's `-i` makes the filename visible, but Hermes's `_SENSITIVE_WRITE_TARGET` only covers `config.yaml` — NOT this plugin's config |
| `tee ~/.hermes/... << 'EOF'` | same: not in `_SENSITIVE_WRITE_TARGET` |

## The Hardline Backstop

**Hardline patterns are Hermes's, and are not this plugin's concern.** `rm -rf /`, `mkfs`, `dd to raw device`, and fork bombs are blocked by Hermes's own hardline floor, which runs before the recoverable approval layer. They cannot be bypassed by anything in this config.

Under 0.4.x this page argued that the plugin's own monkey-patch could not reach
past the hardline check either. That argument no longer applies because there is
no monkey-patch: the plugin never touches the detection path at all.

## Plugin's Stance: Detect, Don't Enforce

> The plugin's stance on self-modification is: **allow it, detect it, log it.**

The plugin will NOT:
- Fail to load if the config is writable by the agent's process user
- Enforce OS-level ownership or permission checks
- Block the agent from editing the config via tool calls or Python I/O

The plugin WILL:
- Track the previous config hash and log a security warning when the config changes between sessions
- Validate `protected: true` patterns at load and CRITICAL-log if they are missing or modified
- Warn at startup for each block pattern that overlaps a built-in and will therefore defer to the built-in gate
- Block commands matching deny patterns immediately, no prompt. Unlike block patterns, `--yolo` does not bypass deny patterns.
- Document the risk and the optional OS-user separation approach

This matches the feedback: the agent is trusted to self-manage; the plugin's role is to surface changes loudly, not to police them.

## Comparison with Other Solutions

| Solution | How it handles config tampering |
|----------|-------------------------------|
| **OpenClaw + Cedar** | Policy engine runs outside the agent process. Agent can't modify policy files. |
| **Claude Code** | Runs in Anthropic's cloud. The agent has no access to its own safety configuration. |
| **Aider + CodeGate** | CodeGate intercepts API traffic. The agent never touches the security proxy's config. |
| **Cursor** | Desktop app with separate security process. Config files are outside the agent's sandbox. |
| **Hermes + this plugin** | Agent and safety config share the same filesystem. The plugin can only detect tampering, not prevent it. |

**The key insight:** Every other major solution places the safety configuration **outside the agent's trust boundary**. Hermes, as a local-first agent, cannot do this without OS-level user separation or container isolation — both of which the plugin documents but cannot enforce.

## What Can Custom Patterns Circumvent?

Much less than before 0.5.0, because there is no exemption mechanism left to
abuse:

- **No pattern in this config can make a command run without approval.** Allow
  patterns were the only such mechanism and they are gone. Commands that should
  never prompt belong in Hermes's own `command_allowlist`, which this plugin
  never reads for exemption purposes and never writes to.
- **Deny patterns** block commands immediately, with no prompt. Unlike block
  patterns, they cannot be bypassed by `--yolo` or `approvals.mode: off`.
- **Block patterns** are bypassed by `--yolo` and `approvals.mode: off`, exactly
  as Hermes's built-in dangerous-command patterns are. This is Hermes's policy
  for recoverable approvals, not something the plugin chooses.
- **A block pattern overlapping a built-in defers** to the built-in gate, so the
  built-in description is shown instead of the custom one, and granting `always`
  on that prompt stops the custom rule firing for that command class. This is an
  enforcement change, and it is disclosed with a required startup warning naming
  both patterns.
- **Hardline checks** (`rm -rf /`, `mkfs`, `dd`, etc.) are Hermes's and run
  before the approval layer, so they are unaffected by anything here.

## Optional Hardening: Config Path Outside Agent Sandbox

For users who need stronger guarantees, place the config file somewhere the agent cannot write:

```bash
# Create config owned by a different user
sudo mkdir -p /etc/hermes-patterns
sudo chown root:staff /etc/hermes-patterns
sudo chmod 755 /etc/hermes-patterns

# Move config there
sudo mv ~/.hermes/custom-dangerous-patterns.yaml /etc/hermes-patterns/custom-dangerous-patterns.yaml
sudo chown root:staff /etc/hermes-patterns/custom-dangerous-patterns.yaml

# Point the plugin at it
export HERMES_CUSTOM_PATTERNS_PATH=/etc/hermes-patterns/custom-dangerous-patterns.yaml
```

This is an optional hardening step — not the default, not enforced by the plugin.

