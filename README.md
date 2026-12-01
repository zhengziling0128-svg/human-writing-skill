# Human Writing Skill (`human-writing` 1.4.0)

**English** · [中文](README.zh-CN.md)

An Agent Skill for natural, evidence-grounded Chinese writing, manuscript revision, and removing AI-style prose templates across essays, forum posts, fiction, speeches, and academic papers.

## What It Covers

- **General & Long-Form Chinese Prose**: Zhihu answers, forum posts, WeChat articles, blogs, commentaries, profiles, historical narratives, industry analysis, tutorials, reviews, and personal essays (`references/forum-prose.md`, `references/reality.md`, `references/formats.md`).
- **Fiction & Dialogue**: Short stories, novels, scripts, and dialogue (`references/fiction.md`).
- **Academic & Research Writing (`1.4.0`)**: Research paper introductions, literature reviews, methodology sections, experimental analyses, proposals, and technical reports — enforcing a four-step logical loop (`pain points -> chained prior routes -> shared gap -> proposed method`) and smooth cross-paragraph transitions grounded in mechanism rather than filler connectors.
- **Anti-AI Prose Guardrails & Linter**: Hard bans against rhetorical clichés (e.g., straw-man flip phrasing, 3+ parallel clauses, nominalized verbs, em-dashes, non-dialogue colons, and buzzword padding), backed by `references/revision.md` and `scripts/check_prose.py`.
- **Non-Goals**: Not triggered for official documents, contracts, pure API/manual docs, code, translations, or short bulleted answers.

## Structure

```text
human-writing-skill/
├── SKILL.md                    # Core skill prompt (1.4.0)
├── VERSION                     # Version marker (1.4.0)
├── LICENSE                     # MIT License
├── agents/openai.yaml          # Agent UI metadata
├── dist/human-writing-lite.md  # Standalone condensed prompt for web chats
├── references/
│   ├── fiction.md
│   ├── formats.md
│   ├── forum-prose.md
│   ├── reality.md
│   └── revision.md
└── scripts/
    └── check_prose.py          # Automated hard-ban checker (Python 3)
```

## Installation

### Google Antigravity (Global)

Clone into Antigravity's global skills folder as `human-writing`:

**Windows (PowerShell)**:
```powershell
git clone https://github.com/zhengziling0128-svg/human-writing-skill.git "$env:USERPROFILE\.gemini\config\skills\human-writing"
```

**macOS / Linux**:
```bash
git clone https://github.com/zhengziling0128-svg/human-writing-skill.git ~/.gemini/config/skills/human-writing
```

To ensure Antigravity activates it automatically across all workspaces for Chinese writing and academic prose, add this rule to `~/.gemini/GEMINI.md`:

```markdown
## Writing Skill Auto-Trigger (User Global)

- **Auto-start `human-writing`**: 遇到中文写作、长帖、文章、故事、演讲/口播、中文去 AI 味改稿，或科研论文（引言、文献综述、方法阐述、实验分析）、开题与研究报告任务时，自动读取并执行 `~/.gemini/config/skills/human-writing/SKILL.md`（按需加载 `references/*.md` 并用 `scripts/check_prose.py` 校验长稿）。公文、合同、纯接口或操作手册类技术文档、代码、翻译与列表式短回复不启用。
```

Start a new conversation to load the skill.

### Codex (Global)

Clone into your Codex skills directory as `human-writing`:

**Windows (PowerShell)**:
```powershell
git clone https://github.com/zhengziling0128-svg/human-writing-skill.git "$env:USERPROFILE\.codex\skills\human-writing"
```

**macOS / Linux**:
```bash
git clone https://github.com/zhengziling0128-svg/human-writing-skill.git ~/.codex/skills/human-writing
```

### Web Chat Clients (Lite Version)

For chat interfaces that do not support Agent Skills, paste the contents below the divider in [`dist/human-writing-lite.md`](dist/human-writing-lite.md) after your writing prompt.

## Prose Checker Script

Run the built-in Python linter against a draft Markdown/text file (requires Python 3):

```bash
python scripts/check_prose.py path/to/draft.md
```

## License

MIT. See [`LICENSE`](LICENSE).
