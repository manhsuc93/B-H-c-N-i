THẾ GIỚI THẦN TIÊN – BẢN TÁCH TRANG

Cấu trúc:
- index.html: ứng dụng học gốc, thêm liên kết sang các trang riêng.
- parent.html: báo cáo phụ huynh, chọn hồ sơ, tải/khôi phục sao lưu.
- rewards.html: sao thưởng và cấp bậc.
- statistics.html: lượt truy cập Firebase và tổng hợp học tập trên thiết bị.
- js/data-store.js: kho dữ liệu dùng chung.
- css/pages.css: giao diện trang phụ.

Cài đặt: giải nén toàn bộ ZIP và tải toàn bộ tệp/thư mục lên cùng một thư mục GitHub Pages. Không tải riêng index.html. Mở index.html để dùng các liên kết.

Bảo toàn dữ liệu: giữ nguyên khóa LocalStorage cũ fairyLearningProfiles_v1 và định dạng hồ sơ. Các trang phải chạy cùng domain/origin để cùng đọc dữ liệu. Trang phụ huynh dùng mã hiện tại 2024. Nên tải tệp sao lưu định kỳ trong Góc phụ huynh.

LƯU Ý QUAN TRỌNG: tiến độ học, điểm và sao vẫn được lưu cục bộ trên trình duyệt/thiết bị. Firebase ở bản này chỉ dùng thống kê truy cập ẩn danh; chưa bật đồng bộ hồ sơ trẻ em lên đám mây. Mã PIN 2024 chỉ chặn giao diện, không phải bảo mật mạnh.

CẬP NHẬT TRÒ CHƠI:
- Khu Trò chơi hiện có 8 trò: Tìm hình, Lật hình ghép cặp, Đoán hình bí ẩn, Tìm đồ vật, Săn kho báu, Đếm hình vui nhộn, Tìm hình khác biệt, Nghe và chọn hình.
- Ba trò mới đều cộng điểm và sao vào hồ sơ hiện tại, đồng thời ghi nhận lượt hoàn thành.
- Không đổi khóa lưu LocalStorage fairyLearningProfiles_v1. Hãy sao lưu dữ liệu trước khi thay phiên bản trên GitHub Pages.
- Đã kiểm tra cú pháp JavaScript của các khối script trong index.html; chưa thực hiện kiểm thử tương tác trực tiếp trên iPhone/Android hoặc triển khai GitHub Pages.


CẬP NHẬT: Chỉ còn một mục Phụ huynh tại parent.html. Mục Góc phụ huynh cũ trong index.html đã được gỡ khỏi giao diện; báo cáo, cài đặt học tập, hướng dẫn, reset và sao lưu/khôi phục được tập trung tại parent.html. Cài đặt khoảng nghỉ và độ dài lượt học được lưu bằng localStorage và áp dụng trên trang học.
