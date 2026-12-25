# teardown_re

A small proof of concept for reverse-engineering products, content and funnels with an AI agent — from the outside, honestly.

We built this after reading Greg Isenberg's free textbook *How to Reverse Engineer Anything with AI Agents* (2027 edition). The 10 pages that started it are in [`basis/`](basis/), credited to the author. This repo is our working version of those ideas: one skill file, a folder structure, and real teardown examples with scores.

## The idea in one line

If people can see it, an agent can help work out how it was made. Features get copied. What keeps people is what they can't see: your audience, trust, data, rights, know-how and community.

## How it works

Two depths only:

1. **Look** — what anyone can see: screens, pricing, ads, emails, posts, reviews.
2. **Use** — how a product behaves while you use it as a real, paying customer.

We never open an app's own files. Most of what you want to know is at the first depth, in plain view.

Every teardown gets a folder:

```text
teardowns/<target>/
  target.md     who we are studying, and why
  evidence/     screenshots, emails, pages, transcripts
  findings.md   each finding labelled SEEN, INFERRED or UNKNOWN
  spec.md       what it does, in our own words
  ours.md       what we will build differently
```

Three rules, every run:

- Every finding names its source, so anyone can go back and check it.
- A guess is labelled as a guess. Agents fill gaps with confident answers; labels stop that.
- Nothing is carried across: no code, text, icons or design. Borrow the shape, never the script, clip, thumbnail or face.

The spec is the only thing that crosses from studying to building. A second, fresh session builds from the spec alone and never sees the original. That is the clean-room part.

## Guardrails

- Public view or paying-customer view only.
- Real name if signing up. No fake accounts.
- No scraping social platforms, no paywall or licence bypass, no hiding identity.
- Private files stay out of the evidence folder. Whatever the agent reads, the model sees.

## Scoring

Text feedback alone does not convey whether a teardown worked, so every run ends with a score out of 10. Five parts, two points each:

| Part | What earns the points |
|---|---|
| Evidence | Sources named, lanes covered |
| Labels | SEEN / INFERRED / UNKNOWN kept honest |
| Spec | Behaviour in our words, buildable |
| Ours | What we build differently, below-the-line rating |
| Usefulness | A decision changed or confirmed |

The weakest part is named, with what would raise it next run.

## Proof of concept: six teardowns, one morning

Built and tested on 25 December 2026. No installs, no API keys, no signups.

| Target | Type | Score | Headline finding |
|---|---|---:|---|
| [liquidate.fun](examples/liquidate-fun/) | Feature | 8.5/10 | No AI of its own — it sells your AI a dataset to interrogate. Edge unproven, by its own quoted probe. |
| Own system | Self | 7/10 | Visible features copyable in a month; memory, lived rules and logged outcomes are not. |
| [Variational funding display](examples/variational-funding/) | Feature | 9.5/10 | Per-interval percent only, dealer-quoted basis, 67% of markets pinned — a daily log already beats the display. |
| [Polymarket odds view](examples/polymarket-odds/) | Feature | 9.5/10 | Percent is consumer language, cents are trading language. Displayed precision is partly subsidised. |
| [Crypto Goodreads](examples/crypto-goodreads-content/) | Content | 9/10 | Curation as content: external artefact first, curator taste second, explanation almost never. |
| [Glassnode](examples/glassnode-funnel/) | Funnel | 9/10 | Free research → narrow paid tier → gate frustration → configurator. People love the data, hate the gates. |

Average: **8.9/10**. Skill evaluation: **9/10**. Fulfilment against the textbook: **8.5/10**.

Honest gaps: depth-2 customer use not yet run, clean-room build not yet tested, funnel email timeline not captured. Those three close the loop.

## Use it

Copy [`SKILL.md`](SKILL.md) into your agent's skills folder, or just paste it into a session and say:

> Teardown [target], [feature]. I want to learn [one sentence].

Five prompts are included in the skill: depth-one sweep, funnel timeline, content table, second room, and teardown of your own thing. One job each.

## Basis and credit

Method adapted from Greg Isenberg, *How to Reverse Engineer Anything with AI Agents*, a free textbook, 2027 edition — pages in [`basis/`](basis/). Examples Pawbook and GroomDesk in the book are made up; our examples are real public products studied from outside. Findings are our analysis, labelled by confidence, with sources.

## Licence

MIT for the skill, examples and this README. The basis images remain the original author's work, included for attribution and study.
