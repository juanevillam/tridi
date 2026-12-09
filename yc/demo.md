# Demo video

YC lets you attach a product demo (in recent cycles, up to 3 minutes `TODO: confirm in the form`). It is optional, but for us it is the strongest thing we have: the product can be seen and understood in seconds.

There is already a 2-minute script from the hackathon: [`docs/pitch/guion-video-2-minutos.md`](../docs/pitch/guion-video-2-minutos.md). This one adapts it for YC: less show, more product, in English.

## Rules

- Screen recording with a founder's voice. No epic music.
- Show the product really working, with no cuts that hide failures.
- Say what does not work yet (walking), the same as in the application.
- 90 seconds is enough. Shorter looks more confident.

## Script (draft, ~90 s)

| Time | Screen | Voice |
| --- | --- | --- |
| 0-10 s | A phone video of a person walking | "This is a phone video of a person walking. A humanoid robot can't learn from it as-is." |
| 10-25 s | Tridi detects the person (with other people in frame) and the 3D skeleton on top | "Tridi finds one person, even in a crowd, and extracts their 3D skeleton: 33 points, 30 times a second." |
| 25-40 s | The skeleton moves onto the G1 | "We map it onto the robot's 29 joints. If the robot just copies it, it falls: the motion isn't physically possible for its body." |
| 40-60 s | The robot training; the network in 3D while it learns | "So the robot practices it millions of times in physics, with reinforcement learning, while we push it and change the floor." |
| 60-75 s | The standing policy: push it with the space bar, it recovers | "This policy runs in your browser: 265 KB, it decides every 20 ms. Push it. It recovers." |
| 75-85 s | The delivery screen: ONNX + dataset | "The customer gets the trained policy and the physics-corrected data." |
| 85-90 s | Logo + URL | "Walking by imitation is next. tridi-alpha.vercel.app." |

`TODO(juan)`: if walking improves this week, replace the ending with the walking clip and the real seconds.

## Checklist

- [ ] Record in 1080p, clean browser (no personal tabs or bookmarks)
- [ ] Video server on and the tunnel working
- [ ] Upload as unlisted; test the link from another account
