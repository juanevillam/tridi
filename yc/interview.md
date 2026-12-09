# The interview

If they invite us: **10 minutes by video** with two or three partners, in November or December. They ask fast and cut you off. What they measure: whether we understand the problem better than anyone, whether we are clear, whether we build fast, and whether we are honest.

## Rules

- **1-2 sentence answers.** If they want more, they ask. Long answers eat the questions that help us.
- **One person answers each question.** The CEO takes the business ones; Pastor or Juan the technical ones. Nobody interrupts or corrects anyone else live.
- **"We don't know yet" is fine.** Making up a number costs the interview.
- Rehearse with `/simulacro` (a skill from the private `platanus-ideas` repo) and with outside people who ask hard questions.

## The ones they will surely ask

| Question | Short answer (draft) |
| --- | --- |
| What do you do? | We turn ordinary video of a person into training data and trained policies for humanoid robots. |
| Who is the customer? Who have you talked to? | **(weak)** TODO: names from this week's conversations. Without that: "Robotics labs and humanoid companies that own robots like the Unitree G1. We've started talking to X." |
| Why will they pay? | Getting a new motion onto a humanoid today means a mocap studio or teleoperation: weeks and thousands of dollars per motion. We do it from a phone video. TODO: validate the real cost with a customer. |
| Does it work? | The full pipeline works and it's live. The standing policy recovers from most 250 N pushes. Walking by imitation doesn't work yet: it follows 3.5 s of an 11.8 s clip. |
| Has it run on a real robot? | No. That's the next step. We export to ONNX, the format a robot runs, but we haven't modeled motor delay and sensor noise, which is what changes on hardware. |
| What's yours, if it's all MuJoCo, MediaPipe and PyTorch? | The pieces are standard; the pipeline is ours: picking and tracking one person in a crowd, recovering where they walk (MediaPipe doesn't give that), retargeting to the G1, the imitation reward, and making the browser and Python give identical results. |
| Why you? | We built the whole thing in 36 hours, from zero, and shipped it live. TODO: one fact about each founder. |
| Competitors? | Research pipelines like G1 Moves and VideoMimic, data vendors like Scale and Micro1, and NVIDIA's own models. Research projects aren't products; data vendors sell raw video; NVIDIA can be a customer of motion data. |
| How are you different from Asimov? (YC W26) | They capture new egocentric video with a network of people and sell human motion. We take any existing video and output whole-body motion a specific humanoid can physically execute, plus the policy that does it. Their data could be our input. |
| Why not GMR or GEM-X, which are free? | They retarget poses without physics: feet slide, legs go through the floor, the robot falls. TODO: our benchmark numbers (foot skating, % of clip tracked without falling, cost per clip). |
| Video has no force. (Hemlock's thesis) | True: we don't measure force. The simulation infers contacts and torques consistent with the robot's body and discards motions it can't do. Measured force would make our data better, and we could take it as an input. |
| Why won't NVIDIA or Figure do this themselves? | They will, for their own robots. The hundreds of teams that buy a G1 can't. We're their data team. |
| How big can this be? | Robot companies already spend over $100M a year on real-world data, and it grows with every humanoid deployed. TODO: bottom-up calculation. |
| What's the hardest part? | Sim-to-real, and getting long motions like walking to work by imitation. |
| What will you do in the next 3 months? | TODO: 1) walking by imitation end to end, 2) one real G1 running our policy, 3) N paying pilot customers. |
| Are you all full-time? | TODO: each person's real answer. |
| Why YC / why move to SF? | Our customers and the hardware are there. |
| Where does the data come from? Do you own it? | Hackathon tests used YouTube videos. To sell, we record our own or licensed video; recording people in Latin America is cheap and already outsourced. |
| How much does a policy cost to make? | 30-70 minutes of laptop CPU today. On a cloud GPU, minutes. TODO: measure it. |

## The hard ones (from [`technical-context.md`](technical-context.md) and the hackathon grilling)

- **"The standing policy doesn't use the video at all."** True: it learned to stand from a reward, not a clip. But it's the base: a robot that can't balance can't imitate anything. First it learns not to fall, then to move like the person.
- **"AMASS is free, clean mocap."** It has few motions, and several datasets (LAFAN1, EgoDex) can't be used commercially. Video has every motion in the world.
- **"This is a hackathon project."** Yes, three days old. What matters is how fast we went, and what we do this week. TODO: what we have done since the hack.
- **"You have another company (Sálvalo / Tripealo)."** TODO: honest answer about commitment ([`other-ideas.md`](other-ideas.md)).

## YC interview questions to practice

The classic list of YC interview questions is in [`resources.md`](resources.md). Practice all of them out loud, timed, with someone who cuts you off at 20 seconds.
