# Bài tập về nhà 2 — Hàng chờ theo độ sáng

Cùng 27 suất còn lại, seed 0, 30% lấy mẫu ngẫu nhiên và tối đa 4 khung mỗi phiên. Hàng chờ thứ hai thay điểm bất định bằng 255 trừ độ sáng V trung bình của khung. Độ phủ tối được tính theo phiên có trung vị độ sáng dưới 70.

| Hàng chờ | Khung đã chọn | Khung thuộc phiên tối | Phiên tối |
|---|---:|---:|---:|
| K (bất định) | 27 | 6 | 4 |
| K (độ sáng) | 27 | 21 | 7 |

Xếp hạng theo độ sáng đi thẳng vào điều kiện thiếu sáng dù M0 không đề xuất người. Cách đó có thể ưu tiên khung rất tối không có người và bỏ qua một số trường hợp khó ở ảnh sáng. Phép so này chỉ đo độ phủ trước khi gán nhãn. Danh sách thử không dùng thêm suất và không đổi A/B.
