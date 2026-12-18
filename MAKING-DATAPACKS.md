# Making a Quasar datapack

A datapack gives a Quasar campaign a game system's kinds of entries and its rules, monsters,
spells and more, as plain text. A datapack holds only Markdown and JSON. It never holds code,
and Quasar never runs anything from one.

A GM installs a datapack once on their computer, then adds it to a campaign. The campaign
carries its own copy, so Co-GMs and players never install anything. Entries from a pack are
read-only inside a campaign, and players can't see them until the GM shares them.

The Wayfarer's Kit example pack is a complete, small datapack: copy it to start your own.

## The folder

```
datapack.json              what the pack is
types/<type>.json          a kind of entry and its fields (optional)
content/<any folders>/<id>.md   one entry per Markdown file
```

Quasar keeps only these files. A README, a LICENSE, pictures or anything else in the folder
is left out when the pack is installed; the install screen tells you how many files were
left out. Files and folders whose names start with a dot are skipped.

You can share a pack as a folder, as a .zip of the folder (with the files at the top of the
zip, or inside a single folder), or as a public GitHub repository with the files at its top.

## datapack.json

```json
{
  "format": "quasar-datapack",
  "id": "wayfarers-kit",
  "name": "The Wayfarer's Kit",
  "version": "1.0.0",
  "license": "CC-BY-4.0",
  "author": "Quasar",
  "system": "Any system",
  "description": "Rules of the road, hazards of the wild and a few creatures."
}
```

| Key | Required | What it is |
|---|---|---|
| `format` | yes | Always `quasar-datapack`. |
| `id` | yes | Lowercase letters, digits and dashes, up to 64 characters. Installing a pack with the same id replaces the old one. |
| `name` | yes | Shown to GMs, up to 120 characters. |
| `version` | yes | Three numbers, like `1.0.0`. Raise it with every release. |
| `license` | yes | The license your text is under, like `CC-BY-4.0`. GMs see it before they install. |
| `author` | no | Who made it. |
| `system` | no | The game system it is for, like `Any system`. |
| `description` | no | A few sentences, up to 2000 characters. |

Nothing else is allowed in this file: a key Quasar doesn't know means the pack is refused.

## Types

Each file in `types/` defines one kind of entry:

```json
{
  "key": "hazard",
  "label": "Hazard",
  "plural": "Hazards",
  "fields": [
    { "key": "terrain", "label": "Found in", "kind": "tags" },
    { "key": "danger", "label": "Danger", "kind": "select", "options": ["Nuisance", "Serious", "Deadly"] },
    { "key": "signs", "label": "Warning signs", "kind": "longtext" }
  ]
}
```

- `key`: starts with a letter; lowercase letters, digits and dashes, up to 40 characters.
- `label` and `plural`: the type's name, as one and as many.
- `description` (optional): up to 500 characters.
- `fields`: up to 60. Each has a `key` (letters, digits and underscores, starting with a
  letter), a `label`, a `kind`, and may have `help` (a hint under the field).

| Field kind | Holds |
|---|---|
| `text` | One line of text. |
| `longtext` | Several lines of text. |
| `number` | A number. |
| `boolean` | Yes or no (`true` or `false`). |
| `select` | One of its `options` (up to 100). |
| `link` | One `[[link]]` to another entry; `linkType` may name the type it links to. |
| `links` | A list of `[[links]]`. |
| `tags` | A list of short words. |

Quasar starts every campaign with built-in types: `npc`, `location`, `faction`, `item`,
`quest`, `session`, `pc`, `deity`, `creature`, `culture` and `event`. A pack may use them as
they are, or define a type with the same key to replace its fields. If two packs in a
campaign define the same type, the one added later wins, and a type the campaign defines
itself wins over both.

## Entries

Every Markdown file under `content/` is one entry. It starts with front matter, then text:

```markdown
---
type: hazard
title: Bog Gas
tags: [marsh]
fields:
  terrain: [marsh, fen]
  danger: Serious
  signs: Bubbles rising in still water, a rotten-egg smell, birds absent.
---
Gas trapped under the mud rises where the ground is disturbed. [[Mire Heron|Mire herons]]
avoid the worst patches.
```

| Key | Required | What it is |
|---|---|---|
| `type` | yes | A type from the pack or a built-in one. |
| `title` | yes | Up to 200 characters. Links find the entry by its title or aliases. |
| `id` | no | Lowercase letters, digits and dashes. Without one, the file name is used (`bog-gas.md` is `bog-gas`). Each entry in a pack needs its own id. |
| `aliases` | no | Other names links can use, like `[Pace]`. |
| `tags` | no | A list of short words. |
| `fields` | no | Values for the type's fields, by field key. |

The text is Markdown. Link to another entry with `[[Its Title]]`, or show different words
with `[[Its Title|these words]]`. Links work between entries in the pack, and to and from
the campaign's own entries. In a `link` or `links` field, write the links the same way:
`related: ["[[Getting Lost]]", "[[Whiteout]]"]`.

Players never see a pack's entries until the GM shares them. A `visibility` in an entry is
ignored, except `owner`, which keeps the entry to the campaign's owner.

## Limits

| What | Limit |
|---|---|
| Types | 200 |
| Entries | 5,000 |
| Files of any kind in the folder | 6,000 |
| One entry | 256 KB |
| datapack.json, one type file | 64 KB |
| The whole pack | 20 MB |
| A .zip of the pack | 30 MB |
| Folders inside content/ | 8 deep |
| Datapacks in one campaign | 10 |

## Checking your pack

In Quasar, open **Datapacks…** at the foot of a campaign's lore list and choose **From a
folder…**. Quasar reads the whole pack and shows what it found before anything is installed:
its types, how many entries, and every file it couldn't use, with the reason. A broken entry
doesn't stop the rest of the pack from installing, so read the list before you release.

## How datapacks travel

- **Installing** puts a checked copy on the GM's computer.
- **Adding to a campaign** copies it into the campaign's `datapacks/` folder. It syncs and
  travels with the campaign, and is checked again every time the campaign opens.
- **Updating**: install the new version (or use **Check for updates** for a pack from
  GitHub), then choose **Use v…** in each campaign that should move to it. Sharing the GM
  chose for single entries stays with every entry the new version still has.
- **Templates**: a campaign published as a template carries its datapacks. Only put a pack in
  a template you publish if its license allows sharing it.
