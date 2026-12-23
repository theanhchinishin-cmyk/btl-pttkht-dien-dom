# BTL Phân tích, thiết kế hệ thống: Điện Đóm

Môn AC3010, học kỳ 26.1, lớp 174433, nhóm G12. Nộp ngày 24/12/2026.

Điện Đóm là trò chơi giải đố mạch điện cho học sinh lớp 8. Repo này chỉ chứa hồ sơ bài tập lớn. Mã nguồn game nằm ở [dien-dom](https://github.com/theanhchinishin-cmyk/dien-dom).

## Trong repo có gì

| Tệp hoặc thư mục | Nội dung |
| --- | --- |
| `Bao_cao_DienDom.docx` | Báo cáo, 40 trang, có mục lục |
| `Mo_ta_use_case_DienDom.docx` | Mô tả 8 use case (báo cáo chép lại ở mục 2.3) |
| `The_CRC_DienDom.docx` | 11 thẻ CRC |
| `Project_Workbook_DienDom.xlsx` | Yêu cầu, truy vết, nhật ký rà soát |
| `Slide_thuyet_trinh_DienDom.pptx` | 27 slide để chiếu khi thuyết trình, làm trên mẫu HUST 2026, có 7 phim bot chạy game và lời nói nháp do AI soạn |
| `Slide_bao_ve_DienDom.pptx` | Bản slide đầu tiên, 13 slide |
| `so_do/` | 17 sơ đồ, mỗi sơ đồ có `.drawio` để sửa và `.png` để xem |
| `minh_chung/` | Ảnh chụp lúc bot chạy thử |
| `giao_dien/` | 8 ảnh màn hình game dùng ở mục 1.3 của báo cáo |
| `trang_ca_nhan/` | 5 trang HTML, mỗi người một trang: học nền PTTKHT từ số 0, giải thích phần của mình, chuẩn bị bảo vệ |

## Phân công

| Thành viên | MSSV | Use case | Trang riêng |
| --- | --- | --- | --- |
| Trần Thế Quang | 202411991 | UC-03 | `trang_ca_nhan/quang.html` |
| Hoàng Mạc Gia Phú | 202411985 | UC-05, UC-06 | `trang_ca_nhan/phu.html` |
| Nguyễn Công Thắng | 202412003 | UC-04 | `trang_ca_nhan/thang.html` |
| Nguyễn Lê Hồng Nhung | 202411982 | UC-01, UC-07 | `trang_ca_nhan/nhung.html` |
| Vũ Minh Phát | 202411983 | UC-02 | `trang_ca_nhan/phat.html` |

Chưa biết gì về môn này thì mở trang của mình và đọc từ trên xuống. Phần 1 có 8 bài học nền, phần 2 giải thích từng sơ đồ và từng lớp, phần 3 để tập nói và tập trả lời.

GitHub chỉ hiện mã của tệp HTML. Muốn xem trang thì tải về (Code, Download ZIP) rồi mở bằng trình duyệt. Mỗi trang đã có sẵn hình và phông chữ, mở được khi không có mạng.

## Còn phải làm trước khi nộp

- Mỗi người tự thử lại kịch bản của mình và ghi kết quả vào mục 3.2.
- Viết lại các đoạn “Bản nháp do AI soạn” bằng lời của mình, ghi đóng góp thật ở mục 5.
- REQ-07 đã sửa theo game (23/12/2026). Thắng đọc lại và ghi lý do nhóm chọn cách này.
- REQ-15 (âm thanh) viết thêm ngày 23/12/2026 theo game. Mức Could do AI đề xuất, cả nhóm xác nhận.
- SD-01 đến SD-04, COM-02, COM-03 và CD-01 có bản mới ngày 23/12/2026. Người phụ trách mở hình trong `so_do` đọc lại.
- Mở sách giáo khoa kiểm lại số trang và kí hiệu điốt, LED.
- Sửa yêu cầu hoặc mô tả use case thì sửa cả mục 1.4, 2.3 trong báo cáo.
- Điền hết các chỗ trong [ngoặc vuông]. Bấm vào mục lục, nhấn F9 để cập nhật số trang, rồi xuất PDF.

## Khai báo AI

Bản nháp của hồ sơ, sơ đồ, 5 trang HTML và lần chạy thử bằng bot do Claude (Claude Code) làm. Chi tiết ở mục 5 của báo cáo.
