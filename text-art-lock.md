# Text-art lock — Thiên Hành Kiện CTA (intro / outro)

Approved by the user on 2026-11-17 (decision card, option A). Every Thiên Hành Kiện CTA video reuses it without asking.

## Route
- Title **THIÊN HÀNH KIỆN**: route A, GPT-Image lettering on a pure black key, turned into alpha by luminance, animated as one
  block (left-to-right mask wipe 1.8 s with a 10% feather, light sweep 1.6 s, warm glow + dark drop shadow).
- Every other line (channel name, genre/author, epigraph, outro line): real font **Cormorant Garamond** variable, weights 600/700 and
  italic 500/600, OFL (green tier), https://github.com/google/fonts/tree/main/ofl/cormorantgaramond, downloaded 2026-11-17.
  `check_glyphs.py` exit 0 for every string below. Never a plain generic sans.

## Title style block (gpt-image, model flare, quality medium, 1536x864, text-only prompt)
Lettering design on a pure solid black background (#000000) with nothing else in the frame. Text (verbatim): "THIÊN HÀNH KIỆN" on one
line, all capitals. Letters with marks: the Ê in THIÊN is E with a circumflex (a small roof, not a tilde); the À in HÀNH is A with a
grave accent; the Ệ in KIỆN is E with a dot below AND a circumflex, two separate marks both clearly visible. Lettering style: ornate
gilded display serif with high stroke contrast and a few subtle calligraphic swashes on the first T and the last N, brushed gold metal
with a bright top highlight and deep bronze shadow, thin dark outline, fine bevel, soft warm glow, like an engraved title plate for an
epic Chinese-fantasy war saga. Placement: centered, about 80 percent of the image width, generous empty black margin. Constraints: only
these characters, no other words, no subtitle, no author name, no frame, no background texture, no watermark.
Accent list pasted from `spell_marks.py`. No reference image was used; the look follows the gold title plate on the series thumbnails.

## Colours and wording (ivory `#F6E9C8`, secondary lines `#F3E7C2`)
- Intro (10.0 s, music only): logo badge + `CHÍNH DỊCH ĐƯỜNG` / title / `Truyện audio huyền huyễn · Tác giả Yến Lũy Sinh` /
  `Thiên hành kiện, quân tử dĩ tự cường bất tức` / `Dịch nghĩa: Trời vận hành mạnh mẽ, người quân tử tự cường không nghỉ. — trích Kinh Dịch`.
  No subscribe button.
- Outro (12.0 s, voice VieNeu Standard "Vinh"): title / `Hẹn gặp lại ở video tiếp theo` / logo badge + `CHÍNH DỊCH ĐƯỜNG`.
  No episode number (the clip is shared), so Tập 40 needs its own outro.

## Placement (1920x1080)
- Intro: logo 100 px + name 32 px (spacing .44 em) at the top; title 1100 px wide at (410, 205); genre line 40 px italic at y 436;
  epigraph 58 px (y 818) and translation 40 px italic (y 904), both on the dark foreground.
- Outro: title 640 px wide at (640, 112); line 50 px italic 600 at y 262; logo 66 px + name 30 px (spacing .34 em) in one row at y 342.
  Text stays inside x 640–1280. Keep x 60–620 and x 1300–1860 free around y 200–520 for the end-screen playlist and video tiles
  (size is an estimate; confirm it in YouTube Studio).

## Playlist podcast cover (2026-11-17, second version)
The first cover (one-line title, 1260 px wide, no character) was rejected as "text too small". Square 1536x1536, art generated at
1024x1024 and upscaled: protagonist bust on the right 60 %, title stacked on three lines `THIÊN` / `HÀNH` / `KIỆN` (same gold style
block, generated on 1024x1536, cropped to alpha) 700 px wide at left 56, bottom 262; `YẾN LŨY SINH` 46 px bold (spacing .3 em) at
bottom 168; logo 64 px + channel name 30 px at bottom 58, all centred under the title block. Left and bottom scrims keep it readable at
120 px. The character is described in text (no reference image: the broker is text-only), so his face is close to but not identical to
the thumbnails. Prompts and sources: Drive `CTA-nguon/`. Final and old covers: `0. TÀI LIỆU & BÁO CÁO/Playlist YouTube/` (old one in `cover-cu/`).

## Checks (measured vs viewed)
- Measured: `check_glyphs.py` exit 0 on all real-font strings; stream parameters and loudness of the finished clips.
- Viewed: Ê, À, Ệ of the lettering at 200%; every frame of the timeline sheets at half size. Not yet viewed at phone width.

## Source
Remotion project, prompts, fonts with OFL.txt, and the two illustrations: Drive `gdrive2` → `1. YOUTUBE AUDIO/2. THIÊN HÀNH KIỆN/CTA-nguon/`
(folder id in `~/.config/videotool/drive-roots.txt`, not in this public repo). The old CTA clips are in `9. LƯU TRỮ (CŨ)/CTA-old-261117/` on the same Drive.
