# Terra Atlas

Ứng dụng web khám phá địa cầu với giao diện tiếng Việt. Người dùng có thể xoay quả địa cầu, tìm quốc gia hoặc đại dương, xem thông tin cơ bản, điểm đến du lịch, linh vật minh họa, bản đồ 3D không nền theo biên giới quốc gia, minh họa hoa biểu tượng theo từng nước ở bốn góc và lá cờ vẫy mềm mại.

## Chạy ứng dụng

Mở `index.html` trong trình duyệt. App cần kết nối Internet để tải thư viện Globe.gl, dữ liệu ranh giới địa lý và thông tin quốc gia.

## Đưa lên GitHub Pages

1. Tạo repository GitHub mới, ví dụ `terra-atlas`.
2. Tải toàn bộ nội dung trong thư mục này lên repository, giữ nguyên cấu trúc `index.html` và `assets/`.
3. Vào **Settings → Pages**.
4. Chọn **Deploy from a branch**, nhánh `main`, thư mục `/(root)`, rồi nhấn **Save**.
5. GitHub sẽ hiển thị địa chỉ trang trong phần Pages sau khi hoàn tất triển khai.

Có thể đẩy source bằng Git từ thư mục chứa `index.html`:

```bash
git init
git add .
git commit -m "Create Terra Atlas"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/terra-atlas.git
git push -u origin main
```

Thay `YOUR-USERNAME` bằng tên tài khoản GitHub của bạn. Nếu đã tạo repository và có source trên GitHub, bỏ qua `git init` và thêm `origin` phù hợp.

## Cấu trúc

```text
.
├── index.html
├── README.md
├── .nojekyll
└── assets/
    ├── earth-atlas-texture.png
    ├── terrain-relief-texture.jpg
    └── country-flowers.js
```

## Hình ảnh và dữ liệu

- `assets/earth-atlas-texture.png` là hình bề mặt địa cầu minh họa riêng được tạo cho Terra Atlas theo cảm hứng từ ảnh tham khảo. Hình không chứa chữ hoặc đường biên chính trị để tránh nhầm lẫn với ranh giới thực tế.
- `assets/terrain-relief-texture.jpg` tạo bề mặt cho bản đồ 3D không nền; đường biên và hình dạng được lấy động từ dữ liệu GeoJSON của quốc gia đang chọn. Hoa minh họa ở bốn góc đổi theo loài hoa và bảng màu của quốc gia.
- `assets/country-flowers.js` cung cấp tên hoa biểu tượng và tình trạng chính thức/truyền thống để vẽ minh họa SVG theo từng quốc gia. Không phải quốc gia nào cũng có quốc hoa được công nhận chính thức; giao diện phân biệt mục chính thức, biểu tượng và dữ liệu tham khảo.
- Ranh giới quốc gia được tải từ GeoJSON Natural Earth; thông tin quốc gia (tên, thủ đô, tiền tệ, ngôn ngữ, diện tích) lấy từ bộ dữ liệu mở mledoze/countries; dân số dùng ước tính Natural Earth. Linh vật được biên tập cho các quốc gia thường tìm kiếm; quốc gia khác dùng biểu tượng đại diện theo khu vực. Điểm đến được biên tập sẵn cho một số quốc gia thường tìm kiếm; các quốc gia khác được tra từ Wikipedia, kèm liên kết Google Maps dự phòng. Lá cờ tải từ FlagCDN. Ứng dụng cần Internet để lấy thư viện, dữ liệu bản đồ, điểm đến và hình lá cờ.
- Dữ liệu hoa tham khảo từ [FlagPictures](https://www.flagpictures.com/countries/national-flowers/) và [Petopia National Animals Dataset](https://novquest.com/en/national-animals/data/) (CC BY 4.0).
- Thư viện quả địa cầu được tải qua CDN.

## Có thể hoàn thiện tiếp

- Lưu dữ liệu bản đồ và quốc gia thành tệp cục bộ để app ít phụ thuộc dịch vụ bên ngoài.
- Kiểm tra tên quốc gia giữa các bộ dữ liệu để bảo đảm chọn trên bản đồ luôn mở đúng thẻ.
- Bổ sung nguồn tham khảo và thời điểm cập nhật cho diện tích, dân số, múi giờ và thông tin đại dương.
- Kiểm tra giao diện trên nhiều kích cỡ màn hình và trình duyệt trước khi chia sẻ rộng rãi.

