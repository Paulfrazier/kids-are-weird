# Contributing a scenario to Kids are weird.

Thanks for helping sharpen this quiz. Scenarios live in one place and the bar is low.

## TL;DR

1. Fork on GitHub and open `index.html`.
2. Find the `#site-config` JSON block near the top (`<script type="application/json" id="site-config">`).
3. Inside `"scenarios": [ … ]`, copy the template below and fill it in.
4. Open a PR. Keep it to one or a few scenarios.

## Scenario template

```json
{
  "q": "The quote, verbatim, in quotation marks.",
  "correct": "kid",
  "why": {
    "kid": "Why it's the four-year-old — or why it isn't.",
    "guru": "Why it's the wellness influencer — or why it isn't.",
    "founder": "Why it's the startup founder — or why it isn't."
  }
}
```

Where each `why` entry is what you'd say if the reader picked that choice.

## The choices for this site

- `kid` — A 4-year-old
- `guru` — A wellness influencer
- `founder` — A startup founder

`correct` must be exactly one of those keys, and `why` must have an entry for **every**
key (no more, no fewer). The site validates this — a mismatched scenario won't render.

## Style

- Bias the bank toward the pedagogical point — most answers should be **kid**. The whole
  joke is that the four-year-old out-weirds the adults; the guru/founder answers are the
  narrow exceptions that keep you honest.
- Keep `q` to one sentence — a single quotable line. The best ones could plausibly come
  from any of the three.
- Keep each `why` punchy — one sentence, and **name the tell** for wrong answers (the word
  or move that gives the real source away).
- The quiz shuffles every session, so order doesn't matter.
- Copy is opinionated and concrete. No hedging, no filler.

More from [Fairpoint](https://fairpoint.website).
