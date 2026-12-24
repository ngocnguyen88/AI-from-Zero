# Nguồn dữ liệu tập 9: cuốc taxi vàng ở New York

| Mục | Ghi |
|---|---|
| Dữ liệu | TLC Trip Record Data, Yellow Taxi, của Ủy ban Taxi và Limousine thành phố New York (NYC Taxi & Limousine Commission) |
| Trang | https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page |
| Tệp gốc đã tải 24/12/2026 | https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2023-03.parquet và `..._2023-10.parquet` (sha256: tháng 3 `e7d44943111b007bf0e7084863511886e0db29f862f9a96239383a1f86c6c26e`, tháng 10 `dc5f069476d350df802ed8120f3b39ec321c34cfa905381e87f608c78ca0c645`) |
| Cũng nằm trên NYC Open Data | "2023 Yellow Taxi Trip Data", https://data.cityofnewyork.us/d/4b4i-vvec (mục lục: https://catalog.data.gov/dataset/2023-yellow-taxi-trip-data, ghi "public") |
| Quyền dùng lại | Bộ luật hành chính New York § 23-502(d): dữ liệu công khai phải được cung cấp "without any registration requirement, license requirement or restrictions on their use"; thành phố được yêu cầu người đăng lại ghi rõ nguồn, phiên bản và chỗ đã sửa. Đọc ở bản chép https://nycadmincode.readthedocs.io/t23/c05/index.html |
| Bảo đảm | Không có. § 23-504: thành phố không bảo đảm dữ liệu đầy đủ hay chính xác; trang TLC cũng ghi vậy |
| Bảng giá niêm yết | https://www.nyc.gov/site/tlc/passengers/taxi-fare.page: 3,00 đô mở cửa; 0,70 đô mỗi 1/5 dặm khi chạy trên 12 dặm / giờ; 0,70 đô mỗi 60 giây khi chạy chậm hoặc đứng |
| Ý nghĩa các cột | https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf (bản 05/11/2026) |

**Chưa chắc về giấy phép:** không có giấy phép kiểu CC gắn trực tiếp vào tệp. Trang data.cityofnewyork.us chặn máy (403) nên mục giấy phép trên trang đó CHƯA đọc tận mắt; điều khoản chung của nyc.gov có câu "All rights are reserved" cho nội dung trang web và không nhắc gì tới bộ dữ liệu. Căn cứ dùng lại là điều luật trên. Có một dự luật năm 2017 (Int. 1707-A) đề nghị sửa đúng câu này, bỏ "registration / license requirement" mà vẫn giữ "without any restrictions on their use"; chưa kiểm nó có hiệu lực không. Vì vậy bộ phát cho người xem chỉ lấy năm 2023 (năm chắc chắn có trên NYC Open Data). Tháng 10/2026 chỉ dùng để thử, không phát.

## Đã sửa gì so với bản gốc
- `cuoc-xe-2023-03.csv`, `cuoc-xe-2023-10.csv`: mỗi ngày rút ngẫu nhiên 300 cuốc (9.300 cuốc / tháng).
- Chỉ giữ cuốc tính theo đồng hồ, giá thường (RatecodeID 1), trả thẻ hoặc tiền mặt. Bỏ cuốc giá cố định đi sân bay JFK, giá thoả thuận, cuốc đặt trước giá (Flex Fare).
- Bỏ dòng ghi hỏng: dưới 3 đô, dưới 0,2 hoặc trên 50 km, dưới 1 hoặc trên 180 phút (1,2% số cuốc theo đồng hồ của tháng 3).
- Đổi dặm ra km (x 1,609344), làm tròn 0,01 km và 0,1 phút.
- 4 cột: `ngay`, `km`, `phut`, `tien` (tiền đồng hồ, đô la Mỹ, chưa gồm phụ phí, thuế, cầu đường, tiền boa).

## Thông tin cá nhân
Tệp gốc không có tên, biển số, số xe hay mã tài xế. Bộ phát còn bỏ luôn giờ đón, giờ trả, khu vực đón và trả, để không ghép ngược ra chuyến đi của ai.
