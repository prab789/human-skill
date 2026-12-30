# Humanizer

A Codex-compatible plugin that packages the Humanizer skill.

## What's included

- `skills/humanizer/SKILL.md`: Humanizer instructions (v5.0.2).
- `.codex-plugin/plugin.json`: Codex plugin manifest.
- `.agents/plugins/marketplace.json`: Repository-local plugin marketplace.

## Install in Codex

Add this GitHub repository as a plugin marketplace:

```bash
codex plugin marketplace add prab789/human-skill
```

Then launch Codex, open the plugin browser with `/plugins`, select the `human-skill` marketplace, find **Humanizer**, and choose **Install plugin**. Start a new Codex session before using it.

To check configured marketplaces:

```bash
codex plugin marketplace list
```

## Use

Ask Codex:

```text
Use $humanizer to rewrite this text in my voice without changing its facts.
```

The skill edits English prose. It does not provide an AI-detector bypass, authentication service, or external API.
