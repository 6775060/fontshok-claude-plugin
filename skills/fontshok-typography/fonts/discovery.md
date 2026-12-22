# Discovery · דיסקברי

Font card · version 1 · 21.12.2026 · verified against `Discovery_Fs-VF` (Version 2.001, September 2026).
Every fact under "Verified facts" was read from the font file or from the FontShok site data. Do not add to it from memory.

## Identity
- Name: Discovery (דיסקברי). Foundry: FontShok (פונטשוק). Designer: Shuki Dayan.
- One line (from the site): סנס גאומטרית כריזמטית לממשקים, אפליקציות ופרינט.
- Character (from the site): גאומטרית, נקייה, הייטקית, רב־שימושית.
- Font page: https://fontshok.co.il/font/discovery/
- Specimen PDF: https://fontshok.co.il/wp-content/uploads/2026/05/Specimen_Discovery-FS.pdf
- Preview id for the `fontshok_preview` tool: `discovery`

## Verified facts
- Variable font, one axis: weight (`wght`) 100 to 800. No italic, no width axis.
- Eight named weights: Thin 100 (דקיק), Extra-light 200 (קל מאוד), Light 300 (קל), Regular 400 (רגיל), Medium 500 (בינוני), Demi-bold 600 (דמוי מודגש), Bold 700 (מודגש), Black 800 (שחור).
- 1,427 glyphs, 762 Unicode characters.
- Hebrew: all 27 letters including final forms. Niqqud: yes (19 marks, with mark positioning). Cantillation marks (טעמי מקרא): no.
- Latin: Basic Latin, Latin-1 and Latin Extended-A (Western and Central European languages). No Cyrillic, Greek or Arabic.
- Figures and currency: lining figures by default, old-style figures (`onum`), tabular figures (`tnum`), slashed zero (`zero`). ₪ and € included.
- Proportions (1000 units per em): Latin x-height 518, cap height 604 at Regular. The Hebrew and the Latin were drawn as one family.
- Kerning: yes.

## OpenType features
| Tag | What it does |
|---|---|
| `dlig` | Discretionary ligatures: Hebrew pairs (אל, אש, לא, סט, סת, פג, פל, קט, קל, קת, ש"ח) and Latin (ff, fi, fl, ffi, ffl, ft, st, "NEW!", and `+` forms such as T+, M+) |
| `ss01` | Alternate letters and symbols: a, g, y, Q, 0, 1, א ג נ ע ק, and @ & % $ ₪ © ® |
| `ss02` | Social icons in place of @ & ₪ |
| `ss03` | Figures in a filled ball (negative) |
| `ss04` | Figures in an outlined ball |
| `ss05` | Thin symbols and arrows |
| `swsh` | Swashes on א and ט |
| `smcp`, `c2sc` | Small caps (Latin) |
| `onum`, `tnum`, `zero` | Old-style figures, tabular figures, slashed zero |

In CSS: `font-feature-settings: "ss03" 1;` or the matching `font-variant-*` property.

## Use
From the FontShok site: interfaces, apps and print. It is the interface font of fontshok.co.il itself, so it is proven in running Hebrew UI text at small sizes.

Works as one family for a whole project: headlines in 700 to 800, running text in 400, UI labels in 500, light display lines in 100 to 300.

Hebrew and Latin share the family, so a bilingual project does not need a second Latin font.

Not the right choice (typographic judgment, not a catalog fact): a project that needs a serif or traditional voice, a biblical text with cantillation, or text in Cyrillic, Greek or Arabic.

## Not in this card yet
- Recommended minimum sizes and pairings with other FontShok fonts: not specified by FontShok yet. Use typographic judgment and say that it is judgment.
- Prices: never state a price from memory. Send the user to the font page, which shows the current price.
