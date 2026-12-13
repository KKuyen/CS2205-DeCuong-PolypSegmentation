# Kết hợp MultiResUNet và mô hình nền tảng Segment Anything để nâng cao khả năng tổng quát hóa liên trung tâm trong phân đoạn polyp nội soi đại tràng

*Combining MultiResUNet and Segment Anything Foundation Models for Cross-Center Generalizable Polyp Segmentation in Colonoscopy Images*

Đề cương đồ án cuối kỳ môn **CS2205 – Phương pháp luận nghiên cứu khoa học** (lớp CS2205.AUG2026)
Giảng viên: PGS.TS. Lê Đình Duy
Trường Đại học Công nghệ Thông tin, ĐHQG-HCM

**Học viên:** Trần Hồng Quyền – MSHV 26848184

## Tài liệu

| Tài liệu | Tập tin |
|---|---|
| Đề cương nghiên cứu | [CS2205.AUG2026.DeCuong.Doc.pdf](CS2205.AUG2026.DeCuong.Doc.pdf) |
| Slide trình bày | [CS2205.AUG2026.DeCuong.Slide.pdf](CS2205.AUG2026.DeCuong.Slide.pdf) |
| Poster A3 | [CS2205.AUG2026.DeCuong.Poster.pdf](CS2205.AUG2026.DeCuong.Poster.pdf) |

File gốc (chỉnh sửa được) nằm trong thư mục [`source/`](source/): đề cương (`.docx`), slide và poster (`.pptx`).

**Video trình bày (YouTube):** https://www.youtube.com/watch?v=seY1Qm0Z4Pg

## Tóm tắt

Các mạng phân đoạn polyp chuyên biệt như MultiResUNet đạt kết quả tốt trên dữ liệu cùng nguồn nhưng giảm mạnh khi áp dụng cho ảnh nội soi của bệnh viện khác. Đề cương này đề xuất quy trình hai giai đoạn: MultiResUNet dự đoán vùng polyp rồi tự sinh prompt (hộp, điểm, mặt nạ), sau đó SAM 2 hoặc MedSAM khoanh lại biên polyp. Mô hình được huấn luyện trên Kvasir-SEG và CVC-ClinicDB, kiểm thử trên năm nguồn ngoài miền là CVC-ColonDB, ETIS, CVC-300, PolypGen (báo cáo theo từng trung tâm) và NeoPolyp (Việt Nam). Thí nghiệm gồm 16 cấu hình (2 mô hình SAM × 4 dạng prompt × 2 chế độ: giữ nguyên trọng số hoặc tinh chỉnh LoRA), so sánh với U-Net, MultiResUNet, PraNet và Polyp-PVT. Kết quả dự kiến gồm bộ đánh giá có thể tái lập, bảng so sánh, khuyến nghị cấu hình theo độ chính xác và chi phí, cùng một ứng dụng web minh họa bằng Gradio.

## Câu hỏi nghiên cứu

1. **RQ1:** MultiResUNet suy giảm bao nhiêu ở bệnh viện chưa thấy, so với PraNet và Polyp-PVT?
2. **RQ2:** Prompt từ MultiResUNet có giúp SAM 2 / MedSAM thu hẹp khoảng cách không? Dạng prompt nào ổn định nhất? LoRA giúp hay hại?
3. **RQ3:** Lỗi còn lại do bước sinh prompt hay bước khoanh biên, và thay đổi theo kích thước polyp ra sao?

## Dữ liệu sử dụng

Toàn bộ dữ liệu đều công khai.

| Vai trò | Bộ dữ liệu | Số ảnh |
|---|---|---|
| Huấn luyện | Kvasir-SEG, CVC-ClinicDB | 900 và 550 |
| Kiểm thử trong miền | Kvasir-SEG, CVC-ClinicDB | 100 và 62 |
| Kiểm thử ngoài miền | CVC-ColonDB | 380 |
| Kiểm thử ngoài miền | ETIS | 196 |
| Kiểm thử ngoài miền | CVC-300 | 60 |
| Kiểm thử ngoài miền | PolypGen | 6 trung tâm |
| Kiểm thử ngoài miền | NeoPolyp (Việt Nam) | 1.000 |

> Đây là **đề cương** nghiên cứu, chưa phải báo cáo kết quả.
