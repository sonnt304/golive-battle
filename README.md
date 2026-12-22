# Đêm Go-live

Game bắn góc nhìn thứ nhất 3D chạy trên trình duyệt. Bạn là lập trình viên trực đêm go-live: bàn phím cơ và chuột là vũ khí, các câu lệnh (`hotfix()`, `git push -f`, `rm -rf /`, `SELECT * FROM bugs`…) là phép thuật.

- 20 sprint, 20 boss: PM, Khách hàng, Hệ thống Legacy, Hacker, Bot AI tự code, Sếp, Lịch họp, Hoá đơn Cloud, Merge Conflict, Tổng giám đốc, MC Team Building, Ứng viên 15 năm kinh nghiệm, Máy pha cà phê hỏng, Máy in tầng 3, Mèo của Sếp, Moderator, Bug múi giờ, Giám khảo Hackathon, Đồng nghiệp troll, Ông Táo
- Mỗi sprint nhận một vũ khí mới (bàn phím, chuột…), nhấn E để đổi
- 4 mức độ khó: Intern, Developer, Senior, On-call 3AM
- Sau mỗi boss: Performance Review, chọn thưởng KPI/OKR hoặc lệnh mới

## Chơi

Mở `index.html` trong trình duyệt, hoặc bản GitHub Pages của repo. Cần bàn phím và chuột.

| Phím | Tác dụng |
|---|---|
| WASD | Di chuyển |
| Shift | Nhấn nhanh để lướt, giữ để chạy |
| Space | Nhảy, trên không thì lướt lên |
| Q | Trên không: lao xuống đập sàn |
| Chuột trái | Gõ lệnh, giữ để tích thêm |
| 1–9, 0, -, = / con lăn | Đổi lệnh |
| E | Đổi vũ khí |
| Tab | Cheatsheet, gán phím |
| Esc | Tạm dừng |

Một file HTML duy nhất, dùng three.js r128 từ CDN.

## Boss

- Các boss người được dựng từ khối bo tròn trên một bộ khung xương (hông, lưng, cổ, vai, khuỷu, gối), nên biết đi, ném, đập, giật lùi khi trúng đòn, quỵ gối và ngã ngửa khi bị hạ.
- Các boss đồ vật (máy in, máy pha cà phê, lịch họp, hoá đơn, đồng hồ, máy Legacy) có thêm tay chân hoạt hình; Bot AI là người máy; Ông Táo ngồi trên cá chép bay.
- Hitbox, tốc độ và các đòn đánh giữ nguyên như cũ.

## Hiệu năng

- Đồ vật tĩnh của mỗi màn được gộp theo vật liệu khi dựng màn, nên số lệnh vẽ mỗi khung chỉ còn khoảng 100 thay vì 300–600.
- Khi máy không giữ được khoảng 44 fps, game tự hạ độ phân giải vẽ (tối thiểu 0.7) và tăng lại khi máy rảnh.
- Thêm `?fps` vào cuối địa chỉ (ví dụ `index.html?fps`) để xem fps, tỉ lệ độ phân giải và số lệnh vẽ ở góc phải dưới.
