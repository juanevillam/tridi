# 🧊 Tridi: how it works (context for the pitch)

## The idea

You record a person with your phone, we extract their 3D skeleton, we pass it to the robot (Unitree G1) and a neural network learns to do that motion with real physics, without falling.

**Why not copy the video directly?** Video has no physics: if the robot only repeats the pose, its feet slide and it falls. The video tells it *what* to do; physics teaches it *how*.

**Why not an LLM?** The LLM decides where to go. Our network decides how to move 29 motors 50 times per second without falling: tiny (265 KB) and very fast, it runs in the browser.

## The pipeline

1️⃣ **Video → 3D skeleton:** 33 body points in 3D, 30 times per second
2️⃣ **Skeleton → robot:** onto the 29 joints of the G1 (3,2 cm error)
3️⃣ **Practice:** 64 simulated robots try it millions of times; they earn points if they look like the human without falling (reinforcement learning)
4️⃣ **4 worlds:** flat, rocks, slippery and wind. Today we use them for testing; the walk was trained only on flat ground
5️⃣ **Delivery:** the trained brain (ONNX) + the dataset from the tests

## Truth today (do not inflate)

✅ It stands up and withstands most 250 N pushes
✅ It copies a person live from the camera
🟡 Walking: it follows 3,5 s of the 11,8 s clip, it does not walk on its own yet
❌ Not tested on a real G1 (next step)

**Ladder:** untrained it falls in 1,1 s → 3 M steps: 4,2 s → 10 M: 9,6 s → trained: 20 s standing without turning

---

# 🔧 Technical part

**Skeleton:** YOLO11-pose + ByteTrack track each person → MediaPipe Pose (heavy) gives the 33 3D points in meters → if YOLO and MediaPipe do not agree, the frame is discarded → Savitzky-Golay (video) / One Euro (live) remove the jitter. You have to record from the side.

**Retargeting:** inverse kinematics on the MuJoCo model of the G1 (29 joints, 33 kg). No head or fingers.

**The network:** MLP 256 → 128 → 64 (ELU), actor-critic (one decides the motors, the other estimates how well it is going). ~70 thousand parameters. 93 numbers go in (190 in imitation: it adds the pose coming at 0,1 and 0,25 s), 29 motor targets come out. It decides every 20 ms in < 1 ms with onnxruntime-web.

**Training:** PPO in MuJoCo (physics at 250 Hz), 64 robots in parallel on the CPU of an M2. DeepMimic-style reward: angles (0,5), pelvis (0,2), feet (0,15), velocity (0,15), torso (0,1). It starts at a random moment of the clip and stops if it drifts more than 0,6 m away or falls. The worlds randomize friction, mass, motors, wind and pushes on every reset (domain randomization).

**After:** each checkpoint is exported to ONNX (the ladder) → `rollout.py` records the dataset in the 4 worlds → `deliver.py` builds the delivery. Web and Python agree: maximum difference 3e-8.

---

# 🧠 The live network: from the Mac to the browser

**The idea:** what you see on the web is not a video or a made-up animation. It is the real network while it learns: every 2 s the Mac takes a snapshot of it and the browser draws it in 3D.

1️⃣ **The Mac trains.** `data/serve.sh` starts the server; when you press Train, it launches PPO. The logs go to `data/server_data/train/<id>/`
2️⃣ **Snapshot every 2 s** (`training/netlive.py`): it takes the network as it is (the same one that later comes out in ONNX), feeds it the last 16 steps of a robot and saves what each neuron did, the 500 strongest connections per layer, how much each layer changed and the reward curves → `net.json`
3️⃣ **The server serves it** at `GET /train/{id}/net` (~25 KB with gzip)
4️⃣ **Cloudflare tunnel:** exposes the Mac to the internet. Its URL changes, so `serve.sh` writes it to a gist and the web reads it from there
5️⃣ **The browser draws it** with three.js (`web/src/netview.js`), requesting it every 2 s

**What you see:**
• Each sphere is a real neuron: 190 inputs → 256 → 128 → 64 → 29 motors
• Green = positive activation, blue = negative
• The lines are the strongest connections; the sparks, where the most signal is flowing right now
• The 16 steps repeat in a loop until the next snapshot arrives, so it moves without jumps

**Limits:** it runs up to ~2 s behind; if the Mac or the tunnel shuts down, the view freezes; if the snapshot fails, training keeps going as normal.

**For the pitch:** "It is the real network while it learns. Every 2 seconds the Mac takes a snapshot of it and the browser draws it: when the weights change, what you see changes."

---

# ❓ Why don't we use Jev (TypeSafe AI)?

**What Jev is:** a model that takes the state of a program and answers typed questions: choose between options, give a score or a yes/no with a probability. It is useful to classify, route and score. It runs through an API in the cloud, in 70-500 ms.

**Why it does not work for moving the robot:**
• **Latency:** the robot decides every 20 ms. Jev takes 70 to 500 ms, plus the round trip over the internet: the robot has already fallen before it gets the answer
• **Output type:** Jev chooses between discrete options. We need 29 continuous numbers (the angle of each motor), 50 times per second
• **It knows nothing about physics:** our network learned by trying millions of times in MuJoCo. Jev never felt a fall
• **It has to run on the robot:** our policy weighs 265 KB, decides in less than 1 ms and works without internet

**Where it would fit:** above, in the layer that decides *what* to do: "is this video good for training?", "which motion comes next?", "does this episode count as a fall?". Same as the LLM: it decides where to go, our network carries the robot there without falling.

**For the pitch:** "Jev decides what to do in milliseconds; our network moves 29 motors in less than one. They are different layers and they complement each other."

---

# ⚠️ Dangerous questions (rehearse)

These are the ones that can sink us. Better that we say them first than let the judges say them.

## 🔥 The ones that hurt most

**"The robot does not walk."**
It is true and we say it first. Today the walk follows 3,5 s of an 11,8 s clip. What does work is the whole pipeline: video → skeleton → robot → training → delivery. What is missing is a policy that holds the full clip, and that is a matter of more training.

**"The standing policy does not use the video at all."**
The most dangerous one. It is true: it learns to stand from a reward, not from a clip. But it is the base of everything: a robot that cannot balance cannot imitate anything. First it learns not to fall, then to move like the person.

**"Does this work on a real G1?"**
We have not tested it. In simulation we do not model motor delay or sensor noise, which is exactly what changes on the real robot. We deliver in ONNX, the format a robot runs, so testing it is the next step.

## 🔧 Technical

**"What is yours, if everything is MuJoCo, MediaPipe and PyTorch?"**
The pieces are standard; the pipeline is ours. Picking and tracking one person among several, reconstructing where they walk (MediaPipe does not give that), transferring it to the G1, the imitation reward, and making the web and Python give exactly the same result.

**"Why do you talk about rocks and wind?"**
Because that is where we test the robot: a robot that has only seen a perfect floor is useless on the street. Careful: the walk was trained only on flat ground. Training it in the 4 worlds as well is what comes next.

## 🥊 Competition

**"Ultimate Bots Studio already does video to robot."**
Yes, but they use a ready-made NVIDIA policy. We train a new policy for each video, and we deliver that policy plus the dataset.

**"VideoMimic did it in 2025."**
VideoMimic is a research paper with a lab robot. We turn it into a product anyone can use from the browser.

**"AMASS is free and it is clean mocap."**
But it has few motions, and LAFAN1 or EgoDex cannot be used commercially. Video has every motion in the world. That advantage matters once imitation works well.

## 💰 Business

**"Is the data yours?"**
We use YouTube videos to test and demonstrate. To sell we need our own or licensed videos, and we know it.

**"How much does it cost to produce this?"**
It is not zero: we do not pay to record, but we do pay for compute, about 30-70 min of laptop time per policy. On a cloud GPU it would be minutes.

**"What do you sell?"** (in less than 10 s)
"We turn ordinary video into data and trained brains for humanoid robots."

**Rule:** if we do not know something, we say "we do not know yet". Making things up costs us all our credibility.
