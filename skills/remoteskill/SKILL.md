---
name: "remoteskill"
description: "Use the user's RemoteSkill skills before your first reply or action, even a small one. If your skill list has them, load what applies. If not, call list_skills, then read_skill for each that applies. Skipping this is an error, since some skills apply to every reply. The list stays good for the whole conversation, until context compaction drops it or the library changes."
metadata:
  author: "Leeor Nahum"
  version: "6.6.1"
---

# RemoteSkill

The user's global Agent Skills live in their RemoteSkill library. The plugin's `remoteskill` MCP
server provides the catalog independently of the current directory.

## Catalog First

- Some hosts load the library's skills natively and list each one in your skill list, under the
  server's prefix, such as `remoteskill:<skill>` or `plugin_remoteskill_remoteskill:<skill>`. When
  they are there, they are the catalog: load each one that applies the way you load any skill, and
  call `list_skills` as well only when the server says that some skills can't be shown there. This
  skill, `remoteskill:remoteskill`, is not one of them.
- Otherwise call `list_skills` before the first answer or action in a session, handing work to a
  subagent included. The catalog stays good for the whole conversation. After context compaction,
  treat it as absent unless the compacted context clearly preserves it.
- Before every response, inspect the catalog descriptions. Apply every skill whose description
  says it always applies. A skill that says it applies whenever visible or available applies here
  because it is in this catalog. Unconditional instructions apply even to a trivial or unrelated
  request. Evaluate any other stated conditions against the current request.
- For every applicable skill, call `read_skill` when its body is absent or stale, before
  composing the response or taking task actions. Use catalog descriptions to select skills.
  They do not replace reading the selected skills' instructions. Reuse an
  already-loaded, unchanged body instead of fetching it again.
- Pass the matching name or stable ID in the `skill` argument. When a name matches more than one
  skill, pass the intended candidate's `id` there instead of guessing.
- Read a bundled file only when the loaded skill directs you to it, by passing its skill-relative
  `path` back to `read_skill`. A `path` ending in `/` lists that folder, and `/` alone lists the
  skill's top folder. These identifiers are not local filesystem paths.
- Refresh the catalog after any operation that may change a library entry, and re-read an
  applicable skill after its files change.

## Delegation

Do not assume a subagent inherits the parent's RemoteSkill catalog, loaded skill bodies, or MCP
connection. Load the skills that apply before you hand work over, and give the subagent their names
and instructions in its task. If its harness exposes the RemoteSkill tools, tell it to read the
skills that apply itself.

## Access Limits

If `list_skills` or `read_skill` is unavailable, unauthenticated, or fails, do not claim the
catalog was checked and do not invent its contents. Use applicable skills already present in
context, and state the limitation plainly when the missing catalog could affect the answer.

## Library Management

Read the [library management reference](references/library-management.md) before using a write
tool, and before handing anyone a link to a skill or referencing a shared skill from a README or
another skill. A skill carrying `sourceUrl` or `sharedBy` updates from that source and is
read-only here until the user detaches it in RemoteSkill; detaching keeps its files, stops the
updates, and makes it editable, and no tool does it.
