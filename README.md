# hot-topic-video

把当天的热榜变成能发布的短视频的 Agent 技能。流程分三步：

1. 抓取知乎、头条、B站、百度热榜，筛出前 5 个选题，停下来等人挑。
2. 把选中的选题用 ChatCut 逐个做成竖屏短视频，不导出，等人看片提意见。
3. 人明确说"导出"才导出。不自动发布。

给 Agent 看的完整指令在 [SKILL.md](SKILL.md)。

## 安装

把整个目录放进 Agent 读取技能的目录（比如 `~/.agents/skills/`），目录名保持 `hot-topic-video`：

```sh
git clone <仓库地址> ~/.agents/skills/hot-topic-video
```

脚本需要 Python 3.8 及以上，只用标准库。

## 使用

在对话里说"今天有什么热点可以做视频"，或者用 `/hot-topic-video` 触发。之后按提示回复选题编号、看片提意见、说"导出"。

## 目录

```text
hot-topic-video/
├── SKILL.md                   给 Agent 看的流程指令
├── references/
│   ├── style-menu.md          四类选题对应的风格
│   └── account-profile.md     账号固定元素：音色、字幕样式、结尾引导语
└── scripts/
    ├── fetch_hot_lists.py     抓四个热榜，输出统一的条目
    └── find_sources.py        用百度资讯搜索找一个话题的报道链接
```

## 维护

- 改选题风格，编辑 `references/style-menu.md`。
- 改音色、字幕样式、结尾引导语，编辑 `references/account-profile.md`。
- 改流程规则，编辑 `SKILL.md`。

两个脚本可以直接运行，参数说明见各文件开头：

```sh
python -I scripts/fetch_hot_lists.py
python -I scripts/find_sources.py "顺丰 货到付款 老人 回应"
```

热榜和百度资讯搜索用的都是平台网页自己在用、没有公开承诺的接口。平台改版后某个榜可能失效，脚本会对那个榜单独报错，不影响其他榜。

第二步需要当前环境里有 ChatCut 的工具，并用到 `chatcut-audio`、`chatcut-create-motion-graphics`、`chatcut-transcription` 这几个技能。
