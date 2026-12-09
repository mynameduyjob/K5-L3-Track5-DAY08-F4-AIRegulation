# Khung quản trị AI của CaseCo

Phần thứ hai của capstone, nộp ở **Checkpoint 2 (Ngày 10)**. Thư mục này lớn dần qua các ngày:

| Ngày | Thêm vào thư mục này |
|---|---|
| 7 | `danh-muc-ai.csv`: danh mục hệ thống AI, ai bị ảnh hưởng, ai chịu trách nhiệm |
| 8 | `xep-loai-rui-ro.csv`: mức rủi ro theo EU AI Act và Luật 134/2025, nghĩa vụ chính, người chịu trách nhiệm tuân thủ, hạn |
| 9 | Đánh giá tác động cho hệ thống rủi ro cao nhất |
| 10 | Kiểm định công bằng, ghép thành Khung quản trị AI hoàn chỉnh |

## Trước khi làm Ngày 8
`danh-muc-ai.csv` trong repo này là **bản tham khảo của lớp** (đáp án Ngày 7). Nếu nhóm đã có danh mục riêng ở fork Ngày 7,
chép đè bằng bản của nhóm, rồi thêm dòng tương ứng vào `xep-loai-rui-ro.csv` cho mọi hệ thống có `la_ai = CO`.

## Cách điền `xep-loai-rui-ro.csv`
- Giả định thị trường: CaseCo hoạt động ở Việt Nam và **chuẩn bị mở dịch vụ ở Ba Lan**. Hệ thống chỉ dùng ở Việt Nam thì `bac_eu = NGOAI_PHAM_VI`.
- `bac_eu`: `CAM`, `CAO`, `MINH_BACH`, `TOI_THIEU`, `NGOAI_PHAM_VI`. `muc_vn`: `CAO`, `TRUNG_BINH`, `THAP`, `CAM`.
- `can_cu`: điều, phụ lục hoặc dòng danh mục cho cả hai luật.
- `nghia_vu_chinh`: 1–5 mã quan trọng nhất trong `du-lieu/nghia-vu.csv`, cách nhau bằng `;`. Bắt buộc với hệ thống rủi ro cao.
- `owner_tuan_thu`: chức danh nghiệp vụ chịu trách nhiệm hoàn thành nghĩa vụ; không phải IT.
- `han`: tháng hoàn thành, dạng `2027-09`.

## Bàn giao xếp loại Ngày 8 · buiquyanh9

Bản danh mục đã được nhập nguyên từ bản Ngày 7 final của nhóm, [`capstone/khung-ai/danh-muc-ai.csv` trong repo Ngày 7](https://github.com/nguyenhung1901/K5-L3-Track5-Day07-Titanic-AIGovernance/blob/main/capstone/khung-ai/danh-muc-ai.csv): 15 dòng, gồm 11 hệ thống AI và 4 hệ thống quy tắc không phải AI. Bảng xếp loại có đủ 11 hệ thống AI, kể cả A12–A15 (shadow AI); 3 hệ thống rủi ro cao theo ít nhất một luật là A05, A08 và A10. Tên và owner tuân thủ khớp bản Ngày 7. Cột `muc_rui_ro_luat` trong danh mục là kết quả Việt Nam từ Ngày 7; bảng Ngày 8 tách riêng hai luật.

Giả định thị trường là Việt Nam và dự kiến Ba Lan theo hướng dẫn capstone; đối với công cụ nội bộ A12–A15, giả định đầu ra cũng được dùng tại Ba Lan. Nếu xác nhận chỉ dùng tại Việt Nam và đầu ra không dùng ở EU, đổi sang `NGOAI_PHAM_VI` theo Điều 2. A05 được xếp cao có điều kiện theo tác động tới thu nhập và đánh giá hành vi từng tài xế; cần Pháp chế xác nhận quan hệ công việc và cách tổng hợp điểm. Không sao chép cơ chế khóa tài khoản/giữ tiền 7 ngày của U06 sang A05: bản danh mục mô tả giữ tiền cuốc nghi gian lận và xem lại khiếu nại trong 24 giờ. Với A11, bậc tối thiểu chỉ đúng khi chức năng giới hạn ở xác minh 1:1; phải đánh giá lại nếu đầu ra trực tiếp ngăn tài xế làm việc.

Mỗi dòng chỉ ghi tối đa 5 nghĩa vụ chính theo yêu cầu biểu mẫu, không thay thế danh sách nghĩa vụ đầy đủ của nhà cung cấp/bên triển khai. Hạn `2027-11` là mục tiêu nội bộ trước mốc Phụ lục III 2/12/2027 trong tóm tắt lab. Hạn `2026-12` là mốc rà soát/khắc phục nội bộ; nghĩa vụ minh bạch đã áp dụng phải thực hiện ngay, chưa đáp ứng thì chưa phát hành. SafeScore và FaceCheck 0.9 vẫn dừng theo mục 6 DPIA Ngày 6, bản nháp ngày 07/12/2026. Đã đối chiếu đủ 8 điều kiện nhưng chưa có bằng chứng chúng đã hoàn thành.

A12–A15 có tác động nội bộ cao hoặc trung bình dù không thuộc danh mục pháp lý mức cao. Phải giữ các kiểm soát R06–R09 trong `ngay-07/risk-register.csv`: chặn tiện ích chưa duyệt và xử lý khóa có nguy cơ lộ; ngừng dán dữ liệu khách lên ChatMau miễn phí; dừng dịch hợp đồng mật trên web công cộng; dừng công cụ ghi âm dùng thử và yêu cầu xóa bản ghi. Hạn phản ứng 24/48 giờ hoặc 5 ngày làm việc trong sổ rủi ro tính từ khi tiếp nhận xử lý, không được trì hoãn tới cuối tháng chỉ vì cột `han` chỉ ghi tháng. Các mã nghĩa vụ AI trong CSV không bao trùm toàn bộ nghĩa vụ bảo mật và bảo vệ dữ liệu này.

Nguồn đối chiếu: `du-lieu/eu-ai-act-tom-tat.md`, `du-lieu/luat-ai-vn-tom-tat.md`, `du-lieu/nghia-vu.csv` và `ngay-08/tranh-luan.md`. Các căn cứ và mốc ở đây dùng trong phạm vi tình huống học tập của repo.
