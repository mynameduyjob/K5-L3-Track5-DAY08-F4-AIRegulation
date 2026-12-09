# TEAM · Track 5 · Day 08

- **Tên nhóm** F4
- **Lớp** L3 - Track 5
- **Nhóm đọc chéo ma trận nghĩa vụ của chúng tôi** DNA

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 8 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | nguyenhung1901 | | | TV1 · EU AI Act & Điều phối ma trận: Chu trình 1 (`ngay-08/bac-eu.csv`), Lab 8 U01–U05 và ghép ma trận (`ngay-08/ma-tran.csv`), chạy kiểm tra, sinh `ket-qua/ma-tran-nghia-vu.md` |
| 2 | hoangngochieu10012000 | | | Chuyên gia Luật AI VN & Tổng kết Lab 8: Chu trình 2 (`ngay-08/so-sanh.csv`), Lab 8 nửa sau (U06–U10), ghi chép `ngay-08/lab-8.md` |
| 3 | buiquyanh9 | | | TV3 · Ca biên & Xếp loại capstone: Lab 8 Bước 5 (`ngay-08/tranh-luan.md`, ca biên U02 SafeScore và U06 Phát hiện gian lận, chốt cùng TV1/TV2); capstone `capstone/khung-ai/danh-muc-ai.csv` (bản danh mục Ngày 7 của nhóm) và `capstone/khung-ai/xep-loai-rui-ro.csv` |
| 4 | mynameduyjob | | | TV4 · Khung quản trị (NIST/ISO), Charter & Sự cố: Chu trình 3 (`ngay-08/nist.csv`), mục "Tuân thủ pháp luật về AI" trong `capstone/van-hanh/charter-v0.md`, mở rộng báo cáo sự cố (`ngay-08/su-co.csv`) & QA Rubric |

## Vai trong ba chu trình và Lab 8

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to thẻ tình huống, đối chiếu tóm tắt luật, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-08/lab-8.md`).

| Phần | Người gõ | Người đọc | Người chạy | Người phản biện / QA chéo |
|---|---|---|---|---|
| Chu trình 1 · EU AI Act | nguyenhung1901 | hoangngochieu10012000 | buiquyanh9 | mynameduyjob |
| Chu trình 2 · Luật AI Việt Nam | hoangngochieu10012000 | buiquyanh9 | mynameduyjob | nguyenhung1901 |
| Chu trình 3 · NIST AI RMF | mynameduyjob | nguyenhung1901 | hoangngochieu10012000 | buiquyanh9 |
| Lab 8 | buiquyanh9 (`tranh-luan.md`, xếp loại capstone) | mynameduyjob | nguyenhung1901 (ma trận và kiểm tra) | hoangngochieu10012000 (ghi `lab-8.md`) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @nguyenhung1901

- Việc đã làm: Hoàn thành Chu trình 1, phân loại E1–E6 theo EU AI Act trong `ngay-08/bac-eu.csv`. Phân tích U01–U05 và điền các nghĩa vụ liên quan vào `ngay-08/ma-tran.csv`. Phối hợp ghép ma trận và kiểm tra kết quả.
- Điều học được: Bậc rủi ro AI cần được xác định theo mục đích sử dụng và vai trò của tổ chức, không chỉ theo công nghệ. DriverFast dùng trong tuyển dụng có thể thuộc nhóm rủi ro cao theo Phụ lục III EU AI Act, trong khi xác minh sinh trắc 1:1 không mặc nhiên thuộc nhóm này. Cần đánh giá riêng nghĩa vụ của nhà cung cấp và bên triển khai, đồng thời không đồng nhất phân loại EU với pháp luật Việt Nam.

### @buiquyanh9

- Việc đã làm: Viết lập luận hai phía, kết luận có giả định và câu hỏi Pháp chế cho U02 SafeScore/U06 phát hiện gian lận trong `ngay-08/tranh-luan.md`; nhập danh mục Ngày 7 final và xếp loại đủ 11 hệ thống AI, gồm A12–A15 shadow AI, trong `capstone/khung-ai/xep-loai-rui-ro.csv`. Đồng bộ owner theo bản nhóm và đối chiếu quyết định dừng cùng 8 điều kiện của DPIA Ngày 6; ghi các giả định và điểm cần bàn giao tại `capstone/khung-ai/README.md`.
- Điều học được: Ngoại lệ phát hiện gian lận tài chính tại Phụ lục III 5(b) không loại trừ việc một hệ thống thuộc nhóm quản lý người lao động ở 4(b); cần xét mục đích và tác động thực tế. Ngoại lệ Điều 6(3) không áp dụng khi hệ thống đã thuộc Phụ lục III và có lập hồ sơ cá nhân.

### @hoangngochieu10012000

- Việc đã làm: Hoàn thành Chu trình 2 (`ngay-08/so-sanh.csv`, vượt qua `kiem_so_sanh.py`), hoàn thành 5 thẻ U06–U10 trong `ngay-08/ma-tran.csv` (vượt qua `kiem_ma_tran.py` đủ 10/10 thẻ), và tổng hợp 3 câu hỏi + câu hỏi Ngày 9 trong `ngay-08/lab-8.md`.
- Điều học được: Cách phân biệt ranh giới giữa phạm vi rủi ro cao theo danh mục 6 lĩnh vực của Luật AI Việt Nam (Luật 134/2025/QH15, QĐ 33/2026/QĐ-TTg) với Phụ lục III của EU AI Act, cũng như sự thay đổi nghĩa vụ và trách nhiệm bồi thường khi CaseCo đóng vai Bên triển khai thay vì Nhà cung cấp.

### @mynameduyjob

- Việc đã làm: Hoàn thành Chu trình 3 xếp 8 hoạt động vào 4 chức năng NIST AI RMF (`ngay-08/nist.csv`, vượt qua `kiem_nist.py`), viết mục "Tuân thủ pháp luật về AI" trong `capstone/van-hanh/charter-v0.md` đồng bộ với danh mục 11 hệ thống AI của nhóm, và hoàn thành thêm bài mở rộng 4 tình huống báo cáo sự cố theo Điều 73 EU AI Act & Điều 19 Nghị định 142/2026/NĐ-CP (`ngay-08/su-co.csv`, vượt qua `kiem_su_co.py`).
- Điều học được: Pháp luật về AI (EU AI Act và Luật 134/2025/QH15) xác định rõ nghĩa vụ pháp lý bắt buộc theo vai trò và mốc thời hạn tuân thủ, còn khung NIST AI RMF 1.0 và tiêu chuẩn ISO/IEC 42001:2023 cung cấp cấu trúc quản trị thực thi (ai phê duyệt, đo chỉ số thiên lệch nào, khi nào dừng mô hình và báo cáo sự cố trong bao lâu).
