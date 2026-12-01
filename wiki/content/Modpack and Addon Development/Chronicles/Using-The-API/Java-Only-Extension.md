---
title: Java Only Extensions
---

Temporary graph. Explain more later.
These are java only extenstion points made for addon devs/other phoenix mods.

| Class | Use |
| --- | --- |
| `QuestCapabilityProvider.of(player)` | `Optional<PlayerQuestData>`: the player's saved progress (`getQuestState`, `getAllStates`, ...) |
| `QuestTreeRegistry` | `getQuest(id)`, `getAllQuests()`, `getRootChapters()`, `getTaskOwner(taskId)`, `registerRootChapter(node)`, `registerBareQuestNode(node)`, `injectDynamicQuestNode(node, parentId)`, `removeQuest(id)`, `reindexTask(taskId, owner)`, `isChapterGatedHidden(...)`, `clear()`. Quests added at runtime are not saved to the quest files |
| `QuestTask` (abstract) | extend it for a Java task. Implement `serializeNBT()`, `deserializeNBT(tag)`, `isCompletedFor(player)`; override `onTick(player)`, `tryConsume(player)`, `dependsOnInventory()`, `getProgressString(player)`, `diagnose(player)`, `getDisplayItemId()`, `matchesItem(stack)`. Register it with `PhoenixTaskRegistry.register(...)` |
| `QuestNode` | a quest: id, chapter, title, description, tasks, rewards, prerequisites and children, `getEffectiveTasks(server, player)`, visibility, `enable_if` |
| `QuestProgressTracker` | `changeQuestState(player, node, state)`, `getQuestState(player, node)`, `checkAndTryComplete(player, node)`, `sendProgressSync(player)`, `autoUnlockSatisfiedQuests(player)`: what `QuestAPI` calls underneath |
| `QuestState` | `LOCKED`, `UNLOCKED`, `ACTIVE`, `COMPLETED` |
