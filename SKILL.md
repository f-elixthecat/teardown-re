# Reverse-engineer teardown

Guardrails, built 25 Dec 2026 from Greg Isenberg "How to Reverse Engineer Anything with AI Agents"  and first run liquidate.fun. 

## Set up
- Ask for target, one feature or funnel or content format, and one sentence on what the user wants to learn.
- Create `~/workspace/teardowns/<target>/` with `target.md`, `evidence/`, `findings.md`, `spec.md`, `ours.md`.
- Write the question and the three rules into `target.md` so every session reads them first.
- Ask the user for resources that aid the run: paid access they already hold, screenshots, links, references of good.

## Guardrails
- Use only what anyone can see in public or as a paying customer. Two depths: look, then use. Never open an app's own files.
- Sign up under the user.s real name only. Never make fake accounts or pretend to be someone else.
- Never scrape X, LinkedIn or Instagram. Never bypass a paywall or licence check. Never hide identity.
- Keep private files out of the evidence folder. The model sees whatever the agent reads.
- Carry nothing across: no code, text, icons or design. Borrow the shape, never the script, clip, thumbnail or face.

## Collect evidence
- Run independent evidence lanes in parallel: product pages, pricing or data-access pages, user-supplied evidence, reviews, help docs, changelog, job posts, ad libraries, Wayback for old pricing.
- Screenshot or save each source into `evidence/` as you go.
- When a supplied evidence link is JavaScript-rendered, read it in the live browser before citing it.
- Collect content outliers by hand or from links the user supplies. Transcribe with yt-dlp guardrails when needed.

## Findings
- Label every finding SEEN, INFERRED or UNKNOWN.
- Name the source for every finding so anyone can go back and check it.
- Treat UNKNOWN as useful: each one is a decision we get to make our own way.
- Report blocked or thin lanes by name with the reason. Never invent counts.

## Spec and ours
- Write `spec.md` as a plain description of behaviour in our own words, with no code in it. The spec is the only thing that crosses from studying to building.
- Write `ours.md`: what we will build differently, and rate the target below the line on Audience, Trust, Data, Rights, Know-how, Community.
- Build only on user greenlight, in a fresh session that reads `spec.md` and nothing else. Where the spec is unclear, stop and ask. Never open the original in the build session.

## Prompts, one job each
- Depth-one sweep: site, pricing, 200 recent reviews, what repeats, SEEN or INFERRED, link each finding.
- Funnel timeline: 30 days of saved emails and screenshots, day by day, mark first ask for money, list three gaps.
- Content table: 20 outlier transcripts, first line, promise, shape, turn, repeat questions, what more than half share, shape only.
- Second room: build from spec only, our codebase and design.
- Own-thing teardown: competitor view of our own thing, what could be copied in a month, what could not, six-row rating.

## Iterate
- Add to this skill every time a run gets something wrong, with user approval.
- Compare against open-source equivalents before widening scope. Audit before installing any tool for a teardown.

## Score every teardown
- End every teardown with a success score out of 10. Text feedback alone does not convey the result clearly .
- Score five parts, 2 points each: Evidence (sources named, lanes covered), Labels (SEEN/INFERRED/UNKNOWN honest, unknowns kept), Spec (behaviour in our words, buildable), Ours (what we build differently, below-line rating), Usefulness (decision changed or confirmed for the user).
- Show the five part-scores and total. Name the weakest part and what would raise it next run.
- Record the score at the end of findings.md.
