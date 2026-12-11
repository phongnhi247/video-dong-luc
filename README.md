# video-dong-luc — Bộ dựng video động lực dọc 9:16

Bộ skill và công cụ để AI (Claude Code, Codex, Google Antigravity qua Orca) dựng video người nói: cắt lặp/vấp/khoảng lặng có bảng duyệt, transcript căn thời gian từng chữ, quét mặt đặt phụ đề, gợi ý phương án theo phong cách, rồi xuất sang CapCut hoặc render MP4 bằng code (HyperFrames).

Gồm đủ bộ lõi dựng video và phong cách `03-obsidian-glass` (thẻ kính đen mờ, dọc 9:16) dành cho video động lực, thói quen, kỷ luật. Mỗi kênh tự tạo hồ sơ riêng trong `kenh/` theo mẫu `docs/mau-ho-so-kenh.md`.

## Có gì bên trong

| Nhóm | Skill / công cụ |
|---|---|
| Quy trình trọn gói | `lam-video` (input → cắt → phương án → CapCut/MP4), `edit-video`, `short-form-edit` |
| Cắt | `cut-silences`, `cut-mistakes`, `scripts/detect-retakes.py` (lặp, vấp, ậm ừ, khoảng lặng; `--cuts` cắt theo bảng đã duyệt), `scripts/stumble-check/detect_stumbles.py` (chữ bị Whisper nuốt) |
| Transcript | `scripts/transcribe-whisperx.py`: faster-whisper + whisperX chỉ-căn-thời-gian, chạy offline (`whisperx-align/`) |
| Dựng bằng code | `hyperframes`, `gsap`, `hyperframes-cli`, `hyperframes-registry`, `hyperframes-video-beats`, `make-a-video`, `motion-showreel`, `website-to-hyperframes`, `video-storytelling` |
| Phong cách | `style-library` (**03-obsidian-glass** cho video động lực, thêm card Vox, Kallaway + khung `_blueprint`), `style-templates`, `docs/phong-cach-video/` (4 gói, mỗi gói có mục "Thông số cho lam-video"), `viet-video-style`, `docs/shotcraft-the-cong-thuc-shot.md` |
| Âm thanh | `models/sfx/` (8 SFX tự tạo), `npm run polish:audio` (lọc tạp âm, −14 LUFS) |
| Hình | Quét mặt + vùng phụ đề (`detect-face-safezone.py`), tách nền (`npm run remove-bg`, tự tải mô hình RVM), làm đẹp da |
| Xuất | `npm run export:capcut` (zoom, keyframe, phụ đề màu, SFX), `cutcli/` (tạo draft CapCut), HyperFrames render |
| Viết | `humanizer` (sửa văn bớt giọng AI cho kịch bản, caption) |
| Phân tích video mẫu | Hướng dẫn cài rea-video bản đã soát: `docs/cai-rea-video.md` |

## Cài đặt (Windows)

Cần sẵn: git, Node.js 20+, ffmpeg, [uv](https://docs.astral.sh/uv/). Có card NVIDIA thì nhanh hơn nhiều; không có vẫn chạy bằng CPU.

```powershell
git clone https://github.com/phongnhi247/video-dong-luc.git D:\video\dong-luc
cd D:\video\dong-luc
powershell -ExecutionPolicy Bypass -File scripts/cai-dat.ps1
```

Đặt repo ở đường dẫn ngắn (ví dụ `D:\video\dong-luc`): Windows giới hạn đường dẫn 260 ký tự và whisperX có file nằm rất sâu; lệnh cài sẽ dừng nếu thư mục dài quá 60 ký tự mà máy chưa bật đường dẫn dài.

Lệnh cài làm 4 việc: gói Node, môi trường Python `.venv`, whisperX riêng trong `whisperx-align/.venv` (kèm mô hình tiếng Việt `dragonSwing/wav2vec2-base-vietnamese`), và đồng bộ skill sang `.agents/skills/`.

## Dùng với AI

- **Claude Code:** mở thư mục repo, skill nằm ở `.claude/skills/`.
- **Codex / Google Antigravity (kể cả qua Orca):** skill nằm ở `.agents/skills/` (Antigravity đọc thư mục này trong workspace). Sửa skill ở `.claude/skills/` rồi chạy `npm run sync:skills`.
- Nói tự nhiên, ví dụ: "dựng video trong input/video-3 theo lam-video, kênh <ten-kenh>".

## Thư mục làm việc

```text
dong-luc/                  # repo này (mở thư mục này trong Orca / Antigravity)
├── kenh/<ten-kenh>.md     # hồ sơ kênh (chép từ docs/mau-ho-so-kenh.md): phong cách mặc định + luật KAIZEN, AI tự ghi thêm sau mỗi video
├── input/<ten-video>/     # video gốc, ảnh, kịch bản (không đẩy lên git)
└── output/<ten-video>/    # thành phẩm (không đẩy lên git)
```

## Âm thanh và nhạc

Repo chỉ kèm 8 SFX tự tạo. Kho SFX lớn (ví dụ bộ Quạ HD) và nhạc nền phải tự tải theo giấy phép của nơi phát hành, đặt vào `models/sfx/qua-hd/` và `models/bgm/`; hai thư mục này không được đưa lên git.

## Giấy phép

- Phần gốc từ Herk Edit Kit: MIT + giấy phép dùng trong `licenses/` (giữ nguyên khi phát tán lại). HyperFrames: `licenses/HYPERFRAMES-LICENSE`.
- Mô hình tách nền RVM tải từ bản phát hành gốc của [RobustVideoMatting](https://github.com/PeterL1n/RobustVideoMatting) theo giấy phép của dự án đó, không kèm trong repo.
- Mô hình căn thời gian `dragonSwing/wav2vec2-base-vietnamese`: Apache-2.0.
- rea-video, cutcli (`cut_cli` trên npm) và các công cụ bên thứ ba khác theo giấy phép riêng của chúng.
