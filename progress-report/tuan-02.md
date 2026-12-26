# Báo cáo tiến độ – Tuần 2

\- **Sinh viên:** Phạm Tuấn Khoa – MSSV 110124095 – Lớp DA24TTC<br>
\- **Đề tài:** Tìm hiểu mô hình Decision Tree (DT) và ứng dụng<br>
\- **GVHD:** ThS. Ngô Thanh Huy<br>
\- **Thời gian:** 26/10/2026 – 08/11/2026<br>

## 1. Công việc đã thực hiện
\- Tìm hiểu và so sánh ba thuật toán ID3, C4.5, CART (độ đo chọn thuộc tính, kiểu thuộc tính xử lý, số nhánh mỗi nút, cách cắt tỉa); xác định scikit-learn cài đặt phiên bản tối ưu của CART.<br>
\- Tìm hiểu các tham số chính của `DecisionTreeClassifier`: criterion, max_depth, min_samples_split, min_samples_leaf, max_features, ccp_alpha, class_weight, random_state.<br>
\- Tính tay entropy, information gain, gain ratio và Gini trên tập "Chơi tennis" (14 mẫu); viết code kiểm chứng, kết quả trùng khớp (H(S) = 0,940; IG(Quang cảnh) = 0,247).<br>
\- Chọn 3 tập dữ liệu công khai: Iris (150 mẫu), Wine (178 mẫu), Breast Cancer Wisconsin (569 mẫu); khảo sát số mẫu, số thuộc tính, phân bố lớp, giá trị thiếu (không có).<br>
\- Tiền xử lý: đảo nhãn Breast Cancer để lớp dương là malignant; chia 70% huấn luyện / 30% kiểm tra có phân tầng, random_state = 42.<br>
\- Huấn luyện thử mô hình với tham số mặc định trên cả ba tập.<br>
\- Viết quyển báo cáo: Chương 1 (Tổng quan) và Chương 2 (Cơ sở lý thuyết).<br>

## 2. Kết quả đạt được
\- Bảng so sánh ID3/C4.5/CART và bảng tham số (Bảng 2.3, 2.4 trong báo cáo).<br>
\- Mô hình mặc định: độ chính xác huấn luyện 1,000 trên cả ba tập; kiểm tra 0,933 (Iris), 0,963 (Wine), 0,901 (Breast Cancer) → có dấu hiệu quá khớp, sẽ khảo sát ở tuần 3.<br>
\- File: `thesis/doc/BaoCao_DACSN_PhamTuanKhoa_DecisionTree.docx` (Chương 1, 2).<br>

## 3. Khó khăn, vướng mắc
\- scikit-learn chỉ tạo cây nhị phân và cần thuộc tính dạng số, nên cây trên tập "Chơi tennis" (sau khi mã hóa one-hot) khác cây ID3 tính tay; đã tìm hiểu nguyên nhân và ghi nhận để trình bày trong báo cáo.<br>

## 4. Kế hoạch tuần tiếp theo (09/11 – 22/11/2026)
\- Vẽ cây quyết định, xem các luật rẽ nhánh và mức độ quan trọng của thuộc tính.<br>
\- Thử các cấu hình tham số: criterion, max_depth, min_samples_leaf, ccp_alpha; ghi lại kết quả.<br>
\- Viết Chương 3 (Hiện thực hóa nghiên cứu).<br>
