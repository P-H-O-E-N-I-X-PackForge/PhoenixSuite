---
title: Gating Features
---

Temporary graph to explain gating features.
Split up and explain further.

Chronicles asks the shared suite gate API (`SuiteGates`, from PhoenixWiki) before it lets a player use a feature. 

Chronicles uses a shared phoenixsuite wide api from it's core lib PhoenixWiki. 
Can look at it in Wiki's docs (`SuiteGates`, ). 

An uncompleted gate will say "You cannot access this yet. Requires: ..."

| `ChroniclesGates` | Value / meaning |
| --- | --- |
| `CLAIM_REWARDS` | `chronicles:claim_rewards` |
| `SUBMIT_TASKS` | `chronicles:submit_tasks` (handing items in) |
| `EMERGENCY_ITEMS` | `chronicles:emergency_items` |
| `AUTO_CLAIM` | `chronicles:auto_claim` |
| `quest(questId)` | `chronicles:quest/<questId>`: a per-quest gate |
| `allowed(player, feature)` | true when the feature gate is open |
| `check(player, feature, questId)` | like `allowed`, also checks the quest gate, and tells the player why when closed |



