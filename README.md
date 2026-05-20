# ensemble-poster-prompt

**群像绘卷** — 输入影视剧或文学作品名，自动生成群像海报提示词。

A Claude Code custom slash command that transforms any movie, TV series, or literary work into a professional, structured image-generation prompt for group portrait posters.

---

## Features

| 特性 | 说明 |
|------|------|
| 风格自动适配 | 武侠→水墨、科幻→赛博朋克、民国→Art Deco…… |
| 白描手法写人 | 忠于原作外貌与经典穿搭，只写"看得见"的东西 |
| 海报级构图 | 群像排列、层次关系、视觉重心一步到位 |
| 文字独立标注 | 标题与台词用双引号呈现，便于画面合成 |
| 审美兜底 | 明确画面精度、色彩、光影等品质约束 |

---

## Installation

Copy the skill file to your Claude Code commands directory:

```bash
# Create directory if it doesn't exist
mkdir -p ~/.claude/commands

# Copy the skill file
cp poster-prompt.md ~/.claude/commands/poster-prompt.md
```

Restart your Claude Code session. Done.

---

## Usage

```
/poster-prompt 琅琊榜
/poster-prompt Harry Potter
/poster-prompt 灌篮高手
/poster-prompt 三体·面壁者
/poster-prompt Game of Thrones
```

---

## Output Structure

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
【群像海报提示词】

■ 作品：{title}
■ 风格：{visual style}
■ 画幅：{aspect ratio}

━━━ 人物描述 ━━━

[人物1 - Character Name]
{sketch-style appearance description}

[人物2 - Character Name]
{sketch-style appearance description}

...

━━━ 构图设计 ━━━

{composition & layout}

━━━ 海报文字 ━━━

"{Title}"
"{Tagline / Quote}"

━━━ 审美要求 ━━━

{quality & aesthetic constraints}

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Example

Input: `/poster-prompt 琅琊榜`

Output (excerpt):

> **■ 风格：** 水墨写意与工笔重彩融合，留白大气，墨色浓淡间见权谋风骨
>
> **[人物1 - 梅长苏]**
> 面容清瘦，颧骨微突，眼窝略深，薄唇紧抿。肤色苍白近乎透明，长发束冠，鬓角贴面。身着素白宽袍大袖，外披月白色氅衣，腰间无饰。右手执白羽折扇，半遮下颌，身形单薄倚于凭几旁。
>
> **海报文字：**
> "琅琊榜"
> "麒麟才子，得之可得天下"

---

## Style Mapping

The skill auto-matches visual style based on the work's genre:

| Genre | Style |
|-------|-------|
| Wuxia (武侠) | Ink wash, splash ink, meticulous brushwork |
| Xianxia (仙侠) | Chinese illustration, blue-green landscape, ethereal mist |
| Modern Urban | Cinematic, high contrast, magazine cover |
| Period Drama (年代) | Vintage film grain, warm tones, retro poster |
| Sci-Fi | Cyberpunk, neon glow, metallic cold tone |
| Republic Era (民国) | Art Deco, calendar poster style, warm yellow |
| Campus/Youth | Japanese fresh style, soft light, bright tones |
| Thriller/Crime | Dark high-contrast, noir, cold blue, sharp shadows |
| Epic Fantasy | Oil painting texture, heavy brushstrokes, grand composition |
| War/Military | Smoke texture, cold grey, documentary feel |

---

## Design Principles

### Sketch-style Character Writing (白描)

Only describe what is **visible**: facial features, body type, clothing, posture. No metaphors, no synesthesia, no abstract modifiers.

### Faithful to Source

- TV/Film: based on the actor's on-screen appearance
- Novel: based on textual descriptions
- No arbitrary beautification or generalization

### Poster-grade Aesthetics

Every output includes explicit quality constraints: resolution, color harmony, lighting consistency, and things to avoid (distorted faces, malformed hands, cluttered composition).

---

## Compatibility

The output is a structured Chinese description, tool-agnostic. You can adapt it to:

- Midjourney
- Stable Diffusion / ComfyUI
- DALL-E
- 通义万相 / 即梦 / 可灵
- Any other image generation tool

---

## Requirements

- [Claude Code](https://claude.ai/claude-code) CLI or Desktop App

---

## License

MIT
