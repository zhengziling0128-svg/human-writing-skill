# 活人感写作 Skill（`human-writing` 1.4.0）

[English](README.md) · **中文**

用于中文写作、改稿与去 AI 味的 Agent Skill。覆盖论坛长帖、深度文章、故事对白、演讲口播与科研论文写作，先核对材料与说话位置，再按文体加载参考细则，并用脚本检查禁用句式。

## 核心内容

- **日常与长帖写作**：知乎回答、论坛长帖、公众号文章、博客、评论、人物故事、历史叙事、行业解读、科普、教程、评测与个人叙事（按需读取 `references/forum-prose.md`、`references/reality.md`、`references/formats.md`）。
- **虚构与对白**：小说、故事、虚构散文、剧本与对白（按需读取 `references/fiction.md`）。
- **科研与学术写作（`1.4.0` 新增）**：科研论文（引言、文献综述、方法阐述、实验分析）、开题与研究报告。切换客观克制学术语域，要求按“痛点 -> 多条前人路线因果演进 -> 共性缺口 -> 本文方案”闭环推进，并强制采用“段尾引出破局特征 + 段首落地代表方案”的前后段交融过渡。
- **硬禁令与自动校验**：禁用翻案腔（如“不是……而是……”及其变形）、三项以上同构排比、抽象名词抒情、动词名词化、破折号、非引语冒号与黑话套话，成稿后可用 `references/revision.md` 与 `scripts/check_prose.py` 逐项清零。
- **不适用范围**：公文、合同、纯接口或操作手册类技术文档、代码、翻译与列表式短回复。

## 目录结构

```text
human-writing-skill/
├── SKILL.md                    # 主 Skill 提示词（1.4.0）
├── VERSION                     # 版本号（1.4.0）
├── LICENSE                     # MIT 协议
├── agents/openai.yaml          # Agent 界面元数据
├── dist/human-writing-lite.md  # 网页聊天窗口精简版
├── references/
│   ├── fiction.md              # 虚构创作细则
│   ├── formats.md              # 短内容/评测/口播/剧本等形式细则
│   ├── forum-prose.md          # 长帖与散文细则
│   ├── reality.md              # 非虚构与事实核验细则
│   └── revision.md             # 审稿与禁用词细则
└── scripts/
    └── check_prose.py          # 成稿硬禁令检查脚本（Python 3）
```

## 安装方法

### Google Antigravity（全局安装）

克隆到 Antigravity 全局 Skills 目录（文件夹名保持为 `human-writing`）：

**Windows (PowerShell)**：
```powershell
git clone https://github.com/zhengziling0128-svg/human-writing-skill.git "$env:USERPROFILE\.gemini\config\skills\human-writing"
```

**macOS / Linux**：
```bash
git clone https://github.com/zhengziling0128-svg/human-writing-skill.git ~/.gemini/config/skills/human-writing
```

如果希望在所有项目里遇到中文写作或科研写作任务时自动触发，可在 `~/.gemini/GEMINI.md` 末尾加入：

```markdown
## Writing Skill Auto-Trigger (User Global)

- **Auto-start `human-writing`**: 遇到中文写作、长帖、文章、故事、演讲/口播、中文去 AI 味改稿，或科研论文（引言、文献综述、方法阐述、实验分析）、开题与研究报告任务时，自动读取并执行 `~/.gemini/config/skills/human-writing/SKILL.md`（按需加载 `references/*.md` 并用 `scripts/check_prose.py` 校验长稿）。公文、合同、纯接口或操作手册类技术文档、代码、翻译与列表式短回复不启用。
```

保存后新开一个对话即可生效。

### Codex（全局安装）

**Windows (PowerShell)**：
```powershell
git clone https://github.com/zhengziling0128-svg/human-writing-skill.git "$env:USERPROFILE\.codex\skills\human-writing"
```

**macOS / Linux**：
```bash
git clone https://github.com/zhengziling0128-svg/human-writing-skill.git ~/.codex/skills/human-writing
```

### 网页端直接对话（精简版）

不支持安装 Skill 的网页对话框，可直接复制 [`dist/human-writing-lite.md`](dist/human-writing-lite.md) 分割线以下内容贴到写作要求后面。

## 成稿检查脚本

对长稿运行自动检查（依赖 Python 3）：

```bash
python scripts/check_prose.py path/to/draft.md
```

## 开源协议

基于 [MIT License](LICENSE) 开源。
