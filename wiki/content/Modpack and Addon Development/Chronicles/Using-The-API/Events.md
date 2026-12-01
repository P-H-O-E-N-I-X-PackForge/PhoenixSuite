---
title: Events
---

Temp page for chronicle's events.
Needs more work



Neo/forge events.
Listen from java with neo/forge event listener. 
KJS can listen from native events or forge events (depending on kjs version)


| Event | Fired | Cancelable | Extra getters |
| --- | --- | --- | --- |
| `QuestEvent.PlayerTick` | every tick for each active quest | yes (skips that quest's checks that tick) | |
| `QuestEvent.StateChanged` | a quest changes state | no | `getOldState()`, `getNewState()` |
| `QuestEvent.RewardClaimed` | a reward claim is about to happen | yes | `getServerPlayer()` |
| `QuestEvent.ExternalEvent` | `QuestAPI.fireExternalEvent` reached a task | yes (that task ignores it) | `getTriggerId()`, `getData()` |
| `QuestEvent.PinChanged` | a player pins or unpins a quest | no | `isPinned()` |
| `QuestEvent.TreeReloaded` | the quest tree was reloaded | no | none (not a `QuestEvent`) |
| `PhoenixQuestScriptRewardEvent` | a Script reward is granted | no | `getServerPlayer()`, `getEventId()`, `getData()` |

All `QuestEvent` types share `getPlayer()` and `getNode()` (a `QuestNode`).

```js
// server script, KubeJS 7
NativeEvents.onEvent('net.phoenixvine.chronicles.common.event.PhoenixQuestScriptRewardEvent', event => {
  if (event.eventId == 'celebrate') event.serverPlayer.tell('Well done!')
})
```

java example

kjs 6 example