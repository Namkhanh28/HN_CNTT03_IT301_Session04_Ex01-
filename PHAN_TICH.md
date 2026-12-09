# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng            | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ   | Thông báo trong các bẫy                              |
| -------------------- | ------------------- | -------------------------- | ---------------------------------------------------- |
| Xem lịch sử,điểm     |                     | Danh sách hóa đơn          | không có đơn nào                                     |
| Thêm hóa đơn         | số tiền (int)       | Thêm đơn thành công        | Là số nguyên >1K , <5tr , kp số nguyên dương         |
| Đếm hóa đơn lớn      | số tiền (int)       | Danh sách đơn lớn +số tièn | `Lỗi: Ngưỡng phải là số nguyên dương`                |
| Tìm hóa đơn lớn nhất |                     | in Hóa đơn lớn nhất        | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5` |
| Thoát                |                     |

## 2. Luồng chương trình

Các bước xử lý theo lựa chọn:

- Chọn 1 – Xem lịch sử và điểm:
  1. Kiểm tra danh sách hóa đơn.
  2. Nếu danh sách rỗng, in Chưa có hóa đơn nào..
  3. Nếu có dữ liệu, hiển thị từng hóa đơn theo số thứ tự.
  4. Gọi total_points() để tính tổng điểm, sau đó gọi tier() để xác định hạng thẻ và in kết quả.
- Chọn 2 – Thêm hóa đơn:
  1. Nhập số tiền hóa đơn.
  2. Kiểm tra dữ liệu phải là số nguyên trong khoảng từ 1.000 đến 5.000.000.
  3. Nếu dữ liệu hợp lệ, thêm hóa đơn vào cuối danh sách.
  4. Tính lại tổng điểm và in thông báo thêm hóa đơn thành công.
  5. Nếu dữ liệu sai, in thông báo lỗi và quay lại menu; lịch sử không bị thay đổi.
- Chọn 3 – Đếm hóa đơn lớn:
  1. Nhập ngưỡng tiền.
  2. Kiểm tra ngưỡng phải là số nguyên dương.
  3. Gọi count_big() để đếm số hóa đơn có số tiền lớn hơn hoặc bằng ngưỡng.
  4. In số lượng hóa đơn đạt ngưỡng theo đúng mẫu thông báo của đề.
  5. Nếu ngưỡng sai, in thông báo lỗi và quay lại menu.
- Chọn 4 – Hóa đơn lớn nhất:
  1. Gọi largest() với danh sách hóa đơn hiện tại.
  2. Nếu kết quả là None, in Chưa có hóa đơn nào..
  3. Nếu có kết quả, định dạng tiền và in Hóa đơn lớn nhất: <tiền>.
- Chọn 5 – Thoát: In Cảm ơn quý khách. Hẹn gặp lại! và kết thúc chương trình.
- Nhập sai lựa chọn menu: In Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và yêu cầu nhập lại. Nếu bổ sung quy tắc giới hạn 5 lần nhập sai liên tiếp thì cần triển khai thêm bộ đếm số lần sai trong main.py; yêu cầu gốc của đề chỉ yêu cầu thông báo lỗi và hỏi lại, chưa quy định khóa chương trình sau 5 lần.

## 3. Ba hàm đệ quy

| Hàm          | Trường hợp cơ sở                                                            | Bước đệ quy | Vì sao dừng |
| ------------ | --------------------------------------------------------------------------- | ----------- | ----------- |
| total_points | Nếu bills rỗng ([]), trả về 0.                                              |             |             |
| count_big    | Nếu bills rỗng ([]), trả về 0.                                              |             |             |
| largest      | Nếu danh sách rỗng, trả về None; nếu chỉ có một phần tử, trả về phần tử đó. |             |             |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):

## 4. Hội viên có 5.000 hóa đơn

Nếu một hội viên có 5.000 hóa đơn, ba hàm đệ quy có thể không xử lý hết được vì mỗi hóa đơn tạo thêm một tầng gọi hàm. Python có giới hạn độ sâu đệ quy mặc định (thường khoảng 1.000 tầng, tùy môi trường chạy). Khi độ sâu vượt giới hạn, chương trình có thể phát sinh lỗi:
RecursionError: maximum recursion depth exceeded
Ngoài ra, biểu thức bills[1:] tạo ra một danh sách con mới ở mỗi lần gọi, làm tăng chi phí bộ nhớ và thời gian xử lý.

Vì vậy, cách viết đệ quy trong bài phù hợp để luyện tập với danh sách nhỏ và hiểu cách chia bài toán thành phần tử đầu cùng phần còn lại. Với hệ thống thực tế có hàng nghìn hóa đơn, nên cân nhắc vòng lặp hoặc cách xử lý theo lô để tránh giới hạn độ sâu đệ quy. Tuy nhiên, trong phạm vi bài tập này, ba hàm vẫn phải giữ đúng yêu cầu sử dụng đệ quy và không dùng vòng lặp.
