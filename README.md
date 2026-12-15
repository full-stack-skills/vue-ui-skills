<div align="center">

# vue-ui-skills

**Vue UI library skills — Element Plus, Bootstrap Vue, Vant, Layui Vue**

[![GitHub](https://img.shields.io/badge/github-full--stack--skills%2Fvue-ui-skills-green.svg)](https://github.com/full-stack-skills/vue-ui-skills)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-purple.svg)](https://agentskills.io)

English | [简体中文](./README.zh-CN.md)

[Introduction](#-introduction) · [Install](#-install) · [Skills](#-skills) · [Supported Agents](#-supported-agents) · [Ecosystem](#-ecosystem)

</div>

---

## 📖 Introduction

**Vue UI Skills** is a curated collection of Agent Skills for AI coding agents, part of the [Full Stack Skills](https://github.com/partme-ai/full-stack-skills) ecosystem maintained by [PartMe.AI](https://github.com/partme-ai).

This package includes **4 skills**. Each skill is a self-contained `SKILL.md` file that AI agents load on-demand.

## 📦 Install

```bash
npx skills add full-stack-skills/vue-ui-skills
```

Or install specific skills: `npx skills add full-stack-skills/vue-ui-skills --skill <skill-name>`

## 🎯 Skills (4)

| Skill | Description |
|-------|-------------|
| `vue-3-bootstrap` | Provides comprehensive guidance for Bootstrap Vue 3 component library including Bootstrap components, grid system, ut... |
| `vue-3-element-plus` | Provides comprehensive guidance for Element Plus Vue 3 component library including installation, components, themes, ... |
| `vue-3-layui` | Provides comprehensive guidance for Layui Vue component library including components, layer dialogs, and utilities. U... |
| `vue-3-vant` | Provides structured guidance for Vant of Vue 3.0. Use when the user needs Vant with Vue 3, asks about mobile UI compo... |

## 🤖 Supported Agents

Works with [Claude Code](https://code.claude.com), [Codex](https://developers.openai.com/codex), [Cursor](https://cursor.com), [OpenCode](https://opencode.ai), [Gemini CLI](https://geminicli.com), [GitHub Copilot](https://github.com/features/copilot), [Windsurf](https://codeium.com/windsurf), and [70+ others](https://agentskills.io/clients).

### Claude Code Installation

**Option 1: npx skills CLI (Recommended)**

```bash
npx skills add full-stack-skills/vue-ui-skills
```

**Option 2: Manual Installation**

```bash
git clone https://github.com/full-stack-skills/vue-ui-skills.git
cp -r vue-ui-skills/skills/* .claude/skills/
```

For more details, see the [Claude Code Skills Guide](https://code.claude.com/docs/en/skills) and [Agent Skills Spec](https://agentskills.io/).

## 🌐 Ecosystem

| Resource | Link |
|----------|------|
| **Full Stack Skills** | [github.com/partme-ai/full-stack-skills](https://github.com/partme-ai/full-stack-skills) |
| **All Skill Groups** | [github.com/full-stack-skills](https://github.com/full-stack-skills) |
| **Agent Skills Spec** | [agentskills.io](https://agentskills.io) |
| **Skills CLI** | [github.com/vercel-labs/skills](https://github.com/vercel-labs/skills) |

## 📄 License

Apache 2.0 — see [LICENSE](LICENSE).

Third-party attribution notices: see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
