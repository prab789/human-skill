# Humanizer

A Codex-compatible plugin that packages the Humanizer skill.

## What's included

- `skills/humanizer/SKILL.md`: Humanizer instructions (v5.0.2).
- `.codex-plugin/plugin.json`: Codex plugin manifest.
- `.agents/plugins/marketplace.json`: Repository-local plugin marketplace.

## Install in Codex

From Codex CLI, add this repository as a plugin marketplace:

```bash
codex plugin marketplace add https://github.com/prab789/human-skill
codex plugin install humanizer@human-skill
```

Then open the plugin browser with `/plugins`, confirm that Humanizer is enabled, and start a new Codex session.

If your Codex client uses the repository marketplace automatically, open this repository as a trusted project and enable `humanizer@human-skill` in the plugin settings.

## Use

Ask Codex to:

```text
Use $humanizer to rewrite this text in my voice without changing its facts.
```

The skill edits English prose. It does not provide an AI-detector bypass, authentication service, or external API.
