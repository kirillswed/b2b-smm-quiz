# B2B SMM Quiz

**Open the quiz: https://kirillswed.github.io/b2b-smm-quiz/**

155 multiple-choice questions for preparing for a B2B content and social media strategist interview, with a focus on B2B media in iGaming and on LinkedIn, Telegram and X. The questions are grouped into six categories:

| Category | Questions | What it covers |
|---|---|---|
| Metrics | 38 | Formulas and how to read them: reach and frequency, ER and ERR (including TGStat's definitions), CPF and cost per retained subscriber, share of voice, UTM and attribution, small samples and seasonality |
| Ranking | 18 | How the LinkedIn and X feeds and Telegram search and recommendations rank content, and which signals help or hurt |
| Keywords and search | 18 | LinkedIn, X and Telegram search, channel and profile naming, hashtags, how t.me pages get indexed, AI search citations |
| Special techniques | 27 | Growth tactics that work and those that are banned: employee advocacy, comments, cross-promotion, Telegram ad buying and its checks, hypothesis testing |
| Text formats | 27 | Hooks, the inverted pyramid, PAS, carousels, newsletters, threads, Telegram post layout, adapting a text to each platform |
| Regulation and iGaming | 27 | Licences and affiliate deal models; gambling ad rules on LinkedIn, X, Meta, Telegram Ads and YouTube; Google policies on hosted casino pages and paid links; UK, Italian, Dutch, German and Russian advertising rules; GDPR |

Pick the topics and difficulty you need. After each answer you see why the right answer is right and why the tempting wrong one is wrong.

The quiz is in English and Russian. It picks the language from your browser; switch with RU | EN in the top corner.

Platform rules, ranking signals and analytics definitions change. The questions were checked against official help pages, engineering posts and open-source code in December 2026; practitioner data is labelled as such. Check the current rules before relying on them at work.

## Where your progress is stored

Only in your browser, in `localStorage` (key `b2b-smm-quiz-v2`). Nothing is sent to a server. Each device and each browser keeps its own progress. Clearing site data or using a private window erases it.

## Adding or fixing questions

Questions live in `src/questions/*.json`. One question looks like this:

```json
{
  "id": "metrics-01",
  "topic": "metrics",
  "level": 1,
  "q": "Вопрос по-русски",
  "q_en": "The question in English",
  "opts": ["А", "Б", "В", "Г"],
  "opts_en": ["A", "B", "C", "D"],
  "a": 1,
  "why": "Объяснение",
  "why_en": "Explanation",
  "en": "A one-line English summary"
}
```

- `a` is the index of the correct option (0–3). It applies to both `opts` and `opts_en`, so keep the options in the same order in both languages.
- `level` is 1 (basic), 2 (intermediate) or 3 (senior).
- `en` is a one-line English summary kept in the data; the site does not show it.
- `topic` is one of `metrics`, `ranking`, `keywords`, `methods`, `formats`, `igaming`. A new topic also needs its id in `TOPICS` in `build.py` and its Russian and English names in both `T` maps in `src/template.html`; the order of the `T` map is the order of the topics on the page.

After editing, rebuild the page:

```
python build.py --write
```

The script checks every question (including that both languages are filled in) and rewrites `index.html`, which GitHub Pages serves.
