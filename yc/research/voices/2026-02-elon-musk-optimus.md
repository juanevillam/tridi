# Elon Musk on humanoids and Optimus: what is useful for Tridi

- **Source:** Dwarkesh Patel podcast, [Elon Musk – "In 36 months, the cheapest place to put AI will be space"](https://youtu.be/BYXbuik3dgA?t=4642), published on 2026-02-05. The robot block runs from **1:17:22 to 1:30:21**.
- **Raw transcript with timestamps:** [`2026-02-elon-musk-optimus-transcript.md`](2026-02-elon-musk-optimus-transcript.md). The quotes below come from there; if they need to be quoted in public, check them against the video.
- **Episode sponsor:** Labelbox ("robotics and RL data at scale", with its Alignerr network). See [`../../competitors.md`](../../competitors.md).
- Written on 2026-11-11 by Juan with Antigravity.

> [!IMPORTANT]
> This document interprets what Elon said. It is **not** evidence of what Tridi has today. Before using any sentence in the application or in the pitch, check [`../../truth-today.md`](../../truth-today.md).

## What he said, in 7 ideas

| # | Idea | Minute | Short quote |
| --- | --- | --- | --- |
| 1 | Humanoids have **only three hard problems**: real-world intelligence, the hand, and manufacturing at scale | 1:18:10 | *"there are really only three hard things for humanoid robots"* |
| 2 | The hand is harder than everything else combined; they had to design their own actuators because "there is no supply chain" | 1:18:30 – 1:19:07 | *"the hand is more difficult than everything else combined"* |
| 3 | The car's AI works for the robot: **video in, control out**. The Tesla turns 1.5 GB/s of video into 2 KB/s of control | 1:19:20 – 1:22:18 | *"photons in, controls out"* |
| 4 | **Dwarkesh points out the gap:** the car got millions of hours of human data for free because the cars were already on the street. The robot does not have that, and it also has many more degrees of freedom. Elon agrees | 1:22:42 – 1:23:19 | *"you're highlighting an important limitation"* |
| 5 | Tesla's answer is an **"Optimus Academy"**: 10,000 to 30,000 real robots doing *self-play*, plus a **physics-accurate "reality generator"** with millions of simulated robots. The real robots are used to **close the sim-to-real gap** | 1:23:25 – 1:24:30 | *"millions of simulated robots in the simulated world… close the sim to real gap"* |
| 6 | Two-layer architecture: **Grok plans** and assigns tasks, and the **motor policy** executes below | 1:24:52 | *"Grok would orchestrate the behavior of the Optimus robots"* |
| 7 | On Unitree: it sells for USD 6k-13k because it is "a small robot that is not intelligent". The first profitable uses are **simple, continuous, 24/7 tasks**. In a Gigafactory, a Gen 3 might do maybe 10-20 % of the work | 1:27:56 – 1:29:43 | *"any 24 by 7 operation"* |

## What it means for Tridi

### 1. The gap Dwarkesh pointed out is our market

Tesla solves the lack of data with **tens of thousands of its own robots plus its own simulator**. Almost nobody else can do that: not the labs, not the universities, not G1 owners. For them, two cheap data sources are left: **the human video that already exists** and **physics simulation**. Tridi combines exactly those two.

**Line for the pitch** (check against `truth-today.md` before using it):
> "Tesla closes the robot data gap with 30,000 robots and its own physics-accurate reality generator. Everyone else needs another way. Tridi turns existing human video into physics-checked robot motion and a trained policy."

### 2. "Photons in, controls out" already describes what we deliver

What Tridi delivers is the compression Elon describes, at a small scale: video → 3D skeleton → robot motion → a **small policy** (ONNX of a few hundred KB; Luigi's runs at 50 Hz on an Arduino UNO). It is a good frame to explain the product in one line without jargon.

### 3. Elon confirms it is worth closing sim-to-real with real robots

Elon says the real robots "close the sim-to-real gap" of the simulator. Our small version of that is the Luigi case: digital twin in MuJoCo → policy → real robot. **The step we are missing** is the return loop: using the real robot's telemetry to recalibrate the twin (friction, motor dead zone, sensor latency). It is logic and engine work, not UI. See "Next steps".

### 4. The hand: today it is our weak point

For Elon the hand is the hardest part. Our `PoseClip` uses the 33 MediaPipe Pose points, which do not include fingers, and the Menagerie G1 does not have dexterous hands. This matches what Hemlock and Axonnic say ("video is missing the force"). **Do not promise hands.** Adding hand landmarks (MediaPipe Hands, 21 points) to the `PoseClip` is a possible future extension of the contract.

### 5. "Cheap and not intelligent" Unitree is our customer, not a problem

Elon presents Unitree as cheap hardware that lacks intelligence. That is Tridi's position: **put the intelligence (data and policies) into catalog hardware**. Tesla designs everything from scratch ("nothing you can pick out of a catalog"); the rest of the market buys from catalogs, and that is where Pastor's hardware catalog points (`luigi_lab3`, `luigi_lab4`).

### 6. Stay in the lower layer

The architecture Elon describes (an LLM or VLM that plans on top and a motor policy below) makes it clear where we should be: **the motor layer**, which a third-party planner (Grok, Gemini, GPT) can call. Do not compete with the planners.

### 7. Verticals: repetitive, continuous tasks

The first thing that will pay off is **simple, continuous, 24/7 tasks in factories**. This supports Ale's industrial focus (factory cells, `luigi_lab4`). When choosing the next real cases, it is better to prioritize repetitive, measurable tasks over flashy demos.

### Watch out

- Dwarkesh reminds us that **going from a convincing demo to real use takes years** (self-driving took about 10). In the YC interview, do not exaggerate timelines.
- Tesla may become the closed standard. Our bet is the rest of the market (Unitree, labs, small robots).

## Next steps (logic and engine, not UI)

1. **Sim-to-real loop with Luigi:** record telemetry from the real robot (PWM commands, ultrasonic, timings) and tune the MuJoCo twin's parameters so the simulation reproduces what was measured (system identification). This is what Elon calls "closing the gap" and it does not depend on the UI.
2. **Measured domain randomization:** the ranges for friction, mass, latency and actuator failures in `training/` should come from those measurements and not from numbers picked by eye.
3. **Hands in the contract (exploratory):** evaluate MediaPipe Hands in `data/` and propose the optional field in [`docs/contract.md`](../../../docs/contract.md), as a separate contract commit.
4. **Pitch:** bring idea 1 into [`../../narrative.md`](../../narrative.md) once Ale validates it.
