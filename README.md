# Growth Audit — MyGrowth

**Live:** https://bterzic123.github.io/mygrowth-flow-rebuild/
**Prototype on a phone:** https://bterzic123.github.io/mygrowth-flow-rebuild/?view=proto

MyGrowth asks every new install 23 questions, then shows the same paywall to all of them. This audit shows a first launch that hands each answer back, in MyGrowth's own design and at its published prices, across three new users: one from the anatomy ad, one from the history ad, one from App Store search.

## The five ideas

| # | Idea | Screen | Expected effect |
| - | ---- | ------ | --------------- |
| 1 | Name the subject they picked in the paywall headline | Paywall | CR +15–20% |
| 2 | Show their first lessons instead of an illustrative chart | Your plan | CR +10–20% |
| 3 | Make the loader read their answers back | Loader | CR +10–15% |
| 4 | Put your 4.5 stars and a real review next to the price | Paywall | CR +10–15% |
| 5 | Tie the free week to the plan it belongs to | Paywall | CR +3–8% |

The paywall's ✕ closes straight into the app. There is no second paywall.

## Grounding

Screens, copy and illustrations come from the MyGrowth iOS onboarding and paywall. The rating (4.5 from 2.7K ratings), the prices ($24.99 a month with a 7-day free trial, $69.99 a year) and the quoted review come from the US App Store listing, read on 18 December 2026. Lesson names come from the App Store screenshots and the Meta ads. Ad dates and counts come from the Meta Ad Library page for My Growth, read on 18 December 2026.

Impact ranges are Adapty's expected effect from teardowns and A/B tests across subscription apps, not measured lift for MyGrowth.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

Prepared by Adapty · [Book a demo](https://calendly.com/d/cty4-37z-zqj)
