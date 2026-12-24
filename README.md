# FontShok Typography

Typography advice with FontShok fonts, inside Claude. Specialised in Hebrew and in projects that mix Hebrew and English.

## Install
In Claude Code:

```
/plugin marketplace add 6775060/fontshok-claude-plugin
/plugin install fontshok-typography@fontshok
```

In Claude (web and desktop): add the connector under Settings, Plugins, "Add custom connector" with the URL `https://fontshok-claude.fontshok-studio.workers.dev/mcp`, and upload the folder `skills/fontshok-typography` as a zip under Skills.

## What it does
- Asks what the project is for, then designs with you and shows the page live in professional Hebrew fonts, before and after.
- Understands your project and recommends two or three type directions, with reasons.
- Shows your own headline or paragraph live in the real font, inside the conversation. You can type in the preview and move weight, size and the font's special axes.
- Shows a whole page design in FontShok fonts, at desktop and phone width.
- Builds a type system (headings, body, buttons) with CSS.
- Points you to the right FontShok license when you are ready to use the font.

## What is inside
- A skill (`skills/fontshok-typography`): the typographic method, Hebrew typography rules, and a verified card for each font.
- A connector to the FontShok preview server, with four read-only tools: `fontshok_preview` (a headline or paragraph), `fontshok_page_preview` (a whole page, with a before-and-after line), `fontshok_font_info` (verified facts about each font) and `fontshok_prices` (current prices, read from fontshok.co.il).

## Try
- "אני בונה אתר למשרד רואי חשבון צעיר. איזה פונט מתאים?"
- "תראה לי את הכותרת 'ברוכים הבאים לסטודיו שלנו' בפונט דיסקברי, במשקל 700"
- "אני מעצב הזמנה לבר מצווה. תציע שני כיוונים ותראה אותם על השם יהונתן"
- "Build a type system for a bilingual Hebrew-English cosmetics shop"

## Licensing
The preview is for evaluation only. Using a font in a project requires a FontShok license: https://fontshok.co.il

## Privacy
The preview tools send the font id, the sample text or page, weight and size to the FontShok server so they can be shown. The server keeps no sample text, no pages and no personal data. No account is needed.

## Rights
© FontShok. The skill text and font cards are published for use with Claude. The fonts themselves are commercial products and are not part of this repository. Full terms: [LICENSE](LICENSE).
