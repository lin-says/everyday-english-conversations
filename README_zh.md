# 生活英语对话数据集 Everyday English Conversations

**1,482 段真实生活场景的英语对话，11,849 句，每句都有 7 种语言对照；分三个难度、六个话题，附 5,928 个重点短语讲解。另有四六级、考研情景带背故事 138 篇（5,791 词）。CC BY 4.0，可免费使用。**

[English](README.md) · [Hugging Face](https://huggingface.co/datasets/lin-says/everyday-english-conversations) · [在 Lin学姐（linsays.com）开口练每一段 ↗](https://linsays.com/zh/?utm_source=github&utm_medium=dataset)

点咖啡、机场值机、和邻居寒暄、视频面试网卡……都是学英语的人真会碰上的场景。每段对话都是为 [Lin学姐](https://linsays.com/zh/?utm_source=github&utm_medium=dataset) 写的：在网站上，每一段是一个动画场景，可以看、逐句跟读，Lin 会逐词告诉你哪里发音要改。这个仓库放的是其中的文字，作为开放数据。

| | |
|---|---|
| 对话 | **1,482** 段（入门 490 · 进阶 502 · 高阶 490） |
| 句子 | **11,849** 句，标明说话人；英文 + 简体中文、繁體中文、Español、Português、Tiếng Việt、日本語、Bahasa Indonesia |
| 重点短语 | **5,928** 个，每个有翻译、什么时候用、小提示 |
| 话题 | 日常 418 · 出行 324 · 职场 240 · 餐饮 222 · 社交 215 · 带老外逛中国 63 |
| Anki 牌组 | 重点短语按语言各一套，按难度、话题分组；四六级考研词汇一套 |

## 示例

`ordering-coffee-beginner`（点咖啡 · 入门）：

| 说话人 | 英文 | 中文 |
|---|---|---|
| Lin | I'd like a small coffee, please. | 我想要一杯小杯咖啡，谢谢。 |
| 对方 | Sure. Do you want milk or sugar? | 好的。你要牛奶还是糖？ |
| Lin | Milk, please, and one sugar. | 牛奶，谢谢，再加一份糖。 |

重点短语：**I'd like a small coffee, please.** 我想要一杯小杯咖啡，谢谢。提示：点单常用，礼貌又自然。
开口练：[linsays.com/zh/scenes/ordering-coffee-beginner](https://linsays.com/zh/scenes/ordering-coffee-beginner?utm_source=github&utm_medium=dataset)

## 四六级考研情景带背

`exam-stories/` 里是 138 篇中文小故事（四级 86 篇、六级 44 篇、考研 8 篇），考试词以英文出现在中文句子里，靠情节记词，和 [linsays.com/zh/cet4](https://linsays.com/zh/cet4?utm_source=github&utm_medium=dataset) 上的「情景带背」是同一套。

- 段落里的词标成 `{{短语|单词|在这句里的意思}}`，例如 `{{was in a state|state|慌乱不安}}`
- 每个词另有词典式核心释义（state → 状态）、音标、ECDICT 的词典义项
- `exam-stories/words.csv`：5,791 个词一行一个，可以直接导入背词软件
- `decks/cet-kaoyan-words.zh.apkg`：Anki 牌组，按四级、六级、考研分组

## 文件

```
data/scenes.jsonl        一行一段对话（标题、难度、话题、逐句 8 语、重点短语、网页链接）
data/lines.csv           一句一行，Excel 直接打开
data/key_phrases.csv     一个短语一行，各语言释义 + 网页链接
decks/*.apkg             Anki 牌组
exam-stories/*.jsonl     四六级、考研故事
exam-stories/words.csv   四六级、考研词表
```

字段说明见 [英文 README](README.md#whats-inside)。

## 怎么用

- **Anki**：下载 `decks/` 里的牌组，文件 → 导入。以后导入新版本会更新原卡片，不会重复
- **Quizlet / Excel**：打开 `data/key_phrases.csv`，把 `en` 和 `meaning_zh` 两列粘进 Quizlet 的导入框
- **开口说**：读懂不等于会说。每段对话在 [linsays.com](https://linsays.com/zh/?utm_source=github&utm_medium=dataset) 都有对应页面（`url` 字段），可以看动画、逐句跟读、看哪些词要改，免费，浏览器里就能用

## 不同母语的英语发音错误

`data/pronunciation_by_native_language.json`：来自 82 个国家的学习者在 Lin学姐 开口读英语时真正读错的音，按母语统计（2026-12-01 更新）。`pct` = 这种母语里至少读错过一次这个音的人 ÷ 读过含这个音的词的人，`ex` 是语音识别听到的例子（如 `["three", "tree"]`），`early: true` 表示这种语言目前学习者还少。

| 母语 | 最常读错 |
|---|---|
| 阿拉伯语 | th 26% · 词尾 s 22% · 长短元音 9% |
| 西班牙语 | th 36% · 词尾 s 18% · 词尾辅音 15% |
| 法语 | 词尾 s 32% · th 29% · 长短元音 10% |
| 俄语 | th 27% · 词尾 s 19% · 词尾辅音 10% |
| 越南语 | 词尾 s 29% · th 27% · 词尾辅音 8% |
| 中文 | th 8% · 词尾 s 5% · 词尾辅音 2% |
| 德语（初步） | th 22% |
| 印尼语（初步） | th 38% |
| 日语（初步） | th 28% · 词尾 s 21% · l / r 15% |
| 葡萄牙语（初步） | th 16% · 长短元音 11% |

一种母语至少 10 人才列出，一个音至少 3 人读错才列出，例子至少 3 个不同的人读错过。语音识别对 p / b、元音音质这类混淆听出来的比实际少，数字是下限。不保存录音，不含任何个人层面的数据。方法和图表：[linsays.com/zh/research/pronunciation-mistakes-by-native-language](https://linsays.com/zh/research/pronunciation-mistakes-by-native-language?utm_source=github&utm_medium=dataset)。每月更新。

## 内容怎么来的

对话、翻译和短语讲解由 AI 辅助编写，并做了结构和一致性的自动检查；网站上每天有学习者在用，看到翻译不对可以一键反馈。**没有逐条人工审校**。发现错误或不自然的地方，请[提 Issue](../../issues/new?template=correction.md) 并写上场景 id，下一版修正。故事里的音标和词典义项来自 [ECDICT](https://github.com/skywind3000/ECDICT)（MIT）。

## 许可与署名

数据采用 [CC BY 4.0](LICENSE)：可以用于任何用途，包括商用，只要署名。请这样署名：

> Everyday English Conversations by Lin Says (https://linsays.com), CC BY 4.0

---

由 [Lin学姐 · Lin Says](https://linsays.com/zh/?utm_source=github&utm_medium=dataset) 制作。小红书搜「Lin学姐」。觉得有用的话，点个 ⭐ 让更多学英语的人看到。
