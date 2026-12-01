---
title: Flags and Variance API
---

Temp page for explaining chronicles' flags and variant systems.
Very messy rn needs work

A flag expression is the text of a quest's or a category's `enable_if`. A quest or category whose expression is false
is hidden from that player.

A flag expression is a quest's or categorie's enable if.

If a flag has an expression that is false, said quest/category is hidden from non devs.

### Expression syntax

| Operator | Meaning |
| --- | --- |
| `a & b` or `a, b` | and |
| `a \| b` | or |
| `a ^ b` | xor |
| `!a` | not |
| `( ... )` | grouping |



A term is name which is flag set from code, or prefix.
Empty = true.
Malformed expression is logged and counts as true, same with unknown.
Unknown prefix = false

| Prefix | Form | True when |
| --- | --- | --- |
| `flag:` | `flag:name` | the static flag or condition `name` is set (same as the bare name) |
| `mod:` | `mod:create` | that mod is loaded |
| `rule:` | `rule:keepInventory=true` | the game rule has that value |
| `config:` | `config:file.toml#some.key=value` | the value in a `.json` or `.toml` file under the config folder matches. Comparators `=`, `!=`, `>`, `<`, `>=`, `<=`; a key with no operator means "set and not false/0" |
| `kjs:` | `kjs:stage.two` or `kjs:count>=3` | the value in `config/phoenix_chronicles/kjs_flags.json` matches (nested objects are flattened with dots) |
| `conflux:` | `conflux:<research id>`, `conflux:discipline:<name>`, `conflux:flag:<name>` | that research is unlocked, that discipline was chosen, or that Conflux flag is set for the player. Needs the player, so it only works where one is known (not in a context with no player) |


adding a prefix in java

Implement `QuestFlagProvider` (`prefix()`, `evaluate(rest, server)`, optionally `evaluate(rest, server, player)`) and call
`PhoenixQuestFlags.registerProvider(provider)`. Built in: `mod`, `rule`, `config`, `kjs`, `conflux`.

maybe adding prefix in kjs too?

both need examples


### Setting flags (server script)

```js
PhoenixQuestFlags.setFlag('boss_dead', true)                      // global
PhoenixQuestFlags.setFlagForPlayer(player, 'rank_gold', true)      // that player's team, or the player
PhoenixQuestFlags.registerCondition('night', () => !level.isDay()) // evaluated every time
PhoenixQuestFlags.clearFlag('boss_dead')
```

| Method | Meaning |
| --- | --- |
| `setFlag(name, value)` / `setFlag(teamKey, name, value)` | static flag, global or for one team scope |
| `registerCondition(name, BooleanSupplier)` / `registerCondition(teamKey, name, BooleanSupplier)` | dynamic flag, replaces a static one with the same name |
| `clearFlag(name)` / `clearFlag(teamKey, name)` | removes the static flag and the condition |
| `setFlagForPlayer`, `registerConditionForPlayer`, `clearFlagForPlayer` | same, scoped to the player's team (or `player:<uuid>` when there is no team) |
| `resolveScopeKey(player)` | the scope key those use |
| `evaluate(expression)`, `evaluate(expression, server)`, `evaluate(expression, server, player)`, `evaluate(expression, server, player, context)` | evaluate an expression yourself. `context` only shows in log lines |
| `describeFlag(player, name)` | text describing why a flag is on or off for a player |
| `invalidateCaches()` | drops the config and `kjs:` file caches (they refresh on their own every 10 to 15 seconds) |
| `currentContext()` | the context string of the evaluation in progress |

A team flag wins over a global flag with the same name.


