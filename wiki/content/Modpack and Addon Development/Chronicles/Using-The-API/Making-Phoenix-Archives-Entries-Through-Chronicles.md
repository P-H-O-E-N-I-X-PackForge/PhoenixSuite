---
title: Making Phoenix Archives Entries Through Chronicles
---

Temp base explaining making phoenix archive entries through chronicles.

Kinda intersects with archive's docs but enough is unique here to say smth.

`ArchiveEntries` defines Phoenix Archive lore entries from Chronicles. It does nothing when Archive is not installed.

```js
ArchiveEntries.entry('mypack:first_contact')
  .title('First Contact')
  .category('Story')
  .content('The signal was never meant for us.')
  .icon('minecraft:ender_eye')
  .unlockedByQuest('mypack:story/first_contact')
  .register()
```

| Method | Meaning |
| --- | --- |
| `ArchiveEntries.entry(id)` | new builder; an id with no namespace uses `phoenix_chronicles` |
| `ArchiveEntries.forQuest(questNode)` | builder pre-filled from a quest (title, description, icon, unlocked by that quest) |
| `title`, `category`, `content`, `icon(itemId)`, `lockedContent`, `voiceLine`, `order(int)`, `shader`, `hidden(bool)`, `hiddenUntil(entryId)` | entry fields |
| `unlockedByQuest(questId)` | adds a quest condition (all must be met) |
| `anyQuest()` | makes the quest conditions "any" instead of "all" |
| `register()` | registers the entry |
| `ArchiveEntries.registered()` | the registered specs |

