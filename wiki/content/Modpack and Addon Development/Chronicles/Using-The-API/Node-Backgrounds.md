---
title: Quest Node Backgrounds
---

Temporary graph/example to show off quest node backgrounds (also called quest shaders throughout the wiki).

These are client only and are activated when "insert picture of quest editor" the field is placed in the
quest background field.

You can either make them in a kjs script or through java api.
Examples for both are here. Built in ones are sun, glitch, and aurora.

We need java example

```js
QuestBackgroundRegistry.register('ember',
  QuestBackgroundBuilder.create()
    .layer(BackgroundEffects.radialGradient(0xFF301000, 0x00301000))
    .layer(BackgroundEffects.sparkle(0xFFFFAA33, 0.4, 1.2), 0.8, QuestBackgroundBuilder.BlendMode.ADD)
    .resolution(14)
    .speed(1.0)
    .build())
```

| Class | Methods |
| --- | --- |
| `QuestBackgroundRegistry` | `register(typeId, background)`, `get(typeId)`, `getAll()` |
| `QuestBackgroundBuilder` | `create()`, `layer(effect)`, `layer(effect, opacity)`, `layer(effect, opacity, blendMode)`, `resolution(cellsAcross)` (default 12), `speed(multiplier)`, `build()`. `BlendMode` is `NORMAL`, `ADD`, `SCREEN` |
| `BackgroundEffects` | `solid(argb[, pulseHz])`, `radialGradient(inner, outer[, pulseHz])`, `ring(color, radius, thickness[, rotationHz])`, `pulse(inner, outer, hz)`, `rotatingRays(color, rayCount, hz, sharpness)`, `colorCycle(hz, ...colors)`, `glitchShear(colorA, colorB, hz, intensity)`, `sparkle(color, density, hz)`. Helpers: `argb`, `clamp01`, `smoothstep`, `hash`, `mix`, `withAlphaScale`, `blend` |
| `BackgroundEffect` | functional interface `int colorAt(nx, ny, dist, angle, animTick)`: write your own layer |
| `IQuestBackground` | interface `render(GuiGraphics, QuestNode, x, y, size, animTick)`: write a whole background |

