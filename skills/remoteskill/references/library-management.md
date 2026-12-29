# Library Management

The tools that change a skill's files take its name or its stable `id` from `list_skills` or
`read_skill`. Names can repeat. When several skills have that name and it isn't clear which one the
user means, ask. `remove_skills` takes the `id` alone. Return the skill's `url` when the user needs
a link to the result.

## What each entry says about editing

A skill with `sourceUrl` mirrors a GitHub repository. A skill with `sharedBy` follows another
person's shared skill. Either one updates from that source and is read-only here until the user
detaches it in RemoteSkill; detaching keeps its files, stops the updates, and makes it editable, and
no tool does it. A skill with neither field has no update source and can be edited. Never collapse
these fields into an invented wrapper. For a read-only entry, do not attempt a RemoteSkill write
against it, because the write is refused: tell the user where it updates from and that they can edit
it themselves at its `url`, where the first change they save asks to detach it, or change the
repository identified by `sourceUrl` outside RemoteSkill. `remove_skills` still removes one from the
library.

Every entry also carries `tokens` (`skillMd` for SKILL.md alone and `total` for every text
file), which is what reading it costs.

## Creating and editing

- `create_skill` accepts the complete new `SKILL.md`. Its frontmatter supplies the name and
  description. It always adds. If the answer has `duplicateOf`, the user now has two skills of
  that name, and `duplicateOf` is the other one's `id`. Tell them, with the new one's `url`.
  Leave both as they are. Only after the user has said that they meant the old one, make the
  change there, and then remove the new one. Two skills with one name are no reason to remove
  either. With `alreadyThere`, that very skill existed and nothing new was made.
- `write_skill_file` writes a complete text file, new or in place of the old one. To replace one,
  read it with `read_skill` first and send the `sha256` it gives as `old_sha256`. When the file
  changed since, nothing is written: read it again, then write. The old text is gone for good, so
  keep what the user did not ask to change.
- `edit_skill_file` replaces one exact fragment that must occur exactly once. Read the current
  file first and include enough surrounding text to make the match unique.
- `delete_skill_file` removes one bundled file. It cannot remove `SKILL.md`.
- Writing `SKILL.md` can rename a skill. Continue with the name and identity returned by the
  write result.
- A new `SKILL.md` that every app can show opens with a `---` frontmatter block on its first line.
  `name` is 1 to 64 lowercase letters, numbers, and single hyphens. `description` is 1 to 1,024
  characters saying what the skill does and when to use it, in the words a request would use,
  because it is all an agent reads when deciding whether to load the skill. `metadata`, if present,
  gives every key a text value, so a version is quoted (`version: "1.0"`), and `compatibility`, if
  present, is text of 1 to 500 characters.
- A skill holds at most 512 files, `SKILL.md` included, and 16 MiB across them, with `SKILL.md`
  at most 1,000,000 bytes. Going past any of them is refused with an error naming the limit.
- A write rides in one request of at most 1 MiB, so a file sent with `write_skill_file` is a
  little under that. A larger file, or one that isn't text, goes in with `upload_skills`.
- Editing a skill that carries `shareUrl` also changes it for everyone who follows it, the next time
  their agent reads it.

## Importing links

Pass each link to `add_skills` as its own item: a GitHub link to a skill's `SKILL.md` or folder, a
link to a whole repository or to a folder in it, or a RemoteSkill share link.

A link that holds one skill adds it. One that holds several adds none, and the answer lists them in
`choose`, each with its name, description, and own link. Send the links of those the user wants, up
to 25 in one call. If it isn't clear which, ask. In a repository, a skill's file has to be called
exactly `SKILL.md`.

A link into a private repository needs two things: the user's GitHub account connected, in
RemoteSkill's settings, and RemoteSkill's GitHub App installed on the account that owns it, with access
to that repository. The user needn't own it, only be able to open it on GitHub.

Read every per-item result. By default a skill keeps updating from its repository or from the person
who shared it. With `mode` set to `copy`, the user gets a copy that is theirs to edit and never
updates. An `updated` outcome means an existing repository-backed skill was
refreshed. Give the user the returned `url`, especially when names repeat.

A call to `add_skills` is not a replay: the same share link sent again adds a second skill, and so
does any link with `copy`. When a call's answer is lost, retry it with the same `idempotency_key` it
was first sent with. Each item that already landed under that key answers what it answered then and
adds nothing twice, and the items that had not landed run. Send a new key for a new batch.

## Finding a skill by its name

When the user gives you a skill's files, upload them as they are. They stay the user's own, also when
the same files are on GitHub. When the user only names a skill, find it on GitHub and add it from
there, so that it keeps updating:

1. Start from the skill's name and whatever the user told you about it, such as an author or a
   repository.
2. Search GitHub's code for that name in files named `SKILL.md`. Repository search alone misses most
   skills, since one repository often holds many. A search sends its words to GitHub, so put nothing
   else from the user's files in one unless they agree to it.
3. Open what you find and compare it with what the user told you. The same name is not proof: many
   skills share one. Prefer the author's own repository over a copy in someone else's collection.
4. Add it, and tell the user whose repository it updates from, with the link. When more than one could
   be meant, ask which.

When nothing matches, say so, and ask for the files.

## Uploading skills

`upload_skills` brings in what you hold as files, including what is too large for a write tool. It
answers one upload link per item, up to 100 in one call, and each link takes one HTTP PUT, whose
answer says what became of it:

- **New skills:** leave the item empty and send a `.zip`, a `.skill`, or a lone `SKILL.md`. A `.zip`
  with several skills adds each of them, and the answer has a result for every one.
- **All files of a skill:** name the skill in `replace_id`, by its name or its `id`. It keeps its
  `id`, and the old files are gone for good.
- **One file, such as a picture:** give its `path` in the skill beside `replace_id`, such as
  `assets/logo.png`. The skill's other files stay.

A link works once and lasts an hour. A skill whose files are all text, each small enough for one write,
can instead be built with `create_skill` and `write_skill_file`, one file a call: that is a series of
separate changes, not one replacement.

If you cannot send a file from where you run, say so in one sentence:

- **For a new skill,** give the user <https://app.remoteskill.md/?add=start>, where they can upload it
  themselves. If you wrote the skill in the chat, first give them its `.zip` or `SKILL.md` to save.
- **For a skill they have,** write its text files with `write_skill_file`. For anything else, say that
  it can't be done from here. The page above only adds new skills, so it would make a second one.

## Links and sharing

Every entry's `url` opens the skill for the user. While the user shares a skill, it also
carries `shareUrl`, its public but unlisted address, and that is the one to hand anyone else.
Without `shareUrl` the skill is private. The user turns sharing on and off in RemoteSkill, and
no tool does it. When they ask you to share a skill, give them its `url`, where the Share button is.
A skill with `sharedBy` has no Share button: it is the other person's to share, unless the user
detaches it first.

`{shareUrl}.md` lets an agent with no RemoteSkill connection read a shared skill. It answers
with the skill's SKILL.md. When the skill has other files, a line in front of it gives the
address they are under, which needs no sign-in either. `shareUrl` itself answers the same way to
a fetch that prefers Markdown.

## Referencing a shared skill

A README or another skill references a shared skill through its badge. Fill `{name}` and
`{shareUrl}` from the skill's entry. The alt text names the skill and the link is the share
address:

```markdown
[![{name} on RemoteSkill]({shareUrl}/badge.svg)]({shareUrl})
```

Where the host renders HTML, this form follows the viewer's light or dark color scheme:

```html
<a href="{shareUrl}">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="{shareUrl}/badge.svg?theme=dark">
    <img alt="{name} on RemoteSkill" src="{shareUrl}/badge.svg">
  </picture>
</a>
```

The larger badge is `{shareUrl}/badge.svg?size=large`, and its dark form is
`{shareUrl}/badge.svg?size=large&theme=dark`. Before a skill has `shareUrl`, its badge shows
only the RemoteSkill mark, so ask the user to share it first.

## Removing skills

List first, resolve the stable `id`, and ask which entry the user means when a name is ambiguous.
`remove_skills` takes up to 100 in one call. It is irreversible, but a `not_found` result makes
retrying a partially completed batch safe. Report every outcome.
