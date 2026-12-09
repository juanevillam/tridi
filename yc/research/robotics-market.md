# Market for robot data and services (October 19, 2026)

Web research to answer who would use Real Steel's data, and to place Relevo and Freno. Every fact has its source. Items marked "unverified" come from blogs or aggregators.

## 1. Who uses human motion to train humanoids, and in what format

**Full-body motion (the closest thing to Real Steel).** It is used to train full-body control: making the robot walk, crouch or imitate a person.

- **HumanPlus** (Stanford, 2024) trained with **AMASS** (40 h of public motion capture, free) converted to the Unitree H1. The robot follows a person with **a single RGB camera**. [paper](https://arxiv.org/pdf/2406.10454)
- **H2O / OmniH2O** (CMU, 2024): full-body teleoperation with an RGB camera or VR, trained with AMASS. [H2O](https://arxiv.org/pdf/2403.04436) · [OmniH2O](https://arxiv.org/pdf/2406.08858)
- **NVIDIA SONIC** (February 2026): a foundation model for full-body control trained with **about 700 h of motion capture**. Its listed skills include boxing. [repo](https://github.com/NVlabs/GR00T-WholeBodyControl)
- **G1 Moves** (March 2026): an open pipeline that turns single-camera video into Unitree G1 motions (dance, martial arts) and trains them in MuJoCo. It is almost the same as what Real Steel does. [site](https://exptech-g1-moves.static.hf.space/index.html)
- **Conclusion: body pose without hands or objects already exists for free and in volume** (AMASS, LAFAN1), and there are open tools to transfer it to robots ([GMR](https://github.com/apx103/gmr)). On its own it is worth little.

**What is actually scarce:**

- **First-person video of hands doing tasks.** It is used by NVIDIA GR00T N1 ([source](https://research.nvidia.com/publication/2025-03_nvidia-isaac-gr00t-n1-open-foundation-model-humanoid-robots)) and Physical Intelligence, which doubles performance on tasks with little robot data by using that human video ([source](https://pi.website/research/human_to_robot)). Figure navigated with human video only and signed with Brookfield to record inside more than 100,000 homes ([Go-Big](https://www.figure.ai/news/project-go-big)). Apple published EgoDex ([paper](https://arxiv.org/pdf/2505.11709)).
- **Teleoperation with the robot's actions:** a person drives a robot and what the robot did is saved.

## 2. Who collects data and how much they pay

- **Scale AI, Physical AI Data Engine:** more than 150,000 hours delivered in 2025. Customers: Physical Intelligence, Generalist AI, Cobot. [blog](https://scale.com/blog/physical-ai) · [2026 letter](https://scale.com/blog/scales-next-era-building-for-2026)
- **Micro1:** thousands of people in more than 50 countries, Argentina included, record household tasks. Its CEO estimates that robotics companies spend **more than USD 100 M a year** on real data. DoorDash and Encord also collect data. [MIT Technology Review, April 1, 2026](https://www.technologyreview.com/2026/04/01/1134863/humanoid-data-training-gig-economy-2026-breakthrough-technology/)
- **What the person recording gets paid:** India about USD 2.5 an hour ([source](https://letsdatascience.com/news/indian-workers-train-ai-robots-with-headcam-footage-463a3761)); offers of USD 6 to 15 an hour ([OpenTrain](https://www.opentrain.ai/jobs/first-person-household-video-data-recorder--cmsgy6rnh000p04jxp5f2tbcz/)); Tesla paid USD 25 to 48 an hour with a motion capture suit in 2024 ([Decrypt](https://decrypt.co/245399/tesla-bot-robotics-job-motion-capture-suit)).
- **China:** more than 40 state data collection centers, with one teleoperator per robot. [source](https://www.all-about-industries.com/china-robot-schools-humanoid-robots-training-a-e91df81a17e3ba9325c6d59aa948fdd7/)
- **Latin America is already in this:** Keywords Studios hires "robot pilots" with VR in CDMX ([job post](https://jobs.workable.com/jobs/c40dc494-226f-4b5e-927e-b7b04585b117.md)); XDOF (an a16z portfolio company) is looking for an operations lead for Latin America ([job post](https://jobs.a16z.com/jobs/xdofai/fab0cea4-1ac2-4e0d-b7e0-fec47e21fb48--latam-operations-lead)); Remotics does teleoperation from CDMX.
- **Sale price per hour of data:** there are no reliable public figures. An unverified blog mentions USD 25 to 80 per demonstration.

## 3. Money in the sector

- Figure: valuation of USD 39,000 M (September 2025). Physical Intelligence: USD 5,600 M (November 2025). Skild AI: more than USD 14,000 M (January 2026). [L.E.K.](https://www.lek.com/sites/default/files/2026-10/humanoid-robotics-assessing-where-value-may-accrue-in-physical-ai-ei.pdf)
- **Apptronik**, which makes the Apollo that Real Steel uses, raised about USD 935 M in its Series A, partly for **training and data collection centers**. [The Robot Report](https://www.therobotreport.com/apptronik-brings-in-another-520m-to-ramp-up-apollo-production/)
- Morgan Stanley projection: about USD 5 trillion in humanoids by 2050. [source](https://humanoid.guide/?p=3205)

## 4. Robot fights as entertainment

- **CMG Mecha Fighting Series** (Hangzhou, May 25, 2025): Unitree G1 robots driven by people, broadcast by CCTV. [source](https://english.henan.gov.cn/2025/05-26/3162232.html)
- **EngineAI** launched a league with a belt worth about USD 1.44 M and gives robots to the teams for free. [source](https://mugglehead.com/worlds-first-humanoid-robot-fight-league-officially-launches-with-us1-44m-gold-belt-prize/)
- **REK** (San Francisco): a league of humanoids **driven with VR**, with tickets at USD 60 to 80 and its own venue in 2026. It held a fight between a person and a robot and received a cease order from the California athletic commission. [Rest of World](https://restofworld.org/2026/chinese-robot-boxing-unitree-rek/)
- **Silicon Colosseum** (San Francisco): tickets at USD 30, sold out. [eWeek](https://www.eweek.com/news/chinese-humanoid-robots-san-francisco-boxing-match/)
- There are no public audience or revenue figures.

## 5. Motion capture with a phone

- **Move.ai** has captured with a single iPhone since 2023 (it cost USD 30 a month). DeepMotion and Rokoko Vision also exist. [CG Channel](https://www.cgchannel.com/2023/11/move-ai-releases-move-one)
- **Conclusion: motion capture with a phone is already a commodity.**

## 6. Teleoperation as a service (Relevo)

- **1X NEO, "Expert Mode":** 1X employees in the US take control of the customer's robot with VR, and what is recorded goes back to 1X as training data. NEO costs USD 499 a month or USD 20,000. [Road to VR](https://roadtovr.com/helper-robot-neo-vr-telepresence/)
- **Telexistence + Astro Robotics:** pilots in **Manila** supervise about 50 robots each in stores in Japan and step in for around 4 % of cases, for about USD 250 to 315 a month. **It is the Relevo model, from the Philippines.** [Rest of World](https://restofworld.org/2025/philippines-offshoring-automation-tech-jobs/)
- **Teleoperating with an iPhone is already technically solved:** LeRobot includes a phone teleoperator ([docs](https://www.mintlify.com/huggingface/lerobot/teleoperators/phone)); COIN uses a phone that costs less than USD 20 ([paper](https://arxiv.org/pdf/2604.16886)); RoboTurk did it with ARKit in 2018 ([paper](https://arxiv.org/pdf/1811.02790)).

## 7. Robot safety (Freno)

- **ISO 10218-1/2:2025:** the industrial robot safety standard, renewed; it absorbs ISO/TS 15066 (collaborative robots) and adds cybersecurity. [The Robot Report](https://www.therobotreport.com/iso-10218-industrial-robot-safety-standard-receives-major-overhaul/)
- **ISO 25785-1:** the first standard for humanoids (robots that stay standing on their own), still a draft. It is pushed by Agility and Boston Dynamics. [ISO](https://www.iso.org/standard/91469.html)
- **The technical problem:** stopping a humanoid abruptly makes it fall like a pendulum. [Synapticon](https://www.synapticon.com/en/newslist/whitepaper-safety-fur-humanoide-roboter)
- **Competition:** Synapticon POSITRON, with an "AI behavior safety" layer separate from certified safety ([source](https://www.synapticon.com/en/newslist/synapticon-auf-dem-robotics-summit-boston-2026)); NVIDIA Halos; Safeworld (USD 12 M in 2026, [source](https://cryptobriefing.com/safeworld-12m-seed-robot-safety/)); 3Laws Robotics (USD 4.1 M in 2024).
- **Nobody showed up selling themselves as an "AI firewall for robots"**, but competing means facing NVIDIA and Synapticon, and certification is expensive and slow.
