# common-skills

跨项目复用的 agent skill 集合。每个 skill 一个目录，入口是 `SKILL.md`（YAML frontmatter + 正文）。

## 索引

| Skill | 用途 | 触发场景 |
|---|---|---|
| [`java-coding-standards`](java-coding-standards/SKILL.md) | Java 编码规范（Google 优先、阿里补充）+ 提示词 + 术语表 | 写/审/重构 Java 代码、定命名、配格式化工具 |
| [`paper-search-reader`](paper-search-reader/SKILL.md) | 论文搜索与深度阅读，产出 Obsidian 笔记 | 搜 arXiv / 读单篇论文 |

## 目录约定

```
common-skills/
├── <skill-name>/
│   ├── SKILL.md              # 必需：入口，含 frontmatter
│   ├── references/           # 可选：按需加载的详细资料
│   ├── assets/               # 可选：可复制的模板
│   └── scripts/              # 可选：可执行脚本
├── .claude/skills/           # Claude Code 识别位置
└── .opencode/skills/         # OpenCode 识别位置
```

`SKILL.md` frontmatter：

```yaml
---
name: <kebab-case>
description: <中文说明> / <English description>
---
```

## 注册到各 agent

**Claude Code / OpenCode**：在本仓库内，`.claude/skills/` 和 `.opencode/skills/` 已是识别路径。把 skill 链接进去：

```bash
cd ~/PycharmProjects/common-skills
ln -s ../../java-coding-standards .claude/skills/java-coding-standards
ln -s ../../java-coding-standards .opencode/skills/java-coding-standards
```

**DeepSeek Harness / 其他 agent**：在项目 `AGENTS.md` 里指向本文件，或把 `SKILL.md` 的规则段复制进项目 `AGENTS.md`。

**临时用一次**：直接把对应 `references/*.md` 的内容贴进对话，不需要注册。

## 规范优先级

适用于所有涉及编码规范的 skill：

```
P0 项目 AGENTS.md / 团队显式约定
P1 Google 规范（格式、命名、Javadoc 等硬规则）
P2 行业/公司手册（如阿里巴巴 Java 开发手册）
P3 当前文件既有风格
```

冲突裁决：**P1 与 P2 冲突 → 按 P1**；P2 更严格且不矛盾 → 采纳 P2；都沉默 → 跟随现状。

细节见 [`java-coding-standards/references/00-precedence-and-conflicts.md`](java-coding-standards/references/00-precedence-and-conflicts.md)。
