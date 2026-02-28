# Claude Code · Plugin System Concept Map

An interactive concept map playground for understanding the Claude Code plugin ecosystem — Plugins, Skills, Subagents, Slash Commands, Hooks, MCP Servers, and Marketplaces.

![Claude Code Concept Map](https://img.shields.io/badge/Claude%20Code-Plugin%20System-ff6b35?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-00d4aa?style=flat-square)

## 🚀 Live Demo

Open `index.html` directly in your browser — no build step, no dependencies.

Or serve it locally:

```bash
npx serve .
# or
python3 -m http.server 8080
```

## 🗺️ What's Covered

| Concept | Type | Description |
|---|---|---|
| **Plugin** | Container | Top-level distributable unit bundling all components |
| **Skill** | Auto-invoked | Markdown context loaded automatically by description match |
| **Subagent** | Orchestrator | Explicitly invoked via `@agent-name` for isolated workflows |
| **Slash Command** | Triggered | User-triggered shortcuts for repeatable workflows |
| **Hook** | Lifecycle | Event handlers at key moments (PreToolUse, SessionStart, etc.) |
| **MCP Server** | Protocol | Universal adapter connecting Claude to external tools/APIs |
| **Marketplace** | Distribution | Git repo hosting curated plugins for discovery & install |
| **CLAUDE.md** | Memory | Always-loaded project context and conventions |

## 🧭 How to Use

- **Click any node** → opens a detail panel with key facts, code examples, and related concepts
- **Drag** the canvas to pan, **scroll** to zoom
- **Legend** (bottom-left) jumps to any concept
- **Reset button (⌂)** returns to default view

## 📁 Project Structure

```
claude-code-concept-map/
├── index.html      ← the entire app (single file, no dependencies)
└── README.md
```

## 🔭 Roadmap

- [ ] Scenario flow animator ("PR Review" → which components fire, in what order)
- [ ] Decision tree: "I want to do X — Skill, Command, or Agent?"
- [ ] File tree explorer with clickable, explained structure
- [ ] Real plugin teardowns (pr-review, plugin-dev meta-plugin)
- [ ] Hook lifecycle deep-dive with all event types
- [ ] CLAUDE.md scope hierarchy (user / project / repo)

## 📚 Official Resources

- [Claude Code Plugins Docs](https://code.claude.com/docs/en/plugins)
- [Plugins Reference](https://code.claude.com/docs/en/plugins-reference)
- [Agent Skills Announcement](https://claude.com/blog/claude-code-plugins)
- [Official Plugin Examples](https://github.com/anthropics/claude-code/blob/main/plugins/README.md)

## License

MIT
