# Học AI từ số 0

Notebook chạy kèm series video "Học AI từ số 0" trên kênh YouTube [Ngọc Nguyễn Văn](https://www.youtube.com/@ngoc-nguyen-88). Dành cho người làm IT chưa học AI bao giờ: mỗi tập một notebook ngắn, chạy được trên Google Colab miễn phí, không cần cài gì trên máy.

## Các tập

### Mùa 1

| Tập | Nội dung | Chạy thử |
|---|---|---|
| 1 | AI không được lập trình, nó được dạy bằng ví dụ. Chạy mô hình nhận dạng ảnh đầu tiên (ResNet-18) | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap01/tap01.ipynb) |
| 2 | P2: Dạy AI một thứ nó chưa từng biết, chỉ với 100 tấm ảnh. Tinh chỉnh ResNet-18 nhận ra thẻ mẫu | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap02/tap02.ipynb) |
| 3 | P3: AI được 98% trong notebook, gặp dữ liệu mới còn 74%. Lỗi chia train/test hay gặp (rò rỉ dữ liệu, chia theo nhóm) | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap03/tap03.ipynb) |
| 4 | P4: AI nhận thẻ mới đúng 79%. Mở khoá phần cuối của mô hình để tăng độ chính xác lên khoảng 97% (so với mốc khoá hết) | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap04/tap04.ipynb) |
| 5 | P5: Cho AI học lâu gấp năm lần, điểm vẫn 80%. Khi nào nên dừng? Phần chọn (validation set) và dừng sớm | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap05/tap05.ipynb) |
| 6 | P6: AI đúng 97% vẫn tưởng hoá đơn là tấm thẻ. Kẻ bảng nhầm lẫn (confusion matrix) để thấy nó sai ở đâu | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap06/tap06.ipynb) |
| 7 | P7: AI đúng 97%, gửi người khác dùng còn 33%. Gói mô hình thành một tệp (ONNX) kèm cả bước đưa ảnh vào | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap07/tap07.ipynb) |
| 8 | P8: Dạy AI phân biệt hoá đơn với vé, phải làm lại bước nào? Đem mấy bước cũ sang ảnh mới, đổi mô hình đi mượn (CLIP) | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap08/tap08.ipynb) |

### Mùa 2: mở mô hình ra xem bên trong

| Tập | Nội dung | Chạy thử |
|---|---|---|
| 9 | P9: AI chỉ có 2 con số mà đoán được tiền taxi. Nó học thế nào? Một phép nhân, một phép cộng, dạy bằng cách thử hết mười nghìn cặp số | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap09/tap09.ipynb) |
| 10 | P10: AI tự sửa sai từng chút một. Nó biết sửa về phía nào? Nhích thử mỗi con số, đi về phía bớt lệch, chọn cỡ bước | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap10/tap10.ipynb) |
| 11 | P11: AI chắc 99% mà vẫn sai. Con số đó ở đâu ra? Mở phần trả lời: ba điểm, chia một trăm phần trăm (softmax), mức chắc trước thứ chưa được học | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap11/tap11.ipynb) |
| 12 | P12: Bỏ một dòng code, AI nhiều lớp chỉ còn là đường thẳng. Đoán tốc độ taxi theo giờ, xếp hai lớp, bật tắt ReLU | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap12/tap12.ipynb) |
| 13 | P13: AI sửa 11 triệu con số một lượt bằng cách đi ngược. Tự viết lượt đi ngược cho hộp 25 con số, so với nhích thử và với PyTorch | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap13/tap13.ipynb) |
| 14 | P14: Chỉ đổi cây số ra mét, AI học mãi không xong. Trừ rồi chia từng cột, và đếm số lượt phải học của từng cách ghi | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap14/tap14.ipynb) |
| 15 | P15: Hai mươi cuốc xe và cái hộp hơn bốn nghìn con số. Học lâu hơn mà đoán cuốc lạ tệ hơn, và ba cách bớt | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap15/tap15.ipynb) |
| 16 | P16: Dời tấm thẻ sang phải là AI không thấy nữa. Hộp nối hết và cái khung nhỏ đi khắp ảnh | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap16/tap16.ipynb) |
| 17 | P17: Mình chưa dạy mà AI đã nhận ra ô chân dung trên thẻ. Mở mô hình đi mượn xem có sẵn gì, rồi thay từng phần bằng con số ngẫu nhiên | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap17/tap17.ipynb) |
| 18 | P18: AI học mãi không lên mà máy không báo lỗi. Tìm từ đâu? Bắt nó học thuộc vài tấm, và kiểu viết sai mà cách thử này bỏ lọt | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap18/tap18.ipynb) |

### Mùa 3

| Tập | Nội dung | Chạy thử |
|---|---|---|
| 19 | P19: AI chỉ biết tính số, vậy chữ bạn gõ thành số nào? Đưa nguyên mã chữ cái vào, rồi phát cho mỗi tiếng một hàng 32 con số bốc đại để máy tự sửa | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap19/tap19.ipynb) |
| 20 | P20: Gõ chữ AI chưa gặp bao giờ, nó đọc kiểu gì? Dính dần từ chữ cái lên cho tới khi bảng đầy 2.000 mảnh, rồi gõ chữ của bạn vào coi nó cắt ra sao | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap20/tap20.ipynb) |
| 21 | P21: Gõ không dấu, AI nhìn vào đâu mà đọc đúng? Dạy một cái hộp nhìn hàng xóm để thêm dấu, thay thử từng tiếng coi nó dùng chỗ nào, rồi gõ câu của bạn vào | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap21/tap21.ipynb) |
| 22 | P22: AI viết cả đoạn văn mà chỉ đoán từng tiếng? Cho một cái hộp nhỏ tự viết tiếp truyện xưa, coi nó kẹt ở đâu, dò coi nó có chép không, rồi gõ câu mở của bạn vào | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap22/tap22.ipynb) |
| 23 | P23: AI trả lời trơn tru về công ty không có thật. Hỏi một mô hình chữ mượn sẵn về công ty bịa, đặt tờ nội quy vào trước câu hỏi, thử mấy câu dặn coi lúc nào nó chịu nói không có | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap23/tap23.ipynb) |
| 24 | P24: Dạy AI là 15 ngày phép, giấy mới ghi 19, nó nói số nào? Khoá con số cũ, gắn thêm một phần nhỏ rồi chỉ dạy phần đó, đưa tờ giấy đã sửa coi nó theo giấy hay theo điều đã dạy, rồi tháo ra hỏi lại (không có GPU thì dùng phần dạy sẵn) | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap24/tap24.ipynb) |
| 25 | P25: Thêm đúng một câu, AI thôi gọi tấm thẻ là phong bì. Đổi ảnh và câu ra cùng một kiểu hàng số rồi so, đếm coi danh sách thiếu tên thì nó gọi nhầm bao nhiêu tờ giấy, rồi thử ảnh và câu của bạn | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap25/tap25.ipynb) |
| 26 | P26: Thẻ hơi mờ, AI đọc trật một chữ số mà không báo. Đưa thẻ mẫu do code tự vẽ cho một mô hình chữ đọc được ảnh, làm mờ dần coi chữ số nào trật, rồi tự viết câu dặn coi nó có nói là không đọc được không | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap26/tap26.ipynb) |
| 27 | P27: Ảnh có hai tấm thẻ, AI khoanh vào chỗ trống ở giữa. Dán thẻ mẫu lên ảnh, dạy máy đưa ra khung ôm vừa tấm thẻ bằng hai cách (góp cả ảnh thành một khung, để từng chỗ tự trả lời) rồi đem ra so, đổi số thẻ và cỡ thẻ để thử | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap27/tap27.ipynb) |
| 28 | P28: Số thẻ có 12 chữ số, AI đọc ra còn 6. Hai bộ đọc nhỏ cùng đọc một dòng chữ in, một bên kẻ ô đều, một bên để máy tự dò, coi từng lát mỗi bên nói gì, rồi gõ dãy số của bạn vào thử (bộ đọc đã dạy sẵn, không cần GPU) | [![Mở trong Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ngocnguyen88/AI-from-Zero/blob/main/tap28/tap28.ipynb) |

## Cách chạy

1. Bấm nút "Mở trong Colab" ở tập bạn muốn (cần tài khoản Google).
2. Chọn Runtime > Run all, hoặc chạy từng ô bằng Shift + Enter.
3. Thử đổi ảnh của bạn ở ô 3 và xem mô hình đoán ra gì.

Chạy trên máy riêng: cần Python 3.9 trở lên và `pip install torch torchvision pillow`, rồi mở file `.ipynb` bằng Jupyter hoặc VS Code. Tập 9 và 10 chỉ cần `numpy pandas matplotlib`.

## Nguồn

- Mô hình ResNet-18 và trọng số IMAGENET1K_V1: thư viện torchvision (BSD-3-Clause).
- Ảnh thử: xem `tap01/anh/NGUON.md`.
- Bộ 112 ảnh tập 2: xem `tap02/DU-LIEU.md` (ảnh chụp từ Wikimedia Commons, CC0 / phạm vi công cộng / CC BY, có ghi tác giả). Dữ liệu tập 3: xem `tap03/DU-LIEU.md`. Ảnh giấy in chữ tập 6: xem `tap06/NGUON.md`. Ảnh hoá đơn, vé tập 8: xem `tap08/NGUON.md`.
- Dữ liệu cuốc taxi tập 9 và 10 (tập 10 tải lại tệp trong `tap09/`): TLC Trip Record Data của Ủy ban Taxi và Limousine thành phố New York, đã lọc và rút mẫu; xem `tap09/NGUON.md`.
- Giá trị tính sẵn tập 11 (không kèm ảnh): xem `tap11/NGUON.md`.
- Dữ liệu cuốc taxi có giờ đón tập 12: cùng nguồn tập 9; xem `tap12/NGUON.md`.
- Mô hình CLIP ViT-B-32 của OpenAI, tải qua thư viện open_clip (tập 8, tập 25).
- Mô hình chữ Qwen3.5-0.8B (Apache 2.0), máy bạn tự tải từ Hugging Face (tập 23, 24, 26). Phần gắn thêm `tap24/gan-san.safetensors` do mình tự dạy trên mô hình này; nội quy trong `tap24/noi-quy-day.json` là của công ty bịa.
- Phông chữ Be Vietnam Pro (SIL OFL 1.1), máy bạn tự tải từ google/fonts (tập 26).
- Mô hình tìm vật fasterrcnn_mobilenet_v3_large_320_fpn của torchvision (BSD-3-Clause), máy bạn tự tải (tập 27).
- Ba bộ đọc trong `tap28/bo-doc.zip` do mình tự dạy từ đầu bằng chữ máy vẽ, tiếng và số đều bịa. Phông chữ trong `tap28/bo-doc.zip` và `tap28/phong-hoc.zip` lấy từ google/fonts (SIL OFL 1.1), tệp giấy phép từng phông nằm trong thư mục `giay-phep` của mỗi gói.

## Giấy phép

Code và notebook trong repo này theo giấy phép MIT (file `LICENSE`). Ảnh theo giấy phép riêng ghi ở `tap01/anh/NGUON.md` và `tap02/DU-LIEU.md`; ảnh tập 8 ghi từng tấm ở `tap08/NGUON.md`. Ảnh nền trong `tap16/mat-ban-va-the.zip` giữ giấy phép gốc, ghi từng ảnh ở `tap16/NGUON.md`. Ảnh nền trong `tap17/the-va-ban.zip` giữ giấy phép gốc, ghi từng ảnh ở `tap17/NGUON.md`. Ảnh nền trong `tap18/the-mau.zip` giữ giấy phép gốc, ghi từng ảnh ở `tap18/NGUON.md`. Dữ liệu taxi tập 9, 10 và 12 không thuộc giấy phép MIT, điều kiện dùng lại ghi ở `tap09/NGUON.md`. Gói chữ `tap19/truyen-cu.jsonl.gz` không theo giấy phép MIT của kho mà theo điều kiện ghi ở `tap19/NGUON.md` (truyện cũ đã hết hạn quyền tác giả; phần chữ do người đóng góp Wikisource viết thêm theo CC BY-SA 4.0).
