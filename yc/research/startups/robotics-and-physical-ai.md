# Robotics and physical AI at YC in 2026

**The most important finding of the whole research:** in 2026 YC accepted at least a dozen startups that sell **data or infrastructure to train robots**. This validates the market: YC is interested. But it is also a crowded category, and one of them, **Asimov (W26)**, presents itself almost exactly like us: *"Real-world human movement data for humanoid robots"*.

Researched on October 27, 2026 using their YC pages, Launch YC, websites and press. The traction metrics are self-reported in the launch posts, which are published during the batch: **they are not what they had when they applied**. The launch videos could not be watched (YouTube blocked the download): for the videos we only have the title and channel. Anything marked "unverified" comes from aggregators.

Of 801 startups in the four 2026 batches, **104** touch robotics, hardware or simulation (16 in W26, 20 in Spring, 39 in Summer, 29 in Fall): the category grows batch after batch. Full list at the end.

---

## A. The closest to Tridi

### Asimov (W26): the closest

- **What it does:** sells real human movement data (homes and businesses) to humanoid labs.
- **How it gets data:** people who record themselves with a phone on their head (egocentric video) and get paid for it (one article cites USD 5-30 per hour); recording kits for workers at partner businesses; and **its own cleaning company** in the Bay Area whose cleaners record while they work. They deliver egocentric video, **3D body pose**, depth, semantic labels and activity segmentation. **They do not mention retargeting to robots or physics correction.**
- **Traction:** they say their customers are the biggest robotics labs, without naming them. 5,000+ contributors according to one article (unverified).
- **Founders (3):** Lyem Ningthou (robotics research in defense, data pipelines for the US Air Force) and Anshul Verma (Scale AI, Amazon, data infrastructure). Roommates at Berkeley; they had already founded a startup together with six-figure revenue.
- **Funding:** not public. Bouken Capital says it invested alongside YC, Robinhood Ventures and angels from OpenAI, Anthropic, Figure and Scale (unverified).
- **How it presented itself:** Launch "On demand human intelligence for robots". It promises a GPT-3 moment for humanoids and asks for three things: labs that buy, partner businesses, and people who record.
- **For Tridi:** **direct competitor** in "human movement → humanoid". Also a **possible customer**: they have video and pose, but not physics or the robot's body.
- Sources: [YC](https://www.ycombinator.com/companies/asimov) · [Launch](https://www.ycombinator.com/launches/PeH-asimov-on-demand-human-intelligence-for-robots) · [website](https://tryasimov.ai/) · [StartupHub](https://www.startuphub.ai/ai-news/claudes-corner/2026/claudes-corner-asimov-yc-w2026) · [Bouken](https://boukencapital.substack.com/p/the-kinematics-of-intuition-bringing)

### Human Archive (W26)

- **What it does:** "Physical AI data lab": multimodal datasets (video, sensors, robots) for AI labs, with a catalog ready to buy.
- **How it gets data:** its own hardware (stereo, tactile gloves, body IMU, wrist cameras; hand and human pose reconstruction) and camera caps for gig workers in India (1,000+ devices, ~USD 1 per hour base pay according to TechCrunch). They say they can capture 8,000 h per day.
- **Traction:** unnamed labs. Controversy: the Indian government opened an investigation over consent and privacy; Urban Company and Pronto declined to partner.
- **Founders:** Raj Patel (left Berkeley), Rushil Agarwal (Berkeley, Coinbase), Shloke Patel (Stanford, robotics), Samay Maini. Friends for 20 years. Team of ~100.
- **Funding:** USD 8.2 M (Wing VC, NVP, YC and angels from OpenAI, Nvidia, Google, Meta), May 2026.
- **For Tridi:** competes for the same budget and shows the scale of the sector. Its focus is hands and manipulation.
- Sources: [YC](https://www.ycombinator.com/companies/human-archive) · [TechCrunch](https://techcrunch.com/2026/05/26/human-archive-taps-into-indias-services-startups-to-collect-data-for-physical-ai/) · [Pulse 2.0](https://pulse2.com/human-archive-8-2-million-raised-to-build-training-data-infrastructure-for-physical-ai/) · [OECD](https://oecd.ai/en/incidents/2026-05-26-a30b)

### Intelligence Factory (Spring 26): our mirror

- **What it does:** "Human Intelligence for Robots". **It sells models** for manipulation, not data.
- **How:** "data factories" with their own gloves (vision, motion, touch) and **retargeting of human motion to the robot** (from a five-finger hand to a gripper). They deploy in warehouses, supermarkets and data centers.
- **Founders (team of 10):** Yash Sinha (robotics at ETH Zurich, founder of Kaio Labs, simulation in F1) and Jalaj Shukla (UPenn GRASP; Dimensional, Blue Sky Robotics). They say they have been deploying robots for 5 years.
- **Funding:** pre-seed with YC and Comma Capital.
- **For Tridi:** **same concept** (human → retargeting → policy), but with hands and gloves. Proof that YC buys the "from the person to the robot" idea.
- Sources: [YC](https://www.ycombinator.com/companies/intelligence-factory) · [vcbacked](https://www.vcbacked.co/company/intelligence-factory)

### Hemlock (F26): the "video is not enough" objection

- **What it does:** EMG wristband that adds **force and contact** to egocentric video. Its thesis: video alone loses the force.
- **Traction, with numbers against a named model:** pi0.5 grasping eggs, 10 times more success with video + wristband than with video alone; Gemini screwing in a light bulb, 2.7 times better. Beta group.
- **Founder:** Julian Olschwang, **solo founder**. Left CMU, UCLA biomechatronics lab, 4 patents.
- **For Tridi:** attacks "video data" directly. We need to have the answer ready (see "What we change", point 3).
- Sources: [YC](https://www.ycombinator.com/companies/hemlock) · [website](https://hemlock.inc)

### Hub (Spring 26)

- Global network of people who record data on customer request, with verified provenance (they hire operators in Brazil, among other places). Egocentric and multimodal video.
- They say they went from five-figure contracts to a **seven-figure** one in weeks.
- Armin Kiani (CS and robotics) and Tim Sprecher. Founded in 2024, team of 60. Seed of ~USD 1.7 M led by SwissBorg.
- **For Tridi:** sells raw data. More a **customer or supplier** than a competitor.
- Sources: [YC](https://www.ycombinator.com/companies/hub) · [Launch](https://www.ycombinator.com/launches/Qoe-hub-real-world-training-data-for-frontier-ai-labs-and-robotics)

### Datoric (Summer 26)

- Takes the customer's model failures, turns them into hypotheses about which data is missing, collects that data and delivers it as "recipes". Invite-only apps, 300k+ contributors.
- "Almost seven figures" of revenue in 30 days (self-reported).
- Nikhil Reddy (UChicago) and Jeffrey Lin (head of data for NYU's robotics team). A striking origin: in 2023 they automated paid annotation tasks by bypassing quality control, earned six figures, and then reported the flaws.
- **For Tridi:** the "model failure → targeted data" pattern is a good way to sell.
- Sources: [YC](https://www.ycombinator.com/companies/datoric) · [website](https://www.datoric.com)

### Praxis Robotics (Summer 26)

- Turns real businesses into robot data vendors: egocentric video, stereo, IMU, gloves, 3D scans, with their own hardware (part of the team is in Shenzhen).
- They say they can reach ~60k workers in 150+ types of places, through conglomerates. No named customers.
- Rohan Seelamsetty, Dev Karpe, Tommy Li (Penn, Wharton): more of a business profile than a robotics one.
- **For Tridi:** video supplier or customer.
- Source: [YC](https://www.ycombinator.com/companies/praxis-robotics)

### DeepReach (Summer 26)

- Builds stereo capture devices and gives them to local partners who set up their own data business. "Several million" in signed contracts (self-reported); 475 devices, 100+ partners, 7 countries.
- Tim Li (founded HireIO and a network of ~70k annotators) and Chris Liu (PhD in vision, USC, Meta).
- **For Tridi:** supplier or customer.
- Sources: [YC](https://www.ycombinator.com/companies/deepreach-inc) · [website](https://deepreach.ai)

### Aktoria Robotics (Summer 26)

- "Human as API for robots": 24/7 teleoperation with operators in India, **Mexico** and the US, 40 ms of latency. Hook: every "autonomous" robot you saw this year had a person behind it.
- Two robotics graduate students at CMU (Jaskaran Singh Walia, Shreenabh Agrawal).
- **For Tridi:** another way to get demonstrations (teleoperation versus video). It is the **Relevo** idea (`platanus-ideas`) turned into a YC company.
- Source: [YC](https://www.ycombinator.com/companies/aktoria-robotics)

### Others in this layer

| Startup | What it does | For Tridi |
| --- | --- | --- |
| [Axonnic](https://www.ycombinator.com/companies/axonnic) (F26) | EMG that captures hand intent and force. Founders from Oxford | Complement |
| [Shotwell AI](https://www.ycombinator.com/companies/shotwellai) (Spring 26) | Quality control and annotation of robot data. Founders from Gradio (sold to Hugging Face), Sunday Robotics, Tesla | Partner |
| [StableBrowse](https://www.ycombinator.com/companies/stablebrowse) (Spring 26) | The one-liner says "data for physical AI" but the product is a browser for agents: likely pivot | Nothing |

---

## B. Simulation, reinforcement learning, evaluation and deployment

| Startup | What it does | Founders | Public traction | For Tridi |
| --- | --- | --- | --- | --- |
| [Fern](https://www.ycombinator.com/companies/fern-bot) (W26) | Says "RL environments for robotics companies", but its Launch is a different product: confusing | PhD Purdue, Meta LLaMA; Meta, Citadel | — | Competes in "RL on the customer's robot". Weak info |
| [One Robot](https://www.ycombinator.com/companies/one-robot) (W26) | World models to evaluate and train robots (textiles, boxes) | JPL, Google, McLaren; Tesla Dojo | — | Partner: evaluate policies |
| [Enact](https://www.ycombinator.com/companies/enact) (Summer 26) | Real-world RL: run, detect failures, demonstrate the recovery, retrain | Stanford IRIS (Chelsea Finn's lab), Meta | pi0.5 from 90/100 to 99/100 with 50 demonstrations | **Method mirror:** show before/after |
| [Robocurve](https://www.ycombinator.com/companies/robocurve) (Summer 26) | Evaluations for robots, open framework | Harvard, Rhodes Scholar, UK AISI. Solo founder | Open v1, one pilot | Partner: independent benchmark |
| [Runtime.si](https://www.ycombinator.com/companies/runtimesi) (F26) | Evaluation layer across thousands of simulated worlds | UPenn GRASP (3) | — | Partner or partial competitor |
| [General Instinct](https://www.ycombinator.com/companies/general-instinct) (Spring 26) | Compresses models to run on the robot's chip | Siemens; ex-DeepMind RL | Deployed pi0.7 with Physical Intelligence | Partner: our ONNX on the robot |
| [Avea Robotics](https://www.ycombinator.com/companies/avea-robotics) (Spring 26) | Teleoperation with VR | UIUC; NASA and DoD flight software | ~USD 18k monthly revenue, ~30 robots. YC marks it as **acquired** | Example of early revenue |
| [OS3](https://www.ycombinator.com/companies/os3) (Summer 26) | Humanoid on wheels for under USD 10k; model trained on ~150k h of video | UCSD, ServiceNow; USC, Coinbase | In hotels; presale with deposit | Weak customer: it has wheels |
| [Nori](https://www.ycombinator.com/companies/noril1) (Summer 26) | USD 1,688 "humanoid" (arms on a mobile base) | Columbia | USD 440k in sales in 6 weeks | Weak customer: it does not walk |
| [Standard Physics](https://www.ycombinator.com/companies/standard-physics) (W26) | Fluid simulation for buildings | — | — | Nothing |

---

## C. Watch out: the basics of our pipeline are already open

A partner will ask "why not use GMR + BeyondMimic?". Today these exist, for free:

- **GVHMR + GMR:** video → G1 in one command ([GMR](https://github.com/apx103/gmr)).
- **NVIDIA GEM-X:** pose from one camera → G1, Apache 2.0 commercial license ([repo](https://github.com/thinhlpg/GEM-X)).
- Paper "SAM 3D Body → G1" ([arXiv 2512.21573](https://arxiv.org/abs/2512.21573v1)).
- **G1 Moves** (March 2026): 60 clips for G1 **with trained policies included**, some from single-camera video ([website](https://exptech-g1-moves.static.hf.space/index.html)).

The technique alone is not a moat. What sets us apart has to be measured (point 4 below).

---

## What we learn

### Who really competes

- **Asimov** is the direct one: almost the same one-liner, and it delivers 3D pose. They capture **new video** with an operation of people recording; we turn **video that already exists** into motion **that the robot can do** (G1) plus a policy. They win on volume and operations; we are closer to something that runs on the robot.
- **Human Archive** overlaps on human pose, but goes for hands and has scale.
- **Intelligence Factory** is the same concept for hands.
- **Hub, Datoric, Praxis, DeepReach, Aktoria** compete for the labs' data budget, but they sell raw data or teleoperation.
- **The gap:** almost all of them target **manipulation with the hands**. Nobody on the list does **whole-body motion for legged humanoids** (walking, balance, gestures, sports). That is our place, even though today the paid demand is smaller than for manipulation.

### The pattern of the accepted startups

- **Founders:** they come from a top robotics lab (GRASP, CMU, Stanford, ETH, Berkeley), from data infrastructure (Scale AI, annotator networks), or they already built a startup with revenue. Teams of 2 to 4, almost all in San Francisco. There are solo founders (Hemlock, Robocurve).
- **Access that others do not have:** its own cleaning company (Asimov), workers in India (Human Archive), conglomerates (Praxis), partner network (DeepReach). The implicit question: "what do you have that someone else cannot get?".
- **Those without revenue show a measured improvement against a named model** (Hemlock: 10x on pi0.5; Enact: 90 → 99 out of 100).
- **The customer:** they all say "AI labs / humanoid companies" without names; it is a market with few buyers. The concrete part is the use case (eggs, light bulb, boxes), not the name.

### What we change in the application

1. **Do not present ourselves as data vendors.** That category already has 8+ YC companies with operations, hardware and capital. We are the **conversion layer**: any human video → whole-body motion the robot can execute + the policy that does it. "Movement data" is Asimov's phrase; ours is **"motion your robot can actually do"**.
2. **Explicit niche:** whole body of legged humanoids, starting with the G1. Say it is a choice: the others are on hands.
3. **Answer Hemlock before they ask:** video does not carry force, but our simulation produces trajectories with consistent contacts, torques and balance, and discards the impossible ones. Be honest: **forces inferred in simulation, not measured**.
4. **Answer "why not GMR or G1 Moves?" with numbers:** compare raw retargeting against Tridi on feet that slide, legs that go through the floor, percentage of the clip followed without falling, and time and cost per clip. The accepted startups without revenue win with before/after.
5. **Turn "it does not walk yet" into a plan with a date:** "3.5 s of 11.8 today; full clip by X". Even better: raise that number before November 2.
6. **User signal this week:** write to 10-20 G1 owners or labs (universities, people who post G1 demos on X and YouTube) and offer to convert their videos for free. Publish a sample dataset on Hugging Face. One or two named "yes, we would use it / pay for it" are worth more than any market size.
7. **B2B channel:** license the pipeline to Asimov, Praxis, DeepReach or Hub as post-processing of their video. It is a concrete sale that does not compete with their operation.
8. **Founders:** make clear who did the RL, the retargeting and the simulation. The 36 hours as proof of speed. Caracas as a cost and resilience advantage, with a move to SF.

### Who could be a customer or partner

- **Pipeline customers:** Asimov, Human Archive, Praxis, DeepReach, Hub, Datoric: they have mountains of human video and sell to humanoid labs; converting it into feasible motion raises its value.
- **Technical partners:** Shotwell (quality), Runtime.si, One Robot, Robocurve (evaluate our policies), General Instinct (our ONNX on the robot's chip), Hemlock and Axonnic (force in hands).
- **End customers:** the best ones are not on this list: Unitree G1/H1 labs and owners, and companies building legged humanoids.

---

## The 104 startups of 2026 that touch robotics, hardware or simulation

Filter: Robotics tag or a keyword (robot, humanoid, embodied, physical AI, motion, teleop, simulation, dexterity, actuator, world model) in the one-liner. Some are false positives (market simulation, for example); they are kept so none is lost.

| Startup | Batch | What it does | Where |
| --- | --- | --- | --- |
| [Asimov](https://www.ycombinator.com/companies/asimov) | Winter 2026 | Real-world human movement data for humanoid robots | San Francisco, CA, USA; Remote |
| [Brumby](https://www.ycombinator.com/companies/brumby) | Winter 2026 | Robot Cowboys that Herd Cattle with AI Drones | Sydney, NSW, Australia |
| [Fern](https://www.ycombinator.com/companies/fern-bot) | Winter 2026 | RL environments for robotics companies | — |
| [General Astronautics](https://www.ycombinator.com/companies/generalastro) | Winter 2026 | Superintelligent space Robots | San Francisco, CA, USA |
| [Hlabs](https://www.ycombinator.com/companies/hlabs) | Winter 2026 | US-Made Parts for Robots | Austin, TX, USA |
| [Human Archive](https://www.ycombinator.com/companies/human-archive) | Winter 2026 | Physical AI data lab | San Francisco, CA, USA |
| [Kyten Technologies](https://www.ycombinator.com/companies/kyten-technologies) | Winter 2026 | Custom Aerospace-Grade Battery Packs | Seattle, WA, USA |
| [OctaPulse](https://www.ycombinator.com/companies/octapulse) | Winter 2026 | OctaPulse builds computer vision and robotics for fish farms and… | Frisco, TX, USA |
| [One Robot](https://www.ycombinator.com/companies/one-robot) | Winter 2026 | World models for robot evals and training. | San Francisco, CA, USA |
| [Origami Robotics](https://www.ycombinator.com/companies/origami-robotics) | Winter 2026 | Manipulate Anything Robot | San Francisco, CA, USA |
| [Polymath](https://www.ycombinator.com/companies/polymath) | Winter 2026 | Simulation environments to train & evaluate long-horizon AI agents | San Francisco, CA, USA |
| [Remy AI](https://www.ycombinator.com/companies/remy-ai) | Winter 2026 | Automating dexterous tasks in warehouses with AI-powered robots | San Francisco, CA, USA |
| [RoboDock](https://www.ycombinator.com/companies/robodock) | Winter 2026 | Robots that run autonomous depots for autonomous fleets. | San Francisco, CA, USA |
| [Servo7](https://www.ycombinator.com/companies/servo7) | Winter 2026 | Container unloading robots for warehouses | Amsterdam, NH, Netherlands |
| [Standard Physics](https://www.ycombinator.com/companies/standard-physics) | Winter 2026 | Fast Physics Simulations for Rapid Design and Real Time Control | San Francisco, CA, USA |
| [Valgo](https://www.ycombinator.com/companies/valgo) | Winter 2026 | Insurance risk layer for physical AI | San Francisco, CA, USA |
| [Advanced Metal Research](https://www.ycombinator.com/companies/advanced-metal-research) | Spring 2026 | Machine intelligence for American Welding | Los Angeles, CA, USA |
| [ANORIA](https://www.ycombinator.com/companies/anoria) | Spring 2026 | The first wearable that reads your emotions to enhance your EQ. | San Francisco, CA, USA |
| [Aseon Labs](https://www.ycombinator.com/companies/aseon-labs) | Spring 2026 | Robotic pitstops for self-driving cars | San Francisco, CA, USA |
| [Auxos](https://www.ycombinator.com/companies/auxos) | Spring 2026 | Simulations of real people for market research | San Francisco, CA, USA |
| [Avea Robotics](https://www.ycombinator.com/companies/avea-robotics) | Spring 2026 | The human-in-the-loop system for robots | San Francisco, CA, USA |
| [Eden Robotics](https://www.ycombinator.com/companies/eden-robotics) | Spring 2026 | Autonomous services for humanity. | San Francisco, CA, USA |
| [Foresight](https://www.ycombinator.com/companies/foresight) | Spring 2026 | Consumer simulations for CPG market research | New York City, NY, USA |
| [General Instinct](https://www.ycombinator.com/companies/general-instinct) | Spring 2026 | Deployment infrastructure for Physical AI | San Francisco, CA, USA |
| [Hub](https://www.ycombinator.com/companies/hub) | Spring 2026 | Real-world training data for frontier AI labs and robotics. | San Francisco, CA, USA |
| [InLoop Robotics](https://www.ycombinator.com/companies/inloop-robotics) | Spring 2026 | Robotic arms that pick and pack your orders. | BY, Germany |
| [Intelligence Factory](https://www.ycombinator.com/companies/intelligence-factory) | Spring 2026 | Human Intelligence for Robots | New York City, NY, USA |
| [Nine Fives](https://www.ycombinator.com/companies/nine-fives) | Spring 2026 | RF test equipment for next-gen spacecraft, drones, and cellphones | San Francisco, CA, USA |
| [Ornadyne](https://www.ycombinator.com/companies/ornadyne) | Spring 2026 | We're building robot birds for surveillance. | Los Angeles, CA, USA |
| [PerfectBit, Inc.](https://www.ycombinator.com/companies/perfectbit-inc) | Spring 2026 | Robotics | San Francisco, CA, USA |
| [Prototyping.io](https://www.ycombinator.com/companies/prototypingio) | Spring 2026 | Autonomous manufacturing for mechanical parts | San Francisco, CA, USA |
| [shotwell.ai](https://www.ycombinator.com/companies/shotwellai) | Spring 2026 | Annotations for robotics data | San Francisco, CA, USA |
| [StableBrowse](https://www.ycombinator.com/companies/stablebrowse) | Spring 2026 | Building the Data Infrastructure layer for Physical AI. | San Francisco, CA, USA |
| [Synphony](https://www.ycombinator.com/companies/synphony) | Spring 2026 | robots & software for farms | San Francisco, CA, USA |
| [Tenet Industries](https://www.ycombinator.com/companies/tenet-industries) | Spring 2026 | AI-automated factory for PCBAs | Munich, BY, Germany |
| [Twolabs](https://www.ycombinator.com/companies/twolabs) | Spring 2026 | RL environments for underexplored domains. | San Francisco, CA, USA |
| [6thSense](https://www.ycombinator.com/companies/6thsense) | Summer 2026 | Nervous System for Physical AI | San Francisco, CA, USA |
| [Agency Tool Company](https://www.ycombinator.com/companies/agency-tool-company) | Summer 2026 | Reliable infrastructure to build, deploy and manage real-world robots. | Denver, CO, USA |
| [Aktoria Robotics](https://www.ycombinator.com/companies/aktoria-robotics) | Summer 2026 | Human as API for robots | San Francisco, CA, USA |
| [Cosmic Robotics](https://www.ycombinator.com/companies/cosmic-robotics) | Summer 2026 | Autonomous construction on Earth and beyond | San Francisco, CA, USA |
| [Datoric](https://www.ycombinator.com/companies/datoric) | Summer 2026 | The training data R&D engine for physical AI | San Francisco, CA, USA |
| [Dawn Industries](https://www.ycombinator.com/companies/dawn-industries) | Summer 2026 | Automatic Diagnosis & Fix for Industrial Automation Cells | San Francisco, CA, USA |
| [DeepReach Inc.](https://www.ycombinator.com/companies/deepreach-inc) | Summer 2026 | Network for Physical AI Data Business | San Francisco, CA, USA |
| [Edgerun](https://www.ycombinator.com/companies/edgerun) | Summer 2026 | Military exoskeletons | San Francisco, CA, USA |
| [Ekho Labs](https://www.ycombinator.com/companies/ekho-labs) | Summer 2026 | World Model for Freight | New York City, NY, USA |
| [Enact](https://www.ycombinator.com/companies/enact) | Summer 2026 | Real-world RL environments for robotics models | San Francisco, CA, USA |
| [Greypoint Industries](https://www.ycombinator.com/companies/greypoint-industries) | Summer 2026 | Building drone swarms that hunt hidden enemies. | San Francisco, CA, USA |
| [Grip](https://www.ycombinator.com/companies/grip) | Summer 2026 | Robots for waste manipulation | Zürich, ZH, Switzerland |
| [Hebbian Robotics](https://www.ycombinator.com/companies/hebbian-robotics) | Summer 2026 | Foundational infrastructure for Physical AI | San Francisco, CA, USA |
| [Hilstart](https://www.ycombinator.com/companies/hilstart) | Summer 2026 | Autonomous Hardware Testing | San Francisco, CA, USA |
| [Libra Robotics](https://www.ycombinator.com/companies/libra-robotics) | Summer 2026 | The robot workforce for infrastructure of the AI era | San Francisco, CA, USA |
| [Maingen](https://www.ycombinator.com/companies/maingen) | Summer 2026 | Simulating Agents Running Industrial Companies | San Francisco, CA, USA |
| [Manifold](https://www.ycombinator.com/companies/manifold-2) | Summer 2026 | Drop-in robotic labor that works on Day 1 | Los Angeles, CA, USA |
| [Mass Magnetics](https://www.ycombinator.com/companies/mass-magnetics) | Summer 2026 | USA-made magnetics for robotics and defense. | Boston, MA, USA |
| [Most Robotic](https://www.ycombinator.com/companies/most-robotic) | Summer 2026 | Research lab building the most robotic household in the world | San Francisco, CA, USA |
| [Moving Atoms](https://www.ycombinator.com/companies/moving-atoms) | Summer 2026 | Scan to 3D Model | San Francisco, CA, USA |
| [Neuromorphic](https://www.ycombinator.com/companies/neuromorphic) | Summer 2026 | Building robots to automate wetlabs | San Francisco, CA, USA |
| [Neuron Industries](https://www.ycombinator.com/companies/neuron-industries) | Summer 2026 | Industrial Controllers built for AI | Los Angeles, CA, USA |
| [Nori](https://www.ycombinator.com/companies/noril1) | Summer 2026 | The most capable American-made humanoid robot for $1,688 | San Francisco, CA, USA |
| [Olam Labs](https://www.ycombinator.com/companies/olam-labs) | Summer 2026 | Crafting simulations for frontier lab model training | San Francisco, CA, USA |
| [OpenVector](https://www.ycombinator.com/companies/openvector) | Summer 2026 | AI that turns any camera to an autonomous worker with real-time vision | San Francisco, CA, USA |
| [OS3](https://www.ycombinator.com/companies/os3) | Summer 2026 | Affordable, intelligent humanoid robots built to deploy at scale | San Francisco, CA, USA |
| [Pacific](https://www.ycombinator.com/companies/pacific) | Summer 2026 | Mass-producing and financing micro data center incredibly quickly. | San Francisco, CA, USA |
| [Pennant](https://www.ycombinator.com/companies/pennant) | Summer 2026 | The World Model for Corporate Governance | New York City, NY, USA |
| [Praxis Robotics](https://www.ycombinator.com/companies/praxis-robotics) | Summer 2026 | Turns real businesses into robotics data vendors | San Francisco, CA, USA |
| [Proprio Robotics](https://www.ycombinator.com/companies/proprio-robotics) | Summer 2026 | Robots to maintain and assemble data centers | San Francisco, CA, USA |
| [ProvenMetal](https://www.ycombinator.com/companies/provenmetal) | Summer 2026 | AI-native electronics manufacturing for the American industrial base | San Francisco, CA, USA |
| [Robocurve](https://www.ycombinator.com/companies/robocurve) | Summer 2026 | Evals for robots | San Francisco, CA, USA |
| [Salem Robotics Inc](https://www.ycombinator.com/companies/salem-robotics-inc) | Summer 2026 | Deploying robots to replace workers in hazardous spaces | San Francisco, CA, USA |
| [Shiraz AI](https://www.ycombinator.com/companies/shiraz-ai) | Summer 2026 | Robots that learn on the job | San Francisco, CA, USA |
| [Studio](https://www.ycombinator.com/companies/studio) | Summer 2026 | Accurately simulate market response at scale | San Francisco, CA, USA |
| [Synapse Semiconductor](https://www.ycombinator.com/companies/synapse-semiconductor) | Summer 2026 | New semiconductors that merge compute and vision | Durham, NC, USA |
| [Tensr](https://www.ycombinator.com/companies/tensr) | Summer 2026 | Robotic factories that build robots | Emeryville, CA, USA |
| [Ultrasonium](https://www.ycombinator.com/companies/ultrasonium) | Summer 2026 | Metal manufacturing, faster, cheaper, and more versatile. | Boston, MA, USA |
| [Waddle Labs](https://www.ycombinator.com/companies/waddle-labs) | Summer 2026 | LLMs that control robots | San Francisco, CA, USA |
| [Ageospatial](https://www.ycombinator.com/companies/ageospatial) | Fall 2026 | Physical intelligence for every decision with Geospatial AI. | San Francisco, CA, USA; Remote |
| [Antropi Robotics](https://www.ycombinator.com/companies/antropi-robotics) | Fall 2026 | Autonomous CNC factories for faster hardware | San Francisco, CA, USA |
| [Applied Kinetics](https://www.ycombinator.com/companies/applied-kinetics) | Fall 2026 | AI-native manufacturing for data center and energy projects | San Francisco, CA, USA |
| [Archgen Labs](https://www.ycombinator.com/companies/archgen-labs) | Fall 2026 | AI-powered EDA tools for faster, cooler 3D chips | San Francisco, CA, USA |
| [Asim](https://www.ycombinator.com/companies/asim-group) | Fall 2026 | Enable robots to operate safely in the real world. | San Francisco, CA, USA |
| [Axonnic](https://www.ycombinator.com/companies/axonnic) | Fall 2026 | Bringing human dexterity to every robot | San Francisco, CA, USA; Remote |
| [Deploy](https://www.ycombinator.com/companies/deploy) | Fall 2026 | The generalist robot deployment company. | San Francisco, CA, USA |
| [Dreamscale Labs](https://www.ycombinator.com/companies/dreamscale-labs) | Fall 2026 | Real-time cloud inference for robotics. | San Francisco, CA, USA |
| [Evident Machines](https://www.ycombinator.com/companies/evident-machines) | Fall 2026 | Real-world benchmarks for electrical engineering | San Francisco, CA, USA |
| [Hemlock](https://www.ycombinator.com/companies/hemlock) | Fall 2026 | Force + contact dynamics collected at scale for training physical AI. | San Francisco, CA, USA |
| [horizontal.](https://www.ycombinator.com/companies/horizontal) | Fall 2026 | AI agents that run factory operations end-to-end. | San Francisco, CA, USA |
| [Hundred](https://www.ycombinator.com/companies/hundred) | Fall 2026 | 100% automated inspection for consumer electronics parts | San Francisco, CA, USA |
| [Lux Foods](https://www.ycombinator.com/companies/lux-foods) | Fall 2026 | Crops engineered for premium fruit, grown without sunlight. | San Francisco, CA, USA |
| [Mantle](https://www.ycombinator.com/companies/mantle-2) | Fall 2026 | The pit crew for machines and robots. | San Francisco, CA, USA |
| [Micora](https://www.ycombinator.com/companies/micora) | Fall 2026 | Microgrids in a box built anywhere in days | San Francisco, CA, USA |
| [Odin Robotics](https://www.ycombinator.com/companies/odin-robotics) | Fall 2026 | Robot arms that do repetitive manual work in existing factories. | ZH, Switzerland |
| [Open Actuation](https://www.ycombinator.com/companies/open-actuation) | Fall 2026 | Quick-turn, purpose-built motors & actuators for all | Los Angeles, CA, USA |
| [Preload](https://www.ycombinator.com/companies/preload) | Fall 2026 | Sensorimotor context for physical AI | San Francisco, CA, USA |
| [Primordiant](https://www.ycombinator.com/companies/primordiant) | Fall 2026 | Embodied Scientific Intelligence | San Francisco, CA, USA |
| [Rhem Labs](https://www.ycombinator.com/companies/rhem-labs) | Fall 2026 | Home care technology for aging parents and their families | San Francisco, CA, USA |
| [Rodeo Robotics](https://www.ycombinator.com/companies/rodeo-robotics) | Fall 2026 | Robots for vehicle maintenance. | San Francisco, CA, USA |
| [Runtime.si](https://www.ycombinator.com/companies/runtimesi) | Fall 2026 | Evaluation Infrastructure for Robotics (YC F26) | San Francisco, CA, USA |
| [Shepherd Robotics](https://www.ycombinator.com/companies/shepherd-robotics) | Fall 2026 | Robots for high skilled labor powering AI infrastructure | San Francisco, CA, USA |
| [Silica](https://www.ycombinator.com/companies/silica) | Fall 2026 | Actuators for Physical AI | San Francisco, CA, USA |
| [Simantic](https://www.ycombinator.com/companies/simantic) | Fall 2026 | Firmware simulation for AI agents | Waterloo, ON, Canada |
| [Sinter](https://www.ycombinator.com/companies/sinter-systems) | Fall 2026 | Accelerated plastics manufacturing | El Segundo, CA, USA |
| [Theseus Robotics](https://www.ycombinator.com/companies/theseus-robotics) | Fall 2026 | Humanoids to restock retail shelves & pick orders | ZH, Switzerland |
| [twentyfour26](https://www.ycombinator.com/companies/twentyfour26) | Fall 2026 | On Demand CNC Prototyping | San Francisco, CA, USA |
| [Workers IO](https://www.ycombinator.com/companies/workers-io) | Fall 2026 | Simulation environments for verifying mission-critical software | San Francisco, CA, USA |
