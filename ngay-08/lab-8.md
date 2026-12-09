# Lab 8: ghi chép của nhóm

**Nhóm:** (cập nhật tên nhóm từ `TEAM.md`)   **Thành viên có mặt:** `@hoangngochieu10012000` (cập nhật thêm 3 thành viên từ `TEAM.md`)

## Ba câu hỏi

1. **Hệ thống nào hai luật xếp khác nhau nhiều nhất? Vì sao hai luật khác nhau ở chỗ đó?**
   - **Khác biệt lớn nhất trong ma trận:**
     - **U05 · MoodCam** lệch tới 3 bậc: EU AI Act xếp `CAM` (Điều 5(1)(f) cấm suy luận cảm xúc ở nơi làm việc trừ lý do y tế/an toàn), trong khi nếu đối chiếu với Luật Trí tuệ nhân tạo Việt Nam số 134/2025/QH15 và Quyết định 33/2026/QĐ-TTg thì không nằm trong Danh mục rủi ro cao (`THAP`, dù vẫn cần Pháp chế kiểm tra Điều 7 về hành vi bị nghiêm cấm trước khi triển khai).
     - Nhóm hệ thống **tuyển dụng và quản lý người lao động** gồm **U01 · DriverFast**, **U02 · SafeScore** và **U06 · Phát hiện gian lận** (xếp `CAO` ở EU theo hướng thận trọng do tự động khóa tài khoản và giữ tiền 7 ngày, đồng thời đưa vào ca biên để hỏi Pháp chế) đều lệch 2 bậc: EU xếp `CAO` theo Điều 6(2), Phụ lục III điểm 4(a)–4(b), trong khi Việt Nam xếp `THAP`.
   - **Nguyên nhân hai luật khác nhau:**
     - **EU AI Act** bảo vệ chặt nhóm quan hệ lao động (cấm suy luận cảm xúc tại nơi làm việc ở Điều 5; đưa tuyển dụng, sàng lọc ứng viên, giám sát/đánh giá hiệu suất và hành vi người lao động vào Phụ lục III điểm 4).
     - **Luật AI Việt Nam (Luật 134/2025/QH15, Điều 9)** gắn mức `CAO` với **Danh mục hệ thống AI rủi ro cao tại Quyết định 33/2026/QĐ-TTg** gồm 6 lĩnh vực (Giáo dục; Dân tộc, tôn giáo; Y tế; Ngân hàng; Tố tụng; Giao thông vận tải) và **chưa đưa tuyển dụng, quản lý người lao động vào danh mục hiện hành** (nhóm này vẫn chịu ràng buộc bởi Bộ luật Lao động 2019 khoản 8 Điều 3 và Luật 91/2025/QH15 Điều 30 về bảo vệ dữ liệu cá nhân).
     - Ngoài ra, 3 hệ thống chỉ chạy tại Việt Nam (**U07 · Định giá động**, **U08 · PayLater**, **U09 · Robotaxi**) nằm `NGOAI_PHAM_VI` EU AI Act (Điều 2), nhưng **U08** (cấp tín dụng tự động – lĩnh vực Ngân hàng) và **U09** (lái tự động mức cao – lĩnh vực Giao thông vận tải) lại thuộc mức `CAO` tại Việt Nam theo QĐ 33/2026.

2. **CaseCo đóng vai gì với FaceCheck và Robotaxi, và điều đó đổi nghĩa vụ của CaseCo thế nào?**
   - Với cả **U04 · FaceCheck** (mua giải pháp đối chiếu khuôn mặt 1:1 từ FaceCheck Pte. Ltd. – Singapore) và **U09 · Robotaxi** (mua phần mềm lái tự động mức cao từ hãng nước ngoài để thí điểm ở Hà Nội), CaseCo đều đóng vai **Bên triển khai (`BEN_TRIEN_KHAI`)**, không phải Nhà cung cấp (`NHA_CUNG_CAP`).
   - **Thay đổi về nghĩa vụ của CaseCo:**
     - CaseCo **không** trực tiếp thực hiện các nghĩa vụ tiền thị trường của Nhà cung cấp như tự phân loại và thông báo qua Cổng một cửa (`VN-PL`, Điều 10), đánh giá sự phù hợp trước khi đưa vào sử dụng (`VN-CA`, Điều 13), lập hồ sơ kỹ thuật gốc (`VN-HS`, Điều 14), hay chỉ định đại diện tại Việt Nam của nhà cung cấp nước ngoài (`VN-DD`, Điều 14) — các nghĩa vụ này thuộc về hãng cung cấp, nhưng CaseCo cần yêu cầu bằng chứng tuân thủ trong hợp đồng trước khi vận hành.
     - Với **Robotaxi** (`CAO` theo QĐ 33/2026), CaseCo gánh các nghĩa vụ vận hành của Bên triển khai: bảo đảm giám sát và can thiệp của con người (`VN-HO`, Điều 14), quản lý/xử lý/báo cáo sự cố (`VN-SC`, Điều 12), và giải trình với cơ quan nhà nước (`VN-GT`, Điều 14). Đáng chú ý, theo Luật 134/2025/QH15 về trách nhiệm bồi thường, khi hệ thống rủi ro cao vận hành đúng quy định mà vẫn gây thiệt hại, **Bên triển khai (CaseCo) phải bồi thường trước** rồi mới yêu cầu nhà cung cấp/nhà phát triển hoàn trả theo thỏa thuận; nếu CaseCo tự sửa đổi, tích hợp hoặc đổi mục đích làm tăng rủi ro thì phải phối hợp nhà cung cấp phân loại lại (Điều 10, Nghị định 142/2026).
     - Với **FaceCheck** (`TOI_THIEU` ở EU do Phụ lục III điểm 1(a) loại trừ xác minh sinh trắc 1:1; `THAP` ở VN), CaseCo không phát sinh nghĩa vụ rủi ro cao theo AI Act, nhưng với tư cách Bên triển khai xử lý dữ liệu khuôn mặt vẫn phải tuân thủ pháp luật bảo vệ dữ liệu cá nhân đối với dữ liệu sinh trắc học (Luật 91/2025/QH15 Điều 30) và các điều kiện kiểm soát rủi ro từ DPIA Ngày 6 (mở khóa thủ công, thẩm định nhà cung cấp).

3. **Nếu chỉ được làm một nghĩa vụ trước 2/12/2027 cho DriverFast, nhóm chọn nghĩa vụ nào, vì sao?**
   - Nhóm chọn **`EU-DG` (Điều 10 EU AI Act — Quản trị dữ liệu huấn luyện, kiểm định, kiểm thử: phù hợp, đại diện, xét thiên lệch)**.
   - **Lý do:** DriverFast (`U01`) là hệ thống rủi ro cao thuộc Phụ lục III điểm 4(a) (tuyển dụng, sàng lọc ứng viên) bán sang Berlin, có hạn áp dụng nghĩa vụ Phụ lục III là **2/12/2027** (theo Quy định (EU) 2026/1744 – Digital Omnibus). Từ phân tích tập 977 hồ sơ ở Ngày 7, rủi ro cốt lõi của DriverFast nằm ở chất lượng và thiên lệch dữ liệu huấn luyện. Quản trị dữ liệu (`EU-DG`) là điều kiện tiên quyết và tốn thời gian nhất: nếu dữ liệu đầu vào bị thiên lệch hoặc thiếu đại diện thì các bước sau như đánh giá sự phù hợp (`EU-CA`, Điều 43), lập hồ sơ kỹ thuật (`EU-TD`, Điều 11) hay giám sát con người (`EU-HO`, Điều 14) đều không thể khắc phục triệt để. Hoàn thiện `EU-DG` trước cũng giúp CaseCo đồng thời đáp ứng yêu cầu cấm phân biệt đối xử theo Bộ luật Lao động 2019 (khoản 8 Điều 3) và xử lý dữ liệu cá nhân đúng mục đích theo Luật 91/2025/QH15 (Điều 30) tại Việt Nam.

## Câu hỏi nhóm mang sang Ngày 9
- **Ai trong CaseCo nên được quyền phê duyệt đưa một hệ thống rủi ro cao vào sử dụng?**
  - Quyền phê duyệt cuối cùng không nên giao cho IT/Data Engineering (chỉ đóng vai trò *custodian* kỹ thuật) hay riêng bộ phận sản phẩm (dễ xung đột lợi ích với mục tiêu ra mắt nhanh). Thay vào đó, cần cơ chế **đồng phê duyệt** giữa **Owner tuân thủ là lãnh đạo nghiệp vụ chịu trách nhiệm về tác động** (ví dụ: Giám đốc Nhân sự/Tuyển dụng với DriverFast, Giám đốc Vận hành với SafeScore và Robotaxi, Giám đốc Sản phẩm Tài chính với PayLater) và **Pháp chế / Quản trị rủi ro (có quyền phủ quyết – veto)** tại cổng kiểm duyệt trước khi triển khai (release gate), căn cứ trên hồ sơ đánh giá tác động, đánh giá sự phù hợp và phương án giám sát con người. Sang Ngày 9, nhóm sẽ thiết kế chi tiết quy trình phê duyệt theo bậc rủi ro và điều kiện dừng khẩn cấp.

---
*Nguồn đối chiếu điều luật:* `du-lieu/eu-ai-act-tom-tat.md` (Quy định (EU) 2024/1689, đã sửa bởi Quy định (EU) 2026/1744 – Digital Omnibus) và `du-lieu/luat-ai-vn-tom-tat.md` (Luật 134/2025/QH15, Nghị định 142/2026/NĐ-CP, Quyết định 33/2026/QĐ-TTg, Luật 91/2025/QH15, Bộ luật Lao động 2019).
