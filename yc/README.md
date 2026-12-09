# Tridi × Y Combinator

Everything about the YC application, in one place. This is our first time applying. Agreed plan: **Winter 2027 now**, and in 2027 apply to every batch (Spring, Summer, Fall, Winter 2028) until we get in.

> `juanevillam/tridi` is **public** for now (Juan's decision, Dec 8, 2026, while YC and Vercel X evaluate it), so this folder can be read. It never goes to the `Torpass/tridi` mirror that Vercel serves. Keep secrets out of it; after the answers the repo is split into a public one and a private one.

## Dates that matter (Winter 2027)

| What | When | Source |
| --- | --- | --- |
| On-time deadline | **Monday, November 2, 2026, 8:00 pm PT** (11:00 pm Caracas time) | [ycombinator.com/apply](https://www.ycombinator.com/apply) |
| Answer if we apply on time | before December 11, 2026 | same |
| Interviews | November and December, almost all by video, ~10 minutes | same |
| Batch | January to March 2027, in person in San Francisco, with a 3-day kickoff | same |
| Late application | it is read, but with no answer date | same |

The standard deal: **USD 500,000**: 125,000 for 7 % (post-money SAFE) + 375,000 on an uncapped SAFE with MFN. [ycombinator.com/deal](https://www.ycombinator.com/deal)

Before sending, open the real form: YC changes questions between batches. The ones in [`application.md`](application.md) are from the 2026 cycle, according to third-party sources.

> **Team today (Dec 9, 2026):** Pastor, Juan and Ale. César left the team in November, after W27 was sent. The W27 application was sent with four founders and stays that way; new applications (Vercel X onward) go with three. See [`applications/`](applications/README.md).

## Where to start

| File | What for |
| --- | --- |
| [`plan-to-deadline.md`](plan-to-deadline.md) | **What each person does from October 27 to November 2.** Start here |
| [`application.md`](application.md) | Every form question with the English draft, ready to paste and edit |
| [`founders.md`](founders.md) | Who applies, roles, time commitment, equity, and what is missing from each person |
| [`narrative.md`](narrative.md) | The story: problem, insight, why now, market, business model, competition |
| [`competitors.md`](competitors.md) | **Who does the same or something similar**, with direct links to their YC page, and what Tridi does in simple terms |
| [`truth-today.md`](truth-today.md) | What works, what does not, which numbers we can say. **Nothing is inflated** |
| [`founder-video.md`](founder-video.md) | Script for the 1-minute video with all the founders |
| [`demo.md`](demo.md) | Script for the product demo video |
| [`interview.md`](interview.md) | Prep for the 10-minute interview: likely questions and answers |
| [`legal-and-equity.md`](legal-and-equity.md) | Company, share split, ownership of the hackathon code, open questions |
| [`other-ideas.md`](other-ideas.md) | Sálvalo, Tripealo and the Platanus ideas: how to talk about them without looking unfocused |
| [`../docs/pitch/tridi-pitch.pdf`](../docs/pitch/tridi-pitch.pdf) | The pitch we presented (4 slides), the base for the video and the interview |
| [`research/startups/`](research/startups/README.md) | **Who got into YC** (2022-2026, 3,100+ startups): robotics and physical AI, Latin America, public applications and videos, and what to change in ours |
| [`research/voices/`](research/voices/README.md) | **Voices**: transcripts of leading people talking about robots (Elon on Optimus, …) and what applies to Tridi |
| [`resources.md`](resources.md) | Required YC reading and links |
| [`applications/`](applications/README.md) | What was sent in each application (YC W27, Vercel X), with the script of each video, the date and the result |

## Rules

1. **Everything sent to YC is written here first**, and saved as-is in `applications/<batch>/` on the day it is sent. That way the next application starts from the previous one and YC sees progress (they keep the previous ones and ask "what changed").
2. **Nothing is inflated.** YC reads thousands of applications and interviews with questions designed to find exactly the exaggeration. What does not work, we say. Base: [`truth-today.md`](truth-today.md).
3. **Clear, short English** in everything that goes into the form. No marketing adjectives. Sentences a partner understands on a quick read.
4. Anything marked `TODO(name)` must be filled in by that person: it is information only they know.

## Status

| Piece | Status |
| --- | --- |
| Company repo with all the hackathon code and its history (`juanevillam/tridi`, public for now) | Done (Oct 27) |
| Drafts of every answer | First version (Oct 27): needs team review and the TODOs |
| Decide who the founders are, the CEO and the split | Done for W27: four, Pastor CEO, 25 % each. Today there are three (César left) |
| Founder video | Done: [`applications/w27/video-script.md`](applications/w27/video-script.md) |
| Demo video | Pending |
| Conversations with possible customers | Pending: this is what improves the application the most this week |
| Account on [apply.ycombinator.com](https://apply.ycombinator.com) and each founder's profile | Pending |
| Sent | Nov 2, 2026 |

## About the code

The rest of the repo is Tridi as it was at the close of Platanus Hack 26 (151 commits from the team). The public hackathon repo (`platanus-hack/platanus-hack-26-ve-team-26`) stays as it is; this is where the product continues. The live demo, [tridi-alpha.vercel.app](https://tridi-alpha.vercel.app), still comes from the `Torpass/tridi` mirror, which copies the hackathon repo: moving the deploy to this repo is a separate decision (see [`legal-and-equity.md`](legal-and-equity.md#deploy)).
