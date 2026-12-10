# hot-topic-video

[![skills.sh](https://skills.sh/b/easysir10/hot-topic-video)](https://skills.sh/easysir10/hot-topic-video)

Chinese version: [README.md](README.md). This is the English mirror; keep both in sync when editing.

An Agent skill that turns each day's trending lists into publishable short videos. It fetches the trending lists of Zhihu, Toutiao (Today's Headlines), Bilibili and Baidu, shortlists 8 topics for you to pick, then turns each chosen topic into a vertical short video with ChatCut. Nothing is exported until you have watched and confirmed; nothing is ever auto-published.

The skill follows the [Agent Skills](https://agentskills.io) standard and works in Claude Code, Codex, Cursor, OpenCode, Gemini CLI, GitHub Copilot, ZCode and other agents.

## How it works

Three steps; each step pauses and waits for your reply:

| Step | What the skill does | What you do |
| --- | --- | --- |
| 1 Pick topics | Fetch four trending lists, exclude previously covered topics, filter out sensitive ones (politics, military, criminal cases), verify sources by opening each one, present the top 8 | Reply with numbers, e.g. "做 1 和 3" (do #1 and #3) |
| 2 Produce | Create a ChatCut project per topic, generate voiceover, visuals and subtitles, plus publish copy | Review and comment, or say "下一条" (next one) |
| 3 Export | Export the items you name as 1080×1920 MP4 | Say "导出" (export) explicitly to export |

Publishing to Douyin or other platforms is out of scope. The videos are AI-generated; make the platform-required declaration when publishing.

Topics fall into four categories: science principles, daily-life tips & practical know-how, scam breakdowns, health myths. Each category maps to one visual style; the style menu is editable.

## Requirements

- Python 3.8+. Both scripts use only the standard library — nothing to install.
- Access to Zhihu, Toutiao, Bilibili and Baidu.
- Step 2 needs ChatCut tools in the current environment, e.g. Codex or Claude Code with the ChatCut plugin. ChatCut's AI voiceover requires a paid ChatCut plan. Without ChatCut, step 1 still works.

## Install

### Option 1: skills CLI

One command installs into Claude Code, Codex, Cursor and dozens of other agents. Requires Node.js 22.20+:

```bash
npx skills add easysir10/hot-topic-video -g
```

`-g` installs to your user directory for all projects; drop it to install only into the current project. The command lists detected agents to choose from, or specify directly:

```bash
npx skills add easysir10/hot-topic-video -g -a claude-code codex cursor
```

To update later:

```bash
npx skills update hot-topic-video
```

### Option 2: the agent's own plugin mechanism

Claude Code:

```text
/plugin marketplace add easysir10/hot-topic-video
/plugin install hot-topic-video@easysir10-skills
```

Codex:

```bash
codex plugin marketplace add easysir10/hot-topic-video
```

Then install `hot-topic-video` in the app's plugin page.

Gemini CLI:

```bash
gemini extensions install https://github.com/easysir10/hot-topic-video
```

### Option 3: manual install

Put the repo's `skills/hot-topic-video` directory into the directory your agent reads skills from. If the target directory already exists, delete the old one first.

macOS / Linux:

```bash
git clone --depth 1 https://github.com/easysir10/hot-topic-video.git /tmp/hot-topic-video
mkdir -p ~/.agents/skills
cp -r /tmp/hot-topic-video/skills/hot-topic-video ~/.agents/skills/
```

Windows PowerShell:

```powershell
git clone --depth 1 https://github.com/easysir10/hot-topic-video.git "$env:TEMP\hot-topic-video"
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\hot-topic-video\skills\hot-topic-video" "$HOME\.agents\skills\hot-topic-video"
```

These commands install to `~/.agents/skills/`, which Codex, ZCode and others all read. User-level directories for other agents:

| Agent | User-level skills directory |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Cursor | `~/.cursor/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| GitHub Copilot | `~/.copilot/skills/` |
| OpenCode | `~/.config/opencode/skills/` |

## Usage

### Triggering

Say "今天有什么热点可以做视频" (any hot topics today for a video?) in the conversation. Or invoke manually: type `/hot-topic-video` in ZCode, `$hot-topic-video` in Codex. English requests like "any hot topics for a short video today?" also trigger it — the skill's description is bilingual.

### A full run

1. You say: any hot topics today for a video?
2. The skill fetches lists, filters, verifies, then presents 8 topics, each with category, suggested style, estimated duration, heat, sources and hook:

   ```text
   1. 85岁老人半年签了107个"货到付款"快递，这套路怎么识破？
      类型：骗局拆解 ｜ 建议风格：警示揭秘 ｜ 预计 45 秒
      热度：百度第 2、知乎第 5
      来源：澎湃号·媒体（已读）、中华网（已读）
      吸引点：家里有老人就容易中招，看完能马上提醒家人
   ```

   (The listing is the actual product copy, so it stays in Chinese.)

3. You reply: 做 1 和 3 (do #1 and #3). As many as you pick. The skill records the chosen topics into the topic history, so they never come up again.
4. The skill presents a recommended style plus alternatives per video (picked from ChatCut's built-in style catalog first), together with the estimated credit cost, and waits for your confirmation before producing. After each video it stops with the project name, full voiceover and publish copy.
5. You review. To change something say "第 3 条字幕太小" (subtitles on #3 too small); it fixes and stops again. When satisfied say "下一条" (next one).
6. After reviewing everything you say: 导出第 1 条 (export #1). The skill exports the MP4 and gives you the path.

If you only want topics for now, don't reply with numbers after the step-2 list.

## Configuration

| To change | Edit |
| --- | --- |
| Visual & tone style of the four categories | `skills/hot-topic-video/references/style-menu.md` |
| Voiceover voice, subtitle style, ending CTA | `skills/hot-topic-video/references/account-profile.md` |
| Topic rules, filters, process steps | `skills/hot-topic-video/SKILL.md` |
| Record of covered topics (auto-dedup) | `skills/hot-topic-video/records/topic-history.md` |

Agent-facing files have English mirrors (`SKILL.en.md`, `references/*.en.md`, `records/topic-history.en.md`); when you change a Chinese file, sync its mirror.

Voice and subtitle style default to "待定" (TBD). After the first production run, fill the chosen names into `account-profile.md` and they will be reused from then on.

Skills installed via options 1 or 2 are repo copies; updating overwrites local changes — including your `account-profile.md` settings and the accumulated `records/topic-history.md`. To keep your own configuration and topic history long-term, install via option 3 or symlink as described in "Development" below.

## Scripts

Both scripts run standalone; see each file's header for parameters.

| Script | What it does | Example |
| --- | --- | --- |
| `scripts/fetch_hot_lists.py` | Fetch the four trending lists, output unified items | `python -I scripts/fetch_hot_lists.py --limit 30` |
| `scripts/find_sources.py` | Find news links for a topic via Baidu News search | `python -I scripts/find_sources.py "顺丰 货到付款 回应"` |

Add `--format json` to `fetch_hot_lists.py` to get links and full summaries. Both scripts share exit codes: 0 success, 1 no results, 2 bad arguments.

The trending lists and Baidu News search use endpoints that power the platforms' own web pages, without public guarantees. A platform redesign can break one list; the script reports an error for that list only and keeps the others.

## FAQ

### All lists fail to fetch

The script prints each list's failure reason — usually no network or a platform redesign. The skill then falls back to its own web search for topics.

### "No ChatCut tools"

The current conversation isn't connected to ChatCut, so step 2 can't run. Move to a conversation with the ChatCut plugin and bring the chosen topic numbers along.

### A trending topic I don't want

The exclusion rules live in the "筛选" (filter) section of `skills/hot-topic-video/SKILL.md`; edit them directly.

### Why isn't a hot topic in the list

It may have been covered before: every confirmed topic is recorded in `skills/hot-topic-video/records/topic-history.md`, and same-subject or same-event topics are not listed again. To cover a confirmed new development of a previous topic, say so explicitly in your reply.

### How many credits does production cost

ChatCut voiceover costs 0.8 credits per 1,000 characters — roughly 0.2 credits for a 60-second narration. The rest floats with usage, so the skill quotes before generating.

## Development

### Layout

```text
hot-topic-video/
├── skills/hot-topic-video/            the skill itself; this directory gets copied on install
│   ├── SKILL.md                       process instructions for the agent (Chinese, canonical)
│   ├── SKILL.en.md                    English mirror of the instructions
│   ├── references/
│   │   ├── style-menu.md              styles for the four categories (Chinese, canonical)
│   │   ├── style-menu.en.md           English mirror of style specs
│   │   ├── account-profile.md         account constants (Chinese; the file edited at runtime)
│   │   └── account-profile.en.md      English mirror of account constants
│   ├── records/
│   │   ├── topic-history.md           daily record of confirmed topics, used for dedup
│   │   └── topic-history.en.md        English explanation of the rules (entries go only into topic-history.md)
│   └── scripts/
│       ├── fetch_hot_lists.py
│       └── find_sources.py
├── .claude-plugin/marketplace.json    Claude Code plugin marketplace; Codex reads this too
├── .codex-plugin/plugin.json          Codex plugin manifest
├── gemini-extension.json              Gemini CLI extension manifest
└── README.md
```

### Local development

Symlink the skill directory into your agent's skills directory; edits take effect immediately without reinstalling. Run these from the repo root.

macOS / Linux:

```bash
mkdir -p ~/.agents/skills
ln -s "$(pwd)/skills/hot-topic-video" ~/.agents/skills/hot-topic-video
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
New-Item -ItemType Junction -Path "$HOME\.agents\skills\hot-topic-video" -Target "$(Get-Location)\skills\hot-topic-video"
```

### Version bumps

The version lives in four places and must change together on release: `.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json`, `gemini-extension.json`, and `metadata.version` in `skills/hot-topic-video/SKILL.md`. After changing them, sync the same version into `SKILL.en.md`.

### Commit & release

Commit messages use prefixes like `feat:`, `fix:`, `docs:`, `chore:`. The install commands above only point to the new version after merging to `main` and pushing to GitHub.
