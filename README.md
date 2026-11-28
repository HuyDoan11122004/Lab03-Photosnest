# WDLab03 — HTML & CSS Management Applications

Bài thực hành môn **Thiết Kế Web**, gồm hai ứng dụng chạy hoàn toàn offline bằng **HTML5, CSS thuần và tài nguyên cục bộ**:

| Ứng dụng | Chủ đề | Quy mô dữ liệu mẫu |
| --- | --- | --- |
| **Travel memory** | Sổ hình kiến trúc và du lịch, cá nhân hóa từ PhotoNest. | 12 SVG tự vẽ, 4 chủ đề, 3 nhóm vùng miền. |
| **study space** | Quản lý công việc và học tập cho sinh viên. | 9 công việc, 3 nhóm môn học, 3 trạng thái. |

Không sử dụng JavaScript, framework, CDN, backend hoặc cơ sở dữ liệu. Không cần cài dependency hoặc chạy bước build để mở hai ứng dụng.

## 1. Travel memory

Source: [App1_PhotoNest_Personalized/](App1_PhotoNest_Personalized/).

### Tính năng

- Thư viện 12 hình minh họa SVG về kiến trúc và hành trình Việt Nam.
- Gallery có một hình nổi bật xen kẽ các hình nhỏ.
- Lọc **đồng thời chủ đề và vùng miền** bằng radio và CSS `:checked`.
- Thông báo khi tổ hợp bộ lọc không có hình phù hợp.
- Xem ảnh và metadata qua cửa sổ chi tiết dùng fragment và `:target`.
- Tải tệp SVG cục bộ qua liên kết `download`.
- Bộ sưu tập, biểu mẫu có validation HTML và trang xác nhận tĩnh.
- Bố cục thích ứng với desktop, tablet và điện thoại.

### Dữ liệu

- **Chủ đề:** Kiến trúc cổ, Hiện đại, Cầu & đường, Di sản — mỗi nhóm 3 hình.
- **Vùng miền:** Miền Bắc có 2 hình; Miền Trung & Tây Nguyên có 9 hình; Miền Nam có 1 hình.
- Ví dụ: chọn **Di sản** và **Miền Trung & Tây Nguyên** sẽ thấy **Cổng thành xưa** và **Tháp gạch Chăm**.

Các hình là minh họa tự vẽ lấy cảm hứng từ nơi chốn, không phải ảnh chụp xác thực công trình.

## 2. study space

Source: [App2_ManagementApp/](App2_ManagementApp/).

### Tính năng

- Dashboard tổng hợp số lượng công việc và tiến độ mẫu.
- Lọc theo **Thiết kế Web**, **Cơ sở dữ liệu**, **Kỹ năng học**.
- Chuyển giữa **Kanban** và **Danh sách** bằng CSS, giữ nguyên bộ lọc đang chọn.
- Hai kiểu xem dùng chung 9 công việc, không nhân bản dữ liệu.
- Xem chi tiết mã công việc, nhóm môn, trạng thái, hạn, mức ưu tiên và thời lượng.
- Hướng dẫn đóng/mở bằng `details` và `summary`.
- Biểu mẫu có kiểm tra bắt buộc, độ dài, ngày và khoảng thời lượng hợp lệ.
- Responsive, có trạng thái focus cho thao tác bàn phím.

### Dữ liệu

| Chỉ số | Giá trị |
| --- | --- |
| Tổng công việc | 9 |
| Chưa bắt đầu | 3 |
| Đang thực hiện | 3 |
| Hoàn tất | 3 |
| Tiến độ hoàn tất mẫu | 3/9, hiển thị 33% sau khi làm tròn |

Đây là kế hoạch mẫu tĩnh, không tự cập nhật theo ngày hiện tại. Các số dashboard và nhãn “việc gốc” là tổng của toàn bộ dataset, không tính lại theo bộ lọc.

## 3. Cách chạy

### Mở trực tiếp bằng trình duyệt

1. Tải source về máy và giữ nguyên cấu trúc thư mục.
2. Mở một trong hai tệp sau bằng Google Chrome hoặc trình duyệt hỗ trợ HTML5/CSS hiện đại:
   - `App1_PhotoNest_Personalized/index.html`
   - `App2_ManagementApp/index.html`
3. Sử dụng các liên kết điều hướng, bộ lọc và biểu mẫu ngay trên trang.

Ứng dụng hoạt động với địa chỉ `file://`, không cần kết nối Internet. Các liên kết HTML khi xem trên GitHub hiển thị source; cần tải về và mở tệp trong trình duyệt để sử dụng giao diện.

### Mở bằng terminal trên macOS

Chạy từ thư mục gốc của project:

```sh
open -a "Google Chrome" App1_PhotoNest_Personalized/index.html
open -a "Google Chrome" App2_ManagementApp/index.html
```

Để xem phiên bản PhotoNest gốc dùng cho đối chiếu Before/After:

```sh
open -a "Google Chrome" original_reference/index.html
```

Trên Windows, có thể nhấp chuột phải vào `index.html` và chọn **Open with → Google Chrome**.

## 4. Giới hạn của ứng dụng tĩnh

Các biểu mẫu dùng:

```html
<form action="form-result.html" method="get">
```

Sau khi nhập hợp lệ, trình duyệt chuyển sang trang **“Đã ghi nhận thông tin!”**. Dữ liệu **chưa được lưu**, không có thao tác thêm/sửa/xóa thật và danh sách mẫu không thay đổi. Trường chọn tệp của Travel memory không tải nội dung tệp lên máy chủ.

Các tương tác bộ lọc, đổi kiểu xem và chi tiết chỉ thay cách hiển thị bằng HTML/CSS.

## 5. Cấu trúc source chính

```text
.
├── App1_PhotoNest_Personalized/
│   ├── index.html
│   ├── styles.css
│   ├── form-result.html
│   └── assets/                     # 12 SVG tự vẽ
├── App2_ManagementApp/
│   ├── index.html
│   ├── styles.css
│   ├── form-result.html
│   └── assets/
│       └── study-map.svg
├── original_reference/             # Source PhotoNest gốc để đối chiếu
├── CHANGES.md                      # Before/After, vị trí code và kiểm thử
├── README.md
└── .gitignore
```

[original_reference/](original_reference/) giữ nguyên source PhotoNest được cung cấp trong bài thực hành. Chi tiết các thay đổi được ghi trong [CHANGES.md](CHANGES.md).

## 6. Kỹ thuật sử dụng

- **HTML5 semantic:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`.
- **CSS variables:** tổ chức màu sắc, font và các giá trị theme tại `:root`.
- **Flexbox:** navbar, toolbar, nhóm nút và metadata.
- **CSS Grid:** hero, gallery, dashboard, Kanban và Danh sách.
- **CSS-only states:** `:hover`, `:focus-visible`, `:checked`, `:target`.
- **Selectors:** combinator `~`, `:not()` và attribute selector như `[data-region]`, `[data-group]`.
- **Responsive:** media query, `minmax()`, `auto-fit`, `clamp()`, `aspect-ratio` và ảnh co giãn.
- **Forms:** `label/for/id/name`, `required`, `minlength`, `min/max/step`, select, radio, textarea, submit và reset.
- **Assets:** SVG cục bộ và font hệ thống, không phụ thuộc tài nguyên mạng.

## 7. Kiểm thử

Nhật ký kiểm thử sản phẩm được ghi tại [CHANGES.md](CHANGES.md), mốc **16/11/2026**, gồm:

- Mở trực tiếp `file://` và thử trong chế độ mạng offline của Chrome.
- Kiểm tra bố cục tại **390px, 768px và 1440px**.
- Thử các tổ hợp lọc, hai kiểu xem, mở/đóng chi tiết và thao tác bàn phím.
- Thử validation, reset và chuyển trang xác nhận của form.
- Đối chiếu đường dẫn, ID/fragment, label, alt, SVG và dữ liệu mẫu.

Chưa xác nhận trên Safari/Firefox, thiết bị cảm ứng thật hoặc bước lưu download qua hộp thoại xuống ổ đĩa.

## 8. Phạm vi đưa lên GitHub

Thư mục báo cáo `Report/` được giữ trên máy và đã được khai báo bỏ qua trong `.gitignore`:

```gitignore
/Report/
```

Quy tắc này loại toàn bộ nội dung trong `Report/`, gồm nguồn LaTeX, ảnh minh chứng, PDF và tệp biên dịch, khỏi các tệp **chưa được Git theo dõi** khi thêm source vào repository. Các ứng dụng vẫn chạy độc lập, không cần thư mục báo cáo.

Nếu `Report/` đã được Git theo dõi từ trước, chỉ thêm `.gitignore` sẽ không tự bỏ các tệp đó khỏi phần đang được theo dõi; cần xử lý riêng trước khi push. Không xóa thư mục cục bộ chỉ để loại nó khỏi repository.

## 9. Nguồn tham khảo

Bài thực hành dựa trên **WDLab03 – HTML CSS Management Applications (Instruction)** và **(Requirement)** của môn Thiết Kế Web. Travel memory được cá nhân hóa từ PhotoNest; study space được xây dựng với chủ đề và bố cục riêng.
