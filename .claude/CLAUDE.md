# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

---

# Daogia RAG – Schema và Hướng Dẫn Wiki

## Mục Đích

Knowledge base tổng hợp toàn bộ tri thức từ ~1,233 bài viết Facebook của Khai Huyền (còn gọi là Khai Nguyên) — một người thầy Đạo Gia Việt Nam (page: vothuongnguyenthuy).

**Mục tiêu:** Kết nối các mảnh tri thức rải rác thành bức tranh toàn diện, mạch lạc về Đạo Gia theo tư tưởng đích thực của thầy — không phải Đạo Gia sách vở hay tín ngưỡng đại chúng.

**Nguyên tắc cốt lõi:**
- Trung thực với những gì thầy đã viết. Không suy diễn, không thêm quan điểm từ nguồn ngoài.
- Khi thầy mâu thuẫn với Đạo Gia phổ thông → ghi nhận đây là quan điểm đặc sắc của thầy, không "sửa" theo sách.
- Khi thầy cập nhật hoặc mâu thuẫn với bài viết trước của chính thầy → ghi chú rõ sự tiến hóa tư duy.
- Nội dung cross-link nhiều chiều — một khái niệm thường liên quan 5–10 trang khác.

---

## Cấu Trúc Thư Mục

```
daogia-rag/
├── raw/                    # Nguồn gốc (KHÔNG sửa đổi)
├── wiki/
│   ├── index.md            # Chỉ mục toàn bộ wiki
│   ├── log.md              # Nhật ký hoạt động (append-only)
│   ├── tong-quan.md        # Tổng quan tư tưởng của thầy
│   ├── vu-tru-quan/        # Vũ trụ quan — cấu trúc thực tại
│   ├── nang-luong-sinh-ly/ # Giải phẫu năng lượng — kinh mạch, khí, thân thể
│   ├── tu-luyen/           # Tu luyện — phương pháp, giai đoạn, nguyên tắc
│   ├── thuc-the/           # Thực thể — thần linh, linh hồn, cõi giới
│   ├── lich-su-tam-linh/   # Lịch sử tâm linh — tái sinh, long mạch Việt Nam
│   ├── ung-dung/           # Ứng dụng — giàu có, sức khỏe, tình duyên, phong thủy
│   ├── phan-bien/          # Phản biện — nơi thầy bác bỏ quan điểm sai lầm
│   ├── dich-vu/            # Dịch vụ — các dịch vụ thầy cung cấp
│   └── nguon/              # Tóm tắt từng bài raw đã xử lý
└── .claude/CLAUDE.md
```

---

## Danh Mục Wiki Chi Tiết

### `vu-tru-quan/` — Vũ Trụ Quan
Cấu trúc thực tại theo thầy: các tầng cõi, nguồn gốc vũ trụ, âm dương, bản thể học.
*Ví dụ:* `dao.md`, `am-duong.md`, `thai-cuc.md`, `ngu-hanh.md`, `bat-quai.md`, `cac-tang-coi.md`

### `nang-luong-sinh-ly/` — Năng Lượng Sinh Lý
Giải phẫu tâm linh: kinh mạch, khí, các trung tâm năng lượng, thần thức.
*Ví dụ:* `trung-mach.md`, `long-mach.md`, `khi.md`, `luan-xa.md`, `duong-than.md`, `hon-phach.md`, `chung-sinh-co.md`

### `tu-luyen/` — Tu Luyện
Phương pháp thực hành: thiền, công phu, kinh chú, các pháp cụ thể.
*Ví dụ:* `nguyen-tac-tu-dao.md`, `thien.md`, `cong-phu.md`, `kiem-phap.md`, `kinh-chu.md`, `khai-nhan.md`, `chan-duong.md`, `sinh-co.md`, `tang-hon-ky-phach.md`

### `thuc-the/` — Thực Thể
Thần linh, linh hồn, chúng sinh phi nhân, cõi giới cụ thể.
*Ví dụ:* `lao-tu.md`, `ngoc-hoang.md`, `kim-mau.md`, `lieu-hanh.md`, `ho-ly.md`, `quy.md`, `to-tien.md`, `ton-ngo-khong.md`

### `lich-su-tam-linh/` — Lịch Sử Tâm Linh
Tái sinh nhân vật lịch sử, long mạch quốc gia, chiến tranh tâm linh, chu kỳ nghiệp lực.
*Ví dụ:* `long-mach-viet-nam.md`, `tai-sinh-lich-su.md`, `chien-tranh-tam-linh.md`, `hoanh-sa-truong-sa.md`

### `ung-dung/` — Ứng Dụng Thực Tế
Cách áp dụng tri thức vào đời sống: giàu có, sức khỏe, tình duyên, phong thủy, nuôi dạy con.
*Ví dụ:* `giau-co.md`, `suc-khoe.md`, `tinh-duyen.md`, `phong-thuy.md`, `gia-tien-mo.md`, `nuoi-day-con.md`

### `phan-bien/` — Phản Biện (Độc Lập)
Nơi thầy phê phán và bác bỏ quan điểm từ các truyền thống khác. Mỗi trang tập trung một đối tượng, có cross-link sang khái niệm tương ứng trong wiki.
*Ví dụ:* `dao-mau.md`, `phat-giao.md`, `cao-dai.md`, `dao-giao-trung-quoc.md`, `kito-giao.md`, `giao-vien-gia.md`

### `dich-vu/` — Dịch Vụ
Các dịch vụ thầy cung cấp — tiết lộ những gì thầy cho là có thể hành động được trong thực tế.
*Ví dụ:* `tu-van-giau-co.md`, `sinh-co.md`, `tang-hon-ky-phach.md`, `khai-nhan.md`, `chan-duong.md`

### `nguon/` — Tóm Tắt Nguồn
Một file per bài raw đã xử lý. Tên file: slug từ tên file raw (bỏ ngày đầu, bỏ dấu tiếng Việt, dấu cách thành `-`).

---

## Format Trang Wiki

### Trang Khái Niệm / Thực Hành / Thực Thể / Lịch Sử / Ứng Dụng

```markdown
---
type: concept|practice|entity|history|application
tags: [tag1, tag2]
sources: [slug-nguon-1, slug-nguon-2]
updated: YYYY-MM-DD
---

# Tên

Định nghĩa một câu theo cách thầy hiểu — không phải định nghĩa bách khoa.

## Quan Điểm Của Thầy

Nội dung chi tiết. Trích dẫn trực tiếp bằng blockquote khi cần.

## Liên Kết

- [[vu-tru-quan/dao]] — lý do liên kết
- [[phan-bien/dao-mau]] — tương phản như thế nào

## Điểm Đặc Sắc

Những điểm thầy dạy khác biệt so với Đạo Gia phổ thông hoặc tôn giáo khác.

## Tiến Hóa Tư Tưởng

*(Chỉ điền nếu thầy cập nhật quan điểm qua các bài viết)*

## Nguồn

- [[nguon/slug]] — tóm tắt liên quan
```

### Trang Phản Biện (`phan-bien/`)

```markdown
---
type: critique
target: [tên đối tượng bị phê phán]
tags: [tag1, tag2]
sources: [slug-nguon-1]
updated: YYYY-MM-DD
---

# Phản Biện: [Đối Tượng]

## Thầy Phê Phán Điều Gì

## Lập Luận Của Thầy

Chi tiết phân tích của thầy, có trích dẫn.

## Quan Điểm Đúng Đắn Theo Thầy

## Liên Kết Với Tư Tưởng Thầy

## Nguồn
```

### Trang Dịch Vụ (`dich-vu/`)

```markdown
---
type: service
tags: [tag1]
sources: [slug-nguon-1]
updated: YYYY-MM-DD
---

# Dịch Vụ: [Tên]

## Dịch Vụ Này Là Gì

## Đối Tượng Phù Hợp

## Cơ Chế (Theo Thầy)

Khái niệm nào trong wiki hỗ trợ dịch vụ này.

## Giá / Hình Thức

*(Giá thay đổi theo thời gian — ghi rõ bài nào, thời điểm nào)*

## Kết Quả Được Ghi Nhận

## Liên Kết

## Nguồn
```

### Trang Nguồn (`nguon/`)

```markdown
---
type: source
raw: tên-file-raw-gốc.md
date: YYYY-MM-DD
url: https://facebook.com/...
---

# [Tên bài]

## Nội Dung Chính

Tóm tắt 3–5 điểm cốt lõi thầy chia sẻ.

## Loại Bài

concept | practice | qa | service | warning | critique | misc

## Khái Niệm / Chủ Đề Liên Quan

- [[vu-tru-quan/thai-cuc]] — lý do
- [[phan-bien/dao-mau]] — lý do

## Trích Dẫn Đáng Chú Ý

> "Câu trực tiếp đặc sắc từ bài"

## Ghi Chú

*(Mâu thuẫn, tiến hóa quan điểm, hoặc điểm chưa rõ cần theo dõi)*
```

---

## Luồng Làm Việc

### 1. Ingest — Xử Lý Bài Mới

1. Đọc bài raw đầy đủ
2. Thảo luận với người dùng nếu bài phức tạp
3. Viết trang nguồn → `wiki/nguon/[slug].md`
4. Cập nhật / tạo mới các trang chủ đề liên quan (có thể 10–20 trang)
5. Cập nhật `wiki/index.md`
6. Cập nhật `wiki/tong-quan.md` nếu bài ảnh hưởng đáng kể đến bức tranh tổng thể
7. Ghi vào `wiki/log.md` → `## [YYYY-MM-DD] ingest | Tên bài`

**Quy tắc:** Không xóa nội dung cũ. Mâu thuẫn với bài trước → thêm section "Tiến Hóa Tư Tưởng", không ghi đè.

### 2. Query — Trả Lời Câu Hỏi

1. Đọc `wiki/index.md` trước để xác định trang liên quan
2. Đọc các trang liên quan
3. Tổng hợp câu trả lời với trích dẫn `[[đường-dẫn]]`
4. Nếu câu trả lời có giá trị lâu dài → hỏi người dùng có muốn lưu thành trang wiki mới không
5. Ghi log nếu được lưu: `## [YYYY-MM-DD] query | Câu hỏi`

### 3. Lint — Kiểm Tra Sức Khỏe Wiki

- Tìm trang mồ côi (không có inbound links)
- Tìm khái niệm xuất hiện nhiều nhưng chưa có trang riêng
- Tìm mâu thuẫn nội tại chưa ghi nhận
- Đề xuất nguồn nên ingest tiếp theo
- Ghi log: `## [YYYY-MM-DD] lint | Tóm tắt`

---

## Quy Ước

- **Ngôn ngữ:** Tiếng Việt toàn bộ
- **Thuật ngữ:** Giữ nguyên Hán-Việt kỹ thuật (Đạo, Khí, Long Mạch, Thuần Dương, Dương Thần...)
- **Liên kết:** `[[đường-dẫn/tên-file]]` chuẩn Obsidian
- **Trích dẫn:** Blockquote `>` cho lời thầy trực tiếp
- **Tên file wiki:** Chữ thường, dấu `-`, không dấu tiếng Việt (ví dụ: `duong-than.md`)
- **Slug nguồn:** Bỏ ngày đầu tên file raw, bỏ ký tự đặc biệt, thay dấu cách bằng `-`, viết thường

## Phân Biệt Quan Trọng

| Thuật ngữ | Ý nghĩa theo thầy |
|---|---|
| Đạo Gia | Tu luyện cá nhân, dòng truyền thừa |
| Đạo Giáo | Tôn giáo có tổ chức — thầy phê phán |
| Chính | Đúng đắn, thuận với nguyên lý vũ trụ |
| Tà | Lệch lạc, bất kể ý định tốt hay xấu |
| Mệnh | Số phận được giao — có thể thay đổi |
| Cách Mệnh | Chủ động thay đổi số phận |
| Duyên | Duyên lành, mối liên kết thuận |
| Nghiệp | Nợ nghiệp, mối ràng buộc |

---

## Ngữ Cảnh Quan Trọng

- **Tác giả nguồn:** Khai Huyền / Khai Nguyên — người thầy Đạo Gia Việt Nam
- **Đội nhóm:** Ad Thu, Ad Văn Thành — cộng sự, không phải thầy, không có thẩm quyền dạy
- **Nguồn:** ~1,233 bài Facebook, nhiều bài không có ngày (0000-00-00)
- **Đặc điểm nội dung:** Thực dụng, phê phán tôn giáo tổ chức, tích hợp thần kinh học, cung cấp dịch vụ thương mại
- **Cảnh báo phân loại:** Phân biệt bài tri thức thực sự với bài thông báo dịch vụ / quảng cáo
- **Số nguồn đã xử lý:** Theo dõi tại `wiki/index.md` phần "Nguồn Đã Xử Lý"