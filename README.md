# window

A Claude Code skill that branches the current conversation into a fresh agent session (Claude or Codex) in a new Warp window, seeded with a handoff prompt composed from the conversation. Identical to the sibling [pane](https://github.com/HartreeWorks/skill--pane) skill but opens new Warp windows instead of split panes — better when there are several tasks or each agent needs full width.

## Requires the pane skill

This skill is a thin wrapper: the full instructions and the launch script live in the sibling `pane` skill, so install both:

```bash
npx skills add HartreeWorks/skill--pane
npx skills add HartreeWorks/skill--window
```

Also requires Warp (macOS) with Accessibility permission, and the `claude` and/or `codex` CLI on your `PATH`.

## Documentation

See [SKILL.md](./SKILL.md), plus the full workflow documentation in [pane's SKILL.md](https://github.com/HartreeWorks/skill--pane/blob/main/SKILL.md).

## About

Created by [Peter Hartree](https://x.com/peterhartree). For updates, follow [AI Wow](https://wow.pjh.is), my AI uplift newsletter.

Find more skills at [HartreeWorks/skills](https://github.com/HartreeWorks/skills).
