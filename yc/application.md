# The application, question by question

English drafts ready to edit and paste into [apply.ycombinator.com](https://apply.ycombinator.com). The questions are from the 2026 cycle according to [Round Funded](https://www.roundfunded.com/en/blogs/how-to-apply-to-y-combinator-2026); **compare with the real form before pasting**, because YC changes them between batches.

How to write for YC (from their own advice, see [`resources.md`](resources.md)):

- Direct and concrete. The first sentence of each answer answers the question.
- Numbers instead of adjectives. "Follows 3.5 s of an 11.8 s clip" beats "promising results".
- No investor jargon ("disruptive", "revolutionary", "TAM").
- What does not work, we say. Partners reward clarity and punish exaggeration.

`TODO(x)` = information only that person knows. **(weak)** = answer to strengthen this week.

---

## Founders

### Who writes code, or does other technical work on your product? Was any of it done by a non-founder? Please explain.

> TODO(team): confirm who the founders are first (see founders.md).
>
> All of the product was built by the founders during Platanus Hack 26 in Caracas (Oct 23-25, 2026), 151 commits in 36 hours. Pastor built the physics: the Unitree G1 in MuJoCo, retargeting and the first standing policy. Juan built the video-to-skeleton pipeline, the training and imitation pipeline, the video server and most of the web app. César built the web experience: the simulation UI and the in-browser physics. Ale led strategy, product and the pitch. No non-founder wrote product code; the only other commits are the hackathon organizers' template.

### Are you looking for a cofounder?

> No.

### Founder profiles

Each founder fills in their profile in the form (education, work, "something impressive you've built or achieved", LinkedIn, GitHub). Drafts and what is missing in [`founders.md`](founders.md).

---

## Founder video

One minute, all the founders, simple camera. Script: [`founder-video.md`](founder-video.md).

---

## Company

### Company name

> Tridi

### Describe what your company does in 50 characters or less.

> Turning everyday video into robot training data

(47 characters. Alternatives in [`narrative.md`](narrative.md#in-one-sentence).)

### Company URL, if any

> TODO: our own domain? (tridi.ai / gettridi.com…). If there is none, use the demo.

### Please provide a link to the product, if any.

> https://tridi-alpha.vercel.app (push the robot with the space bar; move in front of your camera and it copies you; upload a video of a person).

TODO(juan): confirm that the video server on the Mac is on during the days YC might open it, or that the demo works without it (the physics part runs entirely in the browser).

### If you have a demo, attach it below.

1-3 minute video: [`demo.md`](demo.md).

### What is your company going to make? Please describe your product and what it does or will do.

> Tridi turns an ordinary phone video of a person into data and trained policies for humanoid robots.
>
> Humanoid robots have bodies but no data: there is no internet of motion to train on. Today, teaching a humanoid a new motion means a motion-capture studio or teleoperating a real robot. Meanwhile there are millions of hours of people moving on video, but a robot can't use them as-is: different proportions, different mass, and a human motion is often physically impossible for the robot. If it copies it, it falls.
>
> Tridi closes that gap in three steps:
> 1. Capture: we find one person in the video (even in a crowd), extract their 3D skeleton (33 points, 30 fps) and retarget it to the robot's 29 joints (Unitree G1, 3.2 cm median error).
> 2. Gym: the robot practices that motion millions of times in physics (MuJoCo) with reinforcement learning, while we push it and change the floor, friction, mass and motors, until it can do it without falling.
> 3. Policy: the customer gets the trained policy (a 265 KB ONNX network that runs on the robot at 50 Hz in under 1 ms) and the physics-corrected motion dataset across four worlds.
>
> The video says what to do; the simulation teaches how.
>
> Today: the full pipeline runs end to end and the demo runs in any browser. A standing policy recovers from most 250 N pushes. Walking by imitation is in progress: it follows 3.5 s of an 11.8 s clip. Next: full imitation, then testing on a real G1.

### Where do you live now, and where would the company be based after YC?

> TODO(team): each person's city. Draft: We live in Venezuela (Caracas and Barquisimeto). After YC we would base the company in San Francisco.

### Explain your decision regarding location.

> TODO(team): actually decide it, not just for the application. Draft: Our customers, the humanoid companies and robotics labs, and the hardware are in the US. We'd move to San Francisco to be next to them and to test on real robots. We would keep data collection in Latin America, where recording people doing tasks is already outsourced at a fraction of US cost.

---

## Progress

### How far along are you?

> We built a working end-to-end prototype in 36 hours at Platanus Hack 26 (Caracas, Oct 23-25, 2026) and are continuing it. Video or live camera → 3D skeleton → Unitree G1 in MuJoCo → reinforcement learning with randomized worlds → trained policy (ONNX) and dataset. It is live at tridi-alpha.vercel.app: the physics and the trained policy run in the browser.
>
> What works: video to robot motion (3.2 cm median error), a standing policy that recovers from most 250 N pushes (60M training steps), live copying of a person from the webcam, upload a video and train it in a queue, and export of the policy and the dataset.
> What doesn't yet: walking by imitation (follows 3.5 s of an 11.8 s clip), and we have not tested on a real robot.
>
> TODO: add the hackathon result and what we get done this week (customer conversations, seconds of walking).

### How long have each of you been working on this? How much of that has been full-time? Please explain.

> TODO(team): be exact. Draft: We started on Oct 23, 2026 at Platanus Hack 26 and worked full-time for its 36 hours. Since then, TODO hours per week each. Before the hackathon, Pastor and Juan prototyped webcam-to-robot motion for about two weeks (Pastor's "Sombra" MVP and our "Real Steel" prototype), which became Tridi.
>
> TODO: who still has other jobs or companies? (Sálvalo, Tripealo, jobs). Say it.

### What tech stack are you using, or planning to use, to build this product? Include AI models and AI coding tools you use.

> Physics: MuJoCo (Python for training, compiled to WebAssembly for the browser), Unitree G1 model from MuJoCo Menagerie. Training: PyTorch, PPO with 64 parallel environments, DeepMimic-style imitation rewards, domain randomization; export to ONNX, run with onnxruntime-web. Vision: YOLO11-pose + ByteTrack to track one person, MediaPipe Pose (heavy) for 3D landmarks, Savitzky-Golay and One Euro filtering. Retargeting: inverse kinematics on the G1 model. Web: vanilla JS + three.js, deployed on Vercel. Video server: Python/FastAPI TODO(juan): confirm. AI coding tools: Claude Code for most of the code, TODO others.

### Are people using your product?

> Not yet beyond the demo. Hackathon judges and attendees used it live. TODO: analytics numbers if they exist.

### Do you have revenue?

> No.

### If you are applying with the same idea as a previous batch, did anything change? / If you applied with a different idea, why did you pivot?

> First application. (Does not apply.)

### If you have already participated or committed to participate in an incubator, accelerator or pre-accelerator program, please tell us about it.

> TODO(team): did anyone take part in one with Sálvalo or Tripealo? Platanus Hack is a hackathon, not an accelerator, but it is worth mentioning if Platanus Ventures offered something.

---

## Idea

### Why did you pick this idea to work on? Do you have domain expertise in this area? How do you know people need what you're making?

> **(weak)** It has to be rewritten with what comes out of this week's conversations.
>
> We believe the next step after chatbots and agents is AI that moves things in the physical world, and its bottleneck is data: LLMs had the internet, robots have nothing comparable. Pastor had been building webcam-to-robot motion before the hackathon; we tried seven ideas in the weeks before Platanus Hack and this was the one where we could show a real result in 36 hours.
>
> Domain expertise: honestly, early. None of us has worked at a robotics company. In 36 hours we learned to train a humanoid policy that runs in a browser, which is the kind of speed we bring.
>
> How we know people need it: robot companies already spend over $100M a year on real-world data (Micro1's CEO, MIT Technology Review, Apr 2026); Scale AI delivered 150,000+ hours of physical-AI data in 2025; Apptronik raised ~$935M partly for data collection centers. TODO: what the customer conversations say (names, quotes).

### Who are your competitors? What do you understand about your business that they don't?

> TODO: rewrite with [`research/startups/robotics-and-physical-ai.md`](research/startups/robotics-and-physical-ai.md): name Asimov (YC W26) and Intelligence Factory (YC Spring 26) and position ourselves as the whole-body conversion layer.
>
> Closest: open research pipelines like G1 Moves and VideoMimic that turn single-camera video into humanoid motion; Ultimate Bots Studio, which maps video onto NVIDIA's pre-trained controller; data vendors like Scale AI and Micro1 that sell raw human video and teleoperation; and phone mocap tools (Move.ai, DeepMotion) that stop at the skeleton.
>
> What we understand: raw human video and pose capture are becoming a commodity; what's scarce is motion a specific robot can actually perform. The value is in the physics step that turns an impossible human motion into a feasible robot motion, plus a policy that already executes it. We sell that per motion and per robot, not a giant foundation model only NVIDIA or Figure can train. **(weak: validate with customers.)**

### How do or will you make money? How much could you make?

> We charge per trained skill (a policy + its physics-corrected dataset, for the customer's robot) and per volume of motion data. Robotics companies spend over $100M a year on real-world data today, and that spend grows with the number of humanoids deployed. TODO: a bottom-up calculation: N companies/labs × M skills per year × price. E.g.: 500 teams × 20 skills × $2,000 = $20M/yr just for skills, before data volume. Adjust with what customers say.

### If you had any other ideas you considered applying with, please list them.

> Sálvalo (TODO: one line, it already exists as a company), Tripealo (TODO), and from our hackathon prep: Freno (a safety firewall between an AI model and a robot's motors), Relevo (remote human operators in Latin America who take over a robot when it's stuck), and Campo (satellite crop alerts for farmers over WhatsApp).

How to talk about Sálvalo and Tripealo: [`other-ideas.md`](other-ideas.md).

---

## Equity

### Have you formed ANY legal entity yet?

> TODO(team): No for Tridi (draft). If Sálvalo or Tripealo have a company, make clear it is a different one.

### Have you taken any investment yet?

> No.

### Are you currently fundraising?

> No.

### Equity breakdown

The form asks for the split between founders. Decide it first: [`legal-and-equity.md`](legal-and-equity.md).

---

## Curious

### What convinced you to apply to Y Combinator? Did someone encourage you to apply? Have you been to any YC events?

> TODO(team). Be honest and concrete: who suggested it? Platanus or its mentors? Startup School? Name the person if someone from YC or a YC founder recommended us.

### How did you hear about Y Combinator?

> TODO(team).

---

## Batch preference

> Winter 2027. If the form offers "also consider the next batch", check it: we lose nothing.
