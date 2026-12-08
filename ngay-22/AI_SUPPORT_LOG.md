# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

Công cụ AI dùng: Claude Code (Claude Sonnet 5.5) chạy trong VS Code, đọc trực tiếp các file của repo và các file PDF của NTSB do tôi đính kèm.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Hiểu yêu cầu lab và chọn ngành | Đọc các file hướng dẫn của repo, tóm tắt quy trình và luật của bài, giải thích cách chọn ngành | Tự chọn ngành. Lúc đầu chọn Y tế, sau đổi sang Mobility / autonomous driving | AI trích từ chính các file trong repo (docs, RUBRIC) |
| Giải thích 8 kiểu lỗi và 4 lớp của system map | Đối chiếu ảnh slide trang 27–29 tôi gửi với phần Harm Map của lab, chỉ ra trường nào dùng slide nào | Gửi ảnh slide | AI đối chiếu trực tiếp với nội dung ảnh slide |
| Gợi ý case Mobility (Uber ATG Tempe 2018) | Tôi dán một đoạn tóm tắt về vụ Uber (gồm thỏa thuận dân sự, án của vận hành viên, và số mục QĐ 33/2026). AI mở trang điều tra của NTSB để kiểm chứng và chỉ dùng phần NTSB xác nhận được | Dán đoạn tóm tắt và đính kèm báo cáo NTSB/HAR-19/03 (PDF) | Thỏa thuận dân sự, án của vận hành viên, và số mục, số trang QĐ 33/2026 trong đoạn tóm tắt: AI và tôi chưa kiểm chứng được nên đã bỏ khỏi bài, ghi ở mục "Chưa có bằng chứng". AI đối chiếu số liệu NTSB với PDF. Tôi đã đối chiếu |
| Chọn case 2 (Tesla Autopilot, Williston 2016) | Tìm trang điều tra NTSB HWY16FH018; trang đọc được nhưng bản PDF không trích được chữ trên máy tôi, nên AI đề nghị tôi đính kèm PDF | Chọn hướng Tesla Autopilot, đính kèm báo cáo NTSB/HAR-17/02 (PDF) | AI đọc số liệu trực tiếp từ PDF đính kèm, không dùng trí nhớ |
| Soạn Industry Risk Snapshot (Mobility) | Soạn nháp 4 dòng từ kiến thức chung về ngành, ghi rõ là giả thuyết ban đầu; chỉ nêu QĐ 33/2026 theo đúng câu trong file hướng dẫn của repo (slide trang 34) | Tôi đã đọc | AI ghi rõ chưa tự đối chiếu văn bản gốc của QĐ 33/2026 |
| Soạn Brief Case và Harm Map case 1 (Uber) | Soạn nháp từ báo cáo NTSB/HAR-19/03: 7 mục Brief Case, 11 trường Harm Map, đề xuất cách ghép failure mode và layer, ghi số trang cho từng số liệu | Cung cấp nguồn và tôi đã đọc lại nhưng không gửi gì | AI tự soát lại số trang và sửa: một chỗ ghi sai trang cho câu "NTSB không quy lỗi pháp lý", đổi cách gọi vận hành viên cho trung tính. Phần ghép failure mode và layer là đề xuất của AI, tôi chịu trách nhiệm khi nộp |
| Soạn Brief Case và Harm Map case 2 (Tesla) | Soạn nháp từ báo cáo NTSB/HAR-17/02 theo cùng cách | Cung cấp nguồn. | AI tự soát và sửa ba chỗ: thay "12 nhà sản xuất" bằng "khoảng 12 (a dozen)" đúng như báo cáo; sửa câu về AEB cho đúng nguồn (giới hạn chung của ngành, không riêng Tesla); đổi "chính nó" thành "tự". Ghi rõ failure mode "Không chuyển người" chỉ gần đúng, không chắc |
| Điền README mục 1 | Điền họ tên và mã học viên lấy từ tên thư mục repo; điền ngành | Ô Lớp chưa điền | Chưa điền Lớp |
| Chạy script tự kiểm | Chạy `scripts/kiem_nop_bai.py` sau mỗi bước và báo kết quả | Đọc kết quả | Script báo case 1 và case 2 đủ 7 mục và 11 trường, không dùng chung nguồn |
| Chuẩn bị dòng Mobility cho phần A của bảng bàn | Soạn nháp dòng của ngành Mobility từ Snapshot và Harm Map | Mang đi thảo luận với bàn | Sẽ đối chiếu lại với dòng ngành của các bạn trong bàn |
