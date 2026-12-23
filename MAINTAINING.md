# Maintaining

Notes for whoever maintains this repo. This repo is the Microsprite agent plugin: one skill plus an MCP config pointing at `https://microsprite.com/mcp`, with a manifest for each app. The MCP server lives in the main Microsprite app (`server/routes/mcp.js`).

## Layout

| Path | What it is |
| --- | --- |
| `plugin.json` | Portable Agent Plugins manifest; OpenAI listing fields under `extensions.com.openai` |
| `mcp.json` | MCP server for OpenAI (`streamable-http`, OAuth with DCR) |
| `.claude-plugin/plugin.json` | Claude plugin manifest (claude.ai, Cowork, Claude Code) |
| `.claude-plugin/marketplace.json` | Claude marketplace listing this repo's one plugin |
| `.mcp.json` | MCP server for Claude (`type: http`; Claude finds OAuth from the server itself) |
| `skills/microsprite/SKILL.md` | The workflow: draw, edit, share and delete sprites |
| `skills/microsprite/agents/openai.yaml` | Skill interface and its MCP dependency |
| `server.json` | Official MCP Registry entry (`com.microsprite/microsprite`) |
| `assets/` | The 512×512 listing and composer icon |

## Rules

- The product is written **Microsprite**.
- No secrets, hooks, commands, agents or `userConfig`. OpenAI's directory rejects them.
- No `.DS_Store` files, symlinks or submodules.
- The tools describe themselves. The skill teaches the workflow, not tool parameters. When a tool or limit changes on the server, check the skill still matches.
- Keep `SKILL.md` under 300 lines and app-neutral. Keep `skills/microsprite/SKILL.md` in step with the copy in Microsprite/cursor-plugin (only the "No Microsprite tools?" line differs).
- Bump `version` in `plugin.json`, `.claude-plugin/plugin.json` and `metadata.version` in `SKILL.md` together. CI checks they match.
- Run `claude plugin validate .` before submitting to Claude.
- OpenAI reads the review test cases (exactly 5 positive, 3 negative), the demo video (`review.demo_recording_url`) and the release notes from `plugin.json`. The reviewer account must already hold a 16×16 sprite called **Gold coin**, as the test cases expect, and must sign in without an emailed code or MFA.
- Reviewer credentials never go in the ZIP; enter them in the OpenAI dashboard's review form.
- Commits are authored only by the maintainer (no AI co-author trailers). This is a public repo.

## MCP Registry

`server.json` is the listing at registry.modelcontextprotocol.io under the namespace `com.microsprite`. The namespace is proved over HTTP: microsprite.com must serve the public key at `/.well-known/mcp-registry-auth`. The private key lives outside every repo; never commit it. Raise `version` before each republish (published versions can't change), then `mcp-publisher login http --domain microsprite.com --private-key …` and `mcp-publisher publish`. Keep `description` at 100 characters or fewer.

## Package for submission

```
git archive --format=zip -o ../microsprite-plugin.zip HEAD -- . ':!.github' ':!.claude-plugin' ':!.mcp.json' ':!MAINTAINING.md' ':!LICENSE' ':!README.md' ':!.gitignore' ':!server.json' ':!glama.json'
```
