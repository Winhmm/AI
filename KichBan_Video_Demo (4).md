# Kịch bản video demo (bản mới)

Nhóm 12 - Đề 01 "Né Ngập Sài Gòn". Một người quay và nói, ví dụ Nguyễn Thanh Phong.

## 0. Yêu cầu của thầy

- "Khuyến khích kèm link video demo 3 – 5 phút (YouTube không công khai hoặc Google Drive) trong README để người chấm xem sản phẩm chạy."
- `demo.py` chạy bằng `python demo.py`, không cần giao diện, chạy Chức năng 1 – 3 và in kết quả: Lộ trình và chi phí, số nút mở rộng, kết luận suy diễn, độ đo của mô hình.

Kịch bản dài khoảng **4 phút 30 giây**, quay từ lúc clone về một thư mục trống, không mở slide. Video phải nằm trong khoảng 3 đến 5 phút. Đoạn chờ cài thư viện thì cắt bỏ khi dựng.

## 1. Chuẩn bị trước khi quay

- Máy có Python 3.12 và Git. Kiểm tra bằng `py --list`.
- Tạo thư mục trống `C:\DemoVideo`, mở terminal ở đó. Không quay trong thư mục đang làm việc.
- Repo để **Private**, nên máy quay phải đăng nhập GitHub bằng tài khoản thành viên. Nên clone thử một lần ở thư mục khác để chắc chắn không bị hỏi mật khẩu giữa chừng, rồi xóa bản thử đó.
- Lần chạy `python demo.py` đầu tiên sau khi cài sẽ chậm hơn vì TensorFlow nạp lần đầu. Nếu chờ lâu thì cắt bớt khi dựng.
- Terminal: Phóng to chữ lên cỡ 18 trở lên (Ctrl + lăn chuột), nền tối.
- Tắt thông báo Zalo, Messenger, email. Đóng các tab trình duyệt không liên quan.
- Quay thử một lượt không ghi hình để biết vị trí cuộn màn hình.
- Phần mềm quay: OBS, Xbox Game Bar (Win + Alt + R) hoặc Clipchamp. Quay toàn màn hình, độ phân giải 1080p.

## 2. Kịch bản chi tiết

### Cảnh 1: Giới thiệu, tải mã nguồn và cài đặt (0:00 đến 0:45)

Màn hình: Terminal mở sẵn ở thư mục trống `C:\DemoVideo`. Không mở slide.

Vừa nói vừa gõ lần lượt:

```
git clone https://github.com/hao888-dev/Nhom12_De01
cd Nhom12_De01
git --no-pager log --oneline -3 --decorate
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Lời nói:
> Xin chào thầy. Em là Nguyễn Thanh Phong, thành viên Nhóm 12, Đề 01 "Né Ngập Sài Gòn". Sản phẩm giúp người đi xe máy dự báo mức ngập trên từng đoạn đường và tìm lộ trình an toàn khi mưa lớn hoặc triều cường. Em bắt đầu từ một thư mục trống: Clone repo của nhóm, lịch sử commit giữ đủ các mốc. Nhóm dùng Python 3.12, tạo môi trường ảo rồi cài thư viện theo requirements.txt, các phiên bản đều được ghim cố định.

Khi dựng: **Cắt** đoạn chờ `pip install`, chỉ giữ lúc bắt đầu và dòng "Successfully installed".

### Cảnh 2: Demo tự động Chức năng 1 đến 3 (0:45 đến 2:00)

Gõ:

```
cls
python demo.py
```

Chương trình tự chạy không cần nhập. Đợi tới dòng "KẾT THÚC DEMO" rồi **cuộn lên đầu** và đi xuống từng phần.

**Phần CN1.** Dừng ở bảng mưa thường.
> Lệnh python demo.py tự chạy Chức năng 1 đến 3 trên dữ liệu mẫu. Chức năng 1 tìm đường từ N03 tới N19 trên bản đồ 30 nút, 44 đoạn. Chi phí mỗi đoạn bằng độ dài nhân hệ số phạt theo mức ngập. BFS chỉ đếm số đoạn nên chọn đường ngắn nhưng chi phí 4,935. UCS và A* cùng tìm ra chi phí tối ưu 4,465, nhưng A* chỉ mở 19 nút so với 28 nút của UCS nhờ heuristic Haversine.

Cuộn xuống bảng mưa lớn.
> Khi mưa lớn kèm triều cường, chi phí đường BFS tăng lên 8,010. A* vẫn chọn được đường an toàn với chi phí 4,9.

Cuộn xuống phần Minimax.
> Minimax xem thời tiết là đối thủ, luôn chọn tình huống xấu nhất. Ở độ sâu 4, alpha-beta chỉ duyệt 14.064 nút so với 33.568 nút khi không cắt tỉa, giảm 58%, mà kết quả không đổi.

**Phần CN2.** Dừng ở dòng "Đã áp dụng luật 139 lần".
> Chức năng 2 là hệ luật 27 luật IF THEN. Với mưa 45 mm/h, triều 1,65 m lúc 17h, suy diễn tiến áp dụng luật 139 lần. Các luật R01, R04, R06 suy ra mưa lớn, triều cao, giờ cao điểm, rồi luật R10 khuyến nghị hoãn chuyến. Bên dưới là danh sách các đoạn không nên đi.

Cuộn xuống phần suy diễn lùi.
> Suy diễn lùi trả lời câu hỏi: Có nên đi qua đường Trần Hưng Đạo lúc 17h không. Hệ thống đi ngược từ mục tiêu và in chuỗi luật. Ví dụ đoạn N12-N13 dùng R02, P06, R06, W03, W06, kết luận có thể đi nhưng cần chú ý.

**Phần CN3.** Dừng ở 3 tình huống và bảng so sánh.
> Chức năng 3 là mạng MLP bằng Keras dự báo mức ngập từ 0 đến 3. Trời khô thì mức 0, mưa to triều cường ở đoạn trũng thì mức 3. Trên tập test, MLP đạt accuracy 0,793, F1 0,730, cao hơn cây quyết định và Naive Bayes. Quan trọng nhất là recall lớp ngập sâu 0,727 và tỷ lệ báo thấp chỉ 12,2%.

### Cảnh 3: Ứng dụng tích hợp trên menu (2:00 đến 2:40)

Gõ:

```
cls
python demo.py --menu
```

Chọn `7`, rồi nhấn Enter 5 lần để giữ giá trị mặc định (N03, N19, 17 giờ, mưa 12 mm/h, triều tự ước lượng).

Lời nói:
> Chức năng 4 ghép cả ba phần lại. Em chọn mục 7, đi từ N03 tới N19 lúc 17h, mưa 12 mm/h. Mô hình Keras dự báo mức ngập từng đoạn, A* tìm lộ trình theo mức ngập dự báo, dài 3,91 km, chi phí 4,935, rồi hệ luật giải thích từng đoạn trên lộ trình.

Nhấn Enter, gõ `0` để thoát.

### Cảnh 4: Giao diện bản đồ Streamlit (2:40 đến 4:00)

Gõ:

```
streamlit run src/app/gui.py
```

Trình duyệt tự mở `http://localhost:8501`.

1. Thanh bên trái giữ N03 tới N19, giờ 17, tháng 10. Kéo **Lượng mưa** lên **20**.
   > Đây là giao diện web. Em nhập chuyến đi ở bên trái: Từ N03 tới N19, 17h, mưa 20 mm/h. Bên phải là lộ trình A* trên bản đồ, các đoạn được tô màu theo mức ngập dự báo: Xanh là khô, vàng ngập nhẹ, cam ngập vừa, đỏ ngập sâu.
2. Cuộn xuống phần "Vì sao các đoạn trên lộ trình bị cảnh báo?", mở 1 đoạn.
   > Mỗi đoạn trên lộ trình có lời giải thích từ hệ luật, gồm chuỗi luật đã dùng.
3. Cuộn xuống phần "So sánh giờ xuất phát 17h và 19h".
   > Đây là yêu cầu mở rộng. Cùng mưa 20 mm/h nhưng triều lên từ 1,38 m lúc 17h tới 1,45 m lúc 19h. Lộ trình 17h dài 3,91 km, chi phí 6,240. Lúc 19h hệ thống đổi sang đường qua N09, dài 4,32 km, chi phí 6,915, tức là phải đi vòng xa hơn 0,41 km để né ngập.
4. Cuộn xuống phần "Mô hình dự báo mức ngập".
   > Phần cuối là kết quả 3 mô hình và tập luật rút ra từ cây quyết định.

Quay lại terminal, nhấn **Ctrl + C** để tắt Streamlit.

### Cảnh 5: Kiểm thử và kết thúc (4:00 đến 4:25)

Gõ:

```
cls
python demo.py --test
```

Lời nói:
> Cuối cùng là kiểm thử toàn hệ thống, gồm 14 bài từ Chức năng 1 tới Chức năng 4, tất cả đều đạt. Phần demo của Nhóm 12 đến đây là kết thúc. Em cảm ơn thầy đã xem.

## 3. Số liệu phải thấy trên màn hình

Khi quay xong, xem lại video và đối chiếu các số sau:

| Cảnh | Số liệu |
|---|---|
| 2, CN1 mưa thường | A* 4.465, 4.320 km, 19 nút. UCS 28 nút. BFS 4.935 |
| 2, CN1 mưa lớn | BFS 8.010, A* 4.900 |
| 2, Minimax độ sâu 4 | 14064 / 33568, giảm 58% |
| 2, CN2 | 139 lần, "Có thể đi nhưng CẦN CHÚ Ý" |
| 2, CN3 | MLP Keras 0.793, F1 0.730, Rec(3) 0.727, báo thấp 0.122 |
| 3, menu 7 | N03 → N02 → N04 → N17 → N18 → N19, 3.910 km, chi phí 4.935, triều 1.38 m |
| 4, 17h và mưa 20 | Chi phí 6.240, 3.91 km |
| 4, 19h và mưa 20 | N03 → N09 → N10 → N07 → N14 → N15 → N18 → N19, 4.32 km, chi phí 6.915, triều 1.45 m |
| 5 | 14/14 |

Nếu số trên màn hình khác bảng này thì dừng lại kiểm tra, không đăng video.

## 4. Sau khi quay

1. Dựng video: Cắt đoạn chờ cài đặt, các lúc gõ sai hoặc chờ lâu. Thời lượng cuối nằm trong khoảng 3 đến 5 phút.
2. Đặt tên file: `Nhom12_De01_Demo.mp4`.
3. Tải lên Google Drive, chọn Chia sẻ, đổi thành **"Bất kỳ ai có đường liên kết"**, quyền **Người xem**.
4. Mở link bằng trình duyệt ẩn danh để chắc chắn xem được mà không cần đăng nhập.
5. Dán link mới vào 3 chỗ, phải giống hệt nhau:
   - README.md mục 7, sau đó commit `Cap nhat link video demo moi` rồi `git push`.
   - Báo cáo, Phụ lục E, dòng "Video demo" (sửa hyperlink).
   - Slide 22, cả chữ hiển thị và hyperlink.
6. Clone mới, nén cả thư mục thành `Nhom12_De01_CK_Code.zip`.

