# splot.si GEO Visibility Dataset

Weekly brand-visibility data from [splot.si](https://splot.si): how often brands are mentioned in AI answers, across 21 panels (17 Chinese categories + 4 English-question panels), 240 brands, updated weekly.

More people ask AI before they buy. If AI doesn't mention you, you don't exist. This dataset tracks who gets mentioned.

## Files

- `splot-geo.csv` — 757 rows (as of 2026-12-14)
- `splot-geo.json` — same data with dataset metadata

## Schema

| Column | Meaning |
|---|---|
| `category_id` | Panel id (e.g. `coding`, `search-en`) |
| `category` | Panel name (Chinese) |
| `brand` | Brand name |
| `run_finished_at` | Sampling run finish time (UTC) |
| `samples` | Number of answers in the denominator |
| `mention_rate` | Share of answers mentioning the brand (0–1) |

## Methodology notes

- Mention rate counts only **open questions** (prompts that do not name a brand): `answers mentioning the brand / total answers`.
- Every row carries its sample count. Panels are small (typically 5–27 answers per run), so rates move in coarse steps — always cite the sample size alongside any rate.
- English panels (`chat-en`, `coding-en`, `search-en`, `visual-en`) use English questions; the rest use Chinese questions. Rates across languages/panels are not directly interchangeable.
- Live dashboard, weekly insights and per-brand cards: https://splot.si · https://splot.si/en · https://splot.si/weekly

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to use, including commercially, with attribution: "splot.si GEO 可见度监测" linking to https://splot.si/data.

Contact: hello@splot.si

---

## 中文说明

splot.si 中文品牌 AI 回答可见度开放数据集：21 个面板（17 个中文赛道 + 4 个英文问题面板）、240 个品牌、每周更新。

- 提及率只统计开放问题（题面不点名品牌），为「提到该品牌的回答数 / 回答总数」，每行附样本计数（`samples`）。
- 面板样本量小（每轮通常 5–27 个回答），引用任何提及率请同时标注样本数。
- 中英文面板问题不同，数字不可直接互换。
- 许可 CC BY 4.0，可自由使用（含商业），注明来源「splot.si GEO 可见度监测」并链接 https://splot.si/data 即可。
- 看板与每周解读：https://splot.si · https://splot.si/weekly
- 联系：hello@splot.si
