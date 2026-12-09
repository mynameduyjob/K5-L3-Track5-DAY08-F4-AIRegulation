# Charter quản trị dữ liệu CaseCo · v0 · Nhóm F4

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–7 từ fork Ngày 7. Ngày 8 điền mục "Tuân thủ pháp luật về AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

Điền ở Ngày 7.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>

## Tuân thủ pháp luật về AI

- **Thị trường hoạt động và pháp luật về AI áp dụng:** CaseCo đang vận hành tại **Việt Nam** và chuẩn bị mở rộng dịch vụ sang **Ba Lan (EU)**. Tại Việt Nam, mọi hệ thống AI của CaseCo chịu sự điều chỉnh của **Luật Trí tuệ nhân tạo số 134/2025/QH15** (hiệu lực 01/03/2026), **Nghị định 142/2026/NĐ-CP** và **Quyết định 33/2026/QĐ-TTg** (hiệu lực 15/08/2026), song song với **Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15** (Điều 30) và **Bộ luật Lao động 2019** (khoản 8 Điều 3). Tại Ba Lan, mọi hệ thống AI do CaseCo đưa ra thị trường hoặc có đầu ra sử dụng tại EU phải tuân thủ **EU AI Act — Quy định (EU) 2024/1689** (đã sửa đổi bởi **Digital Omnibus — Quy định (EU) 2026/1744**, hiệu lực 27/07/2026) theo nguyên tắc áp dụng theo nơi hệ thống được sử dụng (Điều 2); các hệ thống xác nhận chỉ vận hành nội địa Việt Nam và đầu ra không dùng ở EU thì xếp `NGOAI_PHAM_VI`.
- **Số hệ thống rủi ro cao theo từng luật và sự khác biệt giữa hai luật** (chi tiết tại [capstone/khung-ai/xep-loai-rui-ro.csv](../khung-ai/xep-loai-rui-ro.csv)): Trên tổng số **11 hệ thống AI** trong danh mục chuẩn từ Ngày 7 của CaseCo (`A01, A03, A05, A06, A08, A10, A11` và 4 công cụ shadow AI `A12–A15`), theo **EU AI Act** có **3 hệ thống rủi ro cao (`CAO`)** thuộc Phụ lục III điểm 4 gồm `A10 DriverFast` (điểm 4(a) — sàng lọc, đánh giá hồ sơ ứng viên), `A08 SafeScore` (điểm 4(b) — đánh giá hành vi lái xe ảnh hưởng thưởng và kỷ luật; hiện giữ dừng cấu hình 0.9 theo DPIA Ngày 6 cho tới khi hoàn tất đủ 8 điều kiện) và `A05 Phát hiện cuốc xe gian lận` (điểm 4(b) theo giả định điểm cuốc xe quy về hành vi từng tài xế và giữ tiền ảnh hưởng thu nhập, đang chờ Pháp chế xác nhận quan hệ công việc tại Ba Lan); trong khi theo **Luật 134/2025/QH15 của Việt Nam** có **0 hệ thống rủi ro cao (`CAO`)** trong 11 hệ thống này (2 hệ thống mức `TRUNG_BINH` là `A06, A13` và 9 hệ thống mức `THAP`) vì tuyển dụng, quản lý người lao động và chống gian lận cuốc xe nội bộ chưa thuộc 6 lĩnh vực của **Quyết định 33/2026/QĐ-TTg** (các dự án mở rộng riêng tại Việt Nam trong Lab 8 như cấp tín dụng tự động `PayLater` và lái tự động mức cao `Robotaxi` mới thuộc mức `CAO` theo QĐ 33/2026). Do đó, **`A05 Phát hiện cuốc xe gian lận`, `A08 SafeScore` và `A10 DriverFast`** là ba hệ thống hai luật xếp khác nhau nhiều nhất (`CAO` tại EU nhưng `THAP` tại Việt Nam).
- **Thẩm quyền tự phân loại và phê duyệt hồ sơ phân loại:** Trước khi đưa bất kỳ hệ thống AI mới hoặc thay đổi mục đích/tích hợp làm phát sinh rủi ro cao hơn vào sử dụng (Điều 10 Luật 134/2025/QH15, Nghị định 142/2026/NĐ-CP và Điều 6 EU AI Act), **Chủ sở hữu tuân thủ theo nghiệp vụ** (ví dụ: *Trưởng phòng Tuyển dụng tài xế* với `A10`, *Giám đốc Vận hành tài xế* với `A08` và `A11`, *Trưởng phòng Quản lý rủi ro và Gian lận* với `A05`, *Trưởng phòng Chăm sóc khách hàng* với `A06`, *Trưởng khối Vận hành* với `A01, A03`) chủ trì lập hồ sơ tự phân loại trên cơ sở thông số kỹ thuật do bộ phận Kỹ thuật/Data Engineering cung cấp với vai trò *custodian*. **Trưởng phòng Pháp chế** thẩm định căn cứ pháp lý (đồng phê duyệt với quyền phủ quyết tại cổng phát hành) và trình **Phó Tổng Giám đốc Vận hành (COO)** ký duyệt hồ sơ phân loại chính thức trước khi thông báo cho Bộ Khoa học và Công nghệ qua Cổng thông tin điện tử một cửa về AI (đối với mức Trung bình và Cao) hoặc trước khi đưa vào thị trường EU.
- **Ba nghĩa vụ ưu tiên nhất và hạn hoàn thành:**
  1. *Khắc phục ngay nghĩa vụ minh bạch, hồ sơ phân loại cho nhóm tương tác/nội dung AI (`A06, A13`) và khóa rủi ro rò rỉ dữ liệu của nhóm shadow AI (`A12–A15`)* (`EU-T50-1`, `EU-T50-2` theo Điều 50 EU AI Act; `VN-PL`, `VN-MB` theo Điều 10, 11 Luật 134/2025; kiểm soát `R06–R09` Ngày 7): hoàn tất rà soát và khắc phục nội bộ trong tháng **12/2026** (`2026-12`), không phát hành cấu hình chưa đáp ứng các nghĩa vụ minh bạch đã có hiệu lực (01/03/2026 tại Việt Nam và 02/08/2026 tại EU).
  2. *Quản trị dữ liệu huấn luyện/xét thiên lệch, thiết kế giám sát có quyền can thiệp thực chất của con người và hoàn tất 8 điều kiện DPIA Ngày 6 cho nhóm rủi ro cao (`A10 DriverFast`, `A08 SafeScore`, `A05 Phát hiện cuốc xe gian lận`)* (`EU-RM`, `EU-DG`, `EU-HO`, `EU-D-HO`, `VN-PL` theo Điều 9, 10, 14, 26 EU AI Act và Điều 10 Luật 134/2025): hoàn thành kiểm định nội bộ trước tháng **11/2027** (`2027-11`), giữ nguyên lệnh dừng SafeScore 0.9 và FaceCheck 0.9 cho tới khi có đủ bằng chứng nghiệm thu.
  3. *Chỉ định Đại diện được ủy quyền tại EU, hoàn tất Đánh giá sự phù hợp và Đăng ký cơ sở dữ liệu EU cho các hệ thống rủi ro cao CaseCo cung cấp sang Ba Lan/Berlin (`A10, A08, A05`)* (`EU-AR` Điều 22, `EU-CA` Điều 43, `EU-REG` Điều 49 EU AI Act): chốt hoàn thành nội bộ trong tháng **11/2027** (`2027-11`), bảo đảm xong trước hạn luật định **02/12/2027** dành cho hệ thống thuộc Phụ lục III (sau Digital Omnibus).
- **Khung quản lý dùng để tổ chức việc tuân thủ và lý do chọn:** CaseCo áp dụng **`NIST AI RMF 1.0`** làm khung vận hành cốt lõi ngay từ hiện tại và kết hợp lộ trình chuẩn hóa hệ thống quản lý theo **`ISO/IEC 42001:2023`** trước mốc `2027-11`. Lý do: `NIST AI RMF` miễn phí, linh hoạt và tổ chức công việc rõ ràng theo 4 chức năng (`GOVERN` — chính sách, thẩm quyền phê duyệt và đào tạo; `MAP` — danh mục bối cảnh và người bị ảnh hưởng; `MEASURE` — đo thiên lệch công bằng và red-teaming; `MANAGE` — ngưỡng dừng mô hình, ứng phó sự cố và kênh khiếu nại), khớp trực tiếp với sổ rủi ro Ngày 7 và quy trình kiểm định Ngày 9–10; trong khi `ISO/IEC 42001` cung cấp tiêu chuẩn Hệ thống quản lý AI (AIMS) có thể kiểm toán và chứng nhận độc lập, giúp CaseCo đáp ứng nghĩa vụ Hệ thống quản lý chất lượng (`EU-QMS`, Điều 17 EU AI Act) và tăng độ tin cậy pháp lý khi thương mại hóa sản phẩm B2B như `DriverFast` tại thị trường EU.
