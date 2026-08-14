# ED4C — Thiết kế Kỹ thuật vì Cộng đồng · Trang Landing (bản Tiếng Việt)

Trang landing một file cho Module 5 của ANGC 2026 — **bản tiếng Việt**, dịch từ bản gốc tiếng Anh
tại [ENG---ANGC---ED4C](https://github.com/Thanhtuyentr19/ENG---ANGC---ED4C).
Nội dung lấy từ **Masterplan STEAM International Competition 10/2026**.

## Lịch trình ED4C — chung với các module khác

ED4C thi **cùng ngày** với ICODE, AI Tech4Good và AIGC: **03–04/10/2026 tại Đà Nẵng**.

| Mốc | Thời gian |
|---|---|
| Giới thiệu (trực tuyến) | 14/07/2026 |
| Chuỗi tập huấn | 20/07–02/08 · 07/09–20/09/2026 |
| Tư vấn dự án | 03/08–26/09/2026 |
| Hoàn thiện prototype tại LYDINC Makerspace | 27/09/2026 |
| **Vòng thi quốc tế tại Đà Nẵng** | **03 – 04 / 10 / 2026** |

Đồng hồ đếm ngược trên trang đặt theo mốc **03/10/2026**.

## 12 phần trong trang

1. Hero + video giới thiệu
2. Đếm ngược tới 03/10/2026
3. Giới thiệu module + **10 số liệu** (30+ năm · 10.000+ học sinh · 40+ trường ĐH · 17 SDGs · 1,6 triệu+ người hưởng lợi…)
4. 5 giá trị học sinh nhận được
5. Thể lệ 4 bước
6. **5 tiêu chí đánh giá** (đồng thời là 5 hạng mục giải)
7. **6 buổi tập huấn** theo đúng quy trình thiết kế kỹ thuật
8. **ED4C for Kids** — nhóm 5–7 và 8–11 tuổi, 10 dạng sản phẩm, 8 chủ đề gợi ý
9. Giải thưởng: Overall + 4 hạng mục + chứng nhận
10. Chi phí
11. Lịch trình 5 mốc từ giới thiệu đến vòng thi quốc tế
12. Các module khác · Liên hệ · Footer

## 5 tiêu chí đánh giá

1. **Community Impact** — tác động cộng đồng
2. **Engineering Design** — chất lượng thiết kế kỹ thuật
3. **Solution & Prototype** — giải pháp và mẫu thử
4. **Presentation & Communication** — trình bày
5. **Overall / Top Ranked Teams** — xếp hạng chung

Mỗi tiêu chí đồng thời là một hạng mục giải, nên đội mạnh ở một mặt vẫn được ghi nhận.

## Deploy

- Repo: https://github.com/Thanhtuyentr19/VIE---ANGC---ED4C
- Vercel (live): **chưa deploy — xem hướng dẫn bên dưới**

### Deploy lên Vercel

Repo này chưa được import vào Vercel. Cách nhanh nhất:

1. Đăng nhập [vercel.com](https://vercel.com) → **Add New → Project**.
2. Chọn repo GitHub `Thanhtuyentr19/VIE---ANGC---ED4C` (import từ GitHub, không cần cấu hình build — đây là site tĩnh HTML/CSS).
3. Deploy. Vercel sẽ cấp một URL dạng `https://vie-angc-ed4c.vercel.app/` (hoặc tương tự) — cập nhật URL thật vào mục "Vercel (live)" ở trên và vào đoạn nhúng bên dưới.

`vercel.json` trong repo đã bật sẵn header `Content-Security-Policy: frame-ancestors *` để trang có thể nhúng iframe trong Google Sites.

### Nhúng vào Google Sites

Cách nhúng đã được xác nhận qua thực tế trên bản ENG (2026-08-14): Google Sites **"Nhúng mã"**
hỗ trợ đầy đủ cấu trúc div + iframe + script bên dưới. Trên trang Google Sites của bản tiếng Việt,
Chèn → Nhúng → tab **"Nhúng mã"**, dán đoạn sau (nhớ thay `URL_VERCEL_THAT` bằng URL Vercel thật
sau khi deploy ở bước trên):

```html
<div style="width:100%;">
  <iframe
    id="ed4c-embed-iframe"
    src="URL_VERCEL_THAT"
    title="ED4C — Thiết kế Kỹ thuật vì Cộng đồng · ANGC 2026"
    style="width:100%;height:2600px;border:0;display:block;"
    loading="lazy">
  </iframe>
</div>
<script>
(function () {
  var iframe = document.getElementById('ed4c-embed-iframe');
  window.addEventListener('message', function (e) {
    var h = null;
    if (e.data && typeof e.data === 'object' && e.data.type === 'resize-iframe') {
      h = e.data.height;
    } else if (typeof e.data === 'string' && e.data.indexOf('height:') === 0) {
      h = parseInt(e.data.slice(7), 10);
    } else if (typeof e.data === 'number') {
      h = e.data;
    }
    if (h && !isNaN(h) && iframe) {
      iframe.style.height = h + 'px';
    }
  });
})();
</script>
```

Ô xem trước trong hộp thoại "Nhúng từ web" luôn hiện icon vỡ dù mã đúng — đó là giới
hạn của khung preview nhỏ, không phản ánh kết quả thật. Cứ bấm **Chèn**, rồi
**Xuất bản** để kiểm tra bằng trang thật.

## Refactor sang bản tiếng Việt (2026-08-14)

- Dịch toàn bộ nội dung hiển thị của `index.html` sang tiếng Việt (title, meta, hero, đếm ngược,
  giới thiệu, giá trị, thể lệ, tiêu chí đánh giá, tập huấn, ED4C for Kids, giải thưởng, chi phí,
  lịch trình, module khác, liên hệ). `<html lang>` đổi từ `en` sang `vi`.
- Thanh ngôn ngữ (`langbar`) đổi trạng thái: **VIE** đang active, nút **ENG** trỏ sang bản tiếng
  Anh đã deploy tại `https://eng-angc-ed4c.vercel.app/` — nên thay bằng URL trang Google Sites bản
  ENG thật nếu bạn có (hiện chưa xác minh được slug chính xác của trang ENG trên lydinc.net).
- **Xoá `styles.css`**: file này không hề được `index.html` liên kết tới (`index.html` dùng
  `<style>` inline riêng) và có nội dung hoàn toàn khác — một bản CSS mẫu (`.nav`, `.hero-shell`…)
  không liên quan gì đến trang ED4C. Đây là code chết còn sót lại từ bản nháp trước, đã dọn bỏ.
- **Sửa mục "13 phần trong trang" → "12 phần"**: README bản cũ liệt kê một phần **Gallery** với
  7 ảnh thật trong `images/`, nhưng phần này **không hề tồn tại** trong `index.html` — README ghi
  sai so với code thực tế. Các ảnh gallery trong `images/` (ed4c-epics-*.jpg, ed4c-makerspace-*.jpg…)
  hiện không được trang nào tham chiếu tới; nếu muốn dùng lại cần thêm một section gallery mới.

## CẦN BỔ SUNG TRƯỚC KHI CÔNG BỐ

| Chỗ | Vấn đề |
|---|---|
| **Deploy Vercel** | Repo VIE chưa được import vào Vercel — cần làm theo hướng dẫn ở trên |
| **URL trang ENG trên Google Sites** | Chưa xác minh được slug thật để gắn vào nút ENG trên langbar |
| **Nhóm Zalo riêng** | Chưa có — đang dùng Zalo LYDINC chung |
| **Chi phí** | Masterplan để trống cột này cho ED4C; trang đang dùng $18 theo bảng chi phí chung, **cần xác nhận** |
| **Chi phí ED4C for Kids** | Chưa rõ có khác không |
| `images/ed4c-logo.png` | chưa có logo |
| `images/lydinc-logo.png` | chưa có logo |
| **Ảnh trong `images/`** | 7 ảnh gallery hiện không được trang nào dùng tới — cân nhắc thêm section hoặc xoá nếu không cần |
