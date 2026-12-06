# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** Đặng Duy Anh  
**Lớp:** CNTT 18-08  
**Mã sinh viên:** 1871020038  
**Dữ liệu:** transactions_demo.csv / online_retail.csv  
**Link mã nguồn (nếu có):** https://github.com/Duyadag194/FIT4112.git

## 1. Làm sạch và tạo giỏ hàng
- Số dòng trước/sau làm sạch: 152 / 149
- Vì sao phải loại bỏ hóa đơn hủy và số lượng âm? Để loại bỏ các giao dịch hủy/trả hàng, lỗi nhập liệu hoặc giá trị bất hợp lệ không phản ánh hành vi mua sắm thực tế của khách hàng.
- Kích thước ma trận basket (hóa đơn × sản phẩm): 40 x 9
- Ý nghĩa của giá trị 0 và 1: Mỗi hàng là 1 hóa đơn (giỏ hàng), mỗi cột là 1 sản phẩm. Giá trị 1 (True) cho biết sản phẩm có xuất hiện trong hóa đơn đó, giá trị 0 (False) cho biết không xuất hiện; chuyển sang 0/1 để đo sự cùng xuất hiện trong giỏ mà không bị lệch bởi số lượng mua lớn.

## 2. Năm luật kết hợp đáng chú ý

| STT | Nếu mua | Thì thường mua | Support | Confidence | Lift |
|---|---|---|---:|---:|---:|
| 1 | Rice,Tea | Eggs | 0.200 | 1.000 | 5.000 |
| 2 | Eggs | Rice,Tea | 0.200 | 1.000 | 5.000 |
| 3 | Eggs | Rice | 0.200 | 1.000 | 4.000 |
| 4 | Bread,Eggs | Rice | 2.000 | 1.000 | 4.000 |
| 5 | Rice | Eggs | 0.200 | 800 | 4.000 |

## 3. Thử thay đổi min_support

| min_support | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | 70 | 211 |
| 0.20 | 35 | 84 |

**Nhận xét:** Khi tăng 'min_support' từ '0.10' lên '0.20' ngưỡng tần suất xuất hiện đồng thời cao hơn khiến nhiều tập mục ít phổ biến bị loại từ đầu (tập mục phổ biến giảm từ 70 xuống 35), kéo theo số luật kết hợp sinh ra giảm mạnh (từ 211 xuống 84).

## 4. Diễn giải 2 luật
- Luật 1: Trong các hóa đơn có cả 'Rice' và 'Tea', có 100% hóa đơn xuất hiện kèm 'Eggs' (chiếm 20% tổng giao dịch), và mức độ cùng xuất hiện cao gấp 5 lần so với trường hợp mua độc lập ngẫu nhiên (không khẳng định quan hệ nhân quả).
- Luật 2: Trong các hóa đơn có 'Eggs', 100% hóa đơn có 'Rice' (chiếm 20% tổng giao dịch), với 'lift = 4.000' cho thấy sự kết hợp đáng chú ý giữa hai mặt hàng này.

## 5. Đề xuất và giới hạn
- **Đề xuất một hành động bán lẻ:** Gợi ý mua kèm hoặc đặt trưng bày/combo hợp lý cho nhóm 'Rice', 'Tea', 'Eggs' khi biên lợi nhuận sản phẩm đủ tốt, tồn kho ổn định và mức độ phổ biến đủ lớn để triển khai thực tế.
- **Dựa vào luật nào và vì sao:** Dựa vào luật "Rice, Tea -> Eggs" (support = 0.200, confidence = 1.000, lift = 5.000) và "Eggs -> Rice" (support = 0.200, confidence = 1.000, lift = 4.000) vì các luật này có độ tin cậy cao (100%) và chỉ số lift lớn hơn 1 (5.0 và 4.0), cho thấy mức độ xuất hiện đồng thời cao hơn đáng kể so với mua độc lập ngẫu nhiên.
- **Một hạn chế của kết luận:** Dữ liệu transactions_demo.csv là dữ liệu giả lập quy mô nhỏ, thiếu thông tin khách hàng/thời điểm giao dịch và luật kết hợp chỉ phản ánh sự cùng xuất hiện chứ không chứng minh quan hệ nhân quả.
