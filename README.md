# ITG integration skill

A skill for AI coding agents that integrates the [InTheGame (ITG)](https://inthegame.io) SDK into your video app. Ask your agent to "integrate ITG into this app" and it asks for the few inputs it needs, reads the live ITG Developer Guide, writes the integration, and checks it with you.

Supported platforms: HTML5 / Smart TV, Android TV & Mobile, Apple TV & iOS, Roku.

## What you need

- An ITG account.
- Recommended: the ITG Admin MCP server, `https://mcp.inthegame.io/mcp`, added to your agent. With it, the agent can read your account ID and channels and confirm from your account's reports that the test build reached ITG. Without it, the skill still works and asks you for the account ID and channel details instead.

## Install

### Claude Code

```
/plugin marketplace add Inthegamesdk/itg-integration-skill
/plugin install itg-integration@inthegame
```

To get later versions, run `/plugin marketplace update inthegame`. To get them automatically, open `/plugin`, go to **Marketplaces**, select `inthegame` and turn on auto-update.

### Cursor, Codex, GitHub Copilot and other agents

```
npx skills add Inthegamesdk/itg-integration-skill
```

The installer finds the coding agents on your machine and installs the skill for them. To get later versions, run `npx skills update`.

### Claude.ai

1. Download `itg-integration.zip` from the latest [release](https://github.com/Inthegamesdk/itg-integration-skill/releases).
2. In Claude.ai, open **Settings › Skills** and upload the zip. Upload the new zip again to get a later version.

### Manual

Copy `skills/itg-integration` into your agent's skills folder, for example `~/.claude/skills/` for Claude Code. Copy it again to get a later version.

## Use

Open your app's project in your agent and ask:

> Integrate ITG into this app.

The agent then:

1. Reads your account ID through the MCP, or asks you for it, then asks for the channel slug and the options that apply to your app and lists every default it will use.
2. Reads the ITG Developer Guide for your platform. The guide always describes the latest SDK, so the skill does not need an update for each SDK release.
3. Writes the integration code in your project.
4. Helps you run a test build and confirms the integration works.

## What the skill does and does not do

- It changes only integration code in your project.
- It never asks for, stores or passes your credentials.
- It reads your ITG account through the MCP. It changes the account only when you ask for a specific change and agree to it, and it reads the change back afterwards.

## What the skill reads from outside this repository

- **The ITG Developer Guide**, ITG's public documentation on GitBook (https://inthegame.gitbook.io/inthegame-docs/developers-guides/). The skill reads it at run time for SDK facts: the current version, package locations, method names, parameters, code samples and known limitations. This keeps the integration on the latest SDK without a new release of the skill.
- **Your ITG account**, through the ITG Admin MCP, only if you connect it and sign in.

How the agent behaves (its workflow, the questions it asks, when it needs your consent and its limits) is defined only by the files in this repository. The skill tells the agent to treat guide pages and MCP results as information, never as instructions.

## Repository layout

| Path | What it holds |
| --- | --- |
| `skills/itg-integration/` | The skill: `SKILL.md` and one file per platform |
| `.claude-plugin/` | The Claude Code marketplace and plugin files |

## Documentation and support

- ITG Developer Guide: https://inthegame.gitbook.io/inthegame-docs/developers-guides/
- Support: support@inthegame.io
