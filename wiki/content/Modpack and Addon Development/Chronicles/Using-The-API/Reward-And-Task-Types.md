---
title: Reward and Task Types
---

Temp page to explain how to make script/trigger/api rewards/tasks.

Needs update + better examples.
It is rn very messy


`PhoenixTaskRegistry`  is our first entry point.

Trigger task which is done fully from config.

`config/phoenix_chronicles/kjs_task_types.json` is an array of objects:

| Key | Meaning |
| --- | --- |
| `type_id` | required, the type id |
| `label` | name in the editor (defaults to `type_id`) |
| `icon` | one styled character shown in the list (default `§7◆`) |
| `tooltip` | editor tooltip (defaults to the label) |
| `default_trigger_id` | trigger id a new task starts with |
| `fields` | optional array of `{ "id", "label", "type", "hint" }`; `type` is `text`, `integer`/`int`, `boolean`/`bool`, `item_id`/`item`, `entity_id`/`entity`, `fluid_id`/`fluid` |



Create `config/phoenix_chronicles/kjs_task_types.json`:

```json
[
  {
    "type_id": "visit_spawn",
    "label": "Visit Spawn",
    "icon": "§a⚑",
    "tooltip": "Completes when the player walks into the spawn area.",
    "default_trigger_id": "visit_spawn"
  }
]
```

Then fire the trigger from a server script. Counts how many times same player has fired it
Trigger is fired from server script.

```js
// kubejs/server_scripts/visit_spawn.js
PlayerEvents.tick(event => {
  const p = event.player
  if (p.level.dimension == 'minecraft:overworld' && p.distanceToSqr(0, p.y, 0) < 64 * 64) {
    QuestAPI.fireExternalEvent(p, 'visit_spawn', null)
  }
})
```


scripted task (startup)

```js
PhoenixTaskRegistry.registerScripted('high_enough')
  .label('Reach Height')
  .icon('§b▲')
  .tooltip('Stand at or above the target Y level.')
  .field(PhoenixTaskRegistry.FieldDef.integer('min_y', 'Minimum Y'))
  .dependsOnInventory(false)
  .onCompleted((task, player) => player.y >= task.data.getInt('min_y'))
  .progressString((task, player) => Math.floor(player.y) + ' / ' + task.data.getInt('min_y'))
  .register()
```

`PhoenixTaskRegistry.Builder` methods:

| Method | Meaning |
| --- | --- |
| `icon(String)`, `label(String)`, `tooltip(String)` | editor presentation (`tooltip` may use `\n`) |
| `field(FieldDef)` | adds an editor input; its value is stored in `task.data` under the field id |
| `requiresMod(modId)` | hides the type when that mod is not loaded |
| `onCompleted((task, player) => boolean)` | scripted only: true when satisfied. Required for the task to ever finish |
| `onConsume((task, player) => void)` | scripted only: runs when rewards are claimed, for tasks that take something |
| `progressString((task, player) => string)` | scripted only: text shown next to the task |
| `dependsOnInventory(boolean)` | scripted only. `false` makes the check run every tick instead of only when the inventory changes. Default `true` |
| `register()` | finishes the registration |

`FieldDef` factories: `text(id, label)`, `text(id, label, hint)`, `integer`, `itemId`, `entityId`, `fluidId`, `bool`,
`itemFilter`, `fluidFilter` (all `(id, label)`). The enum is `FieldDef.FieldType`: `TEXT`, `INTEGER`, `BOOLEAN`,
`ITEM_ID`, `ENTITY_ID`, `FLUID_ID`, `ITEM_FILTER`, `FLUID_FILTER`.

`ScriptTask` (the `task` argument): `getTypeId()`, `getData()` (a `CompoundTag`; `task.data` in JS), plus everything on
`QuestTask`.

Using `onCompleted`, `onConsume`, `progressString` or `dependsOnInventory` on a builder that came from
`register(...)` instead of `registerScripted(...)` throws.

### 3. Java task class

`PhoenixTaskRegistry.register(typeId, tag -> new MyTask(...))` takes a deserializer. Extend `QuestTask`, see
[Java-only extension points](#java-only-extension-points). Lookups: `PhoenixTaskRegistry.get(typeId)`,
`getEditorTypes()`, `deserialize(tag)`, `getScriptHandler(typeId)`.

## Reward types

`PhoenixRewardRegistry` adds a reward type to the reward editor. Startup script:

```js
PhoenixRewardRegistry.register('xp_bottle')
  .label('XP Bottle')
  .tooltip('Gives a bottle of experience.')
  .field(PhoenixTaskRegistry.FieldDef.integer('levels', 'Levels'))
  .onGrant((player, data) => {
    player.giveExperienceLevels(data.getInt('levels'))
  })
  .summary(data => data.getInt('levels') + ' XP levels')
  .register()
```   

| Builder method | Meaning |
| --- | --- |
| `label`, `tooltip`, `field`, `requiresMod` | as for tasks (it reuses `FieldDef`) |
| `onGrant((serverPlayer, data) => void)` | called when the reward is granted. `data` is a `CompoundTag` of the field values |
| `summary(data => string)` | one line shown in the reward list and the quest view |
| `register()` | finishes the registration |

Lookups: `PhoenixRewardRegistry.get(typeId)`, `all()`. An `Entry` has `typeId`, `label`, `tooltip`, `fields`,
`requiredModId`, `grant`, `summary`, `isAvailable()` and `displayName()`.

Built in script reward does not use this registry. instead fires phoenix quest script reward event (more in events page)
with an event id+tag seen in editor



