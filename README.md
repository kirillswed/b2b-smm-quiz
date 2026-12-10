# B2B SMM Quiz

**Open the quiz: https://kirillswed.github.io/b2b-smm-quiz/**

246 multiple-choice questions for preparing for a B2B content and social media strategist interview, with a focus on B2B media in iGaming. The core is the metrics a social media strategist reports on LinkedIn, Telegram and X, with their formulas: reach and impressions, ER and ERR, virality, follower growth, CTR, cost metrics and share of voice. Around them: strategy and goals, the B2B audience and funnel, content planning, news hooks and events, community and reputation, founder personal branding, international audiences, the iGaming affiliate market, platform rules and compliance, and tools including AI.

| Topic | Questions |
|---|---|
| Core SMM metrics | 22 |
| Cost metrics and share of voice | 10 |
| LinkedIn analytics | 16 |
| LinkedIn formats and growth | 12 |
| Telegram channel metrics | 18 |
| Telegram formats and community | 10 |
| X metrics and formats | 14 |
| Instagram, Facebook, Medium, Reddit | 10 |
| Analytics, reports, hypotheses | 14 |
| SMM strategy and goals | 14 |
| B2B audience and funnel | 14 |
| Content planning and formats | 16 |
| News hooks, PR, events | 10 |
| Community and reputation | 12 |
| Founder personal branding | 8 |
| International audience and GEOs | 10 |
| iGaming and affiliate market | 16 |
| Platform rules and compliance | 12 |
| Tools and AI | 8 |

Pick the topics and difficulty you need. After each answer you see why the right answer is right and why the tempting wrong one is wrong.

The quiz is in English and Russian. It picks the language from your browser; switch with RU | EN in the top corner.

Platform rules and analytics definitions change. The questions were checked against official help pages and policies in December 2026; check the current rules before relying on them at work.

## Where your progress is stored

Only in your browser, in `localStorage` (key `b2b-smm-quiz-v1`). Nothing is sent to a server. Each device and each browser keeps its own progress. Clearing site data or using a private window erases it.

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
- A new topic also needs its id in `TOPICS` in `build.py` and its Russian and English names in both `T` maps in `src/template.html`; the order of the `T` map is the order of the topics on the page.

After editing, rebuild the page:

```
python build.py --write
```

The script checks every question (including that both languages are filled in) and rewrites `index.html`, which GitHub Pages serves.
