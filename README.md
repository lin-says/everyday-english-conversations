# Everyday English Conversations

**1,482 short real-life English conversations, 11,849 lines, each translated into 7 languages. Three levels, six topics, with 5,928 key phrases explained. Free to use under CC BY 4.0.**

[简体中文](README_zh.md) · [Practise any scene out loud on linsays.com ↗](https://linsays.com/?utm_source=github&utm_medium=dataset)

Ordering coffee, checking in at the airport, small talk with a neighbour, a bad connection in a video interview: the moments English learners actually meet. Every conversation was written for [Lin Says](https://linsays.com/?utm_source=github&utm_medium=dataset), where each one is an animated scene you can watch, shadow line by line and have your pronunciation checked word by word. This repository is the text, as open data.

| | |
|---|---|
| Conversations | **1,482** (beginner 490 · intermediate 502 · advanced 490) |
| Lines | **11,849**, speaker-tagged, in English + 简体中文, 繁體中文, Español, Português, Tiếng Việt, 日本語, Bahasa Indonesia |
| Key phrases | **5,928**, each with a translation, when to use it, and a tip |
| Topics | daily life 418 · travel 324 · work 240 · food 222 · social 215 · China 63 |
| Anki decks | key phrases, one deck per language, by level and topic |
| Bonus (Chinese) | 138 stories that teach 5,791 CET-4, CET-6 and 考研 words in context ([details](README_zh.md#四六级考研情景带背)) |

## A sample

From `ordering-coffee-beginner`:

| speaker | en | zh | es |
|---|---|---|---|
| Lin | I'd like a small coffee, please. | 我想要一杯小杯咖啡，谢谢。 | Me gustaría un café pequeño, por favor. |
| Other | Sure. Do you want milk or sugar? | 好的。你要牛奶还是糖？ | Claro. ¿Lo quieres con leche o azúcar? |
| Lin | Milk, please, and one sugar. | 牛奶，谢谢，再加一份糖。 | Con leche, por favor, y un azúcar. |

Key phrase: **I'd like a small coffee, please.** *Polite way to order a drink.* Tip: common for orders; polite and natural.
Practise it: [linsays.com/scenes/ordering-coffee-beginner](https://linsays.com/scenes/ordering-coffee-beginner?utm_source=github&utm_medium=dataset)

## What's inside

```
data/
  scenes.jsonl       one conversation per line (all fields below)
  lines.csv          one line per row: scene_id, level, topic, n, speaker, en, zh, zh-Hant, es, pt, vi, ja, id
  key_phrases.csv    one key phrase per row, with its meaning in each language and the scene's page
  stats.json         the counts above
decks/
  everyday-english-key-phrases.<lang>.apkg   Anki: English phrase → meaning in <lang>
  cet-kaoyan-words.zh.apkg                   Anki: CET-4 / CET-6 / 考研 words (Chinese)
exam-stories/
  cet4.jsonl · cet6.jsonl · kaoyan.jsonl     Chinese stories with the exam words in English
  words.csv                                  the 5,791 words: IPA, meaning, example phrase, dictionary senses
```

One record in `data/scenes.jsonl`:

```json
{
  "id": "ordering-coffee-beginner",
  "title": { "en": "Ordering coffee", "zh": "点咖啡", "es": "…", "pt": "…", "vi": "…", "ja": "…", "id": "…", "zh-Hant": "…" },
  "level": "beginner",
  "topic": "food",
  "lines": [ { "speaker": "Lin", "en": "I'd like a small coffee, please.", "zh": "…", "zh-Hant": "…", "es": "…", "pt": "…", "vi": "…", "ja": "…", "id": "…" } ],
  "key_phrases": [ { "en": "I'd like a small coffee, please.", "label": { "en": "I'd like", "…": "…" }, "meaning": { "en": "Polite way to order a drink", "zh": "…" }, "tip": { "en": "…" } } ],
  "url": "https://linsays.com/scenes/ordering-coffee-beginner"
}
```

`meaning.en` says when to use the phrase; in the other languages `meaning` is its translation. `speaker` is `Lin` (the learner's side) or `Other`. Many situations come in all three levels (`…-beginner`, `…`, `…-advanced`), so the same moment can be practised at a harder level.

## Use it

**Anki.** Download a deck from `decks/` and open it (File → Import). Re-importing a newer version updates your cards instead of duplicating them.

**Quizlet / spreadsheets.** Open `data/key_phrases.csv`; copy the `en` column and the `meaning_<lang>` column into Quizlet's import box.

**Python.**

```python
import pandas as pd
lines = pd.read_csv("data/lines.csv")
travel_beginner = lines[(lines.topic == "travel") & (lines.level == "beginner")]
print(travel_beginner[["en", "es"]].head())
```

**Say them out loud.** Reading isn't speaking. Every scene has a page on [linsays.com](https://linsays.com/?utm_source=github&utm_medium=dataset) (the `url` field) where you can watch it, shadow each line and see which words to fix. It's free, and it works in the browser.

## How it was made

The conversations, translations and phrase notes were written with AI and checked automatically for structure and consistency; the scenes are in daily use by learners on linsays.com, who can flag a bad translation. They have **not** all been reviewed by hand. If something is wrong or unnatural, please [open an issue](../../issues/new?template=correction.md) with the scene id; fixes go into the next release. The exam stories' dictionary senses and IPA come from [ECDICT](https://github.com/skywind3000/ECDICT) (MIT).

## License and attribution

The data is licensed under [CC BY 4.0](LICENSE): you may use it for anything, including commercial work, as long as you give credit. Please credit it like this:

> Everyday English Conversations by Lin Says (https://linsays.com), CC BY 4.0

To cite it, see [CITATION.cff](CITATION.cff).

---

Made by [Lin Says](https://linsays.com/?utm_source=github&utm_medium=dataset) · [X @LinSayEn](https://x.com/LinSayEn) · [YouTube @lin-english-speak](https://www.youtube.com/@lin-english-speak). If it helps you, a ⭐ helps other learners find it.
