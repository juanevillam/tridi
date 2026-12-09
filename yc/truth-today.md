# What is true today

Basis for everything we tell YC. If an answer claims something that is not here, we either add it with its proof or remove it. Cutoff: **October 27, 2026** (two days after the hackathon).

## Team

Founders today: **Pastor (CEO), Juan (CTO) and Ale (COO)**. César (CIO) applied to YC W27 as the fourth founder and left the team in November 2026. Do not say "four founders" in anything new; if YC asks, say that César left after we submitted and that `TODO(juan)`: what happened to his share of the equity.

## Works

| What | Number | Where to see it |
| --- | --- | --- |
| Video or camera → 3D skeleton of one person, even with more people in the frame | 33 points, 30 times per second | `data/README.md` |
| Skeleton → the 29 joints of the Unitree G1 (MuJoCo) | 3,2 cm median error on the walk | `physics/README.md` |
| Standing policy: stands up and withstands pushes | Most 250 N pushes; 60 M training steps | `training/README.md` |
| The policy runs in the browser | Network with ~70 thousand parameters, 265 KB, decides every 20 ms in < 1 ms (onnxruntime-web). Web and Python differ by at most 3e-8 | `training/policies/`, `web/` |
| Copies a person live from the camera | — | [tridi-alpha.vercel.app](https://tridi-alpha.vercel.app) |
| Upload a video and have it trained in a queue | Up to 30 s; only the motion is stored | `data/server.py` |
| Four test worlds | Flat, rocks, slippery, wind; random friction, mass, motors and pushes | `physics/worlds/` |
| The delivery: ONNX policy + dataset of rollouts in the 4 worlds | — | `training/rollout.py`, `training/deliver.py` |
| The network is shown in 3D while it trains | Snapshot every 2 s from the Mac | `training/netlive.py`, `web/src/netview.js` |

## Does not work yet (say it first)

| What | Today |
| --- | --- |
| **Walking by imitating the video** | Follows 3,5 s of an 11,8 s clip. Does not walk on its own |
| The standing policy does not use the video | It learns to stand from a reward, not from a clip |
| Real robot | Never tested on a physical G1. We do not model motor delay or sensor noise |
| Training in the 4 worlds | The walk was trained only on flat ground |
| Licensed data | The tests use YouTube videos: to sell we need our own or licensed videos |
| Infrastructure | The video server runs on Juan's Mac behind a Cloudflare tunnel |

## Users, customers, revenue

| What | Today |
| --- | --- |
| Users | The hackathon audience and judges tried the demo. `TODO(juan)`: is there analytics on Vercel? Count real visits and uploaded videos |
| Customers | None. **No conversation with a robot company yet** |
| Industrial design partner | ZAKA Systems (José González, almost 30 years as a Rockwell integrator, [`docs/zaka-meeting.md`](../docs/zaka-meeting.md)). Its clients include Polar and PDVSA, among Venezuela's largest factories (Juan, 2026-12-09). Not a paying customer |
| Revenue | USD 0 |
| Investment | None |
| Result at Platanus Hack 26 | `TODO(equipo)`: place in the 🧊 Three-Dimensional track and overall |

## Numbers worth getting before November 2

Each one changes an answer in the application. In order of impact:

1. **Conversations with potential customers** (labs with a G1, humanoid companies, anyone who buys motion data): how many, with whom, what they said, whether any would pay or try it. See [`plan-to-deadline.md`](plan-to-deadline.md).
2. **Walk:** how many seconds of the clip it follows after more training. "From 3,5 s to X s in one week" is measurable progress.
3. **Demo usage:** visits, uploaded videos, from which countries.
4. **Cost per policy:** today 30-70 min on an M2. Measure on a cloud GPU.
