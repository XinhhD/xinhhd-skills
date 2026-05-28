# Xinhhd Skills

邓鑫怀（xinhhd）的个人写作类 agent skills。

这个仓库结构参考了原作者 Matt Pocock 的 [mattpocock/skills](https://github.com/mattpocock/skills)：skills 按目录归类，根目录提供 `.claude-plugin/plugin.json` 作为安装入口，并保留轻量脚本用于本地检查和软链安装。

## Skills

- **[xinhhd-writer](./skills/writing/xinhhd-writer/SKILL.md)**: 技术长文写作，适合技术博客、工程复盘、论文解读、方案介绍、源码分析、系统设计分析。
- **[xinhhd-article-reframer](./skills/writing/xinhhd-article-reframer/SKILL.md)**: 对已有草稿做压缩、重构、去水、提炼主张和视觉核心。
- **[xinhhd-illustrator](./skills/writing/xinhhd-illustrator/SKILL.md)**: 为技术文章规划封面图、正文配图、AIGC prompt 和 Markdown 插图位置。

## Install

如果仓库已经发布到 GitHub，可以用 skills installer 安装：

```bash
npx skills@latest add XinhhD/xinhhd-skills
```

也可以克隆后本地软链：

```bash
git clone https://github.com/XinhhD/xinhhd-skills.git
cd xinhhd-skills
./scripts/link-skills.sh
```

默认会链接到 `~/.agents/skills`。如果你想链接到 Claude Code 的 skills 目录：

```bash
LINK_DEST="$HOME/.claude/skills" ./scripts/link-skills.sh
```

## Repository Layout

```text
.
├── .claude-plugin/
│   └── plugin.json
├── docs/
│   └── upload-to-github.md
├── scripts/
│   ├── link-skills.sh
│   └── list-skills.sh
└── skills/
    └── writing/
        ├── xinhhd-article-reframer/
        ├── xinhhd-illustrator/
        └── xinhhd-writer/
```

## Maintenance

列出仓库内所有 skill：

```bash
./scripts/list-skills.sh
```

修改 skill 后，确认 `.claude-plugin/plugin.json` 中的路径仍然存在：

```bash
for p in $(jq -r '.skills[]' .claude-plugin/plugin.json); do test -d "$p" || echo "missing: $p"; done
```
