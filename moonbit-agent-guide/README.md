# MoonBit Agent Skill

This repository contains an [Agent Skill](https://agentskills.io/home) that teaches AI coding agents the MoonBit programming language and its toolchain.

## 本地整理版

开发规则以 [SKILL.md](SKILL.md) 为唯一入口，语言、工具、测试、工程结构和运行环境示例按需读取。原有 `.mbt.md` 副本保留为路径指引，避免维护两份相同教程。示例来自原有指南，本次整理不代表逐例验证了当前工具链兼容性。

本指南基于 [moonbitlang/moonbit-agent-guide](https://github.com/moonbitlang/moonbit-agent-guide)，保留原 [许可证](LICENSE)。比赛选题与交付由单独的 moonbit-hackathon-delivery 负责。

## Integrate the Skill into your agent

Different AI assistants require different configuration methods. Below are guides for popular coding assistants:

### Codex CLI

```shell
mkdir -p ~/.codex/skills/
git clone https://github.com/moonbitlang/moonbit-agent-guide ~/.codex/skills/moonbit
```

Documentation: https://developers.openai.com/codex/skills

### Claude Code

```shell
mkdir -p ~/.claude/skills/
git clone https://github.com/moonbitlang/moonbit-agent-guide ~/.claude/skills/moonbit
```

Documentation: https://code.claude.com/docs/en/skills

### GitHub Copilot for VS Code

```shell
# enable moonbit skill for current repository
mkdir -p ./.github/skills/
git clone https://github.com/moonbitlang/moonbit-agent-guide ./.github/skills/moonbit
```

Note: Agent Skills support in VS Code is currently in preview and available only in [VS Code Insiders](https://code.visualstudio.com/insiders/). Enable the `chat.useAgentSkills` setting to use Agent Skills. See [Use Agent Skills in VS Code](https://code.visualstudio.com/docs/copilot/customization/agent-skills) for details.

### Cursor & Cursor CLI

> Agent Skills are available only in the Cursor nightly release channel.

Documentation: https://cursor.com/cn/docs/context/skills

### Gemini CLI

It seems that Gemini CLI will support agent skills in next release: https://github.com/google-gemini/gemini-cli/issues/15327
