# crmai.com.vn

Trang chủ tĩnh giới thiệu dịch vụ CRMAI. Không cần build: mở `index.html` là xem được.

## Trước khi công bố
- Mục Liên hệ hiện chỉ có email `ceo@crmai.me` (chủ chọn 15/12/2026). Số Zalo và đơn vị vận hành chưa đưa, chỉ thêm khi chủ đồng ý.
- Đặt trang ở Cloudflare Pages (chủ chọn 15/12/2026), gắn tên miền `crmai.com.vn`.
- Gắn đo lường và theo dõi lượt bấm liên hệ (liên kết email đã có thuộc tính `data-su-kien="bam-email-lien-he"`).

## Công cụ thử: kiểm tra giá thực trả (`/kiem-tra-gia/`)
- Một tệp `kiem-tra-gia/index.html`, không máy chủ, không gọi mạng. Người dùng nhập giá niêm yết và voucher (shop, sàn, VIP) của từng seller trên Shopee, TikTok Shop, Lazada, Tiki; công cụ tính giá thực trả, xếp từ thấp đến cao, lưu lịch sử theo ngày trong localStorage của trình duyệt và tải CSV. Dựa trên quy trình skill `shopee-seller-price-tracker`.
- Chủ yêu cầu thử 15/12/2026. Trang đang `noindex`, chưa có liên kết từ trang chủ và chưa nằm trong `sitemap.xml`; chỉ thêm khi chủ đồng ý công bố.
- Chưa tự lấy giá từ sàn (cần máy chủ riêng và tuân thủ điều khoản từng sàn), chưa có phí vận chuyển.
- Giữ trang không dùng dấu ngoặc ngược, `${` và dấu gạch chéo ngược để tải được qua kết nối Cloudflare.

## Khi sửa nội dung
Chuyển một mục từ "Đang hoàn thiện" sang "Đã có" chỉ sau khi đã chạy thật trên nền tảng đó.
