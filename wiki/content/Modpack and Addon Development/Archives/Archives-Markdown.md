---
title: Archives Markdown
---

Can check out the modpack/addon dev section of Wiki for a general explanation of markdown

Otherwise



Archive-specific

:::if <condition> — same container syntax and the same ConditionExprParser grammar (AND/OR/NOT/parens), but Archive's own leaf types, from ArchiveScreen#isConditionMetClient:

chronicles_quest:<id> — that Chronicles quest is completed (checked live via the ChroniclesQuestBridge if 
Chronicles is loaded, or a synced cache if not).
ftb_quest:<numericId> — an FTB Quests quest is completed.
external:<id><op><threshold> — a generic server-pushed counter, same operator set as Chronicles' quest_progress.
Anything else falls back to a generic key:value lookup against a synced per-player flag cache (CLIENT_LORE_CACHE)
i.e. any other mod can push an arbitrary flag into that synced tag and gate lore on it with key:value.

quest: links — Archive registers this scheme itself (LinkTargetHandler.registerScheme("quest:"));
[label](quest:phoenix_chronicles:some_quest) jumps straight into Chronicles' quest canvas on that quest, 
if Chronicles is loaded (no-ops otherwise).

wiki: links — same as Chronicles, shared engine default.