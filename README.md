# window

A Claude Code skill that branches the current conversation into a fresh agent session (Claude or Codex) in a new Warp window, seeded with a handoff prompt composed from the conversation. Sibling `pane` and `tab` variants do the same with split panes or new tabs. Supports forking the current session (`--fork-session` / `codex fork`) so the new window inherits full history.

## Documentation

See [SKILL.md](./SKILL.md) for complete documentation and usage instructions.

## Installation

```bash
# Run install
npx skills add HartreeWorks/skill--window

# When asked "Which agents do you want to install to?", select "Claude Code"
# in addition to the default "Universal" list.
```

If you get "command not found", [install Node](https://github.com/HartreeWorks/skills/blob/main/how-to-install-node.md) then try again.

Requires Warp (macOS) with Accessibility permission, and the `claude` and/or `codex` CLI on your `PATH`.

## About

Created by [Peter Hartree](https://x.com/peterhartree). For updates, follow [AI Wow](https://wow.pjh.is), my AI uplift newsletter.

Find more skills at [HartreeWorks/skills](https://github.com/HartreeWorks/skills).
