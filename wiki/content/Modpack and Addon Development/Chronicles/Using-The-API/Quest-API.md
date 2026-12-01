---
title: Using the Quest Api 
---

Small temp page for using the quest api (making, deleting, modifying quests)
Explain it better soon 

All methods in ``QuestApi`` are static.

reading state

| Method | Returns |
| --- | --- |
| `getState(player, questId)` | `QuestState` (`LOCKED`, `UNLOCKED`, `ACTIVE`, `COMPLETED`); `LOCKED` for an unknown quest |
| `getAllStates(player)` | `Map<ResourceLocation, QuestState>` copy of the player's whole progress |
| `isCompleted(player, questId)` | `true` when `COMPLETED` |
| `isUnlocked(player, questId)` | `true` when `UNLOCKED` or `ACTIVE` |
| `getProgress(player, questId)` | `float` 0 to 1, the fraction of non-optional tasks done (1 when completed) |

server only state changes

| Method | Effect |
| --- | --- |
| `setState(player, questId, state)` | moves the quest to that state through the normal tracker, so child unlocks, rewards, auto-claim and shared team completion all happen. Returns `false` if it could not run |
| `forceComplete(player, questId)` | shorthand for `setState(..., COMPLETED)` |

server only state triggers 

| Method | Effect |
| --- | --- |
| `registerExternalTrigger(id, description)` | lists a trigger id so the editor can offer it. Does not change gameplay |
| `getRegisteredExternalTriggers()` | the registered `id -> description` map |
| `fireExternalEvent(player, triggerId, data)` | counts one firing for every active `ExternalTriggerTask` using that trigger id. `data` is an optional `CompoundTag` passed to the task and to `QuestEvent.ExternalEvent` |
| `fireRecipeCompleted(player, recipeTypeId, recipeId, times)` | credits Recipe tasks matching that recipe type (and id, when the task names one) |
| `fireMultiblockFormed(player, machineId, times)` | credits Form GT Multiblock tasks for that controller id |


kjs example, server script
```js

PlayerEvents.chat(event => {
  if (event.message == 'secret phrase') QuestAPI.fireExternalEvent(event.player, 'said_the_phrase', null)
})

BlockEvents.broken('minecraft:diamond_ore', event => {
  if (QuestAPI.isUnlocked(event.player, 'mypack:mining/deep')) {
    QuestAPI.forceComplete(event.player, 'mypack:mining/deep_bonus')
  }
})
```

Make java example
