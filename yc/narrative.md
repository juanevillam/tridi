# The Tridi story

The answers in [`application.md`](application.md), the video and the interview come from here. Whatever is marked **(weak)** is where a YC partner will push.

## In one sentence

- **Spanish:** Convertimos un video común en data y cerebros entrenados para robots humanoides.
- **English (≤ 50 characters, for the form):**
  - `Turning everyday video into robot training data` (47)
  - `Training data for humanoid robots, from video` (45)
  - `Teach humanoid robots any motion from a video` (45)

## Problem

LLMs were trained on the internet. Humanoid robots have no internet of motion. Today, teaching a humanoid a new motion requires motion capture in a studio (suits, cameras, people) or teleoperation (a person driving a real robot). Both are expensive, slow and do not scale.

And the video that does exist, millions of hours of people moving, is not useful to a robot as-is: different proportions, different weight, and what the person does is physically impossible for the robot. If it copies it, it falls.

## Solution

Tridi takes a phone video and delivers what a humanoid company needs to train:

1. **Capture:** finds the person, extracts their 3D skeleton and moves it onto the robot's body.
2. **Gym:** the robot practices that motion millions of times in real physics (MuJoCo), with pushes, rocks, slippery floor and wind, until it does it without falling.
3. **Policy:** we deliver the trained network (ONNX, it runs on the robot) and the physics-corrected motion, across many conditions.

**The video says what to do; the simulation teaches how.**

## Why now

- Humanoids already exist and are cheap: a Unitree G1 costs around USD 16,000 `TODO: verify current price`. There are hundreds of labs and companies with the same robot, and all of them need data.
- The money has arrived: Figure valued at USD 39,000 M, Physical Intelligence at USD 5,600 M, Skild AI at more than USD 14,000 M, Apptronik raised ~USD 935 M partly for data collection centers. [L.E.K., Oct 2026](https://www.lek.com/sites/default/files/2026-10/humanoid-robotics-assessing-where-value-may-accrue-in-physical-ai-ei.pdf)
- A lot is spent on data: according to Micro1's CEO, robotics companies spend more than USD 100 M a year on real-world data. [MIT Technology Review, Apr 2026](https://www.technologyreview.com/2026/04/01/1134863/humanoid-data-training-gig-economy-2026-breakthrough-technology/). Scale AI delivered more than 150,000 hours of physical data in 2025.
- The pieces matured in 2024-2026: 3D pose estimation from a single camera, fast simulators (MuJoCo on GPU and in WebAssembly) and papers showing it works (HumanPlus, VideoMimic, NVIDIA SONIC).

## Insight (weak: this is what needs the most work)

**Recommended positioning after studying YC 2026:** not "we sell data" (a crowded category: 8+ YC companies with operations and capital), but **the conversion layer**: any human video → **whole-body** motion that a legged humanoid can execute + the policy that does it. The others are focused on hands.

What we believe and others do not, as a draft:

> Robot companies don't need more raw human video; they need motion a robot can physically perform. The value is not in capturing the pose (that is a commodity) but in the physics step that turns an impossible human motion into a feasible robot motion, plus a policy that already does it. Nobody sells that as a service per motion, per robot.

Why it is weak today: we have not validated it with any customer. A partner will ask "who told you they need this?". The only way to strengthen it before November 2 is to talk to people who train humanoids ([`plan-to-deadline.md`](plan-to-deadline.md)).

Other insight lines to test in those conversations:

- **Latin America as a data factory:** recording people doing tasks costs USD 2.5-15 per hour and is already outsourced (Micro1 in Argentina, Keywords Studios in Mexico City, XDOF is looking for an operations lead for LatAm). A team in Venezuela with the full pipeline can produce physics-corrected data cheaper than anyone.
- **One policy per motion, not a giant model:** companies that are not NVIDIA or Figure cannot train a foundation model; they can buy individual skills that run on their robot.

## Customer

| Who | Why they would buy | Doubt |
| --- | --- | --- |
| Labs and universities with a G1 or H1 | They want demos and new skills without setting up motion capture | Small budget |
| Mid-size humanoid companies (not Figure or Tesla) | They need motion data for their robot and do not have a studio | Do they do it in-house? |
| Physical data companies (Scale, Micro1, Encord) | They could buy the pipeline or outsource the physics part | They can build it themselves |
| Entertainment: shows, robot fighting leagues, brands | Choreographies and motions from real people on a robot | Small market |

`TODO(team)`: pick **one** initial customer for the application. YC prefers one concrete customer over four possible ones.

## Business model (draft)

- **Per motion:** the customer uploads a video and receives the policy + the dataset. Price per trained policy.
- **Per data volume:** hours of physics-corrected motion, in the customer's format (LeRobot, etc.).
- **Platform:** subscription for teams that train often.

Size, simple calculation for the application: if robotics companies spend > USD 100 M a year on data today and that spend grows with the humanoid fleet (Morgan Stanley projects ~USD 5 trillion in humanoids by 2050, [source](https://humanoid.guide/?p=3205)), capturing part of the spend on motion data is a business worth hundreds of millions. **(weak: there is no verified price per hour of data.)**

## Competition

**What is new (Oct 27):** YC 2026 accepted a dozen robot data startups. Profiles and lessons in [`research/startups/robotics-and-physical-ai.md`](research/startups/robotics-and-physical-ai.md). The ones that matter most come first.

| Who | What they do | How we are different |
| --- | --- | --- |
| **Asimov (YC W26)** | "Real-world human movement data for humanoid robots": egocentric video + 3D pose, recorded by a network of people | **The most direct competitor.** They capture new video; we convert any video into motion the robot can execute (physics) + the policy. It could also be a customer |
| **Intelligence Factory (YC Spring 26)** | Gloves → human-to-robot retargeting → manipulation models | Same concept, for hands. We do the whole body |
| **Human Archive (YC W26)**, Hub, Datoric, Praxis, DeepReach (YC 2026) | They sell raw multimodal data for robots, with their own operations and hardware (Human Archive raised USD 8.2 M) | They sell capture; we sell conversion. They are possible customers of the pipeline |
| **Hemlock (YC F26)** | EMG wristband: says video alone is not enough because it is missing the force | Our physics infers consistent contacts and torques (inferred, not measured). Have the answer ready |
| GMR, NVIDIA GEM-X (open) | Video → G1 with one command, free | Raw retargeting with no physics: we have to show with numbers how much better ours turns out |
| G1 Moves (Mar 2026) | Open pipeline: single-camera video → G1 motions trained in MuJoCo | It is the most similar. It is an open research project, not a product or a service. **We have to study it in depth before the interview** |
| VideoMimic (2025) | Paper: video → real humanoid | Lab research; ours is a product in the browser |
| Ultimate Bots Studio | Video to robot | Uses a ready-made NVIDIA policy; we train one per video and deliver the policy + the data |
| NVIDIA SONIC / GR00T | Whole-body control foundation model (~700 h of mocap) | They are the model; we are the data and the skills it does not have. We can be a supplier |
| Scale AI, Micro1, Encord | Physical data collection (egocentric video, teleoperation) | They deliver raw video; we deliver motion the robot can do and the policy |
| Move.ai, DeepMotion, Rokoko | Phone motion capture for animation | They stop at the skeleton; there is no physics or robot |
| AMASS, LAFAN1 | Mocap datasets | Few motions; several cannot be used commercially |

The honest part: phone capture is already a commodity, and the video → robot pipeline exists in papers and open projects. The difference has to be in product, speed, data quality and having customers, not in the technique alone.

## Risks we should name ourselves

1. The robot does not yet walk by imitating the video.
2. No tests on a real robot (sim-to-real).
3. No customers or conversations.
4. The big players (NVIDIA, Figure) generate their own data.
5. We are in Venezuela, far from the customers and the hardware.
