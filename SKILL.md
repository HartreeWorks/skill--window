---
name: window
description: This skill should be used when the user asks to branch the current conversation into a fresh agent session in a new Warp window — e.g. "/window work on 1 and 2", "let's do (1) and (3), new windows", "start that in a new window", "spawn a window to draft X", or "branch this into a new window". Identical to the `pane` skill but opens new Warp windows instead of split panes; better when there are several tasks or each needs full width.
---

# Spawn agent sessions in new Warp windows

This skill is identical to the `pane` skill except that each fresh agent session
opens in a new Warp **window** rather than a split pane. Use it when there are more
than ~3 tasks, or when each agent should have a full-width window.

To run it:

1. Read and follow the full instructions in `~/.claude/skills/pane/SKILL.md`
   (resolving tasks from list numbers, reading agent/branch/dir/model modifiers, and
   reserving before composing a strong handoff prompt per task — terse directive in
   branch mode).
2. Reserve with `--mode window`:
   ```bash
   python3 ~/.claude/skills/pane/scripts/spawn_agent_panes.py reserve --mode window --count <N>
   ```
3. Compose the handoffs, then fulfil the returned reservation exactly as documented
   in the `pane` skill. Report a terse one-line summary per launched window.

All other behaviour — including cancellation, timeout, atomic fulfilment, manifest
format, defaults, branch/fork handling, and the Accessibility-permission requirement
— is exactly as documented in the `pane` skill.
