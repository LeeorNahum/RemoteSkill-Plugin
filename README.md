# RemoteSkill plugin

[![GitHub Release](https://img.shields.io/github/v/release/LeeorNahum/RemoteSkill-Plugin?sort=semver)](https://github.com/LeeorNahum/RemoteSkill-Plugin/releases/latest)

Connects an agent to your global [RemoteSkill](https://remoteskill.md) library through
`https://mcp.remoteskill.md/mcp`. The plugin ships both the
[Agent Plugins 1.0.0](https://agent-plugins.org) manifests (`plugin.json`, `mcp.json`) and a
Claude Code adapter (`.claude-plugin/`, `.mcp.json`). Compatible hosts expose its bundled Agent
Skill from the plugin installation, independently of the current project directory. That skill's
description repeats the instruction the server's own instructions open with: load the skills that
apply before the first reply or action, from the agent's skill list when the host already put them
there, and otherwise with `list_skills` and then `read_skill` for each one that applies. The plugin
runs no hooks and keeps no copy of your library, though a host may hold on to what it reads for a few
minutes. No instruction can guarantee that an agent follows every matching skill, and each host
controls whether it shows the bundled skill to subagents. Codex shows its agent the bundled skill's
name without that description, from version 0.176.0, so there an agent may not load your skills
until you mention them.

## Tools

- `list_skills` loads the catalog and `read_skill` loads one skill, one bundled file, or one
  folder's listing.
- `create_skill` creates a hosted skill from its complete `SKILL.md`.
- `write_skill_file`, `edit_skill_file`, and `delete_skill_file` manage the files of a skill
  with no update source, by the skill's name or ID. Where a file exists already, a whole write also
  needs its hash from `read_skill`, so that no agent writes over text it hasn't read.
- `add_skills` imports repository or share links, `upload_skills` hands out one-time upload links
  for skills or single files the agent holds, and `remove_skills` removes skills by stable ID.

Given a whole repository, `add_skills` adds the skill in it. When it holds several, it lists them,
and you say which you want. A private repository works once you connect GitHub and RemoteSkill's
GitHub App is installed on the account that owns it, with access to that repository.

The server also serves your skills through the MCP skills extension, so a host that supports it
lists them beside its own and loads them the same way. Claude Code does, from version 2.1.331, in
sessions that [support MCP
skills](https://code.claude.com/docs/en/mcp#where-mcp-skills-are-supported), and names them
`plugin_remoteskill_remoteskill:<skill>`. The bundled skill then tells the agent to use those, and
to call `list_skills` as well only when the server says that some can't be shown. Every skill is
also a resource, which a host can show as a file to attach, and a prompt, which a host can show as a
slash command, for a person to pick by hand.

These operations describe the current public tool surface. Agents should use the MCP server's
live tool list as the authority rather than relying on a fixed count. Skills carrying
`sourceUrl` or `sharedBy` update from that source and are read-only until you detach them in
RemoteSkill, which keeps the files, stops the updates, and makes them editable. No tool here
detaches one. You do it from the skill's menu or by saving a change to it, and both ask first. An API
key can too, through
`POST https://api.remoteskill.md/v1/skills/{skill}/detach`. Skills with neither field can be edited.

## Connection

If the host reports that authentication is required, use the host's MCP authentication flow.
If the tools are already available, no separate sign-in step is needed. See [SETUP.md](SETUP.md)
for the Claude Code path and portable troubleshooting guidance.

The server uses Streamable HTTP and currently accepts only MCP revision `2026-07-28`. If it
returns `UnsupportedProtocolVersionError` (`-32022`), update the client. Installing this package
does not guarantee protocol compatibility, and reinstalling it cannot add support to the client.

## Install

```bash
# Claude Code 2.1.292 or later, in a terminal
claude plugin install remoteskill --marketplace LeeorNahum/RemoteSkill-Plugin

# Claude Code before that, in a terminal
claude plugin marketplace add LeeorNahum/RemoteSkill-Plugin
claude plugin install remoteskill@remoteskill
```

In Claude on the web or the desktop app, open Plugins, click Add, choose Add marketplace, and then
Add from a repository. Enter `LeeorNahum/RemoteSkill-Plugin` and click Sync. Then select RemoteSkill,
click Add, and sign in to RemoteSkill.

In ChatGPT, open [RemoteSkill in its plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6acd2a0128d88191af000bda43c26be9)
and click Connect, or Install plugin if that is what it shows. Then sign in to RemoteSkill.

Codex gets RemoteSkill through your ChatGPT account, so change nothing in Codex. Follow the ChatGPT
steps above, with the ChatGPT account that Codex is signed in to. Then start a new Codex session and
ask "What skills do I have in RemoteSkill?" Codex often doesn't load your skills by itself. Ask for
them when you want them, such as "Use my RemoteSkill skills for this". This doesn't work in Codex's
editor extension, or when Codex is signed in with an API key. RemoteSkill can't connect there without
an experimental Codex setting.

For Grok Build, which was called Cursor, press Add to Grok Build on
[RemoteSkill's Connect page](https://app.remoteskill.md/connect?app=grok-build).

An app that supports OAuth, Streamable HTTP, and MCP revision `2026-07-28` can connect to
`https://mcp.remoteskill.md/mcp` without this plugin.

## Update

In Claude Code, first refresh the marketplace metadata, then refresh the installed package:

```bash
claude plugin marketplace update remoteskill
claude plugin update remoteskill@remoteskill
```

In Claude on the web or the desktop app, open Plugins, click Add, then Manage marketplaces, and choose
Check for updates in the menu beside `remoteskill`. **Sync automatically** in the same menu may miss a
new version ([known issue](https://github.com/anthropics/claude-code/issues/93825)). Your skills
themselves are always current, since they come from RemoteSkill and not from the plugin.

Start a new session after the package update so the host can rediscover its manifests, tools, and
skills. After a change to your RemoteSkill library, the server tells hosts to keep what they read for
at most five minutes, but a host may keep it longer. Content already read into an existing
conversation can remain stale, so ask the agent to list your skills again and re-read the ones that
changed.

This repository is generated from RemoteSkill's own source, so a change made here directly does not
last. To suggest one, write to contact@remoteskill.md.

Licensed under the [Apache License 2.0](LICENSE).
