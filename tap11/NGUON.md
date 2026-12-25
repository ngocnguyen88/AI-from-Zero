# Nguồn dữ liệu tập 11

`gia-tri-tap11.npz` chỉ chứa giá trị tính sẵn (512 giá trị mỗi ảnh, con số của phần trả lời, nhãn, tên tệp và tên nhóm ảnh). Không có tấm ảnh nào trong tệp này.

| Phần | Ảnh gốc để tính | Nguồn và giấy phép từng ảnh |
|---|---|---|
| 520 ảnh của bộ thẻ | bộ dùng từ tập 2 tới tập 7: thẻ mẫu tự vẽ (chữ MẪU, thông tin bịa) dán lên ảnh mặt bàn, và ảnh không có thẻ | `../tap02/DU-LIEU.md`, `../tap03/DU-LIEU.md`, `../tap06/NGUON.md` |
| 231 hoá đơn và vé | bộ của tập 8, đã che tên người và chữ ký trước khi tính | `../tap08/NGUON.md` |

Phần biết nhìn mượn từ ResNet-18 (trọng số IMAGENET1K_V1) của thư viện torchvision, giấy phép BSD-3-Clause.
