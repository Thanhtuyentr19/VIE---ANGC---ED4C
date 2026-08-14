# ED4C — Engineering Design for Community · Landing Page

Trang landing một file cho Module 5 của ANGC 2026.
Nội dung lấy từ **Masterplan STEAM International Competition 10/2026**.

## Lịch trình ED4C — chung với các module khác

ED4C thi **cùng ngày** với ICODE, AI Tech4Good và AIGC: **03–04/10/2026 tại Đà Nẵng**. (Ghi chú cũ trong README này về một lịch riêng "12–14/07" là sai — đã xác nhận và sửa lại, xem mục "Đã hiệu chỉnh" bên dưới.)

| Mốc | Thời gian |
|---|---|
| Giới thiệu (trực tuyến) | 14/07/2026 |
| Chuỗi tập huấn | 20/07–02/08 · 07/09–20/09/2026 |
| Tư vấn dự án | 03/08–26/09/2026 |
| Hoàn thiện prototype tại LYDINC Makerspace | 27/09/2026 |
| **Vòng thi quốc tế tại Đà Nẵng** | **03 – 04 / 10 / 2026** |

Đồng hồ đếm ngược trên trang đặt theo mốc **03/10/2026**.

## 13 phần trong trang

1. Hero + video giới thiệu
2. Đếm ngược tới 03/10/2026
3. Giới thiệu module + **10 số liệu** (30+ năm · 10.000+ học sinh · 40+ trường ĐH · 17 SDGs · 1,6 triệu+ người hưởng lợi…)
4. **Gallery** — 7 ảnh thật từ chương trình EPICS High (ASU & DOW Vietnam) và LYDINC Makerspace
5. 5 giá trị học sinh nhận được
6. Thể lệ 4 bước
7. **5 tiêu chí đánh giá** (đồng thời là 5 hạng mục giải)
8. **6 buổi tập huấn** theo đúng quy trình thiết kế kỹ thuật
9. **ED4C for Kids** — nhóm 5–7 và 8–11 tuổi, 10 dạng sản phẩm, 8 chủ đề gợi ý
10. Giải thưởng: Overall + 4 hạng mục + chứng nhận
11. Chi phí
12. Lịch trình 5 mốc từ giới thiệu đến vòng thi quốc tế
13. Các module khác · Liên hệ · Footer

## 5 tiêu chí đánh giá

1. **Community Impact** — tác động cộng đồng
2. **Engineering Design** — chất lượng thiết kế kỹ thuật
3. **Solution & Prototype** — giải pháp và mẫu thử
4. **Presentation & Communication** — trình bày
5. **Overall / Top Ranked Teams** — xếp hạng chung

Mỗi tiêu chí đồng thời là một hạng mục giải, nên đội mạnh ở một mặt vẫn được ghi nhận.

## Deploy

- Repo: https://github.com/Thanhtuyentr19/ENG---ANGC---ED4C
- Vercel (live): **https://eng-angc-ed4c.vercel.app/**

### Nhúng vào Google Sites — ĐÃ XÁC NHẬN QUA THỰC TẾ (2026-08-14)

Đã kiểm tra trực tiếp trang đã xuất bản (`lydinc.net/.../module-ed4c`) bằng browser thật:
Google Sites **"Nhúng mã"** đưa nội dung qua khung sandbox riêng của Google
(`gstatic.com/atari/embeds/...` → `*.googleusercontent.com/embeds/...`), và khung
sandbox đó **chỉ nhận một thẻ `<iframe>` trần, không hỗ trợ `<div>` bọc ngoài hay
`<script>` đi kèm**. Dán cả script tự co giãn chiều cao (`postMessage`) khiến Google
Sites không parse được — kết quả là nó không gửi request nào tới Vercel cả (kiểm
chứng bằng cách bắt toàn bộ network request trên trang thật: 0 request nào chứa
`vercel.app`).

**Cách làm đúng:** Chèn → Nhúng → tab **"Nhúng mã"**, dán **đúng một dòng iframe**
này thôi (không thêm div/script gì khác):

```html
<iframe src="https://eng-angc-ed4c.vercel.app/" style="border:0;" title="ED4C — Engineering Design for Community · ANGC 2026" loading="lazy"></iframe>
```

Sau khi chèn, Google Sites sẽ hiện khung với 8 chấm xanh ở viền — **kéo tay cầm dưới
cùng xuống** để tăng chiều cao khung (vì auto-resize qua script không chạy được ở
đây). Chiều cao trang thật đo được (2026-08-14): **~10 700px ở màn hình rộng, tới
~18 500px ở màn hình điện thoại** (trang co giãn theo bề rộng khung nhúng). Nên đặt
khung khoảng **19 000px** để không bị cắt nội dung ở điện thoại — sẽ dư khoảng trắng
phía dưới trên màn hình rộng, đó là đánh đổi không tránh được với cách nhúng này.

## Đã hiệu chỉnh (2026-08-07)

README bản trước ghi ED4C chạy lịch riêng "12–14/07/2026", trong khi code (đếm ngược + Timeline) lại dùng "03–04/10/2026" — hai nguồn lệch nhau. Đã hỏi lại và xác nhận: **03–04/10/2026 mới đúng**, ghi chú "12/07" là sai. Xử lý:

- Giữ nguyên đếm ngược (`cdRoot`, target `2026-10-03T08:00:00+07:00`) và Timeline 5 mốc như code gốc — không đổi
- Sửa README cho khớp với code, xoá ghi chú sai về lịch riêng
- Thêm phần **Gallery** với 7 ảnh thật (EPICS High / LYDINC Makerspace), đã nén (~9.4MB → ~1.2MB) và đổi tên mô tả, cùng pattern `.gallery` đang dùng ở module DEV

## CẦN BỔ SUNG TRƯỚC KHI CÔNG BỐ

| Chỗ | Vấn đề |
|---|---|
| **Link form đăng ký** | Masterplan để trống — hiện đang là `href="#"` ở 4 chỗ |
| **Nhóm Zalo riêng** | Chưa có — đang dùng Zalo LYDINC chung |
| **Chi phí** | Masterplan để trống cột này cho ED4C; trang đang dùng $18 theo bảng chi phí chung, **cần xác nhận** |
| **Chi phí ED4C for Kids** | Chưa rõ có khác không |
| `images/ed4c-logo.png` | chưa có logo |
| `images/lydinc-logo.png` | chưa có logo |
