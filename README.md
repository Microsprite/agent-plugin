# Microsprite agent plugin

Draw, animate and save pixel art sprites from any agent. Each sprite lands in your Microsprite account, ready to open in the editor, export as a GIF or PNG sprite sheet, and share.

Ask:

> Draw a 16×16 gold coin that spins

> Make a 32×32 slime that bounces, four frames

> Show me the sprites in my Microsprite account

Sprites are private until you ask to share them. Shared sprites get a link anyone can open and remix, an embed for your site, and a spot on your profile.

Sign in with email or Google the first time you're asked. A free account holds 20 sprites; sprite packs add more.

## Install in Claude

Claude Code:

```
/plugin marketplace add Microsprite/agent-plugin
/plugin install microsprite@microsprite
```

claude.ai and the Claude desktop app: Customize → Plugins → Add marketplace, then enter `Microsprite/agent-plugin`.

## Other agents

Agent Plugins hosts (ChatGPT, Codex and others) read `plugin.json` and `mcp.json`. Claude (claude.ai, Cowork, Claude Code) reads the plugin in `claude/`, listed by `.claude-plugin/marketplace.json`. Using Cursor? See [Microsprite/cursor-plugin](https://github.com/Microsprite/cursor-plugin).

Any other agent or app that speaks MCP can connect straight to `https://microsprite.com/mcp` and sign in with OAuth. Setup for each one: https://microsprite.com/docs/agents/connect

Only if an agent can't do that sign-in, like one running on a server with no browser, use an agent token from your Microsprite account instead: https://microsprite.com/docs/agents#tokens

## What's in here

- The Microsprite MCP server at `https://microsprite.com/mcp`: create, read, update, share and delete sprites in the signed-in account.
- `skills/microsprite/SKILL.md`: when to reach for Microsprite and how to draw good sprites with it (sizes, palettes, frames, sharing).

## Data

The plugin only sends Microsprite the sprites you ask it to make or change, and they stay private unless you share them. Privacy policy: https://microsprite.com/privacy

Support: support@microsprite.com
