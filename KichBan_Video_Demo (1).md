# Kịch bản video demo "Né Ngập Sài Gòn" (1 người nói)

Thời lượng dự kiến: 10 đến 12 phút (sau khi cắt đoạn chờ cài thư viện). Một người vừa thao tác vừa thuyết minh. Video bắt đầu từ một thư mục trống, clone mã nguồn về rồi cài đặt và chạy từng chức năng.

## Chuẩn bị trước khi quay

- Máy đã cài sẵn **Git**, **Python 3.12** và **VS Code**. Kiểm tra bằng `git --version` và `py --list`.
- Tài khoản GitHub của người quay đã được thêm vào repo (repo đang để Private).
- Tạo một thư mục trống, ví dụ `D:\Demo`, mở thư mục này bằng VS Code, mở terminal (Ctrl + `).
- Phóng to chữ terminal (Ctrl + dấu cộng) để người xem đọc được.
- Tắt thông báo Zalo, Messenger, Windows. Đóng các tab không liên quan.
- Công cụ quay: Xbox Game Bar (Windows + Alt + R) hoặc OBS. Bật micro.
- Nên quay thử một lượt ở thư mục khác trước, để biết trước bước nào chậm.
- Mẹo: Ở mọi câu hỏi nhập liệu, giá trị mặc định nằm trong ngoặc vuông. Nhấn Enter là dùng mặc định, như vậy kết quả khớp với báo cáo.

## Tổng quan

| # | Phần | Thao tác chính | Thời gian |
|---|---|---|---|
| 0 | Mở đầu | Giới thiệu nhóm, đề tài | 0:30 |
| 1 | Cài đặt từ đầu | Clone, tạo venv, cài thư viện | 1:30 |
| 2 | Chức năng 1 | Menu 1, 2, 5 | 1:30 |
| 3 | Chức năng 2 | Menu 3, 4 | 1:15 |
| 4 | Chức năng 3 | Tạo dữ liệu, huấn luyện, menu 6 | 2:00 |
| 5 | Chức năng 4 | Menu 7, giao diện Streamlit | 2:00 |
| 6 | Kiểm thử | `python demo.py --test` | 0:30 |
| 7 | Kết thúc | Tóm tắt | 0:20 |

---

### 0. Mở đầu (0:30)

**Màn hình:** VS Code mở thư mục trống `D:\Demo`.

**Lời thoại:**

> Xin chào thầy và các bạn. Đây là video demo của Nhóm 12, Đề 01 Né Ngập Sài Gòn, học phần Trí tuệ nhân tạo. Nhóm gồm Nguyễn Chí Hào, Võ Hoàng Quân, Nguyễn Thanh Phong, Lâm Mỹ Uyên và Phạm Thành Danh.
>
> Ứng dụng giúp người đi xe máy dự báo mức ngập trên từng đoạn đường và tìm lộ trình né ngập, khu vực quanh cơ sở An Dương Vương với 30 nút giao và 44 đoạn đường. Mình sẽ bắt đầu từ một thư mục trống: Tải mã nguồn về, cài đặt, rồi lần lượt chạy 4 chức năng.

---

### 1. Cài đặt từ đầu (1:30)

**Thao tác 1:** Clone mã nguồn và vào thư mục dự án:

```bash
git clone https://github.com/hao888-dev/Nhom12_De01.git
cd Nhom12_De01
```

Trong VS Code chọn **File > Open Folder**, mở thư mục `Nhom12_De01` vừa tải, rồi mở lại terminal.

**Lời thoại:**

> Đầu tiên mình clone mã nguồn từ GitHub của nhóm. Bên trái là cấu trúc dự án: Thư mục `data` chứa bản đồ và dữ liệu ngập, `src` chia theo 4 chức năng gồm `search`, `rules`, `model`, `app`, còn `models` chứa mô hình đã huấn luyện.

**Thao tác 2:** Tạo và kích hoạt môi trường ảo:

```bash
py --list
py -3.12 -m venv venv
venv\Scripts\activate
```

**Lời thoại:**

> Nhóm dùng Python 3.12. Mình tạo môi trường ảo venv bằng đúng bản 3.12 rồi kích hoạt. Đầu dòng lệnh hiện chữ venv là đã vào môi trường ảo.

**Nếu lỗi:** Khi `activate` báo "running scripts is disabled" thì chạy lệnh sau một lần rồi kích hoạt lại:

```bash
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

**Thao tác 3:** Cài thư viện:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

**Lời thoại:**

> Tiếp theo cài các thư viện trong `requirements.txt`, gồm TensorFlow 2.16, scikit-learn, pandas, matplotlib và Streamlit.

**Khi dựng video:** Cắt đoạn chờ cài thư viện, chỉ giữ vài giây đầu và dòng "Successfully installed" ở cuối.

**Thao tác 4:** Mở menu:

```bash
python demo.py
```

> Đây là menu chính với 8 chức năng.

---

### 2. Chức năng 1: Tìm đường né ngập (1:30)

**Thao tác 1:** Chọn `1`. Nhấn Enter ở mọi câu hỏi (kịch bản normal, N03 tới N19, độ sâu 3).

**Lời thoại:**

> Đầu tiên là tìm đường từ N03, Nguyễn Văn Cừ giao An Dương Vương, tới N19, Nguyễn Trãi giao Châu Văn Liêm. Chi phí mỗi đoạn bằng độ dài nhân hệ số phạt theo mức ngập, đoạn ngập mức 3 bị loại.
>
> BFS đi ít đoạn nhất nhưng đi qua đoạn ngập nên chi phí 4,935. UCS và A* cùng tìm ra lộ trình tối ưu chi phí 4,465, dài hơn 0,41 km nhưng tránh hết đoạn ngập. A* chỉ mở 19 nút so với 28 nút của UCS nhờ heuristic khoảng cách chim bay.

**Thao tác 2:** Nhấn Enter để về menu, chọn `2`.

**Lời thoại:**

> Menu 2 so sánh ba thuật toán trên 7 cặp điểm ở hai kịch bản. Ở mưa thường, A* luôn cùng chi phí với UCS nhưng tổng số nút mở chỉ 120 so với 184, ít hơn khoảng 35%.

**Thao tác 3:** Về menu, chọn `5`.

**Lời thoại:**

> Menu 5 là kịch bản xấu nhất. Việc đi đường khi trời mưa được xem như trò chơi hai người: Người lái là MAX chọn đoạn tiếp theo, thời tiết là MIN được dâng ngập một đoạn phía trước sau mỗi lượt. Nhóm cài Minimax có cắt tỉa Alpha-beta ở độ sâu 3 và 4. Cắt tỉa giảm từ khoảng 47% đến 69% số nút duyệt mà lộ trình không đổi. Ở đây cũng so sánh lộ trình Minimax với lộ trình A*.

---

### 3. Chức năng 2: Hệ luật cảnh báo ngập (1:15)

**Thao tác 1:** Về menu, chọn `3`. Nhấn Enter ở mọi câu hỏi (mưa 45 mm/h, triều 1,65 m, 17 giờ, tháng 10).

**Lời thoại:**

> Chức năng 2 là hệ luật gồm 27 luật IF THEN: 13 luật mệnh đề và 14 luật logic vị từ. Đây là suy diễn tiến với mưa 45 mm/h, triều 1,65 m lúc 17 giờ tháng 10. Hệ luật kích hoạt R01 mưa lớn, R04 triều cao, R06 giờ cao điểm, R08 mùa mưa, rồi R10 khuyến nghị hoãn chuyến. Bên dưới là cảnh báo cho từng đoạn đường.

**Thao tác 2:** Về menu, chọn `4`. Ở danh sách đường, nhập số thứ tự của **Trần Hưng Đạo**. Các câu hỏi còn lại nhấn Enter (17 giờ, mưa 20 mm/h, triều 1,4 m).

**Lời thoại:**

> Menu 4 là suy diễn lùi, trả lời câu hỏi "Có nên đi qua đường Trần Hưng Đạo lúc 17 giờ không?". Hệ thống bắt đầu từ mục tiêu, tìm luật có kết luận khớp rồi chứng minh ngược các điều kiện. Kết quả có câu trả lời và chuỗi luật đã dùng cho từng đoạn, nên người dùng biết vì sao đoạn đó bị cảnh báo.

---

### 4. Chức năng 3: Dự báo mức ngập (2:00)

**Thao tác 1:** Thoát menu (chọn `0`). Tạo lại bộ dữ liệu:

```bash
python -m src.model.data_prep
```

**Lời thoại:**

> Chức năng 3 dự báo mức ngập từ 7 đặc trưng: Lượng mưa, mực triều, giờ, tháng, cao độ, thoát nước kém và mức ngập lịch sử. Lệnh này tạo bộ dữ liệu 3000 dòng. 50 dòng thật gồm 25 tin ngập từ báo ghép với lượng mưa Open-Meteo đúng giờ đó và 25 dòng mưa nhỏ không ngập, phần còn lại mô phỏng, tỷ lệ mô phỏng 98,3%.

**Thao tác 2:** Huấn luyện lại 3 mô hình (khoảng 1 phút):

```bash
python -m src.model.train
```

**Lời thoại:**

> Lệnh này huấn luyện cây quyết định theo entropy, Naive Bayes và mạng nơ-ron MLP bằng Keras, chia dữ liệu 70, 15, 15 với seed 42 nên chạy lại vẫn ra đúng kết quả cũ. MLP có Dropout và EarlyStopping để chống quá khớp.
>
> Kết quả trên tập test 450 mẫu: MLP Keras tốt nhất với accuracy 0,793, F1 0,730, so với cây quyết định 0,718 và Naive Bayes 0,733. Quan trọng nhất là MLP bắt được lớp ngập sâu tốt hơn hẳn, recall lớp 3 đạt 0,727.

**Khi dựng video:** Có thể tua nhanh đoạn chờ huấn luyện.

**Thao tác 3:** Mở nhanh `models/training_history.png` rồi `models/confusion_matrices.png` trong VS Code.

**Lời thoại:**

> Đây là đồ thị loss và accuracy. EarlyStopping dừng ở epoch 55, đường train và validation không tách xa nhau nên mô hình không bị quá khớp rõ. Còn đây là ma trận nhầm lẫn của 3 mô hình. Lỗi chủ yếu nằm giữa hai mức kề nhau.

**Thao tác 4:** Chạy `python demo.py`, chọn `6`, nhấn Enter ở mọi câu hỏi.

**Lời thoại:**

> Trong menu 6, mình nhập thông số một đoạn đường để mô hình Keras dự báo mức ngập. Bên dưới là bảng so sánh 3 mô hình vừa huấn luyện.

---

### 5. Chức năng 4: Ứng dụng tích hợp (2:00)

**Thao tác 1:** Về menu, chọn `7`. Nhấn Enter ở mọi câu hỏi (N03 tới N19, 17 giờ, mưa 12 mm/h, triều tự ước lượng).

**Lời thoại:**

> Chức năng 4 ghép cả ba phần lại. Mô hình Keras dự báo mức ngập cho từng đoạn, A* tìm lộ trình trên mức ngập dự báo, rồi hệ luật giải thích từng đoạn. Với mưa 12 mm/h lúc 17 giờ, lộ trình đi theo Nguyễn Văn Cừ và Nguyễn Trãi, dài 3,91 km.

**Thao tác 2:** Chọn lại `7`. Nhập giờ `19`, lượng mưa `20`, các câu khác nhấn Enter.

**Lời thoại:**

> Giờ thử mưa 20 mm/h lúc 19 giờ. Lúc này triều lên cao hơn nên nhiều đoạn bị ngập hơn. Lộ trình đổi sang đi qua N09, N10 theo Trần Phú, dài 4,32 km. Đây cũng là phần mở rộng của nhóm: Cùng một chuyến đi nhưng xuất phát 17 giờ và 19 giờ cho lộ trình khác nhau.

**Thao tác 3:** Thoát menu. Chạy giao diện:

```bash
streamlit run src/app/gui.py
```

Trình duyệt mở trang. Ở thanh bên trái chọn N03, N19, giờ 19, mưa 20 mm/h, tháng 10.

**Lời thoại:**

> Đây là giao diện Streamlit. Bên trái là nơi nhập điểm đi, điểm đến, giờ, tháng và lượng mưa dự báo. Bản đồ tô màu từng đoạn theo mức ngập dự báo: Xanh là khô, vàng là ngập nhẹ, cam là ngập vừa, đỏ là ngập sâu. Lộ trình A* đề xuất được tô xanh dương đậm.

**Thao tác 4:** Cuộn xuống phần giải thích và phần so sánh 17h với 19h.

**Lời thoại:**

> Bên dưới là lời giải thích từ hệ luật cho từng đoạn trên lộ trình. Cuối trang là bảng so sánh xuất phát lúc 17 giờ và 19 giờ.

---

### 6. Kiểm thử toàn hệ thống (0:30)

**Thao tác:** Tắt Streamlit (Ctrl + C trong terminal), chạy:

```bash
python demo.py --test
```

**Lời thoại:**

> Cuối cùng là kiểm thử toàn hệ thống, kiểm tra từ đọc dữ liệu, các thuật toán tìm kiếm, hệ luật, mô hình cho tới luồng tích hợp. Kết quả 14 trên 14 kiểm thử đều đạt.

---

### 7. Kết thúc (0:20)

**Lời thoại:**

> Tóm lại, ứng dụng Né Ngập Sài Gòn đã hoàn thành đủ 4 chức năng: Tìm đường né ngập bằng BFS, UCS, A* và Minimax, hệ luật 27 luật với suy diễn tiến và lùi, mô hình Keras dự báo mức ngập, và ứng dụng tích hợp có giao diện bản đồ. Cảm ơn thầy và các bạn đã theo dõi.

---

## Sau khi quay

- Cắt bỏ đoạn chờ TensorFlow tải nếu quá lâu.
- Xuất video MP4, tải lên Google Drive hoặc YouTube ở chế độ không công khai.
- Gửi link cho nhóm trưởng để dán vào README mục 7 và biên bản Tuần 5.
