# Competitors: quick links

The YC startups that do the same as Tridi or something similar, with direct links. The detail on each one (founders, funding, how they presented themselves) is in [`research/startups/robotics-and-physical-ai.md`](research/startups/robotics-and-physical-ai.md). Updated on October 27, 2026.

Batches: **W** = Winter, **X** = Spring, **S** = Summer, **F** = Fall; the number is the year (W26 = Winter 2026).

## What Tridi does, in simple terms

```
Video of a person     →  their 3D motion    →  that motion on the robot's body
(phone, any video         (skeleton,            (Unitree G1: 29 motors)
 that already exists)      33 points)                       │
                                                            ▼
                         What we deliver    ←  The robot practices in real physics
                         · the policy (a 265 KB network      until it does it without falling
                           that moves the motors)            (millions of tries, with
                         · the corrected motion              pushes, rocks, wind)
                           the robot can actually do
```

**The difference in one line:** the others **capture** data from people (with head cameras, gloves, sensors). We **convert** any video into motion a robot can really execute, and we also deliver the brain that executes it.

**What is ours and what is not** (to say it correctly in the application and the interview):

- **Ours:** finding and following one person in the video, moving their motion onto the robot (retargeting), the test worlds, reinforcement learning, imitation, the 3D render in the browser with three.js, and making everything run in the browser the same as in Python.
- **Not ours:** the physics engine is **MuJoCo**, the standard in robotics (open, from Google DeepMind). We compiled it to run in the browser, but we did not write it. Say it like this: "we use MuJoCo; ours is everything on top of it".

## They do the same, or almost

| Startup | Batch | What it does | How similar | Links |
| --- | --- | --- | --- | --- |
| **Asimov** | W26 | "Real-world human movement data for humanoid robots": people record first-person video; they deliver video + 3D body pose | **The closest.** Same customer and same promise. Difference: they capture new video and do not run it through physics or deliver a policy. It could be our customer. Checked on 2026-11-11: no news since October. Their home page still shows "Asimov Cleaning", where cleaners record more than 100 apartments per weekend, and they say they deliver "thousands of hours a day" to the labs | [YC](https://www.ycombinator.com/companies/asimov) · [Launch](https://www.ycombinator.com/launches/PeH-asimov-on-demand-human-intelligence-for-robots) · [site](https://tryasimov.ai/) |
| **Intelligence Factory** | X26 | Gloves that capture hands → **retargeting to the robot** → they sell the model that does it | **The same concept** (person → robot → policy), but with hands and gloves, not the whole body from video | [YC](https://www.ycombinator.com/companies/intelligence-factory) |
| **Human Archive** | W26 | "Physical AI data lab": datasets of video, sensors and human pose (focus on hands); USD 8.2 M raised | Same buyer and delivers human pose. Much larger scale; no physics or policy | [YC](https://www.ycombinator.com/companies/human-archive) · [TechCrunch](https://techcrunch.com/2026/05/26/human-archive-taps-into-indias-services-startups-to-collect-data-for-physical-ai/) |

## Similar: they sell data from people to train robots

They compete for the same budget, but they sell raw capture. All of them are **possible customers** of Tridi: they have mountains of video that we can convert.

| Startup | Batch | What it does | Links |
| --- | --- | --- | --- |
| Cortex AI | F25 | First-person video with hand and body pose + robot trajectories in real workplaces | [YC](https://www.ycombinator.com/companies/cortex-ai) · [site](https://cortexrobot.ai/) |
| Sensei | S24 | Cheap hardware to record human demonstrations + a network of operators ("Scale AI for robot data") | [YC](https://www.ycombinator.com/companies/sensei) · [site](https://senseirobotics.com) |
| Hub | X26 | Global network that records data on demand; they say they have seven-figure contracts | [YC](https://www.ycombinator.com/companies/hub) · [Launch](https://www.ycombinator.com/launches/Qoe-hub-real-world-training-data-for-frontier-ai-labs-and-robotics) |
| Datoric | S26 | Finds where the customer's model fails and collects the missing data | [YC](https://www.ycombinator.com/companies/datoric) · [site](https://www.datoric.com) |
| Praxis Robotics | S26 | Turns real businesses into data providers for robots | [YC](https://www.ycombinator.com/companies/praxis-robotics) |
| DeepReach | S26 | Gives capture kits to local partners so they can set up their own data business | [YC](https://www.ycombinator.com/companies/deepreach-inc) · [site](https://deepreach.ai) |
| Aktoria Robotics | S26 | Teleoperation: people (in India, Mexico and the US) drive robots remotely | [YC](https://www.ycombinator.com/companies/aktoria-robotics) |
| **Labelbox (Terra)** | Not YC (verified: no YC profile; USD 110 M Series D with SoftBank in 2022 and a "USD 100 M+" Series E in 2026) | Labelbox is a labeling platform. Its product **Terra** records egocentric and teleoperation demonstrations with 7 in-house rigs, using the Alignerr expert network and its lab in SF ("1PB+" by January 2026), and has a "diversity engine" that decides what is still missing to record. **It does no retargeting, physics or policies** ("embodiment-agnostic"). It sponsored Dwarkesh's podcast with Elon (Feb 2026). It is the big "capture" player: a possible channel or partner, because our robot-ready layer would sit on top of its corpus | [Terra](https://labelbox.com/products/terra/) · [Alignerr](https://alignerr.com) |

## They attack our weak point

| Startup | Batch | What it says | Links |
| --- | --- | --- | --- |
| Hemlock | F26 | "Video alone is not enough: it is missing the force". A wristband that measures it | [YC](https://www.ycombinator.com/companies/hemlock) · [site](https://hemlock.inc) |
| Axonnic | F26 | Sensor that captures the force and intent of the hands | [YC](https://www.ycombinator.com/companies/axonnic) |

Prepared answer: [`interview.md`](interview.md).

## They do another part of the chain (possible partners)

| Startup | Batch | What it does | Links |
| --- | --- | --- | --- |
| Fern | W26 | Says "reinforcement learning training environments for robotics companies" (unclear information) | [YC](https://www.ycombinator.com/companies/fern-bot) |
| One Robot | W26 | Simulates the world to evaluate and train robots | [YC](https://www.ycombinator.com/companies/one-robot) |
| Enact | S26 | Reinforcement learning in the real world: runs, detects failures, corrects | [YC](https://www.ycombinator.com/companies/enact) |
| Runtime.si | F26 | Evaluates robots in thousands of simulated worlds | [YC](https://www.ycombinator.com/companies/runtimesi) |
| Robocurve | S26 | Open evaluations for robots | [YC](https://www.ycombinator.com/companies/robocurve) |
| General Instinct | X26 | Makes models run on the robot's chip | [YC](https://www.ycombinator.com/companies/general-instinct) |
| Shotwell AI | X26 | Quality control and labels for robot data | [YC](https://www.ycombinator.com/companies/shotwellai) |

## Humanoid makers (possible customers)

| Startup | Batch | What it does | Links |
| --- | --- | --- | --- |
| K-Scale Labs | W24 | Open humanoids. **Listed as inactive** | [YC](https://www.ycombinator.com/companies/k-scale-labs) · [site](https://kscale.dev/) |
| Proception | W25 | Very precise humanoid hands | [YC](https://www.ycombinator.com/companies/proception-inc) · [site](https://proception.ai/) |
| Piggy Robotics | F25 | Home humanoid for the price of an iPhone | [YC](https://www.ycombinator.com/companies/piggy-robotics) · [site](https://piggyrobotics.com) |
| OS3 | S26 | Humanoid on wheels for under USD 10k | [YC](https://www.ycombinator.com/companies/os3) |
| Nori | S26 | USD 1,688 "humanoid" (arms on a mobile base) | [YC](https://www.ycombinator.com/companies/noril1) |

## Outside YC, free and open

What a partner will name with "why not use this?":

| Project | What it does | Link |
| --- | --- | --- |
| GMR (+ GVHMR) | Video → G1 motion in one command, no physics | [GitHub](https://github.com/apx103/gmr) |
| NVIDIA GEM-X | Pose from one camera → G1, commercial license | [GitHub](https://github.com/thinhlpg/GEM-X) |
| G1 Moves | 60 motions for the G1 with trained policies included | [site](https://exptech-g1-moves.static.hf.space/index.html) |
| VideoMimic | Paper: video → real humanoid | — |

## Keeping it up to date

With every new batch: `python3 yc/research/startups/update.py 2027`, search the batch for "humanoid", "motion", "robot data", "retarget", and add the new ones here.
