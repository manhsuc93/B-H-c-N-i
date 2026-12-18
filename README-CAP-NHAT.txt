THẾ GIỚI THẦN TIÊN – SỬA ĐIỀU HƯỚNG VỀ LÂU ĐÀI 2

Quy tắc đã áp dụng:
1. Trong learning.html, speaking.html, games.html: chạm huy hiệu hồ sơ bé ở góc trái sẽ gọi goHome(); trên trang độc lập, goHome() chuyển đến index.html#home.
2. Nút Trang chủ ở các trang học Toán, Tiếng Anh, Góc Âm Nhạc và Thống kê chuyển về index.html#home.
3. parent.html vốn đã có liên kết index.html#home nên giữ nguyên.
4. index.html giữ nguyên cơ chế nhận #home và mở màn hình s-home (Lâu đài 2).

Gói gồm 9 tệp HTML. Giải nén và tải đè các tệp HTML tương ứng ở thư mục gốc GitHub Pages.
Không xóa hoặc thay thế các thư mục assets/, css/, js/ hiện có. Trang chủ cần ảnh trong assets/; parent.html và statistics.html dùng css/pages.css và js/data-store.js.

Không thay đổi khóa LocalStorage fairyLearningProfiles_v1, dữ liệu hồ sơ, điểm, sao, tiến độ hoặc nội dung học.

LƯU Ý: Trong bộ mã nguồn được cung cấp để sửa lần này không có tệp rewards.html độc lập, vì vậy không tạo hoặc ghi đè tệp này để tránh làm mất nội dung Phần thưởng hiện tại. Cần có rewards.html gốc mới có thể sửa chính xác nút điều hướng trong trang đó.

Đã kiểm tra cú pháp tất cả các khối JavaScript nội tuyến trong 9 tệp HTML và kiểm tra toàn vẹn ZIP. Chưa kiểm thử trực tiếp trên GitHub Pages/Safari.
