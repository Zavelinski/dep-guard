# dep-guard

[![License: MIT](https://img.shields.io/github/license/Zavelinski/dep-guard)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-8A2BE2)](https://claude.com/claude-code)

Verify a package/module/API actually exists before adding it: catches hallucinated dependencies and typosquats (slopsquatting) before they reach the lockfile.

## What you get

`/dep-guard` (skill): see [SKILL.md](skills/dep-guard/SKILL.md) for the method, the evidence behind it, compose-with, and honest limits. Skill-only by design: no always-on overlay, zero per-session cost.

## Install

### Option 1 - claude-code-skills marketplace (recommended)

```bash
/plugin marketplace add Zavelinski/claude-code-skills
/plugin install dep-guard@claude-code-skills
```

### Option 2 - standalone marketplace

```bash
/plugin marketplace add Zavelinski/dep-guard
/plugin install dep-guard@dep-guard
```

## License

MIT

---

Part of the **[claude-code-skills](https://github.com/Zavelinski/claude-code-skills)** collection: a one-line [Claude Code](https://claude.com/claude-code) plugin marketplace of focused skills, plugins, and MCP servers.

```
/plugin marketplace add Zavelinski/claude-code-skills
```
