# Nguồn dữ liệu tập 12: cuốc taxi vàng ở New York, thêm giờ đón

Cùng nguồn, cùng tệp gốc tháng 3/2023, cùng cách lọc và cùng căn cứ dùng lại với tập 9: TLC Trip Record Data, Yellow Taxi, của Ủy ban Taxi và Limousine thành phố New York. Đọc `../tap09/NGUON.md`, chỗ chưa chắc về giấy phép ghi ở đó vẫn còn nguyên. Thành phố không bảo đảm dữ liệu đầy đủ hay chính xác. Dữ liệu này không thuộc giấy phép MIT của phần code.

`cuoc-xe-gio-2023-03.csv`: 14.860 cuốc.

- Mỗi ngày, mỗi giờ rút ngẫu nhiên 20 cuốc (31 ngày x 24 giờ, ngày 12/3 đổi giờ mùa hè nên thiếu một giờ). Đây KHÔNG phải tỉ lệ thật trong ngày.
- 6 cột: `ngay`, `thu` (0 = thứ Hai), `gio` (giờ đón, số nguyên 0-23, giờ New York), `km`, `phut`, `tien` (tiền đồng hồ, đô la Mỹ).
- Không có khu vực đón / trả, không có phút lẻ của giờ đón.
- Đoạn 1 tới 6 của Colab chỉ dùng ngày thường và cuốc từ 0,5 km: 10.957 cuốc, 23 ngày.
