# agent-skills

自用与团队沉淀的 AI Agent Skills 合集，遵循 [Agent Skills](https://agentskills.io/specification) 目录约定，按 `skills/<skill-name>/` 组织，便于在 Codex、Claude Code、Cursor、Antigravity 等客户端中直接复用。

## 已收录 Skills

| Skill | 说明 |
| --- | --- |
| [`rpg-guide-writer`](skills/rpg-guide-writer/SKILL.md) | 用 RPG 闯关升级风格（新手村路线图 → `Lv.1`~`Lv.5` 分级闯关 → 毕业分流 → 双栏避坑 → 1 分钟急救箱）撰写或重构团队说明文档、工具上手指南与飞书云文档教程，配套飞书 XML 模板、Excalidraw 手绘风画板 SVG 规范与**真实操作截图 + Excalidraw 手绘视觉引导**规范。 |

## 使用方式

### 方式一：通过 `skills` CLI 安装

```bash
npx skills add key-zxy/agent-skills
```

或仅安装单个 Skill：

```bash
npx skills add key-zxy/agent-skills --skill rpg-guide-writer
```

### 方式二：手动复制到项目的 Skills 目录

克隆本仓库后，将 `skills/<skill-name>/` 复制到目标客户端的技能目录（例如 `.agents/skills/` 或 `.claude/skills/`），重启客户端即可使用。

## License

MIT
