# Lessons inbox — NOT rules; waiting for Claude to verify

Render-only agents (agy, codex) append new lessons here instead of editing the other references.
Once `videotool agent lesson` exists, use it (it appends here and messages the user). Until then
append by hand AND tell the user in the session. When the user asks, Claude verifies each entry
against code/logs and moves it into the right reference, then deletes it from this file.

Entry format:

```
## YYYY-MM-DD <agent> <episode slug>
- What happened:
- Evidence (log line, file, command output):
- Suggested rule:
```

## 2026-11-23 16:11 UTC · agy · dorflinde-001
- dorflinde-001 (German sleep story, Colab lane): (1) colab_render finish/verify aborts with 'captions.youtube.srt starts at 74.315s, intro CTA is 73.515s' whenever the narration WAV has lead silence before the first word (the Story1 TTS kernel keeps 0.8 s). The SRT was right: cross-correlation of the final mp4 audio against the narration file measured +0.021 s at 0:05, 25:00 and 45:00. Because verify fails before state.finished is set, publish/cleanup/purge refuse to run and re-running finish refuses over the existing mp4, so the remaining steps (review, publish) had to be done by hand. Suggested rule: compare the first cue with intro + the first-word offset, or tolerate a lead of up to ~1.5 s. (2) Video/ is the b-roll input folder: do not publish the final mp4 there, it would be picked up as b-roll on the next render. (3) creative.yaml cannot switch music ducking off or set music gain (lint: unknown keys audio.duck / audio.music_gain_db), and the outro CTA is raised to the narration level when it sits more than 1.5 LU under it, so a pre-mixed bed needs the outro clip set to about 1.4 LU under the narration.

## 2026-12-04 04:30 UTC+7 · claude (orchestrator) · thk-tap-07..10
- What happened: Thiên Hành Kiện Tập 7–9 `Image/` on Drive held only 5–6 s "effect-image_NNN_*.mp4" clips (first frame black, last second dissolves); the scene PNGs had been
  replaced by an effect tool, so `videotool creative lint` stopped with "No images or videos found". Tập 7's 285 original PNGs were still in the Drive trash (read-only
  `rclone --drive-trashed-only copy`, folder id from `lsjson --drive-trashed-only` of the episode folder); Tập 8's clips were clean at 2.5 s (frame extracted to `---_SCENE_NNN_---_N.png`);
  251 of Tập 9's 274 clips carry a flame-border overlay on every frame and no PNGs exist, so Tập 9 was not rendered.
- Evidence: `~/.cache/videotool/thk-night/state/R.lint-07.log`, `…/stills/`, `handoff/tap-09.blocked.json`.
- Suggested rule: before staging an episode, count `Image/*.png|jpg` against the scene-plan count; if `Image/` holds only MP4, look in the Drive trash for the originals, never extract
  frames from clips that carry an overlay, and never render without the owner's OK on the picture source.

## 2026-12-04 14:05 UTC+7 · claude (orchestrator) · thk-tap-09
- Owner decision (2026-12-04 ~10:20, supersedes the "never extract frames / never render" suggestion above for Thiên Hành Kiện): when `Image/` holds only the
  effect-image clips, the clips ARE the scene pictures — flame border included ("nó chỉnh là ảnh có làm chuyển động thêm effect, cứ ghép video như bình thường").
- How Tập 9 was made (no repo code changed): each 5–6 s clip lost its fade-in (first 10 frames) and fade-out (last 8), then was played forward + backward
  (`~/.cache/videotool/thk-night/tools/make-loops.sh`, run on the Oracle VPS); after a normal prepare with the stills, `tools/swap_storyboard.py` swapped each
  `image: Image/---_SCENE_NNN…png` for `video: Clips/scene-NNN.mp4` with the same anchored duration; the renderer loops a video scene for its whole slot
  (`-stream_loop -1 -t`). Render 1.87 h for 3.12 h of narration; mp4 3.99 GB (motion costs bitrate). Checked: no black frames, seams clean.
- Seen in the result: the yellow subtitles sit on the bottom flame band (less contrast than other episodes), and some clips show a small "AI" badge lower right.
- Suggested rule: give `storyboard auto` a supported mode for clips that stand in for stills (anchored like an image, looped by the renderer), so this needs no hand swap.
