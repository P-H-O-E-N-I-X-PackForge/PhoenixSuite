---
title: Opening Wiki.
---

## 1. Using the In-Game Wiki
The easiest way to provide documentation is to use the built-in `WikiScreen`.

### Basic Usage
To open a wiki populated with markdown files from your mod's assets (`assets/<modid>/wiki/`):
```java
PhoenixWikiAPI.open(currentScreen, "your_mod_id");
```

### Advanced Usage
You can specify a custom base path and a theme:
```java
PhoenixWikiAPI.open(parent, "your_mod_id", "docs/wiki", WikiTheme.DEFAULT);
```
- **Namespace**: The mod ID to look for assets in.
- **Base Path**: The folder inside `assets/<namespace>/` containing your `.md` files (defaults to `wiki`).
- **Theme**: A `WikiTheme` record defining colors for the UI.





