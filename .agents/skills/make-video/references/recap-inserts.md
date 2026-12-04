# Recap and ending inserts (series with `recap_inserts: true` in series.yaml — Thiên Hành Kiện)

Why: YouTube's "inauthentic content" and "reused content" policy (support.google.com/youtube/answer/1311392, read 2026-11-26) — every
episode must carry the channel's own contribution, not only the author's story read aloud. Owner decision 2026-11-26, extended to every new
episode 2026-12-03. Worked example: Tập 4–6 (plan `plans/261126-1620-thk-recap-commentary/plan.md`, texts on Drive
`0. TÀI LIỆU & BÁO CÁO/recap-loi-binh/`).

## What every episode gets
Final layout: `[intro CTA 10 s][recap][story][ending][outro CTA 12 s]`, spliced into the finished mp4 by stream copy (the story is never re-rendered).

- **Recap** (`tap-NN-dau`, 45–60 s): first line exactly `Xin chào các bạn, chào mừng các bạn đến với bộ truyện <series name> trên kênh <channel>.`, then
  `Ở tập trước, …` — 3–4 sentences about the previous episode only, then one sentence inviting the listener in.
- **Ending** (`tap-NN-cuoi`, 60–90 s): (a) one remark that is true only of this episode, anchored in a cited passage; (b) a spoiler-free introduction of the
  next episode (its opening situation, never an outcome); (c) one question to the listener. No "hẹn gặp lại" — the outro CTA says it.
- Chapters: `Tóm tắt tập trước` at 00:10 and `Góc nhìn & hẹn tập sau`; story chapters shift by the recap length; `captions.youtube.srt` shifts and gains the new cues.
- A pinned comment per episode (`binh-luan-ghim.txt`): a question tied to one concrete event, no spoiler.

## Locked rules
1. ONE voice for everything (VieNeu Standard `Vinh`, the narration voice): a second voice would make new viewers take the intro for the story voice (owner 2026-11-26).
2. Nothing spoken mentions AI, translation tooling or who translates; the channel's own lines say "mình / các bạn", the in-story narrator says "ta" (owner 2026-11-26).
3. Rename test: if swapping the character names makes the comment fit another episode, rewrite it. Every sentence has a cited passage (`evidence-tap-NN.md`);
   an independent reviewer pass checks claims, spoilers, names and continuity with the previous episode's teaser before any audio is made.
   (Tập 6's first recap voiced events of Tập 6 itself and had to be redone — 2026-11-26.)
4. Pictures: title card in the series' locked typography (`text-art-lock.md`), four background pictures per insert timed to the lines, 0.72 s crossfades, yellow 72 px
   subtitles; recap uses the previous episode's scenes, the ending this episode's scenes, the teaser only the next episode's cover art (never its scenes).
5. Loudness: inserts ≈ −15 LUFS (two-pass loudnorm, true peak ≤ −1.5 dBTP), music bed ≈ −30 dB; the whole file ends ≈ −14 LUFS.
6. Encode each insert with the exact stream parameters of the episode so SPS/PPS are identical, chroma location `left`:
   `-c:v libx264 -preset faster -crf 20 -maxrate 12000k -bufsize 24000k -profile:v high -level:v 4.0 -pix_fmt yuv420p -color_range tv -colorspace bt709
   -color_primaries bt709 -color_trc bt709 -r 30 -video_track_timescale 15360 -chroma_sample_location left -c:a aac -b:a 256k -ar 48000 -ac 2`.
   Compare the extradata hash with the episode's video stream; a mismatch stops the splice (measured 2026-11-26: `center` chroma gave a different SPS).
7. Splice with keyframes at the four seams, concat demuxer `-c copy -movflags +faststart`; checks: frame count = story + both inserts, frame spacing ≤ 0.004 s
   around each seam, 40 s decode around each seam clean, loudness, contact sheet of the seams.
8. After the splice rewrite the container tags (the concat drops them) and read back with exiftool: Title == file name == the listed title; see "Titles" in SKILL.md.

## Order of work for a new episode
Render first (VPS lane), write the two texts while it renders, have them reviewed (owner approves when awake; an overnight run lets the orchestrator
approve and the owner reviews in the morning), TTS on the Oracle VPS (never locally), Remotion + ffmpeg here, splice, verify, publish to the episode's `outputs/`.
Keep every file of this work in `~/.cache/videotool/<stage>-inserts/` (TTS downloads, pictures, inserts, joins) and the files to publish in
`<stage>-inserts/final/`; publish that folder, then free the machine at once (user 2026-12-04: no episode leaves junk on M6):
`.venv/bin/python .agents/skills/make-video/scripts/purge_stage.py "$STAGE" --published-to "<remote>/outputs" --outputs-dir "$STAGE-inserts/final"`
— it re-checks the published sizes against the final folder and deletes the stage, its -dl/-vps/… siblings and the -inserts folder. On the VPS delete the
episode's TTS files when they are downloaded. Tập 7–10 piled up ~95 GB because the inserts were made outside the stage and the purge compared the
unspliced render (2026-12-04).
Tooling lives outside the repo, archived on the series Drive at `0. TÀI LIỆU & BÁO CÁO/cong-cu/thk-tools-2026-12-04.tar.gz` (Remotion project,
worker prompts and scripts; paths inside are those of the 2026-12-03 run); nothing here is automated by `videotool` yet. The rclone root
folder id of the series is in `~/.config/videotool/drive-roots.txt` on M6 (kept off this public repo).
