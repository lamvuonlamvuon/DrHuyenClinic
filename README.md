# Phòng khám Sản phụ khoa Cảm Xúc – ThS.BS Trần Thu Huyền

Website giới thiệu Phòng khám Sản phụ khoa Cảm Xúc.

- Địa chỉ: 196A Lê Trọng Tấn, Phương Liệt, Hà Nội
- Hotline: 0989 239 115 · 0987 355 734
- Fanpage: https://www.facebook.com/bsthuhuyentran.sanphukhoa/

## Cấu trúc

```
index.html        Trang chủ (HTML + CSS + JS trong một file)
assets/logo.jpg   Logo phòng khám
assets/posts.js   Bài viết kiến thức & tin tức (lấy từ fanpage)
```

## Xem trang

Mở `index.html` bằng trình duyệt, không cần cài đặt gì.

## Thêm bài viết

Mở `assets/posts.js`, chép một khối `{ ... }` có sẵn rồi sửa `slug` (không dấu, không trùng),
`title`, `cat` (Thai kỳ / Siêu âm & sàng lọc / Dinh dưỡng / Phòng khám), `excerpt` và `body` (HTML).
Mỗi bài có link riêng dạng `index.html#bai/<slug>`.

## Việc còn lại

- Form đặt lịch chưa gửi dữ liệu đi đâu (cần nối Google Sheets / email / Zalo).
- Lịch khám thay đổi theo tuần, cần cập nhật trong `index.html`.
