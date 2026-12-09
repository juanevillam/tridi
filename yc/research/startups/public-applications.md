# The applications that were made public

Very few startups publish their application: **362 in all of YC's history** (15 of the 801 from 2026). They are the only way to see how the accepted founders presented themselves. Full list in [`public-applications-list.md`](public-applications-list.md); open each one's YC page to see them.

Reviewed on October 27, 2026:

- **Videos:** **all 65 public videos from 2022 to 2026** were transcribed with whisper.cpp ([`videos.py`](videos.py)). We also looked at frames from a sample to see where and how they recorded. The videos and transcripts stay in `cache/videos/`, not versioned, because they belong to the founders.
- **Written answers:** we read the 62 applications with public answers. They almost always publish only three: the one-liner, "what are you going to build" and "how long have you been working on this".

## The founder video: how the accepted founders do it

### Numbers (65 videos, 2022-2026)

| What | Data |
| --- | --- |
| Length | **Median of 62 s**. 38 of 65 last one minute or less. Only 2 go over 90 s (the longest, 113 s) |
| Words | Median of ~185 words |
| Speed | **Median of 177 words per minute**: they talk fast, with no presentation pauses |
| Production | None has music, elaborate cuts or slides. They are phone or webcam shots |

### Where and how they record

1. **All the founders sitting together in front of the camera, in a single take.** This is the most common.
   - Neutral background: Moritz (W26).
   - Or their workplace, with the product behind them: Manifold (Summer 26) recorded vertically on a phone, in a warehouse with the robotic arm behind them. Starcloud (S24) points at the hardware they build in their WeWork.
2. **The product working on screen and the founders in a small window** (Polymath Robotics, S22). The tractor drives itself while they introduce themselves. **This is the ideal format for Tridi:** the G1 recovering from pushes while we talk.
3. Some are recorded by one founder alone, even when the team is bigger. It is better when everyone is there.

### The structure that repeats

Almost all follow the same order, and each part lasts 1-3 sentences:

1. **"Hi, I'm X" + one concrete credential for each founder.** Not the title; a fact:
   - "Starlink at SpaceX" (Starcloud)
   - "I founded Starsky Robotics, the first driverless truck on a public highway" (Polymath)
   - "lawyer for OpenAI and Google" (Moritz)
2. **How they met,** in one sentence: "best friends since the first year of college" (Manifold).
3. **Where the problem comes from:** almost always from their own experience.
   - The family recycling business: Revise Robotics.
   - The family warehouse: Manifold.
   - They saw it at their previous job: Manifold Freight at Convoy, Sherpa at Lindy.
4. **What they build,** in one simple sentence, sometimes with an analogy: "like AWS for space" (Starcloud), "what Mint did for personal finance" (Manifold Freight).
5. **Progress with numbers and time:**
   - "Since March" (Manifold).
   - "In 20 days: 22 users interviewed, #1 on Product Hunt, 1,300 users" (Mintlify).
   - "USD 73k in annual revenue in 4 weeks" (Moritz).
   - "55 facilities, USD 350k a year, 15 % monthly" (Ascenix).
   - Those with no revenue give the next concrete date: "first pilot in the first week of December" (Revise Robotics), "we launch the demonstrator in May" (Starcloud).
6. **Short closing:** "See you in San Francisco", "Please give us a reason to drop out of college" (Mintlify). No summary.

### What robotics and hardware startups with no customers yet do

Revise Robotics (W25), Polymath (S22), Starcloud (S24), Voxel Energy (W26) and Manifold (S26) got in **with no revenue**. What they show instead:

- A personal reason for the problem (family business).
- A strong technical background (Caltech, SpaceX, Starsky).
- **Something physical working or being built, in plain view.**
- **A date:** the next pilot or launch.

## The written answers

| Question | Median | Maximum | Pattern |
| --- | --- | --- | --- |
| What the company does in 50 characters | 6 words | 9 | Noun phrase. "X for Y" or "X of Y". E.g.: "Uber for Trucks in Turkey" (Kamion), "lipsync video to audio in any language in one-shot" (sync.) |
| What they are going to build | 76 words | 256 | 1) What it is, in the first sentence. 2) What it does today ("today we're focused on…"). 3) Concrete use cases. 4) Where it is going. No adjectives |
| How long and how much full-time | 23 words | 105 | Exact dates and **honesty about who is not full-time yet**. E.g.: sync. (W24) said one founder was finishing a PhD and would join in May |

**sync. (W24) is the closest reference to us:** models that modify people in video. Their answer cleanly separates "today" (lip dubbing) from "later" (the whole body), without promising the second as a fact. That is the tone ours must have about walking.

**Koywe (W23)** is Latin American: crypto infrastructure for the region. In their video the two founders say they are second-time founders and friends since childhood. But it is the longest video (113 s) and you can tell they improvised it. Lesson: **rehearse**.

## What we do with this (already applied to [`../../founder-video.md`](../../founder-video.md))

1. **60 seconds, all together, a single take**, in a place that says something: with the laptop showing the G1 or the simulation behind us. Even better, the Polymath format: the robot on screen and us in a small window.
2. **Each of us: name + one concrete fact** (not "I'm a developer").
3. **How we met** in one sentence.
4. **The problem told from our side**, not from a market report.
5. **Progress with time and numbers:** "in 36 hours", "3.2 cm of error", "withstands 250 N", and the next date.
6. **Talk fast and naturally** (~175 words per minute): practice until we are not reading.
7. **A one-line closing.**
