# Upload To `XinhhD/xinhhd-skills`

这份文档用于把当前打包好的仓库内容上传到 GitHub 仓库：

<https://github.com/XinhhD/xinhhd-skills>

## 1. 解压并进入目录

```bash
unzip xinhhd-skills.zip
cd xinhhd-skills
```

## 2. 初始化或绑定 Git 仓库

如果本地目录还不是 git 仓库：

```bash
git init
git branch -M main
git remote add origin git@github.com:XinhhD/xinhhd-skills.git
```

如果你习惯用 HTTPS remote：

```bash
git remote add origin https://github.com/XinhhD/xinhhd-skills.git
```

如果目录已经有 remote，先确认：

```bash
git remote -v
```

需要改成目标仓库时：

```bash
git remote set-url origin git@github.com:XinhhD/xinhhd-skills.git
```

## 3. 检查内容

```bash
./scripts/list-skills.sh
cat .claude-plugin/plugin.json
```

期望能看到这三个 skill：

```text
skills/writing/xinhhd-article-reframer/SKILL.md
skills/writing/xinhhd-illustrator/SKILL.md
skills/writing/xinhhd-writer/SKILL.md
```

## 4. 提交

```bash
git add .
git commit -m "Add xinhhd writing skills"
```

## 5. 推送

如果远端仓库是空仓库：

```bash
git push -u origin main
```

如果远端仓库已经有内容，建议先拉取并 rebase：

```bash
git pull --rebase origin main
git push -u origin main
```

如果出现冲突，先解决冲突，再执行：

```bash
git add .
git rebase --continue
git push -u origin main
```

## 6. 验证安装

仓库推送完成后，可以从另一个临时目录验证：

```bash
npx skills@latest add XinhhD/xinhhd-skills
```

或者本地克隆验证：

```bash
git clone https://github.com/XinhhD/xinhhd-skills.git /tmp/xinhhd-skills-check
cd /tmp/xinhhd-skills-check
./scripts/list-skills.sh
```

## Notes

- `.claude-plugin/plugin.json` 是 installer 识别 skill 的入口，新增 skill 时要同步更新。
- `scripts/link-skills.sh` 默认链接到 `~/.agents/skills`，可以通过 `LINK_DEST` 覆盖。
- 这个仓库没有复制原作者 Matt Pocock 的 [mattpocock/skills](https://github.com/mattpocock/skills) 中的业务内容，只复用了它的轻量仓库组织方式。
