# crmai.com.vn

Trang chủ tĩnh giới thiệu dịch vụ CRMAI. Không cần build: mở `index.html` là xem được.

## Trước khi công bố
- Mục Liên hệ hiện chỉ có email `ceo@crmai.me` (chủ chọn 15/12/2026). Số Zalo và đơn vị vận hành chưa đưa, chỉ thêm khi chủ đồng ý.
- Đặt trang ở Cloudflare Pages (chủ chọn 15/12/2026), gắn tên miền `crmai.com.vn`.
- Gắn đo lường và theo dõi lượt bấm liên hệ (liên kết email đã có thuộc tính `data-su-kien="bam-email-lien-he"`).

## Công cụ thử: kiểm tra giá thực trả (`/kiem-tra-gia/`)
- Một tệp `kiem-tra-gia/index.html`, không máy chủ, mã trang không gọi mạng (Cloudflare tự chèn bộ đếm lượt truy cập vào trình duyệt, không đọc dữ liệu người dùng nhập). Người dùng nhập giá niêm yết và voucher (shop, sàn, VIP) của từng seller trên Shopee, TikTok Shop, Lazada, Tiki; công cụ tính giá thực trả, xếp từ thấp đến cao, lưu lịch sử theo ngày trong localStorage của trình duyệt và tải CSV. Giao diện 15/12/2026: một ô nhập tên sản phẩm ở đầu trang, kết quả là các thẻ xếp hạng giá thực trả, nền tím xanh; bố cục tự viết, không sao chép nội dung hay mã của trang nào khác. Dựa trên quy trình skill `shopee-seller-price-tracker`.
- Chủ yêu cầu thử 15/12/2026. Từ 15/12/2026 17:40 chủ đã đồng ý công bố: trang bỏ `noindex`, có `canonical` về `https://crmai.com.vn/kiem-tra-gia/`, nằm trong `sitemap.xml` và có mục "Công cụ dùng thử" ở trang chủ.
- Chưa tự lấy giá từ sàn (cần máy chủ riêng và tuân thủ điều khoản từng sàn), chưa có phí vận chuyển.
- Cách đưa lên: kết nối Cloudflare chỉ chạm được API Cloudflare, không tải được từ GitHub, nên nội dung trang được nhúng thẳng vào mã triển khai dưới dạng chuỗi. Vì vậy giữ trang không dùng dấu ngoặc ngược, `${` và dấu gạch chéo ngược. Mã triển khai kiểm sha256 và số byte trước khi tải lên.
- Đã kiểm 15/12/2026: 45 phép thử trong Chrome đạt trên bản chạy thật (tính voucher, % có trần, đơn tối thiểu, VIP, số lượng, lịch sử không ghi đè, CSV, chống chèn mã, giao diện máy tính và điện thoại).

## Khi sửa nội dung
Chuyển một mục từ "Đang hoàn thiện" sang "Đã có" chỉ sau khi đã chạy thật trên nền tảng đó.
