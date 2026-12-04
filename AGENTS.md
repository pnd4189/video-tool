# Video Tool — Agent Guide

Core rules for every agent (Claude Code, Antigravity `agy`, Codex). `CLAUDE.md` and `GEMINI.md` are
symlinks to this file. The render workflow itself lives in the shared skill
`.agents/skills/make-video/` — read its `SKILL.md` before any render.

## Project intent

Audio-first YouTube videos (kể truyện / audiobook). The product is **audio + background music +
thumbnail**. Visuals exist only to defeat YouTube's static-frame penalty. Speed-to-publish wins.

## Entry points

- Render an episode (Oracle VPS by default; Colab CLI, Modal or local when named): `.agents/skills/make-video/SKILL.md`
  (Claude: `/make-video <folder> [hints]`; agy/codex: the `make-video` skill).
- Local render with pre-rendered parallax clips: `.agents/skills/parallax-video/SKILL.md`.
- References (load only when the step needs them): `.agents/skills/make-video/references/`
  — `colab-runbook.md`, `modal-runbook.md`, `sfx-music.md`, `description-metadata.md`, `fx-parallax.md`,
  `pitfalls.md`, `series.yaml`, `lessons-inbox.md`; Kaggle (dormant): `kaggle-runbook.md`, `kaggle-cpu-runbook.md`.
- Cloud architecture and setup: `docs/cloud-render-setup.md`, `docs/cloud-gpu-whisper-setup.md`. Thiên Hành Kiện CTA text art: `text-art-lock.md`.

## Asset folder convention (short)

Voice `.wav` > `.m4a` > `.mp3` (never fail when `.wav` is absent) · `Image/` · `Video/` b-roll ·
`Parallax/` DepthFlow clips · `Music/` (natural-sorted, `01-`, `02-` prefixes order it) ·
`*_vi_qa.srt` + `*_vi_qa.txt` (provided subtitles + script) · `*_music_prompts.txt` · scene plan
(`*_scene_anchors.md` or `.work/scene-plan.md`) · `CTA voice/` · thumbnail folder (`thumb*`) ·
ending image (`*end*` / "Ảnh end"). No `assets/asset-index.yaml` — policy is `allow-missing-local`.
Ambiguous intro/ending candidates → skip that image, render, report the skip.

## gdrive safety (non-negotiable)

The rclone mount (`/home/dung/cloud/gdrive/...`) and Drive itself are source material. Never
`rm`/`mv`/overwrite anything there. Stage with `rclone copy` into `$HOME/.cache/videotool/<name>`,
publish back with `rclone copy`; `purge_stage.py` then deletes only the local stage *(2026-10-15)*.
The only Drive writes a render makes are its creative/template/config files and `render_job*.json` cleanup.

## Agent roles and lessons

- **Render-only agents (agy, codex)** run renders: no edits to code, tests, notebooks, the skill,
  references, `AGENTS.md` or configs. When something in code looks wrong, stop and tell the user.
- **In agy that is enforced, not trusted** *(2026-09-20)*: `.agents/hooks.json` runs `videotool agent
  guard` on every write and `run_command`, denying repo writes outside `plans/`, writes on the mount,
  state-changing git, `pip install`, `kaggle kernels push`, destructive `rclone` (copy/copyto stay
  allowed — that is how an episode publishes) and stopping the watcher. Everything else runs free; an
  unreadable payload asks the user. A blocked `cloud stage` is also final: never hand-write
  `render_job.json`/upload the config yourself (CHAP 3 failed twice unwatched, 2026-09-22).
- **New lessons go into the repo, never a CLI's private memory:** `videotool agent lesson "<text>"
  --episode <slug>` appends to `references/lessons-inbox.md` and messages the user; the agent also
  says it in the session. Claude verifies an entry against code/logs before moving it into a
  reference, when the user asks. Every rule in a reference names its source.

## Confirmed project decisions (do NOT silently reverse)

Detail and mechanics live in the linked reference. Ask the user before changing any of these.

- **Tier light: no waveform, no self-made subtitles** for generic light jobs; zoompan defeats static
  detection without a re-encode. *(2026-05-28; tier-scoped 2026-05-31.)*
- **Audio-story channels override that: showwaves + burned subtitles ON, progress bar OFF, music bed
  −30 dB.** *(2026-05-31.)*
- **Subtitles and chapters come from the user-provided SRT**, copied to `outputs/captions.srt`;
  `chapters-from-srt` derives chapters. Whisper `transcribe` only when no SRT exists.
  *(2026-07-03.)* → description-metadata.md
- **Mood / atmosphere FX are OFF by default and never proposed**; only on an explicit FX hint, and the
  overlay choice waits for the user's confirmation. *(2026-07-03; overlay gate 2026-06-21.)* → fx-parallax.md
- **WAV-first voice** (`.wav` > `.m4a` > `.mp3`). *(2026-07-03.)*
- **Yellow subtitles (`enhance.subtitle_color: yellow`) for audio-story only**; default white keeps other
  jobs byte-identical. *(2026-07-03.)*
- **Audio AAC 256k, loudnorm −14 LUFS.** *(2026-07-03.)* An outro CTA more than 1.5 LU under the voice
  is raised to the narration level when the voice is composed *(2026-10-13)*. → sfx-music.md
- **Music schedule + default SFX**: `audio.music_schedule` places a track per story-mood span (unset →
  concat + loop); `enhance.sfx` mixes one-shot SFX after render (`videotool sfx`, `-c:v copy`, not
  ducked, `amix normalize=0` + limiter), default ON, auto-burn, no montage. Beds deferred.
  *(2026-07-03.)* Each SFX file **≤ 2× per episode**, every ≥ 5-min chapter keeps a cue — lint
  blocks the stage otherwise *(2026-09-21)*. → sfx-music.md
- **Tier full opts into overlays** (`--enhance full`: burn captions + bundled particles/progress/
  waveform, one re-encode). Audio-story jobs use per-feature `enhance`, not `--enhance full`.
- **Motion amplitude 0.30, pan zoom 1.22** (`render/video_filters.py`). Don't lower without asking. *(2026-05-28.)*
- **No auto Shorts.** Only `youtube-16x9` unless the user asks. *(2026-05-29.)*
- **Every published mp4 carries publisher metadata and is named after the episode title**
  (`videotool metadata`, last step). The filename matters (YouTube prefills the title); in-file tags
  are a cheap bet, not a ranking lever. A series' channel/URL/author/credit is fixed from tập 1 —
  ask for a new series. From BT Chap 41 / ĐS Chap 30; published episodes untouched. *(2026-08-24.)* File name = Title tag =
  the line of the series' title list, never a folder name; THK recap/ending inserts *(2026-11-26/12-03)* → description-metadata.md, series.yaml, recap-inserts.md
- **ĐẠO SĨ title `|` is written as ` - `** in `project.title`. *(2026-08-24.)*
- **No Chinese characters** in descriptions or mp4 tags — Vietnamese names only. *(2026-08-25.)*
- **No CapCut / external editor**; FFmpeg only.
- **Caption mode default `off`** (not `srt-only`); `enhance.subtitles` forces the burn anyway.
- **Intro and ending images overlay the narration** (first 10s / last 10s, no added time) so the
  outro CTA stays in sync. *(2026-06-13.)*
- **Images are timed to the narration per image** (tiers anchor → chapter → even, fail-soft), no
  maximum hold; injecting `=== CHƯƠNG N ===` into prompt files was rejected on evidence. Not a
  retention lever — the frame is right where the listener looks. *(2026-09-07.)* → pitfalls.md
- **B-roll clips interleave with images by story order** (`storyboard auto --videos-dir`), keep their
  real duration, never dropped. *(2026-06-13.)*
- **2.5D parallax, local numpy path = opt-in `enhance.parallax: true`** (independent of tier;
  DepthAnything V2-Small, CPU torch build, `local_files_only`; DepthFlow rejected locally — pyaudio
  needs sudo). *(2026-06-15.)* → fx-parallax.md
- **Pre-rendered DepthFlow clips = `/parallax-video` + `parallax-link`**, a still without a clip stays Ken
  Burns *(2026-06-18)*; `Parallax/` optional on Kaggle too, depth needs `parallax_on_box` *(2026-10-03)*.
- **Progress bar removed from every job** (`enhance.progress_bar` validates but renders nothing). *(2026-06-15.)*
- **Group-A mood FX** (`enhance.mood` clean/melancholy/cozy/horror/action → vignette/grain/glow/
  flicker/grade) are independent of tier; per-effect fields override the mood. *(2026-06-15.)*
- **Atmosphere overlay = one clip from the local CC0/generated library**
  `~/.local/share/videotool/overlays/`, screen-blended in `gbrp` (never yuv420p — magenta tint).
  Masters stay on gdrive `KHÁC/HIỆU ỨNG VIDEO/`. *(2026-06-18; durable dir 2026-06-21.)* → fx-parallax.md
- **Default render = the Oracle VPS** (`scripts/vps_render.py`, 4 cores, 0.88–0.93 h per video-hour): prepared and
  finished here, the VPS runs the Kaggle CPU box, no Drive key on it, no narration cap. Colab CLI only for work
  that needs a GPU or when the user names it, Modal when the user names it *(2026-11-02, reverses Colab 1st of
  2026-10-20)* → vps-runbook.md, colab-runbook.md. Dormant: Kaggle GPU/TPU notebooks *(2026-07-11)* →
  kaggle-runbook.md; Kaggle CPU lane *(2026-10-12; baked + safety net 2026-10-13)* → kaggle-cpu-runbook.md.
- **Local and cloud job preparation merge into one package step** (`videotool.creative`, driven by
  `videotool prepare` / `Colab/cloud_director.py`; `videotool creative lint` + `sfx-pin` check the
  same rules before staging). Reverses the 2026-07-11 "local flow byte-unchanged, cloud is a
  parallel system": the cloud copy silently lost the intro/ending cards from ĐS25 to ĐS38 while
  local was right. *(2026-09-19.)*
- **agy renders with the NEWEST Gemini Pro model at effort High** (`agy models`; today
  `gemini-3.1-pro-high`, BT54 shadow test: Pro 5/5, Flash loại). *(2026-09-19.)* Under review since
  ĐS22 *(2026-09-21)*: Gemini invented lint/stage results; Claude Opus 4.6 did its fixes right, on the
  Antigravity quota (not Anthropic's — the old reason was wrong). Next episode: Opus from scratch.
- **One knowledge source in the repo** (this file + `.agents/skills/`); per-CLI memories only point
  here. Render-only agents work under the guard above. *(2026-09-19.)*

## Verification commands

- `.venv/bin/python -m pytest -q` — full suite (501+ must pass)
- `.venv/bin/videotool doctor` — ffmpeg + environment check
- `ffprobe -v error -show_entries stream=codec_name,width,height -of csv=p=0 <out.mp4>` — h264 + aac + 1920×1080

## Tech notes

- Python 3.12 venv at `.venv/`; call binaries by path (`.venv/bin/videotool`). FFmpeg is required;
  default encoder `libx264-balanced` (`*-capped` / `*-capped-2500k` variants cap the bitrate).
- `faster-whisper` (`ai` extra) is installed; offline `base` model at
  `~/.cache/videotool/models/faster-whisper-base` (pass the PATH to `--model`). Cloud GPU whisper:
  `transcribe --device cuda --compute-type float16 --model large-v3`.
- Render branches at 40 scenes (`render.max_inline_scenes`): above it the segmented path renders
  scene clips in parallel (one per core, cap 8, `VIDEOTOOL_SCENE_WORKERS`) and bakes the overlay per scene.
- Every subprocess capture uses `errors="replace"` — Vietnamese bytes cannot crash a run (2026-07-13).
- The Google CLI is Antigravity (`agy`); Gemini CLI is discontinued. Headless `agy -p` needs `--project
  …video-tool` + `--dangerously-skip-permissions`, exits mid-command — use interactive agy (2026-09-19/20).
- Key files: `src/videotool/core/{job_spec,storyboard,services}.py`, `render/{video_filters,segmented,
  executor,sfx_mix}.py`, `cli/main.py`; cloud: `Colab/{cloud_director,cloud_render_runner,videotool_cloud}.py`
  and the notebooks `Colab/videotool-render{,-tpu}.ipynb`.

## When to update this file

- A user decision changes → update its line here (with the date) and the owning reference.
- CLI command names/arguments change → update `make-video/SKILL.md`.
- Keep this file ≤150 lines; detail belongs in the skill references or `docs/`.
