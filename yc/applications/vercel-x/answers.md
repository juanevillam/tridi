# Vercel X: submitted answers

Source: `vercel_x_answers_en.pdf`, the document Pastor copied the answers from into the form ([vercel.com/x/apply](https://vercel.com/x/apply), deadline Nov 29, 2026, 11:59 PM PT). Vercel does not let you see an application once it is sent, so this is what **was prepared for pasting**, not a capture of the form. The answers were adjusted to the final video ([`video-script.md`](video-script.md)).

The email and personal contact details are left out: the repo is public while we wait for an answer.

## 1. Contact

| Field | Answer |
| --- | --- |
| Name | Pastor Jimenez (applicant) |
| Company name | Tridi |
| X profile | Pastor's own X handle (not saved here on purpose: he knows it, and we add it if it is ever needed) |
| GitHub | https://github.com/Torpass |
| Other profile | https://tripealo.app |

## 2. Location

| Field | Answer |
| --- | --- |
| City / Country | Barquisimeto, Venezuela |
| Willing to stay in SF for the full program? | Yes |

## 3. Project

**What are you building?** (429/500)

> Tridi is a Physical AI engine that runs in the browser using MuJoCo and reinforcement learning. It turns ordinary human video into control policies for humanoid robots like the Unitree G1 and H1. The same engine also simulates physical robots from CAD and code to train small neural networks compiled to C, and uses multimodal AI to turn factory P&ID blueprints into ISA engineering docs, 3D simulations, and PLC code in seconds.

**Website:** https://trytridi.com

**What problem are you aiming to solve, and who is it for?** (458/500)

> Robotics teams and industrial integrators lack fast simulation-to-reality pipelines. Humanoid teams spend months on mocap and teleop because raw video ignores gravity, balance, and contact, while testing code on real hardware breaks machines. Meanwhile, factory automation integrators spend weeks turning plant P&ID blueprints into ISA specs, 3D simulations, and PLC code manually. Tridi gives both physics-verified control and engineering output in seconds.

## 4. Team

| Field | Answer |
| --- | --- |
| Working on this full-time? | **No** (Pastor did not mark full-time; confirmed by Juan, 2026-12-09) |
| Anyone besides you participating? | Yes |
| Participant 2 | Juan Villa (https://github.com/juanevillam) |
| Participant 3 | Jose Alejandro Hernandez Torres (LinkedIn `alehernandezt`) |
| All participants in SF in person? | Yes |

César does not appear as a participant: he was not going to travel.

**Why are you and your team uniquely positioned to solve this problem?** (469/500)

> We have built products together across hackathons and startups. Pastor built the agentic AI stack at the top Odoo partner in Venezuela, cutting dev cost by 73 percent in two months, and cofounded Tripealo. Juan built Crol ERP Movil from scratch for Mexico and cofounded Salvalo. Ale ran vendor events at 12 and founded my-commerce. Cesar digitized his family stores and built an earthquake aid tracker. In four weeks we took Tridi from a hackathon MVP to real hardware.

**One-minute video:** `https://youtu.be/UNLISTED_VIDEO_LINK` in the draft (upload `tridi-vercel-x-intro-subtitled.mp4` as unlisted). `TODO(pastor)`: the real link.

## 5. Funding

| Field | Answer |
| --- | --- |
| Stage | Prototype |
| Demo / repo | https://tridi-alpha.vercel.app (the linked code is `github.com/juanevillam/tridi`) |
| Raised venture or angel funding? | No |
| Raised for a previous company? | No |
| Accelerator that took equity? | No |

**What do you plan to validate by Demo Day?** (417/500)

> By Demo Day on March 2, we plan to validate two things. First, we want to convert our first Rockwell industrial design partner and at least two more automation integrators into paid pilots using Tridi on real factory P&ID blueprints. Second, we want to run our video-trained neural policies on real humanoid hardware like the Unitree G1 with robotics labs in the Bay Area, proving full simulation-to-reality transfer.

## 6. Final questions

**Why do you want to join Vercel X?** (483/500)

> We started Tridi to explore the frontier of Physical AI and hit its real bottlenecks firsthand. Building frontier tech from Venezuela, in the middle of a complex humanitarian crisis and severe resource limits, forced us to stay grounded and ship with whatever we had. Now we want to think as ambitiously and globally as possible. Vercel X puts us in San Francisco around world-class builders and real hardware so we can pressure-test our assumptions and build a truly global company.

**Is your project currently built on Vercel?** Yes

**Anything else?** (480/500)

> Tridi has four equal cofounders: Pastor, Juan, Ale, and Cesar. Pastor, Juan, and Ale will attend San Francisco in person while Cesar supports remotely. In four weeks since Platanus Hack in Caracas, we shipped live 3D demos at trytridi.com, humanoid balance and imitation policies in the browser, our first physical robot transfer compiled to 461 bytes of C running over two minutes with zero crashes on an Arduino, and a live P&ID to PLC pipeline with a 30-year Rockwell engineer.

**How did you hear about Vercel X?** **X (Twitter)** (confirmed by Juan, 2026-12-09).

## Review against what we know (Dec 9, 2026)

- **"four equal cofounders… Cesar supports remotely"**: it was true when sent. César is no longer a founder (see [`../README.md`](../README.md)). If Vercel asks, the honest answer is that the team is now three: Pastor, Juan and Ale, the same three participants that were listed.
- **"461 bytes of C"**: the 461 bytes are the **RAM** the policy uses on the Arduino (22 %), not the code size; Flash is 9.5 KB ([`docs/luigi-sim2real-case.md`](../../../docs/luigi-sim2real-case.md)). Say it correctly if it comes up in an interview.
- **"30-year Rockwell engineer"** and **"Venezuela's largest factories"** (video): José González, ZAKA, "almost 30 years" automating plants, Rockwell integrator ([`docs/zaka-meeting.md`](../../../docs/zaka-meeting.md)). "Venezuela's largest factories" is true: ZAKA Systems works with Polar and PDVSA, among the largest companies in Venezuela (confirmed by Juan, 2026-12-09).
- **"first design partner"**: with ZAKA there is one 2-hour meeting and work on their real DWG drawings; there is no contract or payment. Do not say "customer".
