# Kho Video – Lưu trữ video YouTube (Node.js + Express + MongoDB)

Ứng dụng web lưu và quản lý danh sách video YouTube cá nhân, kèm ghi chú cho từng video. Dự án dùng để thực hành Node.js theo mô hình MVC (theo khóa học Node.js của F8).

## Tính năng

- **Danh sách video** ở trang chủ. Ảnh thu nhỏ được lấy tự động từ YouTube theo mã video.
- **Thêm, sửa, xóa video:** chỉ cần nhập tên và mã video YouTube.
- **Xem chi tiết:** phát video nhúng và **lưu ghi chú** riêng cho video đó. Ghi chú định dạng được: in đậm, nghiêng, gạch chân, đổi màu chữ.
- **Tìm kiếm theo tên** không phân biệt dấu tiếng Việt và chữ hoa/thường. Ví dụ gõ `lap trinh` vẫn tìm ra "Lập trình".

## Công nghệ

- Node.js, Express 5
- Express-Handlebars (giao diện render phía server), Bootstrap 5
- MongoDB + Mongoose
- SCSS (biên dịch bằng `sass`), Morgan (log request), Nodemon

## Cấu trúc

```
src/
├── index.js                 # khởi tạo Express, Handlebars, kết nối DB
├── config/db/               # kết nối MongoDB
├── app/models/Course.js     # name, video, imagine (ảnh), note, nomalizeName (tên không dấu để tìm)
├── app/controllers/         # HomeController (danh sách, tìm, thêm), coursesController (chi tiết, sửa, xóa, ghi chú)
├── routes/                  # định tuyến
├── resources/views/         # giao diện Handlebars (layouts, partials, courses)
├── resources/scss/          # SCSS
└── public/                  # file tĩnh (css sau khi biên dịch)
```

## Đường dẫn

| Phương thức | Đường dẫn | Chức năng |
|---|---|---|
| GET | `/` | Trang chủ, danh sách video |
| GET | `/search?name=...` | Tìm theo tên |
| GET | `/create` | Form thêm video |
| POST | `/add` | Lưu video mới |
| GET | `/courses/:id` | Xem chi tiết và ghi chú |
| GET | `/courses/update/:id` | Form sửa |
| POST | `/courses/updated/:id` | Lưu thay đổi |
| POST | `/courses/save/:id` | Lưu ghi chú |
| POST | `/courses/delete/:id` | Xóa video |

## Chạy thử

Yêu cầu: Node.js 18 trở lên, MongoDB (cài trên máy hoặc dùng MongoDB Atlas).

1. Cài thư viện:

   ```bash
   npm install
   ```

2. Tạo file `.env` ở thư mục gốc:

   ```
   MONGODB_URI=mongodb://localhost:27017/kho_video
   PORT=3000
   ```

3. Biên dịch CSS. Bước này cần làm vì thư mục `public/css` không có trong git. Lệnh dưới đây chạy ở chế độ theo dõi thay đổi; chờ nó biên dịch xong lần đầu rồi bấm Ctrl+C:

   ```bash
   npm run watch
   ```

4. Chạy server:

   ```bash
   npm run dev     # tự khởi động lại khi sửa code
   # hoặc
   npm start
   ```

5. Mở http://localhost:3000.
