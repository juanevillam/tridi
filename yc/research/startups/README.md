# Startups that got into YC

The same thing we did with the Platanus Hack rivals, but with YC: who gets in, what they do, where they are from, how they presented themselves. It is not to copy ideas (every batch is different), but to understand what kind of team and story gets in, and to tell ours better.

What it covers (downloaded on October 27, 2026):

| Year | Batches | Startups | What for |
| --- | --- | --- | --- |
| **2026** | Winter, Spring, Summer, Fall | **801** | **The focus:** analysis, robotics profiles, Latin America |
| 2027 | Winter, Summer (the first ones published) | 7 | Filled in as YC publishes each batch |
| 2022-2025 | All | 2.335 | Compare and see where YC is heading |

It is updated with every new batch.

## Files

| File | What it has |
| --- | --- |
| [`analysis.md`](analysis.md) | **Start here.** What we learned from the 2026 startups: what gets in, who, and what it means for Tridi |
| [`robotics-and-physical-ai.md`](robotics-and-physical-ai.md) | Profile of every 2026 startup in robotics, physical AI, simulation and robot data: competitors, possible customers and mirrors of Tridi |
| [`latin-america.md`](latin-america.md) | 2026 startups with founders or headquarters in Latin America |
| [`public-applications.md`](public-applications.md) | Startups that published their application (answers and video): what patterns the answers and videos have |
| [`videos.py`](videos.py) | Downloads and transcribes the public application videos (whisper.cpp) |
| [`public-applications-list.md`](public-applications-list.md) | The full list, from all years (generated) |
| `2022-*.md` … `2027-*.md` | All the startups of each batch, in a table (generated) |

## How to update it

```bash
python3 yc/research/startups/update.py              # all batches of 2026 and 2027
python3 yc/research/startups/update.py "Spring 2027" # just one
python3 yc/research/startups/update.py 2024 2023     # all batches of those years
python3 yc/research/startups/update.py --publicas    # also, the public applications from all years
```

It takes about 7 minutes per thousand startups (it pauses between pages so it does not load the site). It uses only the Python standard library.

**Where the data comes from:** the public directory at [ycombinator.com/companies](https://www.ycombinator.com/companies) (its search index and each startup's page). Long texts (descriptions, application answers) stay in `cache/`, which is not versioned: they belong to YC and the founders. The tables keep data and the one-liner.

**What is not public:** the application video and answers are visible only if the startup decided to publish them (few do). The other applications, the rejections and the partners' notes are not public.

## When adding a new batch

1. Run `update.py` with the batch.
2. Check the new batch against [`robotics-and-physical-ai.md`](robotics-and-physical-ai.md) and [`latin-america.md`](latin-america.md), and add profiles.
3. Add what is new to [`analysis.md`](analysis.md), with the date.
