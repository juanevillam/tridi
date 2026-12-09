# Voices: important people talking about robots

Transcripts of talks, podcasts and interviews by leading figures (founders, researchers, investors) who talk about robotics, humanoids or data for robots, when what they say applies to Tridi. We use them as guidance.

Each entry has two files:

- `YYYY-MM-<person>-<topic>.md`: the summary, with minutes and short quotes, what it means for Tridi and the next steps.
- `YYYY-MM-<person>-<topic>-transcript.md`: the raw transcript of the segment, with timestamps from the full video.

**How to add one:** download the audio with `yt-dlp -f bestaudio`, cut the segment with `ffmpeg -ss <start> -to <end>` to 16 kHz mono WAV, transcribe it with `whisper-cli` (`ggml-large-v3-turbo-q5_0`, `-l en -osrt`) and shift the timestamps to the real minute of the video. The video is not stored in the repo.

| Date | Who | Where | Topic | Summary |
| --- | --- | --- | --- | --- |
| 2026-02 | Elon Musk | Dwarkesh Patel | Optimus, data for humanoids, sim-to-real, Unitree | [`2026-02-elon-musk-optimus.md`](2026-02-elon-musk-optimus.md) |
