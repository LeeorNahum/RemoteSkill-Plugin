---
name: "remoteskill-setup"
description: "Connect this plugin's RemoteSkill MCP server. Use when the server requests authentication, its tools are unavailable, or someone asks how to connect RemoteSkill."
---

# Connecting RemoteSkill

The plugin declares one remote MCP server, `remoteskill`, at
`https://preview.mcp.remoteskill.md/mcp`. It needs no API key, custom header, environment variable, or
project-local file.

## Connect when the host asks

If the RemoteSkill tools are already present, confirm the connection with `list_skills` and do
not force another sign-in. If the host reports that the server needs authentication, use that
host's MCP authentication flow. Hosts may expose an authentication action, open a browser flow,
or ask for a callback URL. Follow the interface the host actually provides.

In Claude Code, the user says "Sign me in to RemoteSkill" in a session started after the plugin
was installed. There, call RemoteSkill's `authenticate` tool and give the user the link it returns.
They open it in their browser, sign in to RemoteSkill, and allow Claude Code to use it. After that,
RemoteSkill works in that session. Only without that tool or a link, the user types `/mcp`, chooses
`plugin:remoteskill:remoteskill`, and signs in from its menu. If a remote environment cannot receive
the localhost callback, use the completion action offered by the host and provide the full
callback URL only when it asks for it.

## Confirm the result

Call `list_skills`. A returned catalog means the connection works. An empty catalog is valid for
an account with no saved skills. Do not retry authentication merely because the list is empty.

If the server instead reports an unsupported MCP protocol revision, update the client.
If the endpoint is unreachable, check ordinary HTTPS connectivity. Do not infer a credential problem
from either condition.

### Codex

Codex gets RemoteSkill through the user's ChatGPT account, so change nothing in Codex. The user opens
[RemoteSkill in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6acd2a0128d88191af000bda43c26be9)
with the ChatGPT account that Codex is signed in to, connects it, and signs in to RemoteSkill. Then
they start a new Codex session.

This doesn't work in Codex's editor extension, or when Codex is signed in with an API key.
RemoteSkill can't connect there without an experimental Codex setting. Say so and stop.

### Claude Code connection checks

Confirm the connection with a real `list_skills` call in a fresh session. A standalone
`claude mcp get` health probe can negotiate a different revision from an actual session.
If the session call succeeds, a failing standalone probe does not justify another sign-in.

The plugin runs no hooks. The bundled skill's description tells Claude to load the library's
skills that apply before its first reply or action. When Claude Code already lists them as
`plugin_remoteskill_remoteskill:<skill>`, it loads them from there. Otherwise it calls
`list_skills` and `read_skill`. While the server is disconnected or not signed in, neither way
works until the connection is restored.
