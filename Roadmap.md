# Roadmap

## v0.4.0 — Power Features

| Item | Priority | Description |
|------|----------|-------------|
| Include/import directive | Medium | `patterns: ["#include: community/cloud-aws.yaml"]` for YAML-level composition |
| Pattern audit log | Low | Record which patterns triggered, how often, user's decision — helps users refine their config |

## v0.5.0 — Shipped

| Item | Status | Notes |
|------|--------|-------|
| Move enforcement to the public `pre_tool_call` hook | **Done** | This *was* the old "`pre_tool_execution` hook" item below. Hermes shipped it; the plugin now uses it. |
| Retire `allow_patterns` | **Done** | No public surface can express an exemption. See [Migrating to 0.5.0](Migrating-to-0.5.0). |
| Repo-local core-override guard | **Done** | `tests/test_core_surface.py`; catches the table writes `hermes plugins validate` misses. |

## Open Items

These still require Hermes core changes or upstream work:

- **A regex-scoped exemption surface.** No supported hook can express "do not
  apply a gate to commands matching X": `pre_tool_call` only adds gates, the
  approval hooks are observer-only, and `command_allowlist` matches exact text
  or globs. Until one exists, this plugin cannot offer an exemption feature. An
  `allow`/`exempt` directive on `pre_tool_call` would be the natural fix.
- **`rule_key` is plugin-chosen.** Hermes does not reject an empty one, which
  silently collapses every rule on a tool into `plugin_rule:<tool_name>` — one
  `always` then allowlists all of them. Rejecting or warning on empty would make
  the safe path the default.
- **Sensitive-write gate for plugin config** — `_SENSITIVE_WRITE_TARGET` covers
  `config.yaml` but not `custom-dangerous-patterns.yaml`, so an agent can edit
  its own rules through a `sed` or `tee` without tripping a gate.
- **`execute_code` coverage.** The plugin's hook guards the `terminal` tool;
  `execute_code` has its own gate and is not covered here.
- **Structured logging for approval events** — standardized event format for analytics.

## Future Considerations

- Currated pattern sets for common use cases.
- Community patterns: Index of pattern sets via GitHub
