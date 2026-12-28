# Chi tiết cách viết kịch bản từng loại phim

Tài liệu tra cứu cho người đã cài xong phần mềm. Phần giới thiệu và cài đặt nằm ở [README](../README.md).

## Vẽ tay: cách viết kịch bản

Xem `KICH_BAN_MAU.txt`. Mỗi Ô cách nhau 1 dòng trống:

```
TIÊU ĐỀ: TOPIK 4 khỏi chứng minh tài chính?
NGUỒN: Bộ Tư pháp Hàn Quốc – thông báo về visa du học sinh

TOPIK 4 | khỏi chứng minh tiền?
Có TOPIK cấp bốn, sắp không cần chứng minh tài chính khi xin visa du học Hàn?

1. Miễn chứng minh | tài chính
Một: người có TOPIK cấp bốn được miễn chứng minh tài chính khi xin visa du học.

Bạn có TOPIK cấp mấy? | Comment hoặc inbox nhé! @logo
Bạn đang có TOPIK cấp mấy? Comment nhé, hoặc inbox Hội Pattern để được tư vấn lộ trình.
```

- Dòng đầu của Ô: chữ viết lên bảng, `chữ to | chữ nhỏ`. Chữ to tối đa khoảng 18 ký tự.
- Các dòng sau: lời đọc.
- `1. ` `2. ` ở đầu: đánh số ý (vòng tròn cam).
- `@ten_hinh`: tự chọn hình trong kho (`engine/assets/kho`). Không ghi thì máy tự chọn theo nội dung.
- `@logo`: Ô kết (vẽ logo + lời kêu gọi). Không có thì máy tự thêm.
- Phần `KIỂM TRA` ở cuối (AI liệt kê nguồn để soát) không được đưa vào video.

**Nội dung chuẩn quyết định video đẹp.** Trên trang web có nút "Chép câu lệnh" để nhờ ChatGPT / Gemini viết kịch bản đúng định dạng, chỉ dùng thông tin chính thức và có ghi nguồn.

## Kể chuyện – phim người que (kênh Bùi Văn Bắc · Chuyện du học)

Trang riêng: `/ke-chuyen`. Dán kịch bản, xem trước ngay trên máy, bấm **Tạo video có giọng đọc**.

```
ke_chuyen/may_dien.js    máy diễn: đọc kịch bản, nhân vật, hành động, bối cảnh, máy quay (dùng chung cho xem trước và dựng phim)
ke_chuyen/dung_phim.py   giọng VieNeu từng vai (đọc vài lượt, Whisper chọn lượt rõ nhất), tiếng động, xuất video
ke_chuyen/nen/           hình bối cảnh (lấy từ kho Phim-hay)
ke_chuyen/MAU_HU_RUOC.txt         kịch bản mẫu trên trang và trong câu lệnh ChatGPT (công thức 30% hài, 30% kiến thức, 40% tình người)
ke_chuyen/MAU_CA_XOM.txt          kịch bản mẫu kiểu nét que (mặc định), có khung giải thích và mảng miếng
ke_chuyen/MAU_DONG_TIEN_ME.txt   kịch bản mẫu kiểu tranh chi tiết (dòng `KIỂU: tranh`)
.github/workflows/ke-chuyen.yml  máy dựng trên GitHub
```

Thêm bối cảnh: bỏ ảnh ngang 2420×1351 vào `ke_chuyen/nen/` rồi thêm một dòng trong bảng `NEN` ở `may_dien.js`.
Cách kể chuyện và đổi cỡ cảnh học từ dự án mở stickman-video-director (MIT); mã và hình ở đây là tự làm, không chép.

Bước 4 trên trang: ảnh bìa dọc 1080×1920 và ngang 1920×1080 (vẽ bằng chính nhân vật của phim), bài đăng Facebook / TikTok / YouTube, bình luận ghim, tải trọn bộ .zip.
Có thể viết sẵn ở cuối kịch bản các mục `CHỮ BÌA:`, `BÀI FACEBOOK:`, `BÀI TIKTOK:`, `BÀI YOUTUBE:`, `BÌNH LUẬN GHIM:`.

Hai kiểu hình: **nét que** (mặc định: người que mảnh, nền phẳng vẽ bằng mã trong `NQ`, lời kể nằm dưới khung) và **tranh** (`KIỂU: tranh`).
Khung giải thích: `BẢNG`, `SO SÁNH`, `DANH SÁCH`, `BIỂU ĐỒ`, `MỐC`. Dòng bắt đầu bằng `+` hiện ra cùng câu `KỂ` ngay sau nó, `DẤU:` đóng dấu đỏ.
Mảng miếng: `NGHĨ (Tên)`, `ĐẾM`, `SỐ`, `THẺ`, `KẾT`, chia đôi màn hình bằng `CẢNH: nơi một + nơi hai | Người một, Người hai`.
Mỗi lần dựng ra hai video chung một giọng: dọc 1080×1920 và ngang 1920×1080 (`datKhung` trong `may_dien.js` đổi bố cục). Kiểu `tranh` chỉ có bản dọc.
Đồ vật chưa có: kịch bản kèm `HÌNH tên món: <svg …>…</svg>` (AI tự viết), máy đọc một phần nhỏ của SVG (`docSvg`) rồi vẽ bằng cọ của máy, không chạy mã, không tải gì từ ngoài.
Tờ hóa đơn: `HÓA ĐƠN: Tên | ghi chú: …` rồi các dòng `+ Khoản = -số` như BẢNG. Máy in đẩy giấy lên từng dòng, khoanh đỏ khoản trừ, tự tính tiền còn trong túi, và báo nếu dòng `Còn lại` không khớp phép tính. Mẫu: `ke_chuyen/MAU_HOA_DON.txt`.

Máy quay trong khung giải thích (`mocQuay`, `camKhung`): tự phóng vào dòng đang đọc, lia sang mặt nhân vật ở khoản trừ nặng nhất, lùi ra ở dòng chốt, rung nhẹ khi đóng dấu. Kịch bản không cần viết gì thêm.

Phụ đề từng chữ (`chiaTu`, `phuDe`): từ đang đọc nằm trong ô vàng. Giờ của từng từ tính theo chỗ có tiếng trong file giọng (`nhip_cau` trong `dung_phim.py`), giọng ngừng thì chữ ngừng.

Cảnh ẩn dụ (`ADU` trong `may_dien.js`): `ĐÁ RƠI` + `HẤT ĐÁ`, `LỊCH`, `NGÃ RẼ` + `CHỌN`, `BẬC THANG`. Nhân vật tự bước vào cảnh; `đi bộ`, `chạy`, `kéo vali đi` thì máy quay chạy theo.

### Kiểu phim (`KIỂU: phim`, chế độ "Phim nền tranh" trên trang)

- Hình nền tranh tràn màn hình (`ke_chuyen/nen/<mã>.jpg`, 2420×1351), nhân vật vẽ bằng `nguoiP`, máy quay `quayP` tự đổi toàn, trung, cận. Có cả khung dọc và ngang.
- **Hợp kịch bản** (`hopCanh`): lời kể nhắc việc gì thì nhân vật làm đúng việc đó; cảnh chưa giao việc thì làm việc hợp với nơi (`VIEC`); lời kể nhắc đồ vật thì tự quay cận món đó (`vatTrong`). `KC.khop` cho bảng soát từng câu đi với hình gì.
- **Nơi chưa có hình** thì máy vẽ tạm bằng `VE_TAM`. Tải hình lên ở mục "Kho nền cho phim" là tự thay. Nơi tự thêm ghi trong `nen/_them.json`.
- Câu lệnh nhờ ChatGPT vẽ nền: `ke_chuyen/CAU_LENH_NEN.txt`. Kịch bản mẫu: `ke_chuyen/MAU_PHIM.txt`.
- Thêm động tác: một dòng trong `HANH` (từ gọi) và một dòng trong `HD` (tư thế); đồ đạc đi kèm vẽ ở `doSau` hoặc `doSan`.

## Phim Hay – phim hoạt hình 2D (trang `/phim-hay`)

Dán kịch bản kiểu `Mẹ (cười): Con ăn cơm chưa?`, chọn giọng VieNeu miền Bắc cho từng vai, bấm **Dựng phim**. Máy dựng của GitHub chạy khoảng 3–10 phút rồi trả MP4 dọc, ngang hoặc cả hai.

- Máy dựng nằm ở kho `kenhgt247/Phim-hay` (thư mục `phim3`), nhánh ghi ở `PH_REF` trong `web/wrangler.toml`.
- `.github/workflows/phim-hay.yml` tải kho Phim-hay, dựng bằng `phim3/chay_web.py`, đưa video lên Releases với nhãn `ph-<mã>`.
- Nhân vật thêm trên trang (ảnh lưới 3×3 + điểm miệng, mắt) lưu ở `phim_hay/nhan_vat/` của kho này; nền trắng được xóa lúc dựng.
- Dùng chung mật khẩu, mã GitHub và Cloudflare với trang Vẽ Tay, không cần cài thêm gì.

## Anime: đồ cầm tay, kính và bản vẽ thêm
Viết trong ngoặc sau tên nhân vật: `Nam (cười, cầm bó hoa): ...`, `(đọc sách)`, `(kéo vali)`, `(đưa tiền)`, `(giơ cao bằng khen)`, `(đeo kính)`, `(bỏ kính)`, `(cất đồ)`. Trong một cảnh, đồ ở nguyên trên tay tới khi đổi món hoặc "cất đồ"; kính đeo tới hết phim hoặc tới khi "bỏ kính".
`ĐẶT: xe đạp, máy giặt` đặt đồ xuống cảnh vừa mở. Danh sách đồ có sẵn nằm ở mục "Cảnh, nhân vật, cử chỉ đang có" trên trang Anime.

Thứ chưa có trong kho thì trang tự nhờ AI vẽ và nối bản vẽ vào cuối kịch bản. Có thể tự viết hoặc sửa:

```
CÁCH VẼ (phần mềm đọc từng dòng, đơn vị là cm, nhân vật cao 190 cm):
Trục: x sang phải người xem, y lên trên, z ra xa người xem. Mỗi dòng một khối:
hộp x y z rộng cao sâu #màu            (x y z là TÂM khối)
cầu x y z rx ry rz #màu                (quả cầu hoặc hình bầu dục, r là bán kính)
trụ x y z bán_kính cao #màu            (trụ đứng, x y z là tâm ĐÁY)
nón x y z bán_kính cao #màu            (chóp đứng, x y z là tâm ĐÁY)
ống x1 y1 z1 x2 y2 z2 bán_kính #màu    (thanh nối hai điểm, dùng cho chân, quai, dây, cành)
chữ x y z rộng cao "NỘI DUNG" #màu_chữ #màu_nền   (bảng chữ quay về người xem, x y z là tâm)

VẼ ĐỒ: tên đồ | cách cầm
  cách cầm là một trong: một tay, hai tay, dài (dựng đứng như gậy), xách (treo dưới tay), đặt đất
  Gốc 0 0 0 là chỗ tay nắm. Đồ đặt đất thì gốc là giữa mặt đáy.
  Cỡ thật nhưng hơi to cho dễ nhìn: đồ một tay cao 15 đến 30, hai tay rộng 30 đến 50, đồ xách nằm từ y -45 đến 0, đồ dài từ y -60 đến 60.
VẼ CẢNH: tên cảnh | trong nhà hoặc ngoài trời | sáng, chiều hoặc đêm | tường #màu | sàn #màu gạch, gỗ, trơn, cỏ hoặc đất
  Trong nhà: phòng rộng x -270 đến 270, cao 300, tường sau ở z 500. Ngoài trời: x -400 đến 400, z đến 1200.
  Nhân vật đứng ở x -80 đến 80, z 220 đến 330: ĐỂ TRỐNG chỗ đó từ sàn lên. Đồ to đặt sát tường (z 400 đến 490) hoặc hai bên (x dưới -140 hoặc trên 140).
  Khung hình dọc, chỉ thấy rõ x -170 đến 170: món quan trọng nhất đặt trong khoảng này, cao hơn mặt đất 100 trở lên để không bị người che.
  Ngoài các khối trên còn dùng được:
  cửa sổ x y rộng cao                  (trên tường sau, x y là tâm)
  đồ "tên" x z xoay_độ                 (đặt một món có sẵn: cái bàn, cái ghế, chậu cây, cái giường, tủ lạnh, máy giặt, xe đạp, xe máy, đống thùng)
  cây x z cao                          (cây xanh)
  nhà x z rộng cao #màu_tường #màu_mái (nhà nhỏ có mái, chỉ ngoài trời)
Mỗi đồ dùng 6 đến 25 khối, mỗi cảnh 15 đến 45 dòng. Màu tươi, sạch, mỗi món 2 đến 4 màu đậm nhạt khác nhau. Khối phải chạm nhau, không lơ lửng.
```

Ví dụ:

```
VẼ ĐỒ: cái quạt giấy | một tay
ống 0 -8 0 0 6 0 1.6 #7a4a2c
cầu 0 20 0 17 15 1.2 #e2483a
cầu 0 20 -1 13 11 1 #ffd35a
cầu 0 20 -2 5 4 1 #fff6e0

VẼ CẢNH: tiệm bánh | trong nhà | sáng | tường #ffe9d0 | sàn #d8b48a gỗ
chữ 0 235 494 260 46 "TIỆM BÁNH" #ffffff #c8483a
hộp -60 50 440 200 100 60 #a8683a
hộp -60 103 440 210 6 66 #f4e4c8
cầu -120 112 430 12 7 10 #d89a4a
cầu -90 112 430 12 7 10 #e0a850
trụ -40 106 435 14 12 #ffe6ee
hộp 110 170 485 120 4 26 #a8683a
trụ 80 172 480 8 20 #e2a04a
trụ 110 172 480 8 24 #c8803c
cửa sổ -190 170 100 110
đồ "chậu cây" 200 440 0
đồ "cái ghế" 170 330 -30
```
