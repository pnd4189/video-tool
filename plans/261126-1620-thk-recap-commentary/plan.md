# Thiên Hành Kiện — chèn đoạn tóm tắt đầu và lời bình cuối vào Tập 4–6

**Ngày:** 26/11/2026 · **Người chốt:** chủ kênh · **Người làm:** Codex (vai render-only theo `AGENTS.md`)
**Lý do:** giảm rủi ro chính sách kiếm tiền của YouTube (mục *Inauthentic content* và *Reused content*,
trang https://support.google.com/youtube/answer/1311392, đọc ngày 26/11/2026): mỗi tập phải có phần kênh tự thêm,
không chỉ là đọc truyện của tác giả khác.

> **Cập nhật 26/11 21:10 — Drive đã sắp lại:** mọi tập nằm trong `2. 40 TẬP/Tập 0N - …/` trên `gdrive2` (gốc id: dòng `thien-hanh`
> trong `~/.config/videotool/drive-roots.txt`, máy M6, không đưa lên repo): nguồn ở thư mục tập, video đã dựng + mô tả + phụ đề + `binh-luan-ghim.txt` ở `outputs/`.
> Thư mục `YOUTUBE-UP/` và các thư mục `Tập 0N` ở gốc không còn. Playlist ở `0. TÀI LIỆU & BÁO CÁO/Playlist YouTube/`,
> mẫu mô tả ở `0. TÀI LIỆU & BÁO CÁO/template/`, lời tóm tắt/bình đã duyệt ở `0. TÀI LIỆU & BÁO CÁO/recap-loi-binh/`.
> Tập 4–6 đã xong (B1–B8). Dùng lại kế hoạch này cho tập mới thì thay đường dẫn theo cấu trúc trên.
> **Cập nhật 04/12:** thư mục local `~/.cache/videotool/thk-*` đã dọn; công cụ (Remotion, script) lưu ở Drive
> `0. TÀI LIỆU & BÁO CÁO/cong-cu/thk-tools-2026-12-04.tar.gz`. Quy tắc hiện hành: `references/recap-inserts.md`.
> **Tiêu đề (26/11):** tên file mp4 và trường Title = đúng dòng của tập trong
> `0. TÀI LIỆU & BÁO CÁO/Danh_Sach_Title_40_Tap_Thien_Hanh_Kien_2026-11-26_DANG-DUNG.md` (cũng là `title_source` trong
> `series.yaml`), không lấy tên thư mục tập hay file docx cũ.

> **Cập nhật 04/12 04:30:** Tập 7, 8, 10 đã dựng, chèn tóm tắt + lời bình và lên `outputs/` (đêm 03→04/12, Codex làm worker, Claude điều phối). Quy trình hiện nằm ở
> `.agents/skills/make-video/references/recap-inserts.md`; tập mới dùng nó thay cho file này. Tập 9 chưa dựng (nguồn ảnh bị viền lửa). Tiêu đề: danh sách 27/11 (`…2026-11-27_DANG-DUNG.md`) thay bản 26/11.

## Phạm vi

- **Làm:** Tập 4, 5, 6 (chưa đăng YouTube) được ghép thêm 2 đoạn, KHÔNG render lại phần truyện. Sửa mô tả của cả 6 tập.
  Viết sẵn bình luận ghim cho Tập 1–3.
- **Không làm:** đăng lại Tập 1–3; đụng Bình Thiên Sách; giọng thật; giọng thứ hai; render lại tập nào; sửa code,
  test, skill, reference, `AGENTS.md`, config trong repo (vai render-only). Mọi script tạm đặt ở
  `~/.cache/videotool/thk-recap/`.

## Quyết định đã chốt (không đổi)

1. **Một giọng duy nhất:** VieNeu Standard giọng `Vinh` cho mọi đoạn mới, giống giọng kể truyện.
2. **Xưng hô:** đoạn của kênh xưng "mình / các bạn". Người kể trong truyện xưng "ta". Không trộn.
3. **Không nhắc AI** trong lời đọc. Không tự giới thiệu, không nói "kênh dịch từ đâu".
4. **Đoạn đầu** (ngay sau intro CTA 10 s), 45–60 s. Câu mở đúng kiểu:
   `Xin chào các bạn, chào mừng các bạn đến với bộ truyện Thiên Hành Kiện trên kênh Chính Dịch Đường. Ở tập trước, …`
   rồi tóm tắt tập trước 3–4 câu, kết bằng câu mời vào tập này.
5. **Đoạn cuối** (ngay trước outro CTA 12 s), 60–90 s, theo thứ tự:
   một nhận định chỉ đúng với tập này → gợi mở tập sau (không spoil) → một câu hỏi cho người nghe.
6. **Luật lời bình:**
   - **Phép thử đổi tên:** đổi tên nhân vật mà đoạn bình vẫn dùng được cho tập khác thì viết lại.
   - Mỗi tập một góc khác nhau, chọn trong: một mệnh lệnh quân sự và cái giá của nó; lương thảo, đường tiếp tế;
     chỗ người kể tự biện hộ hoặc hiểu sai; động cơ chính trị của một liên minh; so với một trận trước trong bộ;
     một chỗ dịch đáng chú ý (bản dịch do chủ kênh tự làm từ tiếng Trung).
   - Không câu chung chung ("trận chiến thật căng thẳng"), không bịa chi tiết ngoài văn bản, không tiết lộ kết quả.
7. **Hình của đoạn mới:**
   - Mở mỗi đoạn bằng thẻ chữ "Tóm tắt tập trước" / "Góc nhìn & hẹn tập sau", đúng kiểu chữ vàng đã khóa trong
     `text-art-lock.md` (tựa = `title-gold.png`, chữ phụ = Cormorant Garamond).
   - Nền là ảnh minh họa của chính tập đó, có chuyển động chậm, phụ đề vàng chữ to ở dưới.
   - Nhạc nền nhẹ khoảng −30 dB dưới lời, cùng một chuyển nhịp ngắn khi vào và ra khỏi truyện.
8. **Mốc chương mới:** `Tóm tắt tập trước` và `Góc nhìn & hẹn tập sau`.

## Đầu vào (đã có sẵn)

| Thứ | Đường dẫn |
|---|---|
| Video hiện hành Tập 4–6 (đã có intro/outro CTA mới, 1080p) | Drive `gdrive2`, gốc thư mục id trong `~/.config/videotool/drive-roots.txt`, file `2. 40 TẬP/Tập 0N - …/outputs/Tập 0N - ….mp4`. Luôn dùng `rclone … --drive-root-folder-id <id>`, KHÔNG dùng đường dẫn tên (có thư mục trùng tên) |
| Phụ đề, mô tả hiện hành | cùng thư mục `outputs/`: `captions.youtube.srt`, `description.txt` |
| Mô tả bản soạn 17/11 | `~/.cache/videotool/thk-youtube/out/tap-0N-description.txt`; script tạo: `~/.cache/videotool/thk-youtube/build_descriptions.py` (dict `SUMMARY`, `RECAP` dùng lại làm ý tóm tắt) |
| Văn bản truyện từng tập (để viết tóm tắt, lời bình, gợi mở) | `gdrive2` `2. 40 TẬP/Tập 0N - …/thien-hanh-kien-00N_vi.txt` (cần Tập 3–7) |
| Ảnh minh họa từng tập | cùng thư mục tập, `Image/` và `Ảnh bìa Thumbnail-Intro/` |
| Dự án Remotion, font, chữ vàng | `~/.cache/videotool/thk-cta/remotion/` (`src/common.tsx` có sẵn `Hero`, `GoldTitle`, `Grain`, `Dust`, `FONT_CSS`) |
| Nhạc bộ truyện | `~/.cache/videotool/thk-series/Music/01-dem-yen.m4a`, `02-tra-chieu.m4a`, `03-song-nhe.m4a` |
| Công cụ ghép hôm 17/11 (tham khảo cách làm) | `~/.cache/videotool/thk-patch/patch_episode.py`, `batch.py`, `upload.py` |
| TTS | `ssh oracle-vps`; xem `~/thk-tts/run-thk.sh`. Lệnh: `B=$HOME/tts-bench; export PATH=$B/bin:$PATH HF_HOME=$B/hf; $B/venv-std/bin/python $B/code/tts_cli.py <file.txt> --engine vieneu --voice Vinh` (ra `.wav` + `.srt` cạnh file txt). Đặt file vào `~/thk-tts/recap/` |

## Các bước

### Giai đoạn A — soạn và duyệt (không ghi gì lên Drive)

- [x] **A1. Mô tả 6 tập:** từ `tap-0N-description.txt`, bỏ dòng `⏰ Truyện đăng đều đặn hàng ngày`, bỏ cụm
      `mọi yếu tố multimedia chỉ mang tính minh họa`, đổi dòng ghi công thành
      `• Bản dịch & biên tập: Chính Dịch Đường - dịch trực tiếp từ nguyên tác tiếng Trung.` Giữ nguyên phần còn lại.
      Ghi ra `~/.cache/videotool/thk-recap/desc/tap-0N-description.txt`.
- [x] **A2. Lời đọc Tập 4, 5, 6:** viết `tap-0N-dau.txt` và `tap-0N-cuoi.txt` theo quyết định 4–6, căn cứ văn bản
      truyện. Kèm cho mỗi tập 1 dòng: góc bình đã chọn và câu/đoạn trong truyện làm căn cứ. Viết thêm 3 bình luận
      ghim cho Tập 1–3 (một câu hỏi gắn sự kiện cụ thể của tập, không spoil).
- [x] **A3. Mẫu phát âm:** TTS giọng Vinh câu mở ở quyết định 4. Tải `.wav` về để chủ kênh nghe xem đọc đúng
      "Thiên Hành Kiện" và "Chính Dịch Đường" không.
- [x] **⛔ DỪNG:** đưa chủ kênh đọc toàn bộ A1–A2 và nghe A3. Chỉ sang giai đoạn B khi chủ kênh duyệt. Nếu sai
      phát âm: thử cách viết khác trong file txt (dấu phẩy, tách từ), không đổi giọng.

### Giai đoạn B — dựng và ghép (sau khi duyệt)

**26/11, hoàn tất Tập 4–6.** Chủ kênh đã duyệt vị trí mẫu màu `left`. Đã sửa, tạo lại giọng Vinh và bản trộn cho `tap-06-dau`, `tap-04-cuoi`, `tap-06-cuoi`. Cả sáu đoạn dùng bốn ảnh theo lời, chuyển mờ 0,72 giây và phụ đề 72 px. SPS/PPS khớp từng MP4 gốc và cả sáu đoạn giải mã thành công. Ba MP4 gốc đã khớp MD5 với Drive. Đã ghép cả ba tập, dời phụ đề và mốc chương, qua B7, ghi và đọc lại metadata bằng ExifTool. Đã đối chiếu MD5 9/9 file trong `outputs/` trên Drive theo phạm vi chủ kênh chốt. Bản gốc còn ở `in/`.

- [x] **B1. TTS** lời đã duyệt (giọng Vinh). Chuẩn hóa độ to lời về khoảng −15 LUFS, đỉnh ≤ −1,5 dBTP (2 lượt loudnorm,
      như `~/.cache/videotool/thk-cta/tools/make_audio.py`). Trộn nhạc nền mờ dưới lời.
- [x] **B2. Dựng hình** mỗi đoạn bằng Remotion (composition mới, không sửa Intro/Outro/Cover có sẵn), 1920×1080, 30 fps,
      đúng thời lượng audio. Soi chữ tiếng Việt ở 200 %.
- [x] **B3. Mã hóa đoạn mới** đúng thông số đã khớp SPS/PPS với các tập (đo được 17/11):
      `-c:v libx264 -preset faster -crf 20 -maxrate 12000k -bufsize 24000k -profile:v high -level:v 4.0 -pix_fmt yuv420p
      -color_range tv -colorspace bt709 -color_primaries bt709 -color_trc bt709 -r 30 -video_track_timescale 15360
      -c:a aac -b:a 256k -ar 48000 -ac 2`. So SPS/PPS của đoạn mới với file tập (cách so: xem `work/` và
      `patch_episode.py`). Không khớp thì DỪNG.
- [x] **B4. Tải Tập 4–6** từ Drive về `~/.cache/videotool/thk-recap/in/` (mỗi file ~2,2–2,4 GB; ổ còn ~190 GB).
- [x] **B5. Ghép, không mã hóa lại phần truyện:** file hiện là `[intro 10,0 s][truyện][outro 12,0 s]`.
      Kiểm có keyframe ngay tại 10,0 s (sai số ≤ 0,03 s) và tại (độ dài − 12,0 s). Cắt 3 khúc bằng stream copy theo số
      packet như `patch_episode.py`, rồi nối `intro + đoạn đầu + truyện + đoạn cuối + outro` bằng concat demuxer `-c copy`,
      `-movflags +faststart`.
- [x] **B6. Dời và bổ sung:**
  - `captions.youtube.srt`: mọi cue sau giây 10 cộng thêm độ dài đoạn đầu; thêm cue cho lời của hai đoạn mới.
  - Mốc chương trong `description.txt`:
    - `00:00 Giới thiệu`
    - `00:10 Tóm tắt tập trước`
    - các chương cộng thêm độ dài đoạn đầu
    - `Góc nhìn & hẹn tập sau` tại đầu đoạn cuối
  - Mốc chương dưới 1 giờ ghi kiểu `50:36`.
- [x] **B7. Kiểm tra** từng tập (in kết quả từng dòng):
  - `ffprobe`: h264 1920×1080 30 fps + aac 48 kHz.
  - Số khung hình bằng bản cũ cộng khung hình của 2 đoạn.
  - Nhịp khung hình đều quanh 4 chỗ nối (lệch ≤ 0,004 s).
  - `ffmpeg -v error` giải mã 40 s quanh mỗi chỗ nối không lỗi.
  - Độ to 2 đoạn mới khoảng −15 LUFS, độ to cả file khoảng −14 LUFS.
  - Xem tờ khung hình ở các chỗ nối.
- [x] **B8. Lên Drive:**
  - Trước khi ghi đè: sao lưu `description.txt` và `captions.youtube.srt` hiện hành vào `~/.cache/videotool/thk-recap/backup/`.
  - Mp4 cũ không sao lưu, vì bản gốc đang ở `in/`; chỉ xóa `in/` sau khi chủ kênh duyệt.
  - `rclone copyto` mp4, `description.txt`, `captions.youtube.srt` vào `outputs/` của Tập 4–6.
  - Bản mô tả Tập 1–3 giữ tại `desc/`. Phạm vi cập nhật Drive chốt ở `outputs/` của Tập 4–6.
  - So MD5 máy chủ và local từng file.

## Dừng và hỏi chủ kênh chỉ khi

- Chưa có duyệt cho A1–A3.
- Không có keyframe đúng chỗ, hoặc SPS/PPS không khớp.
- Một bước kiểm tra ở B7 không đạt mà không hiểu vì sao.
- Một thao tác sẽ ghi đè file nào khác ngoài `outputs/` của tập đang làm.

## Báo cáo cuối (tiếng Việt, ngắn)

- Độ dài mới từng tập.
- Kết quả B7.
- MD5 đã khớp.
- Đường dẫn file mô tả và bình luận ghim cho Tập 1–3 để chủ kênh dán vào Studio.
- Những gì chưa làm.

Sau khi xong, việc đưa bước này vào `/make-video` cho Tập 7 trở đi do Claude làm (cần sửa code, ngoài vai Codex).
