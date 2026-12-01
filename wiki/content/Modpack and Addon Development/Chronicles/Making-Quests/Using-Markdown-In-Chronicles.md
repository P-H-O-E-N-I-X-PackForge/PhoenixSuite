---
title: Using Markdown in Chronicles
---

Chronicle Markdown: Custom markdown syntax, description/title/subtitle support, and SNBT file usage


How to use chronicle's unique markdown/what it is, what is supported in description vs title/subtitle,
link to Wiki's page, telling how they work in snbt files too.




Chronicles-specific

:::if <condition> / :::else / ::: — conditional content in quest descriptions, 
resolved via net.phoenixvine.chronicles.common.condition.ConditionExprParser. Full grammar:

Leaves are type:value, combined with AND, OR, NOT (case-insensitive) and (...) for grouping.

Example: quest:main/forge AND NOT flag:hide_spoilers.
Leaf types, from QuestTasksScreen#isConditionMet:
quest:<id> — that quest is completed.
quest_unlocked:<id> — that quest is unlocked (not necessarily done).
quest_progress:<id><op><threshold> — e.g. quest_progress:main/forge>=50. Operators: >= <= == != > <; bare quest_progress:<id> means >=1.
flag:<expr> — delegates to PhoenixQuestFlags.evaluate(expr), which has its own nested grammar (see next section) — so flag: values can themselves be boolean expressions with commas/pipes.
Guarded footnotes ([^1?flag:qa_mode]: ...) use this exact same grammar for their condition string.

PhoenixQuestFlags expression grammar (what goes inside a flag:... leaf, or Chronicles' chapter_flags.snbt per-chapter gate expressions): comma = AND, pipe = OR (OR binds looser: a,b|c,d = (a AND b) OR (c AND d)), ! prefixes negate a single term. Terms are either a bare flag name (looked up in a global/per-team static-or-dynamic flag registry) or <prefix>:<value> for a provider:

mod:<modid> — mod is loaded.
config:<key> — a config-file-backed flag.
rule:<gamerule> — a vanilla gamerule.
kjs:<key> — set from KubeJS.
conflux:<...> — PhoenixCore Conflux research integration.
Unknown flag names default to true (with a one-time console warning) — a missing flag doesn't accidentally hide content.

wiki: links — same shared syntax, opens WikiScreen with namespace/basePath#pageId.

Parsing quirk: Chronicles parses with hardLineBreaks=true (quest text is lang-file-sourced) — a single \n in the source becomes a real line break, not a soft-wrapped space like normal markdown.
