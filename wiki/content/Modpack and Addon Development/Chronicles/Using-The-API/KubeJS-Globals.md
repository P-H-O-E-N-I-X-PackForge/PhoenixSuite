---
title: KubeJS Globals
---

Temp page for explaining what chronicle's kjs plugin exposes to every user.
The ones only on client say so


| Global | Class | Use |
| --- | --- | --- |
| `QuestAPI` | `QuestAPI` | read and change quest state, fire triggers |
| `PhoenixTaskRegistry` | `PhoenixTaskRegistry` | add scripted task types |
| `PhoenixRewardRegistry` | `PhoenixRewardRegistry` | add reward types |
| `PhoenixQuestFlags` | `PhoenixQuestFlags` | set flags and conditions used by `enable_if` |
| `ArchiveEntries` | `ArchiveEntries` | register Phoenix Archive entries from Chronicles |
| `QuestBackgroundRegistry` (client) | `QuestBackgroundRegistry` | register a node background |
| `QuestBackgroundBuilder` (client) | `QuestBackgroundBuilder` | build a layered background |
| `BackgroundEffects` (client) | `BackgroundEffects` | the effect layers a background is made of |
| `SunBackground`, `GlitchShearBackground` (client) | the built-in backgrounds | construct your own instances |

The class filter also allows `QuestState`, `QuestNode`, `QuestTask`, `ScriptTask`, `QuestEvent`,
`PhoenixQuestScriptRewardEvent`, `PhoenixTaskRegistry.Builder`, `PhoenixTaskRegistry.FieldDef`,
`PhoenixRewardRegistry.Builder`, `ArchiveEntries.Builder`, `QuestBackgroundBuilder.BlendMode`, `BackgroundEffect` and
`IQuestBackground`, so scripts can use them with `Java.loadClass`.

Registration of task types, reward types and backgrounds need to be in startup.
Everything that changes state belongs in server script.

