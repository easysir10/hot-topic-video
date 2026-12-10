# Style Menu (English version)

Chinese version: [style-menu.md](style-menu.md). This is the English mirror; keep both in sync when editing. The canonical style names (风格名) are the Chinese ones — they appear in topic listings and reports shown to the user.

Pick one style per topic category. To adjust styles, edit this page; SKILL.md stays unchanged. The "style name" column is the short label shown to the user when listing topics.

| Category | Style name | Visual tone | Pace & voice | Ending |
| --- | --- | --- | --- | --- |
| Science principles | 图解动画 Diagram Animation | Deep-blue diagram background, arrows lighting up step by step | Calm and clear, one layer per step | One-sentence principle summary |
| Daily-life tips & practical know-how | 明快图文 Bright Cards | Warm-white rounded cards, flipped one by one | Bouncy, one card one line | One actionable tip for today |
| Scam breakdowns (consumer traps & common scams) | 警示揭秘 Warning Exposé | Charcoal background, red/yellow only at key moments | Throw a question first, peel layers | "三招避坑" (3 moves to dodge the trap) |
| Health myths | 温和辟谣 Gentle Fact-check | Cream background, myth-vs-truth contrast | Restrained, no exaggeration or fear | Say what to do and per whom |

The specs below have two uses, depending on whether ChatCut tools are available:

- With ChatCut tools, this page is the **selection rubric**: query ChatCut's published style catalog (`list_presets` from the `chatcut-create-motion-graphics` skill, filter cjk for Chinese content), pick 3–4 matching the tone of the style name above, and present them with names and thumbnails for the user to choose, marking your recommendation; apply the chosen one with `apply_preset`. ChatCut styles ship as a kit — palette, CJK fonts, motion and caption templates — prefer them over hand-built frames. Only when no published style matches, build frames manually following this page's specs.
- Without ChatCut tools, this page **is the production spec**. Follow it exactly; no improvising beyond it.

Colors and font sizes can be edited directly on this page.

## 图解动画 Diagram Animation (science principles)

- Palette: background deep navy #0F2440, text white #FFFFFF, accent bright cyan #35C4CF, support warm orange #F5A623 (only for key numbers and arrows). These four colors only, all video.
- Font sizes (at 1080×1920): conclusion line 64–72px bold; bullet points 44–52px; source footnote 30px gray-blue #8FA6BF.
- Layout: one concept per screen. The diagram sits centered at ~60% of the frame, text below it, max 3 lines.
- Pace: one concept per page, advancing every 3–5 s. Light up the causal chain arrow by arrow — never all at once.
- Ending card: one-sentence principle summary + the source institution's name.

## 明快图文 Bright Cards (daily-life tips)

- Palette: background warm white #FAF6F0, text charcoal #2B2B2B, accent vivid orange #FF7A3D, support mint green #2BB673 (only for "do" items).
- Font sizes: step title 64px bold; bullets 44–48px; max 14 characters per line.
- Layout: cards. One step per rounded card with one icon; for "do / don't" side by side, do = green check card, don't = gray cross card.
- Pace: flip cards one by one, 3–4 s each. More than 4 steps: merge down to 4.
- Ending card: "one thing you can do today" in one large line.

## 警示揭秘 Warning Exposé (scam breakdowns)

- Palette: background charcoal #17181C, text white, warning red #E5484D (only for key scam actions), warning yellow #FFC53D (only for numbers and "move #N").
- Font sizes: opening question 88px bold, centered; scam name 56px; each of the "3 moves" 44px.
- Layout: one full-screen question page first (max 3 s), then peel the scam layer by layer — one page per trick with a scheme diagram + one-line breakdown; end with the three numbered cards.
- Pace: 4–5 s per layer. Red/yellow appear once at key moments — never blink throughout.
- Ending card: all 3 moves on one page, numbered 1/2/3.

## 温和辟谣 Gentle Fact-check (health myths)

- Palette: background cream #F7F4EC, text ink-green gray #33413C, accent soft green #4C9A6E, alert amber #D99A2B (only for "watch out").
- Font sizes: "误区 Myth / 真相 Truth" column titles 64px; body 40–44px; source 30px.
- Layout: "myth" page first (gray background, strikethrough styling), then "truth" page (green card, white-text conclusion). No shock imagery.
- Pace: slower delivery, hold each page 4–6 s, fade-in transitions only.
- Ending card: one-line conclusion + "per whom" (name the institution, e.g. 中国营养学会 / Chinese Nutrition Society).

## Rules for all styles

- 9:16 safe zones: keep the top and bottom 15% free of key info (the bottom must clear the like/comment bar); key content sits in the middle 70%.
- One screen, one message: never more than 40 characters of total text on any page. More to say = more pages, not denser text.
- Make numbers big: any figure, ratio or amount becomes a large number card (120px+). This is the highest-impact element in this genre.
- Icons over words: if one icon explains it, don't write a line. One icon style per video — outline or solid, pick one.
- Live footage: sharp and level, subject intact after the vertical crop; never use blurry frames, third-party watermarks, QR codes or censored pixels.
- Transitions: 1–2 types per video (fade-in and push-left recommended); never mix flashy transitions.
- Background music: under 20% of voiceover volume; never drown the narration.

## Never allowed

- Text walls over 40 characters per page, or dense small text.
- More than two fonts, or any color outside the spec palette.
- Low-contrast pairs like gray-on-black or green-on-red.
- A different layout every page, or elements hugging edges / colliding with platform buttons.
- Flashing, shaking, 3D-page-turn transitions; warning colors on constantly.
- Shock imagery (skulls, diseased organs, horror faces) — strictly never in health content.

## When one topic fits two categories

Choose by what the viewer cares about most. E.g. "does rinsing chopsticks with boiling water sterilize them" is both a health myth and a life tip: busting the misconception → 温和辟谣 Gentle Fact-check; teaching the how → 明快图文 Bright Cards.

## Two constraints for scam content

- Describe the scheme, never the targets: explain the trick without naming any company or person as a scammer.
- Prefer official sources: police notices, regulators, consumer associations.
