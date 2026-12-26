# PROJECT HANDOFF — TKBCherry

> Nhật ký bàn giao theo từng phiên làm việc, mục mới nhất ở trên cùng.
> Tóm tắt trạng thái hiện hành: xem [`CURRENT_STATE.md`](CURRENT_STATE.md).
> Các mục trước tháng 11/2026 đã chuyển vào `docs/archive/`:
> - [`2026-10`](archive/PROJECT_HANDOFF_2026-10-01_2026-10-31.md)
> - [`2026-09`](archive/PROJECT_HANDOFF_2026-09-01_2026-09-30.md)
> - [`2026-08-10 – 2026-08-31`](archive/PROJECT_HANDOFF_2026-08-10_2026-08-31.md)
> - [`2026-07-28 – 2026-08-09`](archive/PROJECT_HANDOFF_2026-07-28_2026-08-09.md)
> Chính sách: đầu mỗi tháng, chuyển các mục của tháng trước vào `docs/archive/`.

## 2026-12-26 TT GDNN-GDTX Đồng Nai TKB 2 (sid `emsr72aluq2`) — khôi phục Phân công bị xoá — ĐÃ GHI vào kho

- **Chủ dự án**: "bạn check khôi phục pccm cho trường này". Cả `emsr72aluq1` và `emsr72aluq2` đều có 0 dòng Phân công, lưới TKB còn nguyên (653 tiết).
- **Diễn biến (giờ VN, dựng lại từ WAL)**: 07:34:19 TKB 1 còn 378 phân công / 211 ô số tiết / 226 ô giới hạn → 07:34:38 cả 3 bảng về 0, mọi khoá khác
  giữ nguyên (đúng dấu vết nút "Xóa" ở Phân công, `deleteAllPCCM`) → 07:47 tạo TKB 2 bằng sao chép TKB 1 đã rỗng.
- **Cứu**: bản trước lúc xoá nằm ở khung WAL **chu kỳ cũ** (salt khác header, chưa bị ghi đè), ghép lại bằng cách đọc ô leaf rồi lần chuỗi trang overflow
  (`scratch/gdtxdn2/r6.py`). Mới hơn bản sao lưu 24/11 (7 dòng đổi GV, thêm 99 ô số tiết).
- **Ghi TKB 2 lúc 11:16** (`_updatedAt` 1798258614102): chỉ trả 3 bảng, `begin immediate`, dừng nếu kho đã có phân công hoặc danh mục đổi; đọc lại khớp 100%.
  Sao lưu trên VPS `/root/tkb-backups/recover-emsr72aluq2-20261226-041438/` (db + WAL, kho trước khi ghi, bản TKB 1 trước khi xoá).
- **Còn mở**: TKB 1 vẫn 0 phân công (chưa ghi, chờ chủ dự án quyết). GV trên lưới khớp phân công 100%, nhưng 12 cặp lớp–môn Sử/Địa lệch số tiết
  (phân công 659, lưới 653) vì trường sửa số tiết sau lượt xếp 07:12 → cần xếp lại.

## 2026-12-18 THCS Trần Hưng Đạo (sid `ad4acb5dcf6`, 23 lớp/45 GV) — gỡ hết buổi 1 tiết — ĐÃ GHI vào kho

- **Chủ dự án**: "TKB này bị gì mà vẫn bị 3 buổi 1 tiết" → "xử lý triệt để cho tôi nhanh lên". Kho khác hẳn trường THĐ 61 lớp (`cquz335tkr*`).
- Bấm Tối ưu "1 tiết/buổi" 2 lượt trên app chỉ đẩy buổi lẻ từ GV này sang GV khác (7 → 5 → 4). Lượt 2 engine báo "1 tiết/buổi 0 ➔ 0 · Buổi 23"
  (~10% số buổi thật) nên không nhìn thấy các buổi lẻ còn lại; **chưa điều tra** vì sao engine thu hẹp phạm vi như vậy.
- Giải CP-SAT ngoài app bằng `scratch/dot_kit` (chép sang `scratch/thd_ad4acb_1218/`), `--nosingle`. **Sửa 2 chỗ mô hình** (chỉ trong bản chép):
  (1) `mon.gioihan` trong app là **tiết/BUỔI** (`showTKBError` ở phanmon.js), kit hiểu là tiết/ngày nên vô nghiệm ngay; luật `lessonBlocks` nâng
  trần buổi lên cỡ cụm; (2) thêm `lessonBlocks.max` (app có kiểm, kit chỉ có min). `docs/DOT_XEP_TKB.md` mục 4.2 còn ghi sai "gioihan = tiết/ngày".
- Trong lúc giải, kho bị sửa song song: mở ô nghỉ T4 sáng của CN.Hải + xếp lại (14 buổi lẻ), sau đó có tab lưu lại y nguyên. Đã giải lại trên bản mới,
  ghi qua Chrome `TKBStorage.saveRemoteSchoolData` có chốt so nội dung (hash lưới + mọi khoá khác), xoá `tkbSolverResult`/`tkbGapProgressBaseline`.
- **Kết quả (bản F, `--wmove 2` từ lưới A)**: 0 buổi 1 tiết (trước 14), 237 buổi (240), 27 tiết trống (27), 0 trống 2; verify `LOI: khong co`,
  `rb_check.js` **RB 0** (bản trước RB 1: 9A5 Toán thiếu cụm 2 tiết, đã sửa), giữ 46 ghim ChCờ/SHL. Sao lưu: `scratch/thd_ad4acb_1218/live3.json`
  (kho ngay trước khi ghi) + `base0.json`.

## 2026-12-12 Sổ tay "xếp TKB theo yêu cầu của trường" cho agent ngoài

- **Chủ dự án**: "viết md cho cách thực hiện sắp xếp của chương trình để giao cho Dot của OpenAI làm".
- Thêm `docs/QUY_TRINH_XEP_TKB_THEO_YEU_CAU.md`: quy tắc bắt buộc, môi trường (venv ortools; Mac không có node/LibreOffice/SSH),
  cấu trúc file `.cherry` và kho (lưới, ô ghim, `tkbConstraints`, bảng khoá luật ↔ tên trong app), 8 bước
  (nền → prep → kiểm khả thi → `solve_cc.py` → `verify.py` → `finalize.py` → báo cáo), cờ của `solve_cc.py`, mô hình CP-SAT,
  xử lý vô nghiệm (`CORE=1`) và buổi lẻ bắt buộc, 13 bẫy đã gặp, mẫu báo cáo + mục handoff, việc Excel PCCM, danh sách script mẫu.
- Script mẫu vẫn nằm trong `scratch/` (gitignored). Agent chạy trên bản clone GitHub sẽ không có, cần chép sang hoặc đưa vào `tools/`.
- `CURRENT_STATE.md` thêm dòng trỏ tới sổ tay. Chỉ có docs, không chạy test.
- **Bản riêng cho Dot** (chủ dự án: "viết riêng md cho Dot"): `docs/DOT_XEP_TKB.md`, tài liệu tự đủ, kèm 7 script dùng chung ở phụ lục
  (`solve.py` CP-SAT đọc luật app + `truong.json`, `verify.py` độc lập tách lỗi mới / có sẵn trong bản nền / do ghim, `finalize.py`,
  `cherry_io.py`, `prep_lib.py`, `suc_chua.py`, `lich_gv.py`). Nguồn ở `scratch/dot_kit/` (gitignored), dựng lại md bằng
  `cd scratch/dot_kit && python3 build_md.py ../../docs/DOT_XEP_TKB.md` (ghép `DOT_template.md` + `tests.md` + script).
  Luật miệng của Tân Phú Trung đã chuyển thành `scratch/dot_kit/truong_tanphutrung.json`; các trường khác chưa có `truong.json`.
- Đã thử trên kho thật: `verify.py` trên bản giao Tân Phú Trung khớp số cũ (717/102/8/14) và tìm thêm 1 lỗi có sẵn (9A15 Toán 3 tiết T4,
  giới hạn 2); `--fixcur` OPTIMAL ở Tân Phú Trung, Hòa Phú, An Nhơn Tây, Phạm Văn Hai (PVH cần `bo_qua_luat`: lịch đang dùng có
  31 chỗ avoidBreakPair23 chiều + CN.Vân 10 tiết/ngày); giải lại lượt 8 Tân Phú Trung 600 s → 718 buổi · 99 trống · 9 buổi 1 tiết · 36 ô đổi,
  0 lỗi (bản tay: 717 · 102 · 8 · 38). Lượt ngắn (≤ 4 phút) chưa hội tụ.
- Phát hiện: `timeLimit.perSlotBySession.subjects` trong app đếm số MÔN khác nhau chứ không phải số lớp, nên "Tin ≤ 3/tiết" của Tân Phú Trung
  (nhóm 1 môn) không có tác dụng trong app. Giới hạn phòng Tin thật chỉ nằm trong script.

## 2026-12-05 THCS Tân Phú Trung TKB 6 (sid af5ldw7i8y6) — PCCM HKI cập nhật 05/12, xếp lại toàn trường — CHƯA GHI vào kho (chờ nhập .cherry)

- **Chủ dự án**: "xem các sheet từng môn (không dùng sheet tổng) của `Downloads/PCCM_HKI_2026-2027_cap_nhat-2-2.xlsx`, xếp TKB sid af5ldw7i8y6, chỉ đổi phân công, giữ nguyên tắc cũ".
  (Các mục 12–13/11 bên dưới ghi nhầm tên trường là "THCS Củ Chi" — sid `af5ldw7i8y*` là Tân Phú Trung.)
- **Nền** = `scratch/af5ldw/cur_web7.json` (kho 13/11, lưới = `web_tkb_K`) — phiên Mac không có Chrome/SSH nên không đọc được kho sống.
- **Đọc file** (`scratch/af5ldw_pccm1205/parse.py`): 11 sheet môn, cột "LỚP DẠY" dạng chữ ("CN 8 từ 8a11 → 8a18", "9a10,11,12,13", "MT khối 8", TS10 theo môn của sheet).
  Sheet "HĐTN - GDĐP" (theo Word) chỉ dùng đối chiếu; lệch nhiều chỗ với sheet môn → theo sheet môn. Chủ dự án sửa file giữa chừng (GDĐP 9A2 → Thuận, 9A5 Liên → Phượng).
- **Chủ dự án chốt**: HĐTN 8A4 = TD.Tiền (CN sheet ghi cả Liên); GDĐP 9A16 = CN.Liên (LS ĐL ghi cả Kiều); **Toán 6A5 = PHT.Tín** (sheet Toán thiếu lớp);
  **HĐTN 6A15 = PHT.Định**; **GDĐP 8A12 = TN.Nữ**. Tổng 106 ô PCCM đổi (`changes_final.json`; phần lớn GDĐP/HĐTN; GDTC bỏ TD.Bảo, Kiệt 6A1–6A3; Toán 6A7↔6A9 Hương/Xuân…).
- **Bỏ ÔnTSAnh khối 9** (yêu cầu chủ dự án): xoá 40 ô, khoá ô (fixedOff.class + tkbUserOff), xoá khoá pccm/tkbLessonTeachers/Rooms và dòng `mon` M101; ÔnTSVăn/Toán giữ.
- **Vướng → gỡ (đã hỏi chủ dự án)**: T.Xuân 20 tiết sáng / 18 ô (nghỉ trọn T3, sáng T2 t1–2 ghim SHL) → **bỏ nghỉ sáng T3**; CN.Phượng 16 tiết sáng / 15 ô → **bỏ nghỉ sáng T6**.
  Tự xử lý theo luật sẵn có: Định + Thủy bỏ nghỉ T2 sáng t1–2 (SHL lớp mình), Định maxSessions 1 → 2; thả ghim GDTC 11 lớp đổi GV (xếp lại trái buổi, khối 2 tiết, sân ≤8/tiết, Đ1 ≤7, Đ2 ≤2),
  GDĐP 8A13 (A.Khánh nghỉ sáng T6), tiết HĐTN thứ 3 của 9A10 (Ti.Dương nghỉ chiều T5 t5).
- **Giải**: `solve_cc.py` (bản sao + `--in`, `--unpin`, trần sân GDTC) `1800 --in cur2.json --rooms --wmove 0 --w 14 --wsingle 200 --cap "T.Trung=8,A.Dung=8,TD.Quí=9,TD.Tiền=9" --nosingle --single-ok … --release <GDTC> --unpin "9A10|HĐTN|thu5|chieu|4"`
  → C, rồi `--hint web_tkb_C.json` → **D**. Tìm nguyên nhân INFEASIBLE: tách nhóm ô PCCM (`mksub.py`), core giả định của CP-SAT trả rỗng (không dùng được).
- **Kết quả** (`store_D.json`, `verify.py` độc lập): 2341 tiết, 0 trùng giờ, 0 dạy ô nghỉ, đủ tiết lớp-môn, 0 tách môn trong buổi, 0 buổi ≥2 tiết trống;
  GV **695 buổi · 30 tiết trống · 12 buổi 1 tiết** (Nhạc.Dương ×4 + PHT.Định bắt buộc), ngày >8 tiết chỉ Nhạc (ghim). TKB 13/11: 708/24/8 với PCCM cũ. Đổi 1322 ô. (Đã thay bằng bản J — xem lượt 2.)
- **Lượt 2 (05/12 chiều)** — chủ dự án: "cô Mạch Thị Tú thứ 2 có tiết GDĐP, đổi với 1 tiết Văn; buổi ít tiết (trái buổi) học ở Địa điểm 2 (Tin ngoại lệ);
  GV di chuyển 2 cơ sở phải có tiết trống hoặc đổi trong giờ ra chơi 2-3". **Luật địa điểm mới** (chỉ có trong mô hình local, chưa có trong Yêu cầu của app):
  tiết buổi chính = địa điểm lớp, tiết buổi trái = Địa điểm 2, Tin/THQT bỏ qua; GV không được dạy 2 tiết liền ở 2 cơ sở trừ cặp tiết 2→3. Đếm bằng `loc.py <store>`
  (TKB 13/11: 84 lượt; bản D: 75). `solve_cc.py --locrule` (cứng, chỉ cấm lượt mới) / `--locall --wloc N` (phạt mọi lượt); `--optcell "lop|ma|o"` = ô tùy chọn chỉ cho 1 bài.
  Văn 6A7 không đổi thẳng được (cô Tuyền dạy 6A13 tiết 4 sáng T2) → **Văn 6A7 đặt tiết 2 sáng T2 (ghim)**, khoá tiết 4, GDĐP về buổi chính; liền mạch với tiết sáng Đ2 của cô Tuyền.
  Rồi xếp lại toàn trường `--locall` (wloc 60 → 300, hint nối tiếp H → I → J). **Bản cuối J** (`store_J.json`, đã ghi đè file .cherry): verify 0 lỗi, 0 buổi ≥2 tiết trống,
  **715 buổi · 63 tiết trống · 11 buổi 1 tiết · 15 lượt chuyển cơ sở sát tiết** (3 lượt là hai ô ghim cứng: Quí, Phát, Th.Hương chiều T2 t3→t4; phần lớn còn lại là ÔnTS K9 ghim cạnh tiết K7).
  Tiết trống tăng (31 → 63) là giá của luật di chuyển. Cô Tú hết buổi 1 tiết.
- **Lượt 3 (05/12 tối)** — "sao cô Hậu lại lẻ tiết?". Cấm buổi 1 tiết cho mọi GV → INFEASIBLE; thử từng GV: 5 buổi lẻ là **bắt buộc theo luật cũ**
  (A.Lan/A.Nga: Anh K9 3 tiết, ≤2/ngày, chỉ 1 lớp sáng → tiết thứ 3 đứng một mình — đây là nguyên nhân "chưa rõ" của mục 13/11; A.Hải: 8A8 tương tự;
  CN.Bằng: HĐTN 6A1 tiết thứ 3, lớp sáng duy nhất; CN.Thiện: 8A10 là lớp chiều duy nhất, 1 tiết CN). **Ti.Hậu** lẻ vì luật cũ `oneLocationPerSession`
  (sáng T5 Tin 7A9/7A10 t1–2 ở Đ1, HĐTN 6A9 ở Đ2) → tắt luật đó **riêng sáng T5** của Hậu (chuyển cơ sở ở giờ ra chơi 2–3, đúng luật chủ dự án nêu).
  Thêm `--maxgap1` (≤1 tiết trống/buổi GV, cứng). **Bản cuối M** (`store_M.json`, file .cherry đã ghi đè): verify 0 lỗi, 0 buổi ≥2 trống,
  **715 buổi · 69 tiết trống · 10 buổi 1 tiết** (Nhạc.Dương ×4, Định, Bằng, Thiện, Lan, Nga, Hải — đều bắt buộc), 15 lượt chuyển cơ sở sát tiết; đổi 33 ô so với J.
- **Lượt 4 (05/12 khuya)** — chủ dự án đối chiếu luật TKB 5 (af5ldw7i8y5): (1) lớp trái buổi **không xếp tiết 5 sáng / tiết 1 chiều**, trừ Âm nhạc;
  (2) **bỏ Bản ngữ** (tạm ngưng: 28 ô khoá, xoá pccm/mon); (3) GDTC sinh hoạt chuyên môn thứ 5 → **cả 10 GV GDTC nghỉ trọn thứ 5**;
  (4) **cô Định 3 tiết HĐTN liền sáng T2** (6A15 t1–3 ghim, `maxSessions` 1, giới hạn 3/ngày); (5) **khoá Ti.Ân tiết 5 sáng T3**.
  `prep7.py` → `cur7.json`; `solve_cc.py` thêm `--tbedge` (luật 1), env `RELDAY` (giới hạn ngày cho bài thả ghim), và **sửa 2 lỗi của `--release`**:
  trần "≤2 tiết/buổi" làm TATC 3 tiết thả ghim luôn INFEASIBLE; bài thả ghim không được vào ô mà bài thả ghim khác cùng lớp vừa rời.
  Phải thả ghim thêm: TATC 7A1/7A3/8A1/8A2, THQT 7A5/7A9, Tin 9A10, GDTC 6A2/6A13/7A20/8A13/9A6/9A11/9A15/8A1, Nhạc+MT 8A2
  (8A1 và 8A2 TATC cùng A.Duyên mà cô chỉ trống chiều T2 → 8A2 xếp chiều T5: Nhạc t1, TATC t2–4, MT t5). **Bản cuối P** (`store_P.json`, .cherry đã ghi đè):
  verify 0 lỗi (29 "ghim đổi" là các bài thả ghim), 0 vi phạm 5 luật mới, 0 buổi ≥2 trống, **715 buổi · 71 tiết trống · 11 buổi 1 tiết**
  (thêm MT.Nam, Ti.Dương; Định hết lẻ), 15 lượt chuyển cơ sở sát tiết, số buổi trái của lớp vẫn 202.
- **Lượt 5 (05/12 ~22:30)** — chủ dự án đã nhập bản P, tự dời nhiều ghim (GDTC, THQT, ÔnTS, TATC, Nhạc/MT), xoá 31 ô tự do, đổi vài giờ nghỉ GV
  rồi xuất `~/Downloads/af5ldw7i8y6.cherry` (bản sao `scratch/af5ldw_pccm1205/live2205/`). Yêu cầu: giữ mọi ghim, tối ưu phần còn lại; HĐTN được 3 tiết liền
  (`pccmGioihanMatrix` HĐTN = 3 cho 56 lớp); chuyển cơ sở phải có tiết trống hoặc ở ra chơi 2–3 (`--wloc 5000`, gần như cứng);
  **T.Nhơn và A.Hải hạn chế dạy cùng giờ** (`--avoidpair`, chủ dự án xác nhận cô Hải = A.Hải). `prep8.py`: lấp 31 ô trống bằng đúng bài thiếu → `cur8.json`.
  **INFEASIBLE** vì giờ nghỉ mới của **V.Hoa tiết 1 chiều T3**: 16 tiết Văn 7A chiều, nghỉ cả T4, chiều T2 t4–5 ghim HĐTN cả 4 lớp, chiều T3 t2–3 ghim ÔnTSVăn 9A11
  → chỉ còn 15 chỗ. Tìm ra nhờ chế độ `CORE=1` mới trong `solve_cc.py` (literal giả định theo lớp-buổi / GV-buổi → `SufficientAssumptionsForInfeasibility`).
  Chủ dự án chọn **bỏ giờ nghỉ đó**; đồng thời tắt `oneLocationPerSession` chiều T3 của V.Hoa → `cur9.json`.
  **Bản cuối R** (`store_R.json` → `~/Downloads/af5ldw7i8y6_TanPhuTrung_toiuu_05-12.cherry`): giữ 100% ghim; 0 trùng giờ Nhơn–Hải; 0 vi phạm trái buổi/GDTC T5;
  **720 buổi · 68 tiết trống · 9 buổi 1 tiết**, 0 buổi ≥2 trống; **19 lượt chuyển cơ sở sát tiết** (3 ghim–ghim; 16 cạnh ghim ÔnTS chiều t2–3 ở Đ2
  của GV dạy 7A/8A chiều ở Đ1, không tránh được, cận dưới ≈ 19–20); 8 lớp có HĐTN 3 tiết liền. Verify chỉ báo **sân GDTC** quá mức ở sáng T3 t1–2 (8 lớp, Đ1)
  và chiều T3 t2–3 (3 lớp, Đ2), **toàn bộ là ghim chủ dự án tự đặt**.
- **Lượt 6 (05–06/12 ~23:30)** — chủ dự án nhập R, dời ÔnTS 9A7/9A11/9A13/9A17 sang chiều t4–5, xoá 11 ô, đổi giờ nghỉ (thêm Ti.Hậu sáng T3,
  TN.Thanh chiều T4 t2–5; bỏ nghỉ TN.Tân, TN.Thủy, V.Dung), ÔnTSVăn cho phép vắt ra chơi chiều; môn AI đổi số tiết nhưng **chưa phân công GV, không có trên lưới**
  → bỏ qua. Bản sao `live2330/`, lấp lỗ → `cur10.json`. S: 14 lượt chuyển cơ sở, 1 tiết trùng Nhơn–Hải; T (`--wpair 2000`): **0 trùng Nhơn–Hải**,
  **716 buổi · 66 trống · 12 buổi 1 tiết** (thêm Nhơn, Chi), **14 lượt chuyển cơ sở sát tiết** (19 → 14 nhờ ÔnTS dời t4–5), 0 buổi ≥2 trống, giữ 100% ghim.
  Sân GDTC sáng/chiều T3 vẫn vượt mức — do ghim của trường. Xuất `~/Downloads/af5ldw7i8y6_TanPhuTrung_toiuu2_05-12.cherry`.
- **Lượt 7 (06/12 sáng)** — chủ dự án chê nhiều buổi 1 tiết; nhập T rồi tự sửa cô Tuyền (bỏ ghim Văn 6A7 sáng T2, ghim CN 6A7 sáng T2 t4),
  đổi MT/Văn/GDĐP 8A16/8A17 (gom thầy Nam), mở nghỉ chiều t4 của GD.Chi; xuất lại (`live3/`), nhờ gom thầy Nhơn. Lưu ý `single_ok6.txt` gần như gồm
  mọi GV nên `--nosingle` cũ hầu như không có tác dụng; nay `single_ok10.txt` bỏ V.Tuyền, T.Nhơn, GD.Chi, MT.Nam (cấm buổi 1 tiết cứng).
  Giải ít thay đổi (`--wmove 100` rồi 5, `cur11.json`) → **Y**: giữ 100% ghim, 66 ô đổi so với bản trường, **8 buổi 1 tiết** (chỉ còn Nhạc.Dương ×4, Lan, Nga, Hải, Thiện
  — đều bắt buộc), 14 lượt chuyển cơ sở, nhưng **86 tiết trống** (T: 66) và **1 tiết trùng Nhơn–Hải** (chiều T4 t3: 8A13 Toán / 7A4 Anh).
  Xuất `~/Downloads/af5ldw7i8y6_TanPhuTrung_toiuu3_06-12.cherry`.
- **Lượt 8 (06/12 trưa)** — "cô Đặng Thị Dung nghỉ chuyên môn cả ngày thứ 3; thầy Tâm Sử nghỉ thứ 6 nếu được". Cả tổ Sử–Địa nghỉ chuyên môn T3,
  riêng SĐ.Dung đang nghỉ T5 → **đổi nghỉ T5 thành T3** (không cộng dồn); SĐ.Tâm nghỉ thêm trọn T6 (giải được, cứng). `prep12.py` → `cur12.json` (từ `store_Y.json`).
  Giải `wmove 5` + hint Y đảo 677 ô (705 buổi/98 trống) → bỏ; `wmove 100` → **Zm**: đổi 42 ô, giữ 100% ghim, **717 buổi · 102 trống · 8 buổi 1 tiết**
  (như Y), 14 lượt chuyển cơ sở, 1 tiết trùng Nhơn–Hải; polish `wmove 5` từ Zm chỉ được 101 trống → giữ Zm. `check12.py <web> [base] GV…` in lịch GV
  theo nhãn đầy đủ (bản cũ so nhãn thô với mã môn nên sót tiết). Xuất `~/Downloads/af5ldw7i8y6_TanPhuTrung_toiuu4_06-12.cherry` (`store_Zm.json`).
  Scratchpad bị dọn giữa phiên → venv ortools phải tạo lại (`python3 -m venv venv && pip install ortools openpyxl`); python3 hệ thống không có ortools.
  Việc dở: hoàn chỉnh sheet tổng PCCM Excel theo kho (diff ở `tonghop/cmp.py`, `cmp2.py`) — tạm dừng theo yêu cầu.
- **File PCCM tổng hợp (06/12 tối)** — "tổng hợp lại phân công từng môn, làm lại phân công tổng, đưa ra Desktop; chủ nhiệm 6A1 = Nguyễn Ánh Linh".
  Bản `-2-2.xlsx` đã bị xoá khỏi Downloads → dùng `iCloud Downloads/PCCM_HKI_2026-2027_cap_nhat-2.xlsx` (đã kiểm: sheet tổng + TÍNH TIẾT trùng bản -2-2,
  sheet môn chỉ khác 4 dòng CN/AN mà kho đã có). `tonghop/build.py` (in.xlsx, store_Zm.json, out): sửa 6 dòng sheet môn cho khớp kho (KHTN Nữ +GDĐP 8A12;
  LS DL Kiều −GDĐP 9A16, M 19; CN Liên −GDĐP 9A2/9A5 −HĐTN 8A4; CN Phượng +GDĐP 9A5; AN Dương/Hiền đổi 8A12↔8A16) + TÍNH TIẾT F; Hậu M 20→16, P 4;
  TOAN!M20 (Hùng) trỏ nhầm TÍNH TIẾT I8 → I32. **Sheet tổng: cột L, M = công thức trỏ về sheet môn** (134 dòng), N–S giữ nguyên; 3 chỗ P/Q khác sheet môn ghi RÀ SOÁT.
  GVCN 6A1: Bằng → Linh (chuyển P 4; HĐTN 6A1 vẫn là Bằng theo TKB — RÀ SOÁT "Cần xác nhận"). Sheet HĐTN-GDĐP thêm cột G–I (PCCM chốt, khác Word).
  Máy không có LibreOffice → `tonghop/inject_values.py` tự tính và ghi `<v>` cho 1262 ô công thức (1195 ô trùng giá trị Excel cũ; khác chỉ ở ô đã sửa);
  `tonghop/verify_xlsx.py`, `cmp3.py` = 0 lệch với kho. Kết quả `~/Desktop/PCCM_HKI_2026-2027_tong_hop_06-12.xlsx` (tổng tiết 2291, trước 2287).
  Lưu ý: E155 sheet tổng là "x " (có dấu cách) nên COUNTIF đếm thiếu 1 BC (126/127) — lỗi có sẵn, chưa sửa.
- **Bàn giao**: `~/Downloads/af5ldw7i8y6_TanPhuTrung_PCCM_05-12.cherry` — chủ dự án tự nhập (nút File .cherry = THAY toàn bộ kho); nếu kho sống đã sửa sau 13/11 thì phải xuất kho sống và chạy lại `prep.py`/`prep2.py` trên đó.
  Ghi xong nên tải kho về chạy `verify.py`. Test không chạy (chỉ dữ liệu trường + docs).

## 2026-12-04 THCS An Nhơn Tây TKB 3 (sid 6c5p6ewusv3) — PCCM HKI lần 3 (áp dụng 07/12/2026) — ĐÃ XẾP, CHƯA GHI vào kho

- Nguồn: `phancong/annhontay/moi/PCCM HKI LẦN 3.xlsx` (sheet PCCM, BPC = phân công dạng chữ + GVCN + ghi chú, PPGD).
- **Không đọc được kho v3**: máy Mac không có mật khẩu VPS (DPAPI chỉ trên Windows, VPS nay chỉ nhận khoá SSH), SSH bị bộ kiểm quyền chặn,
  phiên không có Chrome. Nên **nền = kho TKB 2 bản 18/11** (`scratch/annhontay2/live_after4.json`), giả định TKB 3 là bản sao chưa sửa.
- Đổi phân công (`scratch/annhontay3/parse3.py` → `pccm3.json`, `change3.py` → `store_rules5.json`), 19 ô: HĐTN chủ đề (TNCĐ) chia lại —
  `TNHN.Trâm` thôi dạy; lấy theo cột TNHN của sheet PCCM vì BPC ghi lệch (Chuẩn 9a4/9a7); 8A4 thêm TNCĐ cô Phưởng (GVCN Đào còn 2 tiết TNHN);
  GDĐP 6A7 → `GDĐP.Trung`, 9A2 → `GDCD.Mai`; TIN 7A6 → `TIN.An`; TA 8A7 → `TA.Đào`; MT 9A7 → `MT.Thắng`. BPC ghi "CN 6a8" (không có lớp) — bỏ qua.
- Luật mới so với lần 2: `MT.Quyên` nghỉ thứ 2 (ghi `fixedOff`); `AN.Thảo` phải có tiết sáng T2 (cờ `--need` trong `ant_model.py`, KHÔNG có trong
  Yêu cầu của app). Giữ: Trân không tiết 1 sáng + nghỉ sáng T5 (15/11), Thủy chỉ chiều T2–T4, 3 CBQL khác ngày gọn 1 buổi, Hà không trống sáng,
  tiết đôi 1-2/3-4 + ≤3 tiết/ngày, KNS/STEM tiết 2-3 chiều T2 (ngoại lệ ghim sẵn 6A1 KNS t3 + STEM t4), 21 ô TABN y TKB 2.
- Giải: `ant_model.py` 600 s (319/1/18/0) → LNS k6 → LNS k8 60 vòng → `w3_grid.json`. Kết quả `store_final5.json`: 986/986 tiết, verify 0, `check3.py` 0 lỗi
  (trừ ngoại lệ 6A1), GV trường **310 buổi · 1 buổi 1 tiết · 15 trống 1 · 0 trống 2** (TKB 2: 312/1/22/0), 170 ô ghim giữ. Đổi 468 ô so với TKB 2.
  `rb_check.js` không chạy (máy Mac không có node).
- **Bàn giao**: `phancong/annhontay/moi/6c5p6ewusv3_PCCM_lan3.cherry` (meta.scheduleSid đã đổi sang v3) để chủ dự án nhập bằng nút File .cherry —
  nhập = THAY TOÀN BỘ kho v3; nếu kho v3 đã sửa khác TKB 2 thì phải xuất kho v3 ra và chạy lại `change3.py` trên đó.
- **05/12 trường phản hồi** (danh sách GV đổi PCCM: Mỹ Trúc, Chuẩn, Song Đào, Kim Quyên, Mỹ Tiên, Trang, Phưởng, Chấp, Tùng, Hảo, Thanh Mai, Minh An,
  Phong, Trang Quyên; Thu Trâm không tiết; Minh Trung GDĐP 6a5–6a7 + 9a1): khớp phần đã áp. So file lần 2 ↔ lần 3 còn `MT.Thắng` (+9A7) và `KHTN.Hà`
  (+TNCĐ 8A1) — đối ứng của Trang Quyên/Trâm, giữ theo file. **Luật mới: `TIN.Phong` không dạy thứ 4** → `store_rules6.json` (fixedOff T3+T4);
  lưới `w3` đã đúng sẵn (Phong chỉ sáng T5) nên không giải lại; `store_final6.json` → ghi đè file `.cherry` cùng tên (986 tiết, 310/1/15/0).
- **05/12 (2)**: chủ dự án "thầy Phong dạy thứ 2 được không? trường không dạy chiều thứ 6 sao lại mở chiều thứ 6". **Lỗi của bản trước**: `ant_model.py`
  cho khung linh hoạt 7A1/8A1/9A1 mở chiều T6 chỉ với phạt `t6` → 8 tiết chiều T6 (TKB 2 không có). Sửa: khung FLEX bỏ hẳn chiều T6 (vòng `range(4)`).
  `TIN.Phong` chỉ dạy thứ 2 (`store_rules7.json`, fixedOff T3–T7). Giải lại `x1` 600 s (hint/ref `w3`) → LNS `x2` k8, `x3` k10 → `store_final7.json`:
  986 tiết, 0 tiết chiều T6, Phong 7A7/7A8 tiết 3–4 sáng T2, verify 0, `check3.py` 0 lỗi (trừ 6A1 ghim), **309 buổi · 1 lẻ · 8 trống 1 · 0 trống 2**.
  Khác bản gửi trước 426 ô. Ghi đè `.cherry` cùng tên. `check3.py` thêm kiểm chiều T6 + Phong.
- **05/12 (3)**: chủ dự án "các tiết anh văn tối đa 2 tiết/buổi, như 6A1 sáng thứ 4 là không đúng" (6A1 sáng T4 = TABN×2 + TA×2; còn 6A5 chiều T5,
  7A6 sáng T5; TKB 2 cũng có 9A1 chiều T4). Giới hạn cũ chỉ theo TỪNG lesson (`gioihan` 2) nên TA + TABN cộng dồn lọt. Sửa `ant_model.py`: mỗi lớp mỗi buổi
  ΣTA+TANN ≤ 2; `check3.py` kiểm theo. Giải `y1` 600 s (hint/ref `x3`, thả 1 ghim mềm 7A8) → LNS `y2` k8, `y3` k10 (dừng tay ~1700 s, lưới tốt nhất
  đã lưu) → `store_final8.json`: 986 tiết, 0 ghim lệch, verify 0, `check3.py` 0 lỗi (trừ 6A1 ghim), **312 buổi · 1 lẻ · 14 trống 1 · 0 trống 2**.
  Ghi luật vào Yêu cầu của app: `groups.subject.ANHVAN` (items TA, TANN + 17 tên TABN) + `subjectGroup.ANHVAN.byClass.*.maxPeriods = {sang:2, chieu:2}`
  → `store_final8b.json` → ghi đè `.cherry`. CHƯA kiểm bằng `tkb-constraints.js` thật (không có node) — engine v3 có đọc `subjectGroup` hay không chưa rõ.

## 2026-12-05 THCS Hòa Phú (sid wj2ny4ilyp2, áp dụng 07/12/2026) — PCCM mới, xếp lại toàn trường — CHƯA GHI vào kho (chờ nhập), lượt 2 = store2

- **Chủ dự án**: "xem `phancong/hoaphu/moi` và xếp tối ưu cho sid=wj2ny4ilyp2, lưu ý các quy tắc cũ". Nguồn: `2627- PCCM HKI- HoaPhu_5.xlsx`
  (sheet M3 = ma trận phân công như lần trước; sheet PCCM_261207 chỉ đối chiếu). Lần trước (TKB 3, sid `wj2ny4ilyp1`, 05–06/11) chưa có mục handoff;
  công cụ + kho đã ghi ở `scratch/hoaphu/` (`hp_build.py`, `hp_cpsat.py`, `hp_verify.py`, kho đã ghi `sent_g3b.json`).
- **Luật cũ giữ nguyên** (đọc từ `sent_g3b.json`): ô nghỉ lớp (K6–8 học sáng T2–T6 4 tiết + chiều T2–T4 3 tiết; K9 chiều T2 3, T3 3, T4 2, T5 2), ô nghỉ GV =
  ngày SHCM theo tổ (khớp cột SHCM của file mới), HĐTN_SHTT ghim T2 sáng tiết 1, 1 buổi/ngày cho môn ≥2 tiết, ≥1 tiết đôi Văn/Toán/Anh/LSĐL/KHTN,
  Tin + Nhạc 1 lớp/tiết toàn trường, GV ≤8 tiết/ngày (trừ GV chỉ MT/Nhạc/CN), Tin khối 6 ghim 7 ô như cũ (33 ô ghim tổng).
- **Khác lần trước** (chỉ 5 ô PCCM): Toán 9B1, 9B2 `Lâm`→`Bạo`; Toán 9B3 `Lâm`→`Diễm`; HĐTN_SHTT + HĐTN_CĐ 9B1 `Lâm`→`Tâm` (Lâm không còn tiết;
  sheet PCCM_261207 dòng Lâm vẫn ghi 9b1–9b3 nhưng M3 + dòng Bạo/Diễm/Tâm khớp nhau → theo M3). `Tâm` thêm luật ≤8 tiết/ngày.
- **Vướng**: `Bạo` 24 tiết + nghỉ trọn T3 (SHCM Toán) → chỉ còn 23 ô → INFEASIBLE. Theo tiền lệ `Lý`/`Thuy` (LSĐL, 24/21 tiết, chỉ nghỉ sáng T3):
  **Bạo chỉ nghỉ sáng thứ Ba** (Claude tự quyết theo tiền lệ, chưa ai xác nhận).
- **Cách** (`scratch/hoaphu5/`): `prep.py` (kho 06/11 + `new_pccm.json` → `base.json`, mồi `hint.json`), `../hoaphu/hp_cpsat.py base.json g1.json --tl 1500 --workers 14 --hint hint.json`,
  `finalize.py g1.json store1.json`, `to_cherry.py`. Máy Mac không có ortools → venv tạm trong scratchpad (`pip install ortools openpyxl`); không có node → chưa chạy RB `tkb-constraints.js`.
- **Kết quả** (`store1.json`): 761/761, `hp_verify.py` 0 vi phạm, **230 buổi GV · 0 buổi 1 tiết · 9 trống 1 · 0 trống ≥2** (lần trước 238 / 12), không GV nào >1 tiết trống; khác lịch cũ 613/761 ô.
- **Lượt 2 (05/12)**: trường gửi lại file (tô vàng Tâm/Bạo/Diễm/Lâm ở sheet PCCM_261207 cho khớp M3; Lâm "Nghỉ bệnh từ 07/12/2026"). M3 KHÔNG đổi so với lượt 1.
  Đối chiếu tổng tiết GV hai sheet: khớp, trừ P.Thanh/Thi/Hiển/Th.Phong (dạy thêm điểm trường khác, đã có ô nghỉ). Tối ưu thêm `hp_cpsat.py base.json g2.json --tl 2100 --hint g1.json
  --plan busy:0.4,spread:0.1,gap1:0.4,freeday:0.05` → `store2.json`: 0 vi phạm, **227 buổi · 0 buổi 1 tiết · 8 trống 1 · 0 trống ≥2**, 34 ngày GV nghỉ trọn. File `.cherry` đã thay bằng bản này.
- **Chưa ghi lên máy chủ**: phiên không có Claude in Chrome và không được SSH → không đọc được kho sống `wj2ny4ilyp2` (có thể trường đã sửa sau khi tạo bản).
  File nhập tay: `~/Downloads/wj2ny4ilyp2_HoaPhu_PCCM_07-12.cherry` (nhập = THAY toàn bộ kho). Ghi xong cần tải kho về chạy lại `hp_verify.py`. Test không chạy (chỉ dữ liệu trường + docs).

## 2026-12-01 THCS Phạm Văn Hai TKB 5 (sid ry7gvvz7vk5) — "YÊU CẦU XẾP TKB LẦN 5 (áp dụng 07/12/2026)" — ĐÃ GHI vào kho

- Nguồn: `Documents/Codex/phancong/phamvanhai/07.12.2026_ YÊU CẦU XẾP TKB.docx`. Kho ban đầu = TKB 4 (hash tkb 374824338).
- Áp (`scratch/pvh5/prep5.py` → `cur.json`, `req5.json`): VA.Đức nghỉ T7; TO.Thinh nghỉ T5; CN.Được nghỉ → CN.Vân dạy cả khối 8
  + 9A7→9A13 (chủ dự án chốt 01/12: "9/7 9/12" = 9A7→9A12 và **9A13 vẫn cô Vân**); GDĐP 9A4→9A6 → TN.Mai (Đậu Thị Mai);
  9A1/9A2 sáng T7 chỉ 2 tiết (khoá t3–5 sáng T7, mở tiết 5 sáng 3 ngày đang khoá).
- Giải `solve_pvh.py 1500 --w 14 --in cur.json --gdtc-cap 4 --wmove 2 --nosingle --hint web_tkb_A.json --capsess web_tkb_0.json --out _B`.
  Thử chặn TN.An ≤5 buổi → INFEASIBLE, nên chấp nhận An 5→6.
- Kết quả đã ghi (655 ô, `_updatedAt` 1796131730632): 0 lỗi `verify_pvh.py`, 380 buổi (cũ 385), 30 tiết trống (cũ 20),
  0 buổi 1 tiết, 0 trống 2 liền. GV tăng buổi: CN.Vân 5→7, TN.Mai 4→5 (nhận thêm lớp), TN.An 5→6 (bắt buộc).
  Ngoại lệ giữ như TKB 4: TN.Tuấn HĐTN ghim 8A8 chiều T2.
- Bài học: app khi lưu tự XOÁ ô nằm trên `fixedOff.class`/`tkbUserOff` — GDTC 9A13 chiều T5 t4 bị mất 1 tiết; đã vá (bỏ dấu
  nghỉ, ghi lại). Sau mỗi lần ghi phải tải kho về chạy verify. Sao lưu localStorage QuotaExceeded → bản trước ở `scratch/pvh5/web0.json`.
- **Tối ưu thêm (01/12 tối)** theo yêu cầu chủ dự án: `solve_pvh.py 2400 --w 16 --wmove 1 --nosingle --hint web_tkb_W.json` (W = kho sau lượt 1)
  → 378 buổi, **26 tiết trống**, 0 buổi 1 tiết, 0 lỗi verify; ghi thêm 298 ô, `_updatedAt` 1796138229059, hash tkb 2563989970 (tải lại khớp).
- **Sửa 2 tiết trống/buổi (01/12 khuya)**: VA.Đức sáng T5 dạy t1,t3,t5 (2 tiết trống không liền) — solver cũ chỉ cấm trống 2 LIỀN.
  Thêm `--maxgap1` vào `solve_pvh.py` (mỗi buổi GV ≤1 tiết trống) + verify đếm "buoi >=2 tiet trong". Giải lại toàn trường với maxgap1
  ra xấu hơn (32 trống, 7 GV tăng buổi) → bỏ; sửa cục bộ: `--in cur3.json` (tkb = kho web) `--wmove 20 --maxgap1 --nosingle` 600 s → đổi 6 ô.
  Đã ghi: 379 buổi, 28 tiết trống, 0 buổi ≥2 tiết trống, 0 buổi 1 tiết; `_updatedAt` 1796142677405, hash tkb 77860210.

## 2026-11-29 (22:10) `dtv4bw29lc3` THCS NGUYỄN HUỆ TKB 3 — TÚ / THANH HƯNG / HÂN NGHỈ SÁNG THỨ SÁU, ĐÃ GHI LẠI

- **Chủ dự án**: "nếu được cho thầy Tú (Nhạc), thầy Thanh Hưng (Mĩ thuật) và cô Hân (Mĩ thuật) nghỉ sáng thứ Sáu. Còn ko thì ưu tiên cho cô Hân thôi."
  → **cả ba được**. Ghi vào kho `fixedOff.teacher` `AN.Tú` / `MT.Hưng` / `MT.Hân` ô `thu6|sang|0..4` (cộng với nghỉ trọn thứ 5 có sẵn); trong `nh3_build.py` là `FRI_AM_OFF` (env `NH3_FRI_AM_OFF`).
- Kho sống lúc nhận = đúng bản ~20:30 (chỉ khác `meta`). Bản đó có 8 tiết vi phạm (T.Hưng 4, Hân 4; Tú đã trống sáng T6). `nh3_lns.py` thêm đếm `off` (tiết rơi vào ô nghỉ GV, phạt 5000);
  `repair_nss.py` gỡ cả `nss` + `off` (3 bước), rồi 2 vòng LNS phạt ô đổi 2 so với bản ~20:30.
- **Kết quả đã ghi ~22:10** (`store6_final.json`, mốc 1795964746155; sao lưu `backup_dtv4bw29lc3_20261129-22*_truoc-ghi.json`; kéo lại live = đúng bản dựng): 786/786, verify 0, RB 0,
  **278 buổi · 0 buổi 1 tiết · 0 trống ≥2 · trống 1 = 24** (y bản ~20:30; `CN.Trâm` 2 tiết trống, còn lại ≤1); khác bản ~20:30 ở 51/786 ô. Luật không chung buổi + trợ giảng = GV TATC giữ nguyên.
  Người trung tâm KNS/STEM/AVGT ở 14 dòng phân công đổi trong cùng hãng; `Gela2` lại có tiết (AVGT khối 8 chia Gela/Gela2) nên trở lại danh sách GV.

## 2026-11-29 (tối) `dtv4bw29lc3` THCS NGUYỄN HUỆ TKB 3 — ANH/TATC/AVGT VÀ LSĐL 1/LSĐL 2 KHÔNG CHUNG BUỔI, ĐÃ GHI LẠI

- **Chủ dự án**: "các tiết ngoại ngữ như anh, tatc, avgt ko được xếp chung buổi với nhau, các tiết lsdl1 và lsdl 2 cũng ko được xếp chung buổi".
  Hiểu theo từng lớp, từng buổi: tối đa 1 môn trong {Anh, TATC, AVGT} và tối đa 1 môn trong {LSĐL 1, LSĐL 2}. Bản ghi 18:25 vi phạm 14 + 4 buổi.
- **Ghi vào Yêu cầu của app** (Môn học không cùng buổi): `tkbConstraints.subjectNoSameSession.byClass[lopId].sameSession.groups = {"1": ["Anh","TATC","AVGT"], "2": ["LSĐL 1","LSĐL 2"]}`
  cho cả 22 lớp (lớp không có TATC: nhóm 1 = Anh + AVGT). Đã kiểm `tkb-constraints.js` thật: trên lưới cũ báo đúng 18 buổi (56 thông báo); trên lưới mới RB 0.
  **Engine v3 (Cherry/Tối ưu) KHÔNG đọc luật này** (chỉ `tkb_new/adapter.py` đọc) → bấm Cherry trên kho này có thể phá lại.
- **Cách** (`scratch/nguyenhue3/`): `nh3_lns.py` thêm ràng cứng trong vùng (`B.NO_SAME_SESSION`) + đếm `nss` toàn cục (phạt 2000); `nh3_build.py` ghi luật vào kho; `nh3_verify.py` kiểm cả lưới
  lẫn việc kho có đủ nhóm; `repair_nss.py` gỡ 18 buổi trong 6 bước (vùng 6 lớp quanh lớp vi phạm). Sau đó LNS: phạt ô đổi 2 → 286 buổi / 35 trống; bỏ phạt + `run_rounds2.sh` (vùng 6/9/12 lớp, 5 vòng × 6 phút) → 278 / 24.
- **Kết quả đã ghi ~20:30** (`store5_final.json`, mốc 1795958895662; sao lưu `backup_dtv4bw29lc3_20261129-*_truoc-ghi.json`; kéo lại live = đúng bản dựng): 786/786, verify 0, RB 0,
  **278 buổi GV · 0 buổi 1 tiết · 0 trống ≥2 · trống 1 = 24** (không ai quá 1 tiết trống; bản 18:25: 282 / 35). Trợ giảng AVGT vẫn = GV dạy TATC của lớp. Khác bản 18:25 ở 499/786 ô.
  Gela dạy cả 6 lớp AVGT khối 8 (9 tiết) nên `Gela2` bị bỏ khỏi danh sách GV (file PCCM cũng chỉ ghi "Gela: Khối 8"). Test không chạy (chỉ dữ liệu trường + docs).

## 2026-11-29 `dtv4bw29lc3` THCS NGUYỄN HUỆ TKB 3 — SỬA TRỢ GIẢNG AVGT (GV DẠY TATC CỦA LỚP), ĐÃ GHI LẠI

- **Chủ dự án** (kèm hình trường tô đỏ ở `phancong/thcs nguyen hue/moi/*.jpg`): "GV nào dạy TATC lớp nào thì dạy GTTA lớp đó mà". Tức trợ giảng AVGT đúng là cột **PCCM**
  ("TCTA & GTTA <lớp>"): Dung 8A2/8A3/9A4, M.Chi 6A3/9A3, N.Điệp 6A2/9A1/9A2, K.Cương 6A1/6A4, Q.Minh 7A3/7A4/8A1, Uyên 7A1/7A2 — y như TKB 2; 8A4–8A6, 9A5–9A8 chỉ trung tâm.
  **Bản 24/11 lấy cột Nguyện vọng là SAI** (lỗi diễn giải của Claude; nút "Đúng, giữ vậy" hôm 24/11 không còn giá trị). Dòng "TRỢ GIẢNG AVGT …" ở cột Nguyện vọng không dùng.
- **Kho sống lúc nhận** = đúng bản ghi 24/11 (chỉ khác `meta.scheduleSid` app tự chuẩn hoá). Sau khi đổi GV: 15 ô trùng giờ + 5 buổi 1 tiết.
- **Cách** (`scratch/nguyenhue3/`): `nh3_build.py` đọc trợ giảng từ `new_pccm.json["gtta_pccm"]` (env `NH3_TRO`), `nh3_lns.py` thêm phạt ô đổi so với lưới tham chiếu (`NH3_REF`, `NH3_WCHG`)
  và ô mềm riêng cho thầy Minh chiều T6; `repair_seq.py` gỡ trùng giờ bằng 3 bước mở 5–7 lớp quanh tiết trùng (99 ô đổi). Mở cả trường một bước thì hỏng (433 ô đổi, 317 buổi) — đã bỏ.
  LNS với `NH3_WCHG=8` kẹt ở 287 buổi / 42 trống → hạ còn 2 (TKB 3 chưa áp dụng, ưu tiên chất lượng), 4 vòng × 5 phút, vòng vét cuối 137 bước không nhận thêm.
- **Kết quả đã ghi 29/11 ~18:25** (`store4_final.json`, mốc 1795951533987; sao lưu `backup_dtv4bw29lc3_20261129-*_truoc-ghi.json`; kéo lại live = đúng bản dựng): 786/786, verify 0, RB 0,
  **282 buổi GV · 0 buổi 1 tiết · 0 trống ≥2 · trống 1 = 35** (bản 24/11: 281 / 30); chỉ `AV.NĐiệp` có 2 tiết trống; khác bản 24/11 ở 107/786 ô. Không ai dạy ngày nghỉ, kể cả
  `AV.Minh` (30 tiết dồn T2–T5, 8 tiết thứ 2 và thứ 3, nghỉ trọn thứ 6) và Tin (trọn thứ 3). Người trung tâm KNS/STEM của vài lớp đổi trong cùng hãng.
- Các điểm khác của mục 24/11 bên dưới giữ nguyên (Toán Tuấn↔Ý, Ichi Skill/Stepping Stone, ngày nghỉ theo sheet NGUYEN VONG, luật Lộc thứ 4…). Test không chạy (chỉ dữ liệu trường + docs).

## 2026-11-28/29 THCS Củ Chi 2 TKB 5 (sid 0l2vcan0xx5, áp dụng 30/11) — KNS trung tâm cho 21 lớp phân hiệu, xếp lại toàn trường — ĐÃ GHI vào kho

- **Chủ dự án**: xếp TKB 5 theo `phancong/thitran/moi 3` (`LUU Y GV 30.11.xlsx` = ghi chú GV cột K chữ đỏ, không có cột phân công; `PHAN PHOI TIET … (30.11).xls`)
  + tin nhắn của trường + "đổi 4 lớp GDĐP cô Bảo Châu với thầy Tấn" + "nhớ quy luật cũ". Kho TKB 5 lúc nhận = bản sao TKB 4 bản 30/10 13:31
  (bản "≤2 tiết/ngày" 30/10 tối chưa từng được ghi lên máy chủ nên luật `maxPeriods.day` không có trong kho).
- **Khác TKB 4** (`scratch/tt7/tt7_prep.py live0.json base.json`, 1870 → **1891 tiết**):
  1. KNS cho 21 lớp phân hiệu K6–K8, GV trung tâm mã `GV.KNS 01` … `GV.KNS 11` (11 dòng GV mới `GV123`–`GV133`), ô CỐ ĐỊNH chiều thứ 2:
     tiết 3 = 6A8–6A13, 7A10–7A14 (chiều T2 đúng 3 tiết); tiết 4 = 6A7, 7A8, 7A9, 8A9–8A15 (chiều T2 đúng 4 tiết). Mỗi GV dạy tiết 3 một lớp + tiết 4 một lớp,
     `GV.KNS 11` chỉ tiết 3 lớp 7A14 (buổi 1 tiết duy nhất của lưới, do trường thiết kế).
  2. Trụ sở chính K6–K8 chiều T2: **tiết 3 = KNS, tiết 4 = STEM** theo file 30.11 (TKB 4 ngược lại), vẫn GVCN dạy.
  3. Văn/Toán/Anh/KHTN/LSĐL: tiết đôi (đã có `lessonBlocks`) + **≤2 tiết/lớp/ngày ghi vào kho** `subject[mã].byClass[lớp].maxPeriods.day = 2` (295 dòng); GDTC không đôi, 0 lớp 2 tiết GDTC/ngày.
  4. `TO.Anh`, `SĐ.Cường` bỏ nghỉ sáng T6; `TC.Quân` bỏ nghỉ sáng T6, nghỉ trọn T5 (ngày CM); `TA.Vân` không đổi (chỉ nghỉ T6 = CM tổ Anh). TABN 6A6 → `TA.Vân`, 8A4 → `TA.Đức` đã có sẵn.
  5. GDĐP: `CN.Châu` dạy 8A10–8A13 (+8A5–8A8, 8A14), `SĐ.Tấn` dạy 8A1–8A4 (trụ sở chính).
- **Vướng đã xử lý**: `SĐ.Tấn` (nghỉ T3 + trọn T6) sau khi nhận 4 tiết ở trụ sở chính còn đúng 19 tiết / 19 ô → file ghi "không xếp tiết 1 buổi sáng" không thể giữ cùng lúc với nghỉ T6
  (không tiết 1 chỉ còn 17 ô). Giữ theo quyết định 30/10: nghỉ trọn T6, dạy tiết 1 sáng T4 + T5. Thêm luật cứng "mỗi buổi chỉ một cơ sở" cho `SĐ.Tấn` như `CN.Châu`
  (`--pure_sess`): cả 4 tiết GDĐP 8A1–8A4 nằm trọn sáng T4; `CN.Châu` còn 1 buổi trụ sở chính (sáng T4). `SĐ.Thảo` vẫn dạy sáng T3 như TKB 4 (21 tiết, không thì một lớp K8 phải học chiều 4 tiết).
  6A1 chiều T5 4 tiết vì `AN.Phú` chỉ dạy chiều T2 + chiều T5 (6 tiết / 5 ô).
- **Kết quả ĐÃ GHI 29/11 00:29** (`_lastModified` 1795886965365; sao lưu `scratch/tt7/backup_0l2vcan0xx5_20261129-*_truoc-ghi.json`; kéo lại `after_write.json` khớp, chỉ khác `meta`):
  1891/1891, `tt7_verify.py` 0 vi phạm, RB Node (`rb_check.js`) 0, 0 trùng giờ, 0 buổi lớp 1 tiết, 0 trống ≥2, GV ≤8 tiết/ngày. Mọi GV 605 buổi / 1 buổi 1 tiết (`GV.KNS 11`) / **7 tiết trống**;
  GV trường 579 buổi / 7 trống (TKB 4: 581 / 13 với 1870 tiết). Đổi 1276/1891 ô so với TKB 4. File nhập tay dự phòng: `Downloads/0l2vcan0xx5_TKB5_CuChi2.cherry`.
- **Quy trình** (CP-SAT toàn trường từ lưới TKB 4 không ra lời giải trong 240 s): `--soft_demand 1000 --zero_soft` (thiếu tiết có phạt) → `lns_fix.py` (vùng = lớp thiếu + lớp của GV đó, 60–75 s)
  tới 0 tiết thiếu → toàn trường 480 s với mục tiêu đầy đủ (trống 51 → 19) → `lns_gap.py` 3 lượt (22 + 24 + 16 vùng × 70–75 s, `--day2_hard`). Công cụ `scratch/tt7/`:
  `tt7_prep.py`, `tt7_model.py` (thêm `--soft_off`, `--pure_sess`, `--tsc_gom`, `--zero_soft`), `lns_fix.py`, `lns_gap.py`, `tt7_verify.py`, `tt7_report.py`, `tt7_finalize.py`, `tt7_cherry.py`, `tt7_apply.py` (so băm `tkb` + luật với `live0.json` rồi mới ghi).
- **Chưa áp, chờ trường nói rõ**: file ghi 3 tiết tăng thêm của K9 (Văn/Toán/Anh) là "tiết buổi 2" — chưa ép phải nằm buổi chiều (7 lớp K9 có môn không có tiết chiều, TKB 4 là 10 lớp).
- **Điều tra mở (không do phiên này, phiên chỉ sửa file này)**: `python run_tests.py` 29/11 báo 6 test `[MOI HONG]` nhóm js-e2e (`planner_constraint_audit_stale_class`, `planner_fixed_chao_co_survives_load`,
  `planner_ghep_stale_pin`, `planner_lesson_block_impossible_min`, `planner_lesson_block_standard_periods`, `planner_teacher_code_nfc`). Nguyên nhân đã thấy ở 1 test: cây làm việc đang để
  `web/pages/phanmon.js` xuống dòng CRLF (17042 dòng), còn test cắt hàm bằng chuỗi `"\n}\n"` → "khong thay ket thuc ham". Chưa sửa, chưa ghi lại mốc `docs/test-baseline.json`.

## 2026-11-25 THCS Quang Trung TKB 6 (sid obo2ow4q6d6) lượt 2 — KNS 3/STEM 3 không còn buổi 1 tiết (8 lớp) — ĐÃ GHI vào kho

- Trường phản hồi bản 23/11 (mục dưới): "STEM 3, KNS 3 tiết lẻ 1 buổi 1 tiết GV không thể đi được". Chủ dự án: "đưa các tiết bên các GV khác cho họ để lấp".
- Kho trước khi sửa (`scratch/qt6/live6_b0.json`) = đúng bản đã ghi 23/11 (app chỉ lưu lại `meta` lúc 20:31). Nền mô hình `rules6b.json` = luật 23/11 + phân công
  gốc + lưới hiện tại; giữ cứng 4 lớp đã chuyển (`--poolkeep`), ràng cứng 0 buổi 1 tiết cho MỌI GV (bỏ `--singleok`), không dời ghim (`--maxdrop 0`).
- **Tối thiểu đã chứng minh (OPTIMAL):** phải chuyển thêm 4 lớp (tổng 8), 0 ghim dời. Chọn bộ cho lưới gọn nhất: KNS 8A5 (KNS 1), 9A5 (KNS 2) → `KNS 3`;
  STEM 9A4, 9A5 (STEM 1) → `STEM 3`. Tổng: KNS 3 = 7A1, 8A5, 9A1, 9A5 (chiều T3 t3–4, chiều T4 t3–4); STEM 3 = 7A1, 8A2, 9A4, 9A5 (chiều T2 t2 + t4, trống t3; chiều T3 t3–4).
- **Kết quả ĐÃ GHI 25/11 09:33** (`_updatedAt` 1795574006207, sao lưu `scratch/qt6/backup_obo2ow4q6d6_20261125-*_truoc-ghi.json`, kéo lại `live6_b_after.json` khớp 100%):
  749/749, `verify6.py` 0 lỗi, RB Node 0, 0 ngày > 7 tiết, 0 ghim đổi. Mọi GV 273 buổi / **0 buổi 1 tiết** / 24 trống / 0 trống 2 (bản 23/11: 274/4/19);
  GV trường 234/0/19 (trước 235/0/16). Đổi 385/749 ô so với bản 23/11 (`--wmove 1`; `--wmove 3` giữ thêm 21 ô nhưng 276 buổi).
- Lệnh: `QT_LIVE=rules6b.json solve_qt6.py 720 … --pool "KNS=KNS 3;STEM=STEM 3" --poolpref/--poolkeep "7A1:KNS,9A1:KNS,7A1:STEM,8A2:STEM" --maxpool 8 --maxdrop 0
  --wmove 1 --hint web_tkbP3.json --seed 5` (W2); `final6.py`/`verify6.py` nhận env `QT_BASE`, `QT_PINREF`, `QT_OUT`, `QT_REF`; ghi `apply6.py … --expect live6_b0.json --write`.

## 2026-11-24 `dtv4bw29lc3` THCS NGUYỄN HUỆ TKB 3 — PCCM THÁNG 12, XẾP LẠI TOÀN TRƯỜNG — ĐÃ GHI

- **Chủ dự án**: "xem `phancong/thcs nguyen hue/moi`, xếp và tối ưu theo PCCM mới" cho `sid=dtv4bw29lc3` (TKB 3, bản sao TKB 2 tạo 24/11 17:13, áp dụng 30/11).
  Nguồn: `moi/MAU SAP TKB HK1 - THCS NGUYEN HUE 2026-2027 THÁNG 12-2026.xls` (5 sheet: SO TIET 6789, PCCN, PCCM, NGUYEN VONG, DIEU KIEN CUA TRUONG) —
  lần đầu có file mẫu gốc của trường (tháng 9 chỉ có bản xuất SmartScheduler).
- **Khác TKB 2** (so tự động bằng `scratch/nguyenhue3/parse_new.py`, số tiết/lớp không đổi, 786 tiết):
  1. Toán đổi chéo: `TO.Ý` dạy 6A1, 6A2, 9A3, 9A8; `TO.Tuấn` dạy 7A1, 7A2, 9A6, 9A7.
  2. Trung tâm: KNS + STEM khối 7, 8 = **Ichi Skill**; khối 6, 9 = **Stepping Stone** (hãng "RV" không còn). Mã mới `KNS ICHI1/2` (K7-8), `KNS SS1/2` (K6, 9),
     `STEM ICHI1/2`, `STEM SS1/2/3`; tên hiển thị (`magv2`) "KNS Stepping Stone 1"…; bộ giải chọn người trong hãng như tháng 9.
  3. Trợ giảng AVGT lấy theo cột **Nguyện vọng** (khác cột PCCM vẫn ghi "TCTA & GTTA" theo GV Anh của lớp): Dung 8A3/9A2/9A3, M.Chi 7A1/7A2, N.Điệp 6A1/6A4/9A1,
     K.Cương 8A1/8A2, Q.Minh 7A3/**8A4**, Uyên 6A2/6A3; **7A4 và 9A4 không có trợ giảng** (chỉ trung tâm). Lưu ý 21/09 chủ dự án từng bảo "Quốc Minh bỏ AVGT 8A4" — file mới ghi lại 8A4.
  4. Ngày nghỉ theo sheet NGUYEN VONG: MT/Nhạc **thứ 5** (kho cũ thứ 6), `AN.Loan` thêm thứ 6; Tin nghỉ **trọn thứ 3** (kho cũ chỉ sáng); `AV.Minh` nghỉ trọn thứ 6 (kho cũ chỉ sáng),
     `AV.Dung` chỉ nghỉ sáng thứ 6 ("có thể sắp luôn chiều thứ Sáu"); `TC.Lộc` nghỉ thứ 5, không tiết 1, **cố định sáng thứ 4 hai tiết + chiều thứ 4 hai tiết** (2 tiết HĐTN 2,3 6A3 xếp ngày khác);
     PE khác chỉ còn nghỉ thứ 5 (ô "tiết 1 chiều" theo GV bỏ, vẫn cấm theo MÔN GDTC). Giữ luật 21/09 không có trong file: `TO.Ý` trống tiết 1 sáng; Lộc/Minh Thọ ≤3 tiết/1 lớp/1 buổi.
- **Luật giữ nguyên** (11–24/09): khung vừa khít, HĐTN 1 T2 tiết 1, tiết đôi Văn/Toán/Anh/KHTN/LSĐL 2/TATC/GDTC/AVGT, mỗi môn 1 buổi/ngày, tiết 4 chiều = ngoài NT,
  KNS/STEM/IC3/AVGT/TATC là hậu tố của buổi (không xen kẽ), KNS/STEM/IC3/AVGT chỉ chiều, GDTC không tiết 1 chiều + ≤3 lớp cùng lúc, HT 2 tiết liền buổi chiều và không trùng giờ `CN.Trâm`.
  Ghi thêm vào kho: `subject.AVGT.byClass.*.sessionAllowed = {allowMorning:false, allowAfternoon:true}`.
- **Cách** (`scratch/nguyenhue3/`, gitignored): `nh3_build.py` (đọc kho `live3_0.json` + `new_pccm.json`, mô hình CP-SAT toàn trường) — bản ràng cứng "0 buổi 1 tiết" trả UNKNOWN sau 600 s,
  bản `--softq` ra lịch đủ sau 200 s (5 lẻ / 2 trống ≥2) nhưng tự cải thiện rất chậm; `nh3_lns.py` (LNS mở 4–12 lớp, chỉ nhận khi điểm toàn cục giảm) + `run_rounds.sh`
  (3 tiến trình × 7 luồng, mỗi 5 phút gom về bản tốt nhất) đưa 311 → 281 buổi trong ~45 phút. Ô "mềm" (Tin chiều T3, Minh chiều T6) phạt 300/tiết: Minh tự về 0; thầy Dũng (26 tiết)
  phải mở cả 18 lớp với phạt 5000 mới ra 0, sau đó LNS gom lại. `nh3_verify.py` (bộ đếm độc lập, đối chiếu cả file mới) + `rb_check.js` (tkb-constraints.js thật).
- **Kết quả đã ghi** (`store3_final.json`, mốc `_updatedAt` 1795521041871; sao lưu `backup_dtv4bw29lc3_20261124-*_truoc-ghi.json`; kéo lại live = đúng bản dựng): 786/786, verify 0 vi phạm, RB 0;
  **281 buổi GV · 0 buổi 1 tiết · 0 trống ≥2 · trống 1 = 30** (GV trường 27, trung tâm 3; không ai quá 1 tiết trống), không ai dạy vào ngày nghỉ. TKB 2 đo cùng bộ đếm: 281 buổi / 27 trống
  nhưng vi phạm luật mới (Lộc dạy thứ 5 + tiết 1, HT 2 tiết không liền, Minh chiều T6, Tin chiều T3). GDTC cùng lúc 3 lớp ở 4 ô (file ghi 2 sân nhưng cũng ghi "không xếp 4 lớp" → giữ ≤3 như 23/09).
  Phương án thay thế trên đĩa: `store3_t1.json` (thầy Dũng dạy 2 tiết IC3 chiều T3 → 280 buổi / 25 trống).
- **ĐÃ BỊ THAY 29/11 — xem mục 29/11 ở trên: trợ giảng đúng là GV dạy TATC của lớp (cột PCCM).** Ghi chú cũ: chủ dự án xác nhận 24/11 ("Đúng, giữ vậy"): trợ giảng AVGT theo cột Nguyện vọng — 7A4/9A4 không có trợ giảng, Minh nhận lại 8A4 (thay lời 21/09).
  **Còn là diễn giải của Claude, chưa ai xác nhận** (đã báo trong phiên): MT/Nhạc đổi nghỉ sang thứ 5; `TO.Ý` còn giữ "trống tiết 1 sáng"; GDTC ≤3 lớp cùng lúc dù file ghi 2 sân.
  Lịch mới khác TKB 2 ở 677/786 ô (không ràng giữ vị trí cũ). Phòng Tin 1 / phòng STEM 1 trong sheet điều kiện KHÔNG ràng (STEM 22 lớp chỉ có 17 ô chiều; Tin/IC3 vẫn 14 ô có 2 lớp cùng lúc như TKB 2).
  Luật Lộc thứ 4, HT–Trâm, hậu tố ngoài NT, ≤3 sân không biểu diễn được trong Yêu cầu của app → bấm Cherry/Tối ưu trên kho này có thể phá; sửa thì chạy lại `nh3_lns.py`.
  Test không chạy (chỉ dữ liệu trường + file docs).

## 2026-11-24 GỘP GÓI MAX: MỘT GÓI 1.000.000 Đ/NĂM, KÍCH HOẠT 365 NGÀY — **ĐÃ LÊN LIVE 24/11 23:50**

- **Đã lên live** (chủ dự án: "chạy giùm đi" → Claude chạy `python scratch/goi-cuoc/run.py`, lần này không bị chặn): Rust build 2 phút 24 giây từ nguồn mới, chờ IDLE, đổi binary (bản cũ ở `/root/tkb-backups/rust-bin-20261124-234729/`), restart `tkb-app` lúc 16:49:56 UTC, `/api/health` OK; rồi 5 file web (backup `/root/tkb-backups/goi-max-20261124/`). Kiểm live: `auth.js` `d56d3914f5341466`, trang chủ `TKBAuth.PLANS.max2` = "Max" / 1.000.000 / `ACTIVATION_GRANT` 365 ngày / 1 bậc giá, các trang `/`, `/school-portal`, `/super-admin`, `/app`, `/huong-dan` trả 200, registry còn đủ 82 trường và hạn trường đã cộng vẫn đúng. **CHƯA thử luồng đăng ký + xác thực email thật trên live** (cần tạo tài khoản thử). Các dòng "chờ chủ dự án chạy" bên dưới là trạng thái trước lúc này.


- **Chủ dự án** (2 tin nhắn 24/11): "Bỏ gói Max 2 để thành gói Max 1.000.000 cho tất cả các trường trong 1 năm. Khi kích hoạt thì thời gian sẽ cộng 365 ngày thay vì chỉ 30 ngày. Hiện tôi cho
  thầy cô trải nghiệm free" và "gói Plus vẫn giữ… Gói Max 1 và Max 2 giờ thành 1 là gói năm. Ai đăng ký Max 2 cứ để Max giữ nguyên hạn, ai hạn dưới 30 ngày thì + thêm cho họ 365".
  Câu "vì năm sau mới thu phí nên tạm thời vẫn để là Trial (gói này coi như sau này ai hết hạn sẽ về đây)" CHƯA rõ nghĩa — đã hỏi lại, chưa làm gì theo câu này. **25/11 chủ dự án chốt: "kích hoạt xong lên Max 365 ngày luôn"** → giữ như đang chạy, không đổi tên gói thành Trial.
- **Phát hiện**: thay đổi 04/09 (kích hoạt 365 ngày) có trong git nhưng CHƯA BAO GIỜ lên live — live `web/shared/auth.js` (bản 23/08) vẫn cấp 30 ngày và Rust trên VPS (nguồn 25/08, binary build
  21/11) chỉ nhận hạn kích hoạt ≤31 ngày. Nên KHÔNG được đưa `auth.js` mới lên trước khi Rust được build lại: client xin 365 ngày thì server cũ bỏ qua, trường kích hoạt xong không được gói nào.
- **Mã đã sửa (chỉ giao diện)**: `web/shared/auth.js` — `MAX_PLAN_PRICING` còn 1 bậc (`id:"from-40-classes"`, `planId:"max2"`, 1.000.000, nhãn "Max"; giữ id cũ vì Rust coi đúng cặp này là
  không giới hạn lớp), `PLANS.max2` = "Max" 1.000.000/365 ngày, `PLANS.max1` = "Max 1 (cũ)" `legacy:true`, mặc định `classCount` không còn lấy `tiers[0].maxClasses`.
  `web/school-portal.js` — thẻ Max một giá, không còn bảng chọn bậc (ô radio ẩn giữ luồng nút), thêm dòng "Mọi trường, không giới hạn số lớp". `web/super-admin.js` — ô chọn gói: Free/Trial/Plus/
  Max/Ultra ("Max 1 (cũ)" chỉ hiện cho trường đang ở gói đó). `web/school-portal.html`, `web/index.html` — bỏ chữ "30 ngày miễn phí" → "1 năm gói Max miễn phí". Plus (300.000/30 ngày) và Ultra giữ nguyên.
  Rust KHÔNG sửa thêm (nguồn trong git đã có trần 366 ngày từ 04/09).
- **Dữ liệu live (đọc 24/11 ~23:35, 82 trường)**: 45 `max2`, 9 `max` cũ (đều bậc from-40 → không bị trần lớp), 20 `ultra`, 8 `free`; KHÔNG có `max1` nên không ai bị giới hạn 39 lớp và không cần chuyển
  dữ liệu. Chỉ 1 trường hạn <30 ngày (kích hoạt hôm 24/11 nên được 30 ngày): đã +365 ngày bằng `scratch/goi-cuoc/extend_under30.py --apply` (sao lưu DB bằng sqlite backup API vào
  `/root/tkb-backups/goi-max-registry-20261124-163504/`, ghi 1 giao dịch vào khoá `auth_registry`; hạn 24/12/2026 → 24/12/2027). Các trường Max 2 khác giữ nguyên hạn.
- **Đã làm trên VPS**: tải `rust_api/src/main.rs` (bản git, chỉ khác trần 31→366 ngày + test) lên, backup `/root/tkb-backups/goi-max-rust-20261124/`. **Binary đang chạy CHƯA đổi** — bước
  `build-rust.py` bị bộ kiểm quyền chặn với Claude. **Việc còn lại = chủ dự án chạy `python scratch/goi-cuoc/run.py`**: (1) `build-rust.py --apply` của worktree `claude/ssh-host-key-pin`
  (build ở thư mục riêng, chờ hết lượt xếp, đổi binary, restart, kiểm `/api/health`); (2) nếu OK thì `scratch/goi-cuoc/run_plans.py deploy` đưa 5 file web lên (preflight chấp nhận 3 file cũ đã diff:
  chỉ khác 30→365 và chuỗi `?v=`). Sau đó cần kiểm: đăng ký một trường thử → xác thực email → được Max 365 ngày.
- **Test**: `max_plan_pricing_node` (đã cập nhật theo chính sách mới; còn 3 mục hỏng CŨ do so chuỗi `?v=`/CSS, y như trước khi sửa), `auth_activation_grant_one_year_node` + `super_admin_default_school_node` qua.
  Kiểm giao diện trên máy chủ thử local (`scratch/goi-cuoc/check_portal.py`): thẻ Max "1.000.000 đ / năm… Mọi trường, không giới hạn số lớp… Gia hạn · 1.000.000 đ", hộp chuyển khoản 1.000.000 đ, trang quản trị
  hiện Free/Trial/Plus/Max/Ultra, 0 lỗi JS.

## 2026-11-24 VIDEO HƯỚNG DẪN BẢN 5 — LINH VẬT TRONG VIDEO, HIỆU ỨNG, SỬA 14 KHUNG ĐỎ — ĐÃ DEPLOY

- **Chủ dự án**: "thật ra tôi muốn chèn nhân vật vào video, bạn rà soát lại khúc bạn đóng khung đỏ có nhiều chi tiết chưa chính xác, tôi muốn bạn thêm hiệu ứng cho đẹp".
- **Rà khung đỏ**: xem lại cả 67 câu có khung (dàn ảnh `scratch/video_huongdan/explore/hl/`), sửa 14 chỗ khoanh lệch lời nói bằng `fix_hl.py` (bản gốc giữ ở `scenes_*.prefix.json`):
  thanh bảng dữ liệu (trước chỉ khoanh nút Dạy ghép), 3 ô Thêm nhanh lớp (trước khoanh nhầm ô Địa điểm), cột Số tiết, hàng nút lọc khối + ô đang sửa, danh sách lớp + khung Thêm nhanh,
  nửa trên/nửa dưới trang Sắp xếp, hàng tiết 5 + cột thứ 7 (ô Nghỉ), cột Min của tiết xếp liền, cột "Học buổi sáng", cả 3 nút ▶/Cherry/Tối ưu, dòng Đã xếp/Chưa xếp, chỉ nút Hoàn tác
  (trước khoanh cả nút Làm lại), thẻ "Phiên bản thời khóa biểu". Toạ độ sửa tay theo px CSS của ảnh 1280×660.
- **Bộ dựng mới `build2.py`** (thay `build.py`, vẫn import hàm vẽ thẻ/con trỏ/đo thời lượng từ đó): mỗi câu sinh từng khung hình bằng PIL rồi đẩy thẳng vào ffmpeg (rawvideo qua stdin),
  đoạn dựng ở `seg_fx/`. Hiệu ứng: chuyển cảnh mờ dần 8 khung; nền tối dần + khung đỏ thu từ lớn về đúng cỡ (có viền mờ ngoài); con trỏ lướt từ vị trí câu trước tới đích rồi có vòng "bấm";
  **linh vật cô giáo Cherry** (`scratch/linh-vat/cherry-mascot.png`) nhún nhẹ chu kỳ 32 khung ở góc phải dưới (cao 232 px, thanh phụ đề chừa 190 px); ở thẻ chữ linh vật lớn (560 px) trượt vào từ phải.
  Mặc định dùng giọng Ran (`ran/<cảnh>_<nn>.mp3`), `--edge` để dùng edge-tts, `--only <cảnh>` ra `out/preview.mp4`. Đổi `VER` trong file để dựng lại tất cả. Cả video dựng ~12 phút.
- **Kết quả**: thời lượng và mốc chương KHÔNG đổi (13'32", lời và giọng giữ nguyên) nên trang chỉ đổi `?v=20261124e` (`web/huong-dan/index.html`, `VERSION` trong `web/shared/guide-notice.js`).
  File gốc 86 MB (preset veryfast) → bản web nén lại `libx264 -preset slow -crf 25`, âm thanh mono 96k: **50,5 MB** (bản 4 là 28 MB; nặng hơn vì linh vật chuyển động liên tục). Bản 4 giữ ở `out/huong-dan-tkbcherry.v4.mp4`.
- **Deploy** (`scratch/huongdan-deploy/run_video_v5.py` + `nginx_media.py`): video sha `a24dfb1fd073909b`; preflight 2 file web = HEAD; backup `/root/tkb-backups/huongdan-video-v5-20261124/`; không restart.
  Live sha: guide-notice `e6226dfcbb945b48`, huong-dan `bd919f60b6035d2e`. Kiểm live (Playwright 1366 + 390 px): bấm "Bước 8" → 6:08 và phát, thời lượng 812 s, 0 lỗi JS.
  Claude chỉ kiểm được bằng khung hình trích ra (không xem được chuyển động liên tục, không nghe được tiếng).
- **Gói cước (chưa làm)**: cùng tin nhắn, chủ dự án yêu cầu bỏ Max 2, còn một gói Max 1.000.000/năm cho mọi trường, kích hoạt +365 ngày, đang cho dùng thử miễn phí. Chị chọn tách phiên riêng nhưng
  bản mô tả việc gửi sang phiên đó bị bộ kiểm quyền chặn 2 lần → phiên mới CHƯA nhận việc. Ghi chú tra mã sẵn ở `scratch/goi-cuoc/brief.md` (PLANS/ACTIVATION_GRANT trong `web/shared/auth.js`,
  `web/school-portal.js`, `web/super-admin.js`, `MAX1_CLASS_LIMIT` + cấp gói khi xác thực email trong `rust_api/src/main.rs`; kích hoạt hiện đã là max2 + 365 ngày, chữ "30 ngày" còn sót ở
  `web/index.html` và `web/school-portal.html`). Bỏ giới hạn 39 lớp phải sửa + restart dịch vụ Rust.

## 2026-11-24 LINH VẬT "CÔ GIÁO CHERRY" TRÊN TRANG CHỦ + TRANG HƯỚNG DẪN — ĐÃ DEPLOY

- **Chủ dự án**: "cần 1 nhân vật vui vui để xếp TKB… tạo chibi bằng meshy.ai"; ban đầu muốn Ran Mori (Conan) rồi Aemeath (Wuthering Waves), kể cả "na ná đổi quần áo" — Claude từ chối
  (nhân vật có bản quyền của hãng khác) và làm NHÂN VẬT MỚI: cô giáo chibi tóc nâu dài buộc nơ đỏ, kẹp tóc quả cherry, áo dài trắng viền đỏ, cầm bảng TKB + que chỉ.
  Chủ dự án chọn "Hình 2" trong 4 phương án, rồi chọn đặt ở "Trang chủ + Hướng dẫn".
- **Nguồn** (`scratch/linh-vat/`, gitignored): meshy.ai → công cụ Hình ảnh (model Nano Banana Pro, 36 credit/4 hình, tài khoản chủ dự án đăng nhập trong trình duyệt của Claude);
  `co-giao-cherry-1..4.png` là 4 hình gốc. `make_mascot.py` (PIL + numpy) xử lý hình 2: vẽ lại mặt bảng bằng chữ Việt ("THỜI KHÓA BIỂU", T2–T7, tiết 1–5) rồi nắn phối cảnh vào khung
  bảng (hình gốc ghi "TIMETABLE/Mon/Tue"), tách nền trắng bằng loang từ 4 góc (áo dài trắng không bị thủng) → `cherry-mascot.png` (~660×910, nền trong suốt), `-512`, `-256`.
- **Web**: `web/assets/mascot/cherry-teacher.png` (378×512, 212 KB); `web/about/about.css` thêm khối `.ab-mascot` / `.ab-mascot-img` / `.ab-mascot-say` (hình 132 px + bong bóng lời thoại,
  104 px dưới 860 px); `web/index.html` đặt dưới hàng nút của hero ("Chào thầy cô, mình là Cherry! Xem video 14 phút…" → `/huong-dan`); `web/huong-dan/index.html` hero thành 2 cột
  (`.hd-hero-row`: chữ trái, linh vật phải; điện thoại xếp dọc). Cả hai trang đổi `about.css?v=20261124-mascot-v1`.
- **Deploy** (`scratch/huongdan-deploy/run_mascot.py`): preflight 3 file cũ = HEAD, backup `/root/tkb-backups/mascot-20261124/`, không restart. Live sha: index `f3afec5c2623f83f`,
  huong-dan `1fbc187a95930598`, about.css `3f8a86281494eee1`, hình `c46c0b8516e041b9`. Kiểm live (Playwright 1366 + 390 px, `/` và `/huong-dan`): hình nạp đủ, không tràn ngang, 0 lỗi JS.
  Test không chạy lại (chỉ HTML/CSS/hình tĩnh của trang công khai).
- **Chưa làm**: linh vật trong phần mềm (thẻ thông báo, hộp video), trong video; mô hình 3D; các dáng khác. Lời thoại trong bong bóng do Claude viết, chủ dự án chưa duyệt chữ.

## 2026-11-24 VIDEO HƯỚNG DẪN BẢN 4 — GIỌNG "RAN" (MINIMAX AUDIO, GIỌNG NHÂN BẢN CỦA CHỦ DỰ ÁN) — ĐÃ DEPLOY

- **Chủ dự án**: giọng edge-tts "hơi gò bó" → nghe 4 mẫu edge-tts không chọn, bảo dùng giọng **Ran** trong My Voices của tài khoản MiniMax Audio (minimax.io/audio, giọng
  Instant Clone, model `speech-2.8-hd`, 1 credit/ký tự). Lời thuyết minh GIỮ NGUYÊN, chỉ đổi giọng; hình và thứ tự cảnh không đổi.
- **Cách làm** (`scratch/video_huongdan/`): `ran/texts.json` = lời từng cảnh, các câu nối bằng thẻ nghỉ `<#1.5#>`; mỗi CẢNH tạo một lần trên trang Text to Speech (≤5.000 ký tự),
  lấy `audio_url` (CDN `cdn.hailuoai.video`, tải thẳng không cần đăng nhập) từ phản hồi `/v1/api/audio/details`; `ran_split.py <cảnh> <url>` tải về và cắt theo quãng lặng ≥1,1 s
  (`silencedetect`, kiểm số quãng = số câu − 1) thành `ran/<cảnh>_<nn>.mp3`; `build.py --ran` dùng các file đó thay edge-tts, đoạn dựng nằm ở `seg_ran/` (bản edge-tts vẫn còn ở `seg/`).
  Tổng 13 cảnh / 105 câu / ~14.400 ký tự. Bản 3 (edge-tts) giữ ở `out/huong-dan-tkbcherry.v3.mp4`.
- **Bẫy thao tác**: làm trong trình duyệt của Claude (chủ dự án đăng nhập sẵn); Claude in Chrome gõ vào ô soạn thảo của MiniMax là treo tab (3 lần). Xoá ô nhập bằng nút tẩy cạnh bộ
  đếm ký tự rồi mới gõ — Ctrl+A/Delete có lúc không ăn, chữ mới chèn vào giữa chữ cũ (hỏng 1 lượt ~4.900 credit, phải tạo lại Bước 8). Luôn xem bộ đếm ký tự trước khi bấm Generate.
  Tài khoản từ 84.271 còn ~64.000 credit sau cả việc.
- **Kết quả**: video 13'32" (812 s) — giọng Ran đọc nhanh hơn. Mốc: Giới thiệu 0:00, B1 0:24, B2 0:45, B3 1:40, B4 2:17, B5 2:54, B6 3:40, B7 4:07, B8 6:08, B9 8:33, Cherry Agent 9:35,
  Trường hợp đặc biệt 10:48, Tổng kết 13:18. Web: `?v=20261124d`, mốc mới trong `web/huong-dan/index.html` + `web/shared/guide-notice.js`, chữ "14 phút" (cả `web/index.html`).
- **Deploy**: video 28.491.723 byte sha `3b9d7dcc5899c1d7`; 3 file web qua `scratch/huongdan-deploy/run_video_v4.py` (preflight = HEAD), backup `/root/tkb-backups/huongdan-video-v4-20261124/`,
  không restart. Live sha: guide-notice `66fe9e270d214d99`, huong-dan `8af5d99ad4a53ac5`, index `7570e8141c1a1800`. Kiểm live (Playwright 1366 + 390 px): 13 mốc, bấm "Trường hợp đặc biệt"
  → 10:48 và phát, thời lượng 812 s, 0 lỗi JS. **Claude không nghe được âm thanh**: chưa ai nghe trọn bản mới (phát âm "Che-ri chấm e xê", "tê ca bê", tên tiếng Anh; chỗ cắt câu).
- **Linh vật chibi**: chủ dự án muốn chibi Ran Mori (Conan) / Aemeath (Wuthering Waves) bằng meshy.ai — Claude từ chối vì là nhân vật có bản quyền của hãng khác (kể cả "na ná đổi quần áo"),
  đề xuất nhân vật mới theo phong cách anime chibi (cô giáo nhỏ kẹp tóc cherry). CHƯA làm, chờ chủ dự án chốt.

## 2026-11-24 VIDEO HƯỚNG DẪN BẢN 3 (17'17", ĐỦ 12 TRƯỜNG HỢP ĐẶC BIỆT) — ĐÃ DEPLOY

- **Chủ dự án** (sau bản 2 chỉ nói 6/12 trường hợp): "đưa mấy cái đó vào clip chứ" → chương "Trường hợp đặc biệt" nay đi đủ 12 thẻ theo đúng thứ tự trang `/huong-dan`:
  thêm lớp nghỉ buổi/tiết (phím X + Yêu cầu cố định lớp học), môn chỉ học chiều (Giới hạn buổi của môn học), Dạy ghép, tiết cố định (bấm đúp), tiết đôi + giờ ra chơi.
  **Bài học: trang chữ có gì thì video phải có đủ, đừng tự bỏ vì "đã nói ở bước trước".**
- Video 17'17" (1037 s): Cherry Agent 12:22, Trường hợp đặc biệt 13:57 (16 câu), Tổng kết 16:58. `record_c.py` (đã viết lại phần `c_dacbiet`, ảnh Dạy ghép `shots/c_dg.png`),
  bản 2 giữ ở `out/huong-dan-tkbcherry.v2.mp4` + `scenes_c.v2.json`. Giọng đọc đoạn mới CHƯA nghe lại bằng tai.
- Web: `?v=20261124c`, mốc Tổng kết `1018` trong `web/huong-dan/index.html` và `web/shared/guide-notice.js`, chữ "17 phút" (cả `web/index.html`).
- Deploy 24/11: video 33.709.325 byte sha `9d5d0d8253593760` (`install-public-media-nginx.py --apply`, nginx không đổi); 3 file web qua `scratch/huongdan-deploy/run_video_v3.py`
  (preflight = HEAD), backup `/root/tkb-backups/huongdan-video-v3-20261124/`, không restart. Live sha: guide-notice `b75ac77e974cf8a9`, huong-dan `4e98511c836d621c`,
  index `bd82ae7d0106245b`. Kiểm live (Playwright 1366 + 390 px): 13 mốc, bấm Tổng kết → 16:58 và phát, thời lượng 1037 s, 0 lỗi JS; hộp video của module cũng nhảy đúng.

## 2026-11-24 VIDEO HƯỚNG DẪN BẢN 2 (16'02", THÊM 2 CHƯƠNG) + LINK "ĐỌC THÊM" TRONG HỘP VIDEO CỦA APP — ĐÃ DEPLOY

- **Chủ dự án** duyệt danh sách 12 trường hợp ("Danh sách ổn rồi") rồi bảo làm tiếp 2 việc còn ngỏ: link tới 2 mục chữ trong hộp video của app, và đưa
  Cherry Agent + trường hợp đặc biệt vào video.
- **Video bản 2**: 16'02" (bản 1 là 12'41"), thêm 2 chương TRƯỚC Tổng kết — "Cherry Agent" 12:22 (8 câu: công tắc ở đâu, hộp "Cherry Agent cần Cherry.exe",
  3 bước cài, Chrome hỏi, Tắt Agent xếp trên máy chủ, ý nghĩa chấm màu) và "Trường hợp đặc biệt" 13:57 (10 câu: 2 cơ sở, giới hạn buổi dạy, môn tránh tiết,
  giới hạn tiết/ngày, giới hạn số tiết/1 thời điểm, còn tiết Chưa phân, thẻ "Xem thêm"); Tổng kết dời tới 15:44. Các chương 1–9 KHÔNG đổi (dùng lại đoạn đã dựng).
  Nguồn: `scratch/video_huongdan/record_c.py` → `scenes_c.json`; `build.py` chèn `scenes_c.json` trước cảnh `ket` và thêm cách đọc `Cherry.exe`/`Cherry.zip`/`100 MB`/`Run`.
  Bản 1 giữ ở `scratch/video_huongdan/out/huong-dan-tkbcherry.v1.mp4`. Quay không chạy lượt xếp nào và không sửa kho mẫu (chỉ mở bảng ra chụp). Giọng đọc CHƯA nghe lại bằng tai
  (các chữ tiếng Anh "Run anyway", "More info", "Agent" là chỗ dễ đọc sai nhất).
- **Web**: `web/huong-dan/index.html` (13 mốc, `?v=20261124b`, "khoảng 16 phút"), `web/shared/guide-notice.js` (`CHAPTERS` 13 mốc, `VERSION` `20261124b`, thẻ thông báo ghi
  "16 phút…", dòng "Đọc thêm:" dưới video với 2 link `/huong-dan#agent` và `/huong-dan#truong-hop-dac-biet`), `web/index.html` (nút "…9 bước (16 phút)").
- **Deploy 24/11 ~11:55**: video qua `install-public-media-nginx.py --apply` (ghi đè cùng tên, 30.989.369 byte, sha `b2118d1b87ef31b9`, cấu hình nginx không đổi); 3 file web qua
  `scratch/huongdan-deploy/run_video_v2.py` (preflight cả 3 = HEAD), backup `/root/tkb-backups/huongdan-video-v2-20261124/`, không restart. Live sha: guide-notice `94b390254f3a73ed`,
  huong-dan `8c2aad96d6f185b3`, index `4ad2bdb4f5e70db4`.
- **Kiểm live** (Playwright 1366 và 390 px): `/huong-dan` 13 mốc, bấm "Trường hợp đặc biệt" → 13:57 và phát, thời lượng 963 s, không tràn ngang, 0 lỗi JS; nạp module trên
  trang công khai → hộp video phát bản `?v=20261124b`, bấm "Cherry Agent" → 12:22, 2 link Đọc thêm đúng. Hộp video trong app sau đăng nhập chỉ kiểm trên máy chủ thử local.
  Test không chạy lại (chỉ HTML/JS tĩnh của trang công khai và module độc lập).

## 2026-11-24 TRANG /huong-dan THÊM MỤC "CHERRY AGENT" + "MỘT SỐ TRƯỜNG HỢP ĐẶC BIỆT" — ĐÃ DEPLOY

- **Chủ dự án**: "bạn nên ghi rõ chỗ sử dụng cái đặt agent rồi 1 số trường hợp đặc biệt của các trường". Claude hiểu là viết thành CHỮ trên trang Hướng dẫn
  (video giữ nguyên, chưa có đoạn nào về Agent); danh sách trường hợp do Claude chọn từ các tình huống đã gặp khi xếp cho các trường — CHỜ chủ dự án duyệt/bổ sung.
- `web/huong-dan/index.html` (chỉ file này): 2 nút nhảy dưới video (`.hd-jump`), mục `#agent` (4 hộp: công tắc Agent ở đâu + ý nghĩa chấm màu trên nút Cherry; cài
  Cherry.exe 3 bước; khi Chrome hỏi / chặn; tắt Agent để xếp trên máy chủ + ô ⏱ + Dừng) và mục `#truong-hop-dac-biet` (12 thẻ: 2 cơ sở, lớp nghỉ buổi/tiết, môn chỉ
  học chiều, dạy ghép, GV thỉnh giảng/kiêm nhiệm, tiết cố định, tiết đôi + ra chơi, giới hạn tiết/ngày, môn tránh tiết, phòng có hạn, còn tiết Chưa phân, liên hệ).
  Chữ lấy nguyên từ giao diện: hộp cài đặt trong `tkb-rust-bridge.js`, tên luật trong `shared/constraints-meta.js`, nhóm menu trong `tkb-constraints-menu.js` —
  **đổi tên luật / chữ hộp Agent thì sửa cả trang này**. Không nêu tên trường thật. Theo chỉ đạo 31/10 không viết "máy mạnh / máy yếu".
- Deploy 24/11 (runner `scratch/huongdan-deploy/run_doc_sections.py`): preflight remote = HEAD, backup `/root/tkb-backups/huongdan-doc-sections-20261124/`, không restart;
  live sha `a4262eb5ada16b1e`, `/api/health` 200. Kiểm bố cục bằng Playwright trên bản local (1366 và 390 px: không tràn ngang, 0 lỗi JS, nút nhảy tới đúng mục).
  Chưa đối chiếu từng thẻ bằng cách bấm thật trong app (chỉ đối chiếu với mã nguồn); test không chạy lại (chỉ đổi HTML tĩnh).

## 2026-11-24 THÔNG BÁO + NÚT "HƯỚNG DẪN" XEM VIDEO NGAY TRONG APP — ĐÃ DEPLOY

- **Chủ dự án**: "tôi muốn có 1 thông báo khi người dùng vào họ vẫn thấy được video hướng dẫn này trong giao diện app".
- **Module mới `web/shared/guide-notice.js`** (tự chèn CSS, không phụ thuộc file khác; nạp ở `web/app.html` và `web/pages/sapxep.html`):
  - Thẻ thông báo `#tkbGuideNotice` góc dưới phải ("MỚI · Video hướng dẫn xếp TKB", nút "▶ Xem video" / "Để sau" / ×), KHÔNG chặn thao tác.
    Hiện ~1,8 s sau khi vào trang, mỗi trình duyệt một lần (`localStorage TKB_GUIDE_NOTICE_V1`, ghi khi bấm bất kỳ nút nào của thẻ hoặc mở video);
    đang xếp (`__TKB_RUST_SOLVER_RUNNING` / `__TKB_SOLVE_UI_BUSY`) hoặc đang có hộp Cherry Agent / cài Cherry.exe thì chờ. Muốn hiện lại cho mọi người: đổi khoá sang `_V2`.
  - Hộp `#tkbGuideModal` (`window.TKBGuide.open()` / `.close()`, Esc hoặc bấm nền để đóng, đóng thì dừng video): `<video>` + mục lục 11 mốc bấm để nhảy, link
    "Mở ở trang riêng" → `/huong-dan`. Video lấy `/media/huong-dan-xep-tkb.mp4` (nginx); ngoài tkbcherry.com (Cherry Local, Netlify, máy thử) lấy từ `https://tkbcherry.com`.
    `CHAPTERS` + `VERSION` trong file phải sửa cùng `web/huong-dan/index.html` khi thay video.
- **Nút cố định `#btnGuideVideo`**: `app.html` thêm "▶ Hướng dẫn" cạnh "File .cherry" (class `cf-nav-btn`); `sapxep.html` thêm "Hướng dẫn" cạnh nút Home (dùng lại class
  `agent-helper-button` có sẵn CSS), **ẩn dưới 900 px** vì thanh công cụ điện thoại đã kín (nút làm thanh xuống thêm một hàng) — điện thoại vẫn thấy thẻ thông báo và nút ở trang nhập liệu.
- **Deploy 24/11** (Claude, runner `scratch/huongdan-deploy/run_app_notice.py`, khoá SSH qua worktree `claude/ssh-host-key-pin`): 3 file web, backup
  `/root/tkb-backups/huongdan-app-notice-20261124/`, không restart, không đụng DB. Preflight: `sapxep.html` trên VPS = HEAD; `app.html` trên VPS khác HEAD đúng 1 dòng
  (`shared/auth.js?v=20260823…` thay vì `20260904…` — bản 02/09 chưa được đẩy lại sau khi đổi `?v=`; static trả `no-store` nên vô hại), đã tải về diff rồi mới ghi đè.
  Sau deploy sha khớp: `guide-notice.js 858f000d0e3123f7`, `app.html 460701ab0fbb082d`, `sapxep.html 8c4fdd71cd753cb6`; `/api/health` 200.
- **Kiểm**: máy chủ thử local cổng 2399 (`scratch/huongdan-deploy/check_app_notice.py`, Playwright 1366×768 và 390×844 mobile): thẻ hiện ở cả trang nhập liệu và
  Sắp xếp, bấm Xem video → hộp mở, "Bước 8" nhảy 08:00 và phát, Esc đóng + dừng video, F5 không hiện lại thẻ, nút menu mở lại được, không tràn ngang, 0 lỗi JS.
  Trên live chỉ kiểm được phần KHÔNG cần đăng nhập (3 file trả đúng sha; nạp module trên một trang công khai của tkbcherry.com → thẻ hiện, video phát từ `/media/`).
  **CHƯA kiểm bằng tài khoản thật trên live**, chưa thử điện thoại thật.
- **Test** `run_tests.py`: vẫn đúng 7 [MOI HONG] như mục dưới (6 bộ planner do `phanmon.js` CRLF + `test_engine_v3_cpsat_lns` trượt ngưỡng thời gian), không thêm mục nào.

## 2026-11-24 THCS Hồ Văn Long (Chính) TKB 7 — LẦN 4: nhóm ghép theo THỐNG KÊ-L2 + PCCM 23/11, khung chiều mới, tiết ghép cuối buổi — ĐÃ GHI vào kho

Chủ dự án thêm 2 file vào `phancong/hovanlongchinh/moi3` (`THỐNG KÊ...-L2.xlsx` có cột "XẾP LỚP" ghi rõ lớp nào ghép lớp nào;
`21.11-...PHAN CONG...xlsx` bản 23/11 23:59 đổi GV TATC/TABN, Tin QT, STEM) + dặn trong chat (24/11):
**sáng học full; chiều T2–T4 tới tiết 4, T5–T6 tới tiết 3; lớp chỉ 29 tiết được nghỉ 1 buổi; tiết GHÉP nằm cuối buổi chiều, trước đó
phải có tiết chính khoá (ai không học thì về); các lớp cùng khối, số tiết gần nhau thì ra về giống nhau.**

- Nhóm (xem `scratch/hvl7/build10.py`): K6 nguyên lớp; TATC/TABN ghép 7/3+7/4 (TA.Hương), 8/1+8/8 (TA.My), 9/1–9/5+9/9 (TA.Nghi),
  9/6+9/7 (TA.Vũ2), 9/10+9/11 (TA.Vũ1); **8/4 tách đôi** (14 HS học với 8/6 – cô Vương, 5 HS với 8/7 – cô Mỹ) → một dòng Dạy ghép
  3 lớp 2 GV `TATC-8/4+8/6+8/7` (2 nhóm bắt buộc cùng giờ, nếu khác giờ lớp 8/4 cần 41 ô > 38). Tin QT ghép 8/7+8/8. STEM ghép
  7/1+7/2+7/3, 7/4+7/5+7/8, 8/2+8/4, 8/1+8/6+8/7+8/8; **K9 không còn STEM** (bảng STEM không phân GV cho K9). 6/7 TATC file không ghi GV →
  giữ TA.Vương. GV TATC khác: 7/1 TA.Quỳnh, 7/5 + 7/6 TA.Hảo, 7/2 + 7/7 TA.Mỹ, 7/8 TA.Ni, 8/2 TA.Nhân.
- Khung: `fixedOff.class` mở `thu4|chieu|3`, đóng `thu5|chieu|3` + `thu6|chieu|3` (38 ô/lớp). Gốc = kho sống 23/11 ~23:42 (chủ dự án
  vừa thêm ô nghỉ tiết 3–4 chiều cho SĐ.Thy, TA.Quỳnh, TN.Thơ, TO.Thu, MT.Diễm chiều T5…): giữ nguyên, trừ **TA.Quỳnh `thu4|chieu|2`
  phải gỡ** (cô nhận TATC/TABN 7/1 nhưng bị đánh dấu nghỉ hết ô cuối buổi → không còn chỗ; `softfo10.json`).
- Bộ xếp `h10_lns.py` (sinh từ `mk_h10.py` trên h9): sáng full (`MORN_ALLOW`=0), `OFF_ALLOW` (lớp ≤29 tiết CK và tiết chiều ≤15 được
  nghỉ 1 chiều → cả K9), tiết ghép cấm buổi sáng và cấm buổi "trọn liên kết" (`joint_place`), `dismiss()` + `W_DIS` (cùng khối cùng số
  tiết → độ dài buổi chiều từng ngày bằng nhau), chiều 3 tiết (T5/T6) cho 1 tiết CK rồi LK (`W_ONE`, phạt nhẹ). `h10_finalize.py`.
  Bài học tốc độ: lượt toàn trường có đủ mục tiêu mềm KHÔNG gỡ nổi vài tiết cuối; `REPAIR=1` + `FORCE` cả khối (8 lớp, 45–150 s) gỡ
  ngay, sau đó chạy lượt thường 4–7′ để gọn lại lịch GV.
- Kết quả đã ghi (`final13.json` = `live_f13.json`, `_updatedAt` 1795457558202): 1249 tiết-lớp đủ, sáng lớp nào cũng 4 tiết, 0 trùng GV,
  RB Node 1 thông báo (THQT 8/4 chưa thành tiết đôi). K9: 10 lớp có LK nghỉ chiều T4, 9/8 + 9/12 nghỉ chiều T6. GV 446 buổi / 21 buổi
  1 tiết / 42 trống 1 / 0 trống 2 (buổi 1 tiết tăng vì GV liên kết dạy tiết ghép cuối buổi). Ra về lệch khối: 5 lớp (6/5, 6/7, 7/1, 7/4,
  8/4). 9 buổi chiều T5/T6 chỉ 1 tiết CK trước LK. Excel: `moi3/TKB LIEN KET - TKB7 lan 4 (24-11-2026).xlsx` (`export10.py`).
- **24/11 sáng — chủ dự án bấm "Chạy tiếp" (gỡ lệch giờ ra về) → ĐÃ GHI `final14.json` = `live_f14.json` (`_updatedAt` 1795491871403).**
  Gỡ thêm được **6/5** (còn lệch 4 lớp: 6/7, 7/1, 7/4, 8/4); RB Node vẫn 1 (THQT 8/4 chưa đôi); GV 444 buổi / 18 buổi 1 tiết / 41 trống 1 /
  0 trống 2 (tốt hơn bản `final13`). 242 ô ở 29 lớp đổi so với `final13` (do lượt gọn buổi GV). `apply.py` EXPECT = `live_f14.json`.
  Đã CHỨNG MINH (CP-SAT OPTIMAL, mở cả khối, các khối khác giữ nguyên): K6 muốn 6/7 theo mẫu (4,4,4,2,3) thì TATC + TABN 6/7 phải chung
  chiều T2 (trái luật nhóm "Anh/TATC/TABN không cùng buổi"); K8 ép 8/4 theo mẫu thì dư 1 tiết THQT 8/4; riêng K8 không tạo được tiết đôi
  THQT 8/4. K7: 7/1 kẹt CN.Dung (19 tiết/19 ô) + ô cuối buổi của TA.Quỳnh; 7/4 kẹt TQT.Dũng. Toàn trường ép cứng (240 s) và K6+K8 (200 s)
  không hội tụ (còn 2–4 tiết chưa xếp). Muốn gỡ tiếp phải NỚI luật (chưa hỏi/chưa được duyệt): cho 6/7 học TATC + TABN cùng chiều, hoặc
  bớt ô nghỉ cuối buổi của GV liên kết.
  Công cụ thêm vào `h10_lns.py`: `HARD_DIS=6,7,8` (ép cứng cả khối ra về cùng giờ khi cả khối nằm trong vùng), `PAT="6/5:4,4,4,2,3"` (ép độ
  dài buổi chiều của 1 lớp), `NEIGH_T=1` (vùng = lớp chung GV với lớp bị ép); sửa lỗi `REPAIR` (mục tiêu "gần lưới cũ" trước đây thêm SAU
  `Minimize` nên không có tác dụng). Bài học: (1) gỡ 1 lớp = `PAT` + vùng NHỎ (K=3, 15 s, nhiều vòng) — vùng 14–18 lớp không hội tụ trong
  60–90 s; (2) chạy `K=1` trước để biết tiết nào/GV nào kẹt rồi mới chọn vùng; (3) lượt gọn buổi sau đó phải để `W_DIS` < `W_RULE`
  (4500 < 5000): đặt 20000 thì bộ xếp đổi 1 ô trống buổi sáng lấy 1 điểm ra về (trái luật "sáng full").
  Hỏi "cho 6/7 học TATC + TABN chung một buổi chiều để khối 6 ra về đều không?" → chủ dự án 24/11: **"Giữ vậy"** — KHÔNG nới luật nhóm
  Anh/TATC/TABN; chấp nhận 4 lớp ra về lệch + THQT 8/4 chưa đôi. `final14` là bản dùng.
- **24/11 trưa — chủ dự án: "dạy 1 tiết/buổi còn nhiều quá xử lý giúp được không" → ĐÃ GHI `final15.json` = `live_f15.json`
  (`_updatedAt` 1795496512526, `apply.py` EXPECT = `live_f15.json`).** GV 441 buổi / **13 buổi 1 tiết** (trước 18) / 39 trống 1 / 0 trống 2;
  **RB Node 0** (THQT 8/4 đã thành tiết đôi); 389 ô ở 33 lớp đổi so với `final14`. Đổi lại: ra về lệch khối 5 lớp thay vì 4
  (6/7, 7/1, 7/4 như cũ; 8/4 hết lệch, 8/1 + 8/8 lệch mới: (4,4,4,3,2) và (4,4,3,3,3) so với khối 8 (4,4,4,2,3)); 9 buổi chiều T5/T6 1 tiết CK.
  13 buổi còn lại: ST.3 ×4, ST.Khải ×4 (mỗi người 4 nhóm × 1 tiết, tiết ghép phải cuối buổi chiều + cả khối ra về cùng giờ → mỗi chiều chỉ
  1 ô; ép cứng `NOSING` thì ST.3 dư 1 tiết, ST.Khải mất 1 tiết đôi + lệch ra về +3 lớp — chưa chứng minh OPTIMAL), TA.Hương, TA.Hảo
  (tiết TATC lẻ cuối buổi; gỡ thì lệch ra về), MT.Vĩ, SĐ.Linh, TN.Thái (chưa thử hết).
  Công cụ thêm: `NOSING="GV,..."` (ép cứng GV không có buổi 1 tiết), `FORCE_T="GV1;GV2"` (vùng = mọi lớp của GV), `nosing_drv.py`
  (đi từng GV: REPAIR + NOSING + FORCE_T, chỉ nhận khi không thêm vi phạm). Bài học: REPAIR bỏ mục tiêu buổi 1 tiết nên gỡ người này đẩy
  sang người khác (18 → 30 tạm thời) — phải chạy lượt thường sau đó (`W_SG=2400 W_DIS=4900 W_ONE=1500`, K=4 SUB=10 nhanh hơn K=6 SUB=20);
  lượt nhắm `FORCE_T` 7 GV ở chế độ thường (không REPAIR) hiệu quả nhất: 16 → 13 và tự gỡ luôn tiết đôi THQT 8/4.
- **24/11 ~12:45 — chủ dự án bấm "Thử nới cho STEM" (cho vài lớp ra về lệch để gom buổi GV STEM) → ĐÃ GHI `final17.json` = `live_f17.json`
  (`_updatedAt` 1795499001641, `apply.py` EXPECT = `live_f17.json`).** GV **434 buổi / 3 buổi 1 tiết** (SĐ.Linh chiều T5 t1 7/8, TA.Hảo chiều
  T3 t4 TATC 7/6, VA.Loan chiều T5 t1 6/3) / 44 trống 1 / 0 trống 2; RB Node 0; 0 trùng GV; ST.3 dạy chiều T4 + T5, ST.Khải chiều T5 + T6
  (mỗi người 2 buổi × 2 tiết). Ra về lệch khối **4 lớp** (6/7, 7/1, 7/7, 8/3) — KHÔNG tăng; mẫu K7 + K8 đổi thành (4,4,4,3,2). Giá phải
  trả: 11 buổi chiều T5/T6 chỉ 1 tiết CK trước LK (trước 9). 407 ô đổi so với `final15`.
  **ĐÍNH CHÍNH**: kết luận "8 buổi 1 tiết của GV STEM kẹt luật" ở mục trên là SAI — các lượt thử 130–150 s chưa hội tụ. `REPAIR=1 NOSING=<GV>
  FORCE_T=<GV> W_DIS=500 W_ONE=500`, SUB **240 s**, 10 luồng → cả hai GV đều ra lời giải 0 vi phạm, dis không đổi (ST.Khải OPTIMAL).
  Hai lượt chạy song song từ cùng một lưới (K7 / K8 rời nhau) rồi GHÉP theo lớp (`s_merge.json`, 1 trùng GV → lượt thường tự gỡ), sau đó
  lượt thường `NOSING="ST.3,ST.Khải,ST.Duy"` K=4 SUB=10 300 s (19 → 6) + 2 lượt `FORCE_T` nhắm GV còn buổi 1 tiết (6 → 5 → 3).
  Bài học: đừng kết luận "bất khả" từ lượt FEASIBLE ngắn — chỉ nói thế khi CP-SAT trả OPTIMAL; vùng cả khối 8 lớp cần ~4 phút.
- **24/11 chiều — LUẬT MỚI của chủ dự án: "Tin quốc tế là buổi chiều nhé" + "Tiếng Anh tăng cường cũng xuống chiều luôn"** (hỏi tiếp sau câu
  "vẫn còn 3 tiết lẻ có cách nào xử lý triệt để không"). → `base16.json` = `base15` + `subject.THQT/TATC.byClass[*].sessionAllowed.allowMorning
  = false` (cả 4 môn LK giờ cấm buổi sáng; 10 buổi sáng "trọn liên kết" TATC+THQT của `final17` không còn hợp lệ).
  **BẢN XEM THỬ đã ghi `prev19.json` = `live_p19.json` (`_updatedAt` 1795505274187, `apply.py` EXPECT = `live_p19.json`) — CHƯA PHẢI BẢN
  CUỐI:** 1249 tiết đủ, sáng lớp nào cũng 4 tiết chính khoá, 0 tiết LK buổi sáng, 0 trùng GV; **RB Node 5 thông báo = 2 lỗi** (THQT 8/5
  chưa đôi; TN.Quang 4 tiết chiều T4, `maxPeriods` = 3); GV 424 buổi / **16 buổi 1 tiết** / 45 trống 1 / 0 trống 2; **ra về lệch 9 lớp**
  (6/1, 6/3, 6/4, 6/6, 6/7, 7/1, 7/2, 7/6, 8/3); 12 chiều T5/T6 chỉ 1 tiết CK. Bản tốt trước khi đổi luật: `final17.json`/`live_f17.json`
  (3 buổi 1 tiết, lệch 4 lớp, RB 0) — giữ để quay về nếu chủ dự án đổi ý.
  Vì sao khó: (1) mỗi lớp K6/K7 có 8 tiết LK phải nằm hết cuối các buổi chiều (9 tiết CK chiều) — gần như không còn tự do; TQT.Dũng
  16 tiết/18 ô chiều (8 tiết đôi trên đúng 8 chỗ đặt được); (2) **sáng T3**: 27 GV chính khoá nghỉ cả buổi, số còn lại dạy tối đa 142 tiết
  cho 140 ô lớp (dư 2) — `morn_bound.py BASE` chứng minh 700/700 ô sáng lấp được (nới lỏng), và cuối cùng lấp được thật bằng `FORCE`
  quanh lớp bị trống + lớp của GV còn rảnh sáng T3 (lỗ trống cứ dời 8/5 → 9/1 → hết).
  Đã chứng minh OPTIMAL: riêng K8 (khối khác giữ nguyên) không tạo được tiết đôi THQT 8/5; riêng 7/3 + 7/6 không gỡ được TN.Quang
  (chỉ dạy chiều T3/T4/T6, ≤3 tiết/buổi, 8 tiết KHTN). K7 cả khối 200 s + vùng liên khối `NEIGH_T` 290 s: chưa gỡ, CHƯA chứng minh.
  Trình tự đã chạy: REPAIR 23 lớp K6–8 480 s (hết `morning_forbidden`, còn 11 tiết thiếu) → REPAIR LNS K=8–14 (11 → 0 thiếu) → FORCE
  sáng T3 → lượt thường K=4 SUB=10 (51 → 19 buổi 1 tiết) → +2 lượt (16). Việc còn lại: 2 lỗi luật, `NOSING` cho ST.3/ST.Khải/ST.Duy
  (đang lại có buổi 1 tiết), kéo `dis` 15 xuống.
- **24/11 tối — chủ dự án: "Giữ luật, chạy tiếp" → BẢN XEM THỬ MỚI `prev20.json` = `live_p20.json` (`_updatedAt` 1795507580856, `apply.py`
  EXPECT = `live_p20.json`):** GV 423 buổi / **10 buổi 1 tiết** (ST.3 ×2, ST.Khải ×2, ST.Duy, TA.Ni, TA.Trang, TO.Hoàng, TO.Thảo1,
  VA.Trang) / 41 trống 1 / 0 trống 2; **ra về lệch 8 lớp** (6/1, 6/2, 6/3, 6/7, 7/1, 7/6, 7/7, 8/3); 10 chiều T5/T6 chỉ 1 tiết CK;
  **vẫn 2 lỗi RB** (THQT 8/5 chưa đôi; TN.Quang 4 tiết chiều T4). Đủ tiết, sáng full CK, 0 LK buổi sáng, 0 trùng GV.
  Đã thử thêm mà KHÔNG gỡ được 2 lỗi (đều FEASIBLE, không chứng minh): REPAIR cả K7 320 s; REPAIR K8 + 9/1, 9/3, 9/4, 9/5, 9/6 320 s.
  Ép `NOSING` GV STEM theo khối dưới luật mới: ST.Khải được nhưng `dis` +2 (OPTIMAL); ST.3 → vỡ luật nhóm TATC + two_sess; ST.Duy → mất
  2 tiết đôi (2 cái sau FEASIBLE 250 s). Lượt thường `W_SG=3500 W_DIS=3000`: 16 → 10 buổi 1 tiết rồi đứng yên (2 lượt 10′ không giảm) —
  LNS đã chạm ngưỡng. Hướng còn lại cần chủ dự án quyết: chấp nhận 2 lỗi (cho TN.Quang 4 tiết chiều T4, THQT 8/5 2 tiết rời) hay nới
  ô nghỉ/giới hạn GV.
- **24/11 ~16:25 — chủ dự án: "coi lại file pccm mới rồi chỉnh lại các phân công liên kết rồi chạy lại" → BẢN XEM THỬ `prev21.json` =
  `live_p21.json` (`_updatedAt` 1795512315684, `apply.py` EXPECT = `live_p21.json`).** File `moi3/23.11-…-GỬI ÂN.xlsx` được sửa 16:00
  24/11 (bản sao `scratch/hvl7/pccm2411.xlsx`), thêm sheet `Sheet1` "MÔN LIÊN KẾT" ghi rõ lớp riêng/lớp ghép + GV; trường đã xoá 2 file
  THỐNG KÊ và file Excel xuất cũ khỏi `moi3`. So từng dòng với kho: **chỉ khác 1 chỗ — nhóm STEM 7/4+7/5+7/8 do STEM4 dạy** (kho để
  ST.3). `build11.py IN OUT`: thêm GV `ST.4` (GV094, "STEM 4"), `DG929.gv = ['ST.4']` + 3 khoá `pccmMatrix` → `base17.json` (luật) và
  `g0.json` (lưới f4). Các chỗ file tự mâu thuẫn, GIỮ như kho và đã báo chủ dự án: Sheet1 khối 6 ghi "6/1…6/5, 6/7" (thiếu 6/6) nhưng
  sheet PCCM ghi cô Vương dạy 6/6 và Tin QT/STEM "6/1->6/7" (thống kê L2: 6/6 và 6/7 đều 38 HS, giữ nguyên lớp) → cả 6/6 lẫn 6/7 có
  LK, 6/7 vẫn cô Vương; Sheet1 khối 9 bỏ trống cột TABN nhưng PCCM ghi "TATC,TABN" + Số tiết CT TABN K9 = 2 → giữ TABN K9; nhóm
  "8/4+8/7 (Mỹ)" và "8/6+8/4 (Vương)" vẫn là 1 dòng ghép 3 lớp 2 GV cùng giờ (8/4 tách đôi). Chính khoá: danh sách lớp từng GV khớp
  (cột tổng của file lệch ở SĐ.Tràng 17/20, TO.Hưởng 19/18 — file cộng sai, không sửa). Kho sống trước khi ghi chỉ khác bản p20 ở chỗ
  app tự bỏ 11 khoá `pccmTietMatrix` `<lớp>|STEM` = '1' (bằng tiết chuẩn) — không phải chủ dự án sửa.
  Chạy lại: K7 mở cả khối 300 s (lượt thường; REPAIR cùng lúc đổi `t_max_per` lấy lỗi khác → bỏ) → `FORCE_T` GV có buổi 1 tiết 240 s
  = `h8.json`. Kết quả ghi: GV 422 buổi / **8 buổi 1 tiết** (ST.3, ST.4 — chỉ 1 tiết/tuần nên luôn là buổi 1 tiết, ST.Duy, TA.Ni,
  TA.Trang, TN.Giang, TO.Hoàng, TO.Thảo1) / 38 trống 1 / 0 trống 2; **ra về lệch 9 lớp** (6/1, 6/2, 6/3, 6/7, 7/1, 7/6, 7/7, 8/3, 8/5);
  **vẫn 2 lỗi RB cũ** (THQT 8/5, TN.Quang chiều T4). Lượt `W_DIS=4500` sau đó (`h9.json`, KHÔNG ghi) chỉ đổi ngược: 10 buổi 1 tiết /
  8 lớp lệch — hai chỉ số đang đánh đổi nhau. Excel: `phancong/hovanlongchinh/moi3/TKB LIEN KET - TKB7 lan 5 (24-11-2026).xlsx`.
- **24/11 ~16:45 — chủ dự án trả lời: "thiếu 6/6 và STEM3 dạy luôn lớp ghép 7/4 7/5 7/8" → ĐÃ BỎ `ST.4`, kho = `prev22.json` =
  `live_p22.json` (`_updatedAt` 1795513312351, `apply.py` EXPECT = `live_p22.json`).** Tức Sheet1 ghi thiếu 6/6 (6/6 vẫn học đủ 4 môn
  LK) và ô "STEM4" trong file là sai: ST.3 dạy cả 2 nhóm ghép K7. Luật quay về `base16.json` (phân công = y bản p20; `base17.json`,
  `build11.py`, `prev21` chỉ còn là lịch sử). Lưới: `h8.json` chấm lại theo base16 (0 trùng GV) + 1 lượt `FORCE_T` 240 s = `j1.json`.
  Kết quả ghi: GV 421 buổi / **8 buổi 1 tiết** (ST.3 ×2: chiều T4 t4 nhóm 7/1+7/2+7/3, chiều T5 t2 nhóm 7/4+7/5+7/8; ST.Duy, TA.Ni,
  TA.Trang, TN.Giang, TO.Hoàng, TO.Thảo1) / 37 trống 1 / 0 trống 2; ra về lệch 9 lớp (như p21); **vẫn 2 lỗi RB** (THQT 8/5 chưa đôi,
  TN.Quang 4 tiết chiều T4). Excel "lan 5" đã xuất lại từ `live_p22.json`. Bài học: file mới khác kho đúng 1 ô lạ (GV chưa từng có)
  thì hỏi trước rồi mới thêm GV.
- **24/11 ~16:55 — chủ dự án: "Chấp nhận, chốt bản" → `prev22.json` = `live_p22.json` LÀ BẢN DÙNG (không còn là xem thử).** Hai chỗ lệch
  luật được chấp nhận: THQT 8/5 hai tiết rời (chiều T2 + T5) và TN.Quang 4 tiết chiều T4 (giới hạn 3) — bảng RB trên web sẽ vẫn báo
  5 dòng cho 2 chỗ này, KHÔNG phải lỗi mới. Đừng chạy gỡ lại 2 chỗ này, số buổi 1 tiết (8) hay ra về lệch (9 lớp) nếu không được yêu cầu.
- **24/11 ~17:00–18:10 — chủ dự án: "có cách nào hạn chế dạy 1 tiết/buổi không? tôi thấy có thể ép được" → THỬ ÉP ~1 GIỜ, KHÔNG GỠ ĐƯỢC BUỔI
  NÀO, KHO GIỮ NGUYÊN `live_p22.json`.** Công cụ mới `scratch/hvl7/`: `okgv.py BASE GRID [gv,…]` (in mọi GV đang KHÔNG có buổi 1 tiết —
  đưa vào `NOSING` để cấm sinh buổi 1 tiết mới), `ns2.py BASE START OUT [TRIES] [SUB] [DIS_SLACK] [K]` (env `ONLY=gv,…`; gỡ từng buổi
  1 tiết: lượt thường + `NOSING` = GV ổn + GV đích, vùng = `FORCE_T` mọi lớp của GV đích + K lớp chung GV; chỉ nhận khi `unpl=0`, không
  thêm vi phạm, buổi 1 tiết giảm, `dis` ≤ mốc + slack). Kết quả:
  (1) TA.Trang (TATC 6/5 chiều T3 t4): OPTIMAL ×4 — phải phạm `same_session` (TATC cùng buổi Anh/TABN) mới bỏ được ⇒ bất khả nếu giữ luật
  nhóm; (2) TN.Giang (KHTN 8/1 chiều T6 t1): OPTIMAL ×5 — phải trống tiết sáng/rơi tiết; (3) TA.Ni (TATC 7/8 chiều T5 t3): OPTIMAL 120 s
  trong vùng lớp của cô + 2 — mất 1 tiết đôi + trống 1 tiết sáng; (4) TO.Hoàng, TO.Thảo1, ST.3 ×2, ST.Duy: mọi lượt FEASIBLE còn rơi
  tiết/vi phạm (40–120 s vùng GV; 280–290 s cả K6, cả K7, K6+K7) — CHƯA chứng minh. **Bẫy:** `NOSING` cứng + tiết chưa xếp chỉ là phạt mềm
  ⇒ bộ xếp "gỡ" buổi 1 tiết bằng cách bỏ rơi chính tiết đó (`unpl=1`, vẫn in OPTIMAL và `viol` sạch) — phải kiểm `unpl` trước khi tin
  (em đã báo nhầm ST.Duy/TA.Ni "gỡ được, chỉ lệch ra về" rồi đính chính). REPAIR + NOSING một GV thì đẩy tiết lẻ sang GV khác (8 → 10).
  Hỏi "cho TATC học cùng buổi với TABN ở các lớp còn tiết lẻ để ép tiếp?" → chủ dự án 24/11: **"Không, giữ bản chốt"** — KHÔNG nới luật
  nhóm Anh/TATC/TABN, `live_p22.json` vẫn là bản dùng với 8 buổi 1 tiết; đừng tự chạy ép lại.
- **24/11 ~18:20–20:10 — chủ dự án gửi ảnh TA.Trang/TN.Giang "sao không kéo tiết Anh ở trên xuống", rồi LUẬT MỚI: "chiều thứ 5 và 6 không
  nhất thiết nghỉ giống nhau, chiều thứ 5 và 6 tối đa 3 tiết" → KHO = `prev23.json` = `live_p23.json` (`_updatedAt` 1795519214267,
  `apply.py` EXPECT = `live_p23.json`): 7 buổi 1 tiết.** `h10_lns.py`/`h10_finalize.py` nhận env **`DIS_DAYS=3`** (ra về giống nhau chỉ
  tính T2–T4; mặc định 5 = như cũ) — từ nay chạy trường này luôn đặt `DIS_DAYS=3`. Theo luật mới còn lệch T2–T4: 6 lớp (6/1, 6/2, 6/3,
  6/7, 7/7, 8/5). Kết quả: mở trọn K7 lượt thường `W_SG=4900 NOSING=<mọi GV đang ổn>` 280 s gỡ được TA.Ni (8 → 7) = `u7.json`; GV 420
  buổi / 38 trống 1 / 0 trống 2; vẫn 2 lỗi RB đã chấp nhận. **Còn 7:** ST.3 ×2 (chiều T4 t4 nhóm 7/1+7/2+7/3; chiều T5 t2 nhóm
  7/4+7/5+7/8), ST.Duy (6/7 chiều T2 t3), TA.Trang (TATC 6/5 chiều T3 t4), TN.Giang (KHTN 8/1 chiều T6 t1), TO.Hoàng (HĐTN-HN 3 7/4
  chiều T5 t1), TO.Thảo1 (Toán 7/8 chiều T5 t1).
  Công cụ thêm: `swap_ls.py BASE START OUT` (thử MỌI nước đổi 2 ô cùng lớp có dính GV còn tiết lẻ, chấm bằng `score_of` của h10_lns —
  2.772 nước, 0 nước sạch; ~0,12 s/nước), `swap_why.py BASE GRID GV` (in từng nước "kéo tiết khác của GV về sát tiết lẻ" và lý do bị chặn),
  `rp.py BASE START OUT SUB "GV,..|lớp,..;…"` (chuỗi REPAIR + NOSING theo khối, chỉ nhận bản sạch).
  Vì sao còn lẻ: (a) mỗi lớp K7–K8 có 1 buổi chiều T5/T6 chỉ 1 tiết CK trước tiết LK/nhóm ghép — ai dạy tiết đó cũng lẻ trừ khi có tiết
  lớp khác ngay sau; (b) TA.Trang: muốn kéo Anh 7/6, 7/7 xuống chiều T3 t3 thì vướng tiết đôi TABN 7/6 / THQT 7/7 (LK cuối buổi), Anh 6/5
  thì phạm "Anh–TATC không cùng buổi"; nước gần nhất là HĐTN-HN 3 6/5 xuống chiều T3 t3 (vướng TN.Hằng1 dạy 6/4 sáng T3 t4 + KHTN 2 buổi/
  ngày); (c) TN.Giang: đổi với N Văn 8/1 sáng T6 t2 thì sạch luật nhưng tiết lẻ sang VA.Trang; mở 8/1+8/6+8/7+8/8+9/9 = INFEASIBLE.
  Đã thử mà KHÔNG ra bản sạch (FEASIBLE còn vi phạm, chưa chứng minh): K6/K7/K8 trọn khối lượt thường 230–280 s × 20 luồng; `rp.py`
  230 s mỗi ca (Giang + K8: thừa 1 `two_sess` + 1 `block_miss`; Trang + 6/5 + K7: phải `same_session`; Hoàng/Thảo1 + K7 + 4 lớp K6;
  ST.3 + K7). Excel "lan 5" xuất lại từ `live_p23.json`.
- **24/11 ~20:15–21:10 — chủ dự án: "Chạy lượt dài" + "bạn xử lý và cố định các môn liên kết giúp tôi" → KHO = `prev25.json` =
  `live_p25.json` (`_updatedAt` 1795524402111, `apply.py` EXPECT = `live_p25.json`): 6 buổi 1 tiết, 226 ô LK ĐÃ CỐ ĐỊNH.**
  Lượt dài (`rp.py`, env `RP_WORKERS`, `RP_TMP` để chạy 2 ca song song trên 2 khối rời nhau; `merge_cls.py` ghép theo lớp):
  chặng 1 880 s × 10 luồng — **TN.Giang + K8 + 9/9: OPTIMAL sạch → NHẬN (7 → 6)** = `la.json` (các lượt 230 s trước đó chỉ FEASIBLE còn
  vi phạm ⇒ ca "sát" cần ~15′, không phải 4′); ST.3 + K7: FEASIBLE rơi 2 tiết → bỏ. Chặng 2 440 s × 10 luồng mỗi ca: TO.Hoàng + K7,
  TO.Thảo1 + K7, ST.Duy + K6, TA.Trang + K6 — đều FEASIBLE còn vi phạm → bỏ (chưa chứng minh). REPAIR không tối ưu tiết trống: trống 1
  tiết 38 → 42; lượt dọn `NOSING=<GV ổn>` 240 s không giảm được (0 nhận) — và lượt thường nhận cả nước ĐỒNG điểm nên `OUT` có thể khác
  `START` dù "accepted=0": đừng ghi `OUT` đó lên kho. `pin_lk.py IN OUT`: mọi ô TATC/TABN/THQT/STEM (kể cả dòng ghép, từng lớp) →
  `{fixed: true, mon}`; 78 ô cố định cũ (HĐTN-HN sáng T2…) giữ nguyên; tổng 304 ô cố định. Sau khi cố định: RB Node vẫn đúng 5 dòng (2 chỗ
  đã chấp nhận), 0 trùng GV, đủ 1249 tiết, lưới không đổi so với `prev24`. CHƯA mở trang Sắp xếp để nhìn (mở trang có thể tự lưu đè kho).
  **Hệ quả cần nhớ:** LK đã cố định ⇒ THQT 8/5 (2 tiết rời) và mọi tiết lẻ dính ô LK (ST.3 ×2, ST.Duy, TA.Trang) không gỡ được nữa nếu
  không bỏ cố định trước; các lượt `h10_lns` sau phải dùng kho này làm BASE (S.fixed đọc từ lưới) hoặc bỏ cờ `fixed` của LK khi cần dời.
  Còn 6: ST.3 ×2, ST.Duy, TA.Trang, TO.Hoàng, TO.Thảo1. GV 419 buổi / 42 trống 1 / 0 trống 2; ra về T2–T4 lệch 6 lớp.

## 2026-11-24 TRANG /huong-dan + VIDEO HƯỚNG DẪN 9 BƯỚC TRÊN tkbcherry.com — ĐÃ DEPLOY

- **Chủ dự án**: "dựa vào các TKB đã xếp tạo video hướng dẫn thật chi tiết… ví dụ Chi Lăng", rồi "up lên trang chủ hoặc chỗ nào gọi là hướng dẫn cho thầy cô xem".
- **Video** 12'41", 1920×1080, giọng đọc `vi-VN-HoaiMyNeural` + phụ đề, quay từ app thật chạy trên máy (Chi Lăng TKB 2, tên GV/trung tâm giả, trường hiện là
  "THCS Mẫu"; bỏ 8 ô nghỉ của một GV Tin để nút Cherry xếp đủ 1339/1339). Dựng tự động trong `scratch/video_huongdan/` (gitignored: Playwright chụp + edge-tts +
  ffmpeg; sửa lời trong `scenes_*.json` rồi `build.py` chỉ dựng lại đoạn đổi). Giọng đọc CHƯA được nghe lại bằng tai.
- **Trang mới `web/huong-dan/index.html`** (`/huong-dan`): dùng `about/about.css` + `<style>` riêng (`hd-*`), trình phát `<video>` + mục lục 11 mốc bấm để nhảy
  (`data-t` giây, tô mốc đang phát), tóm tắt 4 việc, lời mời đăng nhập. Ảnh bìa `web/assets/huong-dan/poster.jpg`. Mốc thời gian chép từ
  `scratch/video_huongdan/out/muc-luc.txt` — dựng lại video làm lệch mốc thì sửa `data-t` + `<time>`.
- **Trang chủ `web/index.html`**: menu thêm "Hướng dẫn"; nút "Xem video hướng dẫn" ở hero (menu ẩn dưới 860 px nên điện thoại cần nút này), nút dưới 4 bước
  "Cách bắt đầu", link chân trang. `web/sitemap.xml` thêm `/huong-dan`.
- **Video do NGINX phục vụ, không nằm trong git**: Rust `is_public_static_file` không nhận `.mp4` và không có HTTP Range (iPhone không phát/tua được). Công cụ mới
  `tools/vps-deploy/install-public-media-nginx.py [--apply] [file.mp4…]` (mẫu theo `install-public-seo-nginx.py`): tải file vào
  `/var/www/tkbcherry-public/media/`, chèn khối `TKB_PUBLIC_MEDIA_BEGIN/END` (`location ^~ /media/`, chỉ type mp4, cache 1 ngày) trước `location /`, sao lưu,
  `nginx -t`, reload. File đang chạy: `/media/huong-dan-xep-tkb.mp4` (23,2 MB, faststart, âm thanh mono 80k; nguồn `scratch/huongdan-deploy/`). Thay video = chạy
  lại công cụ với file cùng tên, rồi đổi `?v=` trong trang (cache 1 ngày).
- **Deploy 24/11 ~00:50** (Claude chạy, khoá SSH qua `connect_vps` của worktree `claude/ssh-host-key-pin` vì nhánh này chưa có; runner `scratch/huongdan-deploy/
  nginx_media.py` + `run.py`): nginx backup `/root/tkb-backups/nginx-public-media-20261124-005017/`; web backup `/root/tkb-backups/huongdan-20261124/`
  (index.html + sitemap cũ), không restart. Preflight: index/sitemap trên VPS = HEAD. Sau deploy sha khớp (index `fd51ab0799a8fdde`, huong-dan `790174baecf7cc56`).
  Gỡ: `install-public-media-nginx.py --remove --apply` + trả `web/index.html`, `web/sitemap.xml` từ backup, xoá `web/huong-dan/`.
- **Kiểm live** (Playwright Chromium 1366×768 và 390×844): từ trang chủ bấm link → `/huong-dan`, không tràn ngang, 0 lỗi JS, bấm "Bước 8" video nhảy tới 08:00 và
  phát; `/media/…mp4` trả 206 + `Content-Range`; `/media/` 404; thẻ đăng nhập trang chủ đổi tab bình thường; `/api/health` 200. CHƯA thử trên iPhone/Android thật.
- **Test** `run_tests.py`: 7 [MOI HONG] không do việc này — 6 bộ planner vì `web/pages/phanmon.js` ở cây chính là CRLF (đã ghi 02/11), và
  `py-solver/test_engine_v3_cpsat_lns` trượt ngưỡng thời gian (3,08 s > 2,0 s, chạy riêng vẫn vậy trên máy này). Thay đổi chỉ gồm HTML, sitemap và công cụ nginx.

## 2026-11-23 THCS Quang Trung TKB 6 (sid obo2ow4q6d6) — cô Chung/thầy Tài nghỉ T2, hết ngày 8 tiết chính khoá — ĐÃ GHI vào kho

- TKB 6 = bản sao y hệt TKB 5 (chỉ khác `meta`, effectiveDate 2026-11-30). Trường xin: (1) CN.Chung (Điêu Thị Thủy Chung) nghỉ
  trọn T2, tránh "T4 buổi chiều" vì nhà ở Củ Chi; (2) TC.Tài dồn tiết chiều T2 qua T4, nghỉ T2; (3) 7/2, 7/4, 8/2, 9/1 "học chính khoá
  8 tiết/ngày là sai quy định".
- **Cách trường đếm (khớp đúng 4 lớp trường nêu, đã thử mọi cách phân loại môn):** tiết "học" trong ngày = MỌI tiết buổi sáng (kể cả
  TCTA/AI ở sáng) + tiết chính khoá buổi chiều; ≤ 7. Vì sáng luôn 4 tiết ⇒ buổi chiều 4 tiết phải có môn ngoài chính khoá
  (AVNN/IC3/KNS/STEM/TCTA/TS10/AI) ở tiết 4. 4 ngày vi phạm cũ đều do CN/MT ở tiết 4 chiều (ô "môn nhẹ" mở từ TKB 4 lần 2).
  Luật cũ `--ck7` (TKB 5) coi AI/TCTA ở sáng là ngoài chính khoá nên chỉ thấy 1 ngày — sai so với cách trường đếm.
- **Ghi vào kho:** `fixedOff.subject` đóng lại CN T2, MT T3, MT T4 tiết 4 chiều (giờ mọi môn chính khoá cấm tiết 4 chiều ⇒ RB/Cherry tự
  giữ luật ≤7); `fixedOff.teacher` CN.Chung nghỉ trọn T2 + chiều T4 (làm cả 2 nghĩa của "T4 buổi chiều": thứ Tư chiều, và tiết 4 chiều
  — CN đã bị cấm tiết 4); TC.Tài thêm nghỉ chiều T2. `CN.Chung maxDays 2` giữ nguyên.
- **Bất khả đã chứng minh (`cap6.py` + mô hình đầy đủ):** 52 buổi chiều 4 tiết/tuần (T2 16 lớp, T3 13, T4 13, T5 7, T6 3) nhưng GV
  ngoài chính khoá rảnh cùng lúc chỉ lấp tối đa 49 (thiếu T2, T3: tổ Toán nghỉ CM T3 nên không có TS10; TO.Phương nghỉ chiều tiết 3–5).
  Cho TO.Phương dạy tiết 3–4 chiều vẫn vô nghiệm; luật 6A2–6A4 (`--pair64`) + ghim tiết 4 thì kể cả thêm GV cũng phải dời ≥4 ghim.
  **Chủ dự án chốt (hỏi trong phiên): thêm GV liên kết, chuyển 4 lớp** — KNS 7A1, 9A1 → `KNS 3`; STEM 7A1, 8A2 → `STEM 3` (2 mã có sẵn
  trong danh sách GV, trước 0 tiết). Đánh đổi: KNS 3/STEM 3 mỗi người 2 buổi 1 tiết (muốn 0 buổi 1 tiết phải chuyển ≥8 lớp).
- **Kết quả ĐÃ GHI 23/11 19:52** (`_updatedAt` 1795438374931, sao lưu kho trước `scratch/qt6/backup_obo2ow4q6d6_20261123-195254_truoc-ghi.json`
  = `live6_0.json`, kéo lại `live6_after.json` khớp 100%): 749/749, `verify6.py` 0 lỗi, RB Node 0; 0 ngày > 7 tiết; GV trường 236→235 buổi,
  0 buổi 1 tiết, trống 24→16, 0 trống 2; GV liên kết 36→39 buổi, 4 buổi 1 tiết (KNS 3/STEM 3); tối đa 8 tiết/ngày. CN.Chung dạy T3 (sáng 4 +
  chiều 3) + chiều T6; TC.Tài nghỉ trọn T2, thêm chiều T4. Dời 5 ghim tiết 4 chiều (6A1 TCTA T3, 7A2 TCTA T5, 7A3 KNS T2, 7A3 IC3 T5,
  7A4 KNS T5; KNS 7A3/7A4 ghim lại ở tiết 4 ngày mới). 518 ô đổi ở 20 lớp (chạy `--wmove 0` cho gọn buổi; `--wmove 1` giữ ~290 ô nhưng 279 buổi).
- Công cụ `scratch/qt6/`: `mk_rules6.py` (luật mới → `rules6.json`), `solve_qt6.py` (= solve_qt5 + `--ck7m`, `--pool/--poolfix/--singleok`,
  `--pinpen` giữ cứng HĐTN 1/2, `--maxdrop/--maxpool`, `--minonly`, `--fixfrom/--free` cho LNS, `--movefrom`, `--seed`), `cap6.py` (mô hình
  nhỏ tiết 4 chiều), `lns6.py`, `final6.py` (dựng kho + đổi pccm + ghim lại), `verify6.py`, `apply6.py` (connect_vps, so băm, `--write`),
  `pull.py`, `rb_check.js`. Quy trình hiệu quả: CP-SAT toàn trường 25′ (279–282 buổi) → LNS 6 lớp kẹt ở 279 → toàn trường `--wmove 0` có
  gợi ý 20′ + 15′ → 274.
- Luật "liên kết cuối buổi", "6A2–6A4" vẫn chỉ có trong mô hình (bấm Cherry trên web có thể phá). Không chạy `run_tests.py`: phiên này chỉ đổi tài liệu.

## 2026-11-22 THCS Hồ Văn Long PHÂN HIỆU TKB 7 (sid g1eegcr1ww7) — ghép lớp tiết liên kết, K9 nghỉ T7, ≤8 phòng chiều K9 — ĐÃ GHI vào kho

- Yêu cầu trường (chủ dự án dán) + `phancong/hovanlong/moi/` (PHAN_LOP K8 v4, K9 phương án B, sơ đồ trường PDF): K9 xếp lại buổi chiều
  cho HS nghỉ T7 (bỏ khung cứng 9/15–20 chiều T2-T4, 9/21–27 chiều T5-T7); 9/23–9/27 ở dãy D nhường phòng buổi chiều cho 8/11–8/15;
  K6 chỉ ghép ToánK 6/8+6/10, 6/9+6/11; K7 chỉ ghép ToánK 7/9+7/10; K8/K9 ghép TABN/KNS/STEM theo file; ToánK 9/13+9/14.
- Chủ dự án chốt (hỏi trong phiên): bỏ ABN 9/13, 9/14 (0 HS) và ToánK 8/9, 8/10 (không mở lớp), đóng 2 ô t5 chiều mỗi lớp;
  K9 chiều = 3 buổi từ tiết 3 (3+2+2 tiết), máy chọn ngày T2–T6; mỗi tiết chiều ≤8 lớp/nhóm K9 9/15–27 (nhóm ghép = 1 phòng);
  nhóm ghép khác GV trung tâm → máy chọn 1 GV trong các GV hiện có của nhóm.
- Kho: 24 dòng Dạy ghép `ten "<môn> (ghép)"`, nhãn = mã môn, 1 GV (gỡ phân công chính lớp|môn, chiếu `pccm*` + `dayGhepProjected`);
  `maxPeriods.day = 8` cho mọi GV trừ GV chỉ dạy MT/Nhạc/CN (luật chung của chủ dự án 30/10). Ô dư của 7/14–7/20 (trường mở 34 ô/33 tiết)
  chỉ được trống ở sáng t5. Luật phòng chiều K9 chỉ có trong mô hình (kho không biểu diễn được).
- Kết quả đã ghi (`_updatedAt` 1795323374514, sao lưu `scratch/hvlph7/backup_g1eegcr1ww7_20261122-115547_truoc-ghi.json` = `live0.json`):
  1820 tiết, RB Node 0, kiểm độc lập 0, kéo lại khớp. Mọi GV 594 buổi / 1 buổi 1 tiết (GD.Thắm, nghỉ T5) / 32 trống 1 / 0 trống 2
  (TKB 6: 615/4/39/0); GV trường 504/1/27 (TKB 6: 501/2/33). Phòng chiều K9 max 8; mọi lớp dãy D có phòng mượn cố định cả buổi (`report7.py`).
- Công cụ `scratch/hvlph7/`: `model7.py` (CP-SAT: khung biến K9/8/9/8/10, nhóm ghép + chọn GV, phòng, ≤8 tiết/ngày), `lns7.py`,
  `finalize7.py`, `verify7.py`, `report7.py`, `apply.py` (connect_vps, so băm bản mong đợi, `--expect <file>`). Cách nhanh nhất: giải toàn
  trường 25′ có gợi ý từ bản LNS tốt nhất (19 448 → 18 333).
- **Tối ưu lượt 2 (chiều 22/11, ĐÃ GHI `_updatedAt` 1795332040472, sao lưu `backup_g1eegcr1ww7_20261122-142040_truoc-ghi.json`):** bỏ
  điểm "đổi ô so với live0" (`--w_chg 0`, không `--ref`), LNS 3 chuỗi × 10 vùng 17 170 → 17 065, rồi toàn trường 25′ + 20′ có gợi ý →
  16 715 (`q4.json`). Mọi GV 579 buổi / 1 / 28 / 0; GV trường 489/1/24. Khung chiều K9 và GV nhóm ghép giữ nguyên; 576 ô đổi so với lượt 1.
- **Buổi 1 tiết của GD.Thắm là bất khả (đã chứng minh):** 10 lớp chiều (6/16–19, 8/16–21) có buổi sáng toàn GDTC/TinQT cố định, nên
  GDCD phải ở chiều; cô nghỉ T5, T7 và tiết 1–2 mọi buổi chiều; chiều T2 tiết 4–5 là HĐTN cố định mọi lớp → chỉ đúng 10 ô (T2 t3 + T3/T4/T6
  t3–5) cho 10 tiết, T2 chiều luôn 1 tiết. `model7.py --max_single 0` → INFEASIBLE 15 s. Muốn hết: cho cô dạy tiết 2 chiều một ngày
  T3/T4/T6, hoặc chuyển GDCD một lớp chiều cho GV khác.
- **Lượt 3 (22/11 ~16:03, ĐÃ GHI `_updatedAt` 1795338171858, sao lưu `backup_g1eegcr1ww7_20261122-160251_truoc-ghi.json`):** chủ dự án
  "chỗ cô Thắm không sao", bỏ lỗ trống: 7/14–7/20 (34 ô/33 tiết) **nghỉ T7 sáng tiết 5** (OFF 3 chỗ) → 33/33, hết ô trống.
  `model7.py --k7_sat5_off` (đóng ô 54); `finalize7.py`/`verify7.py` hiểu khung mới. Hệ quả đã chứng minh: luật ABN/STEM cuối buổi
  + mất 7 ô cuối buổi T7 → **≥3 buổi 1 tiết** (`--max_single 1/2` INFEASIBLE); chừa 2 lớp (7/15, 7/16) mới giữ được 1 (`--k7_sat5_w`,
  `--k7_max_exc 1` INFEASIBLE). Chủ dự án chọn đóng cả 7 lớp. Kết quả: mọi GV 583 / 3 (GD.Thắm, GEMS1, STEM2) / 37 / 0; GV trường
  491/1/33; RB 0, verify 0, kéo lại khớp. Cách làm: sửa riêng 7 lớp (`--free`, gợi ý `q4.json`) rồi toàn trường có gợi ý + `--ref q4_store.json`
  (giải toàn trường thẳng từ gợi ý không hợp lệ cho 9 buổi lẻ — đừng làm vậy). Lời giải `q10.json`.
- **Lượt 4 (22/11 ~18:05, ĐÃ GHI `_updatedAt` 1795345475335; bản thử 17:50 = 1795343343952):** trường bổ sung:
  (1) lớp ghép ToánK thì 2 tiết ABN bổ trợ cũng ghép: thêm nhóm ABN 6/8+6/10 (Smart), 6/9+6/11 (Smart2), 7/9+7/10 (Smart),
  9/13+9/14 (Smart) — **khôi phục ABN 9/13, 9/14** (lượt 1 đã bỏ vì 0 HS), mở lại ô t5 chiều T2/T3;
  (2) AVS2 là GV của GEM → ABN 6/14, 6/15, 7/11, 7/13 thành nhóm 1 lớp, máy chọn trong GEMS1–5 (`CAND_OVERRIDE`): 6/14, 7/13 GEMS2;
  6/15, 7/11 GEMS4; AVS2 còn trong danh sách GV nhưng 0 tiết; (3) bỏ ABN 8/9, 8/10 (đi chung ToánK đã bỏ) → `o5` Σ=1 (đóng 4/5 ô t5 chiều).
  `--w_chg 0`, nên nhóm ABN K8/K9 cũng đổi GV trong ứng viên của nhóm: GEMS3 chỉ còn 2 tiết/1 buổi, GEMS5 gánh phần lớn ABN K9.
  Kết quả: mọi GV 580 / 3 (Thắm, GEMS1, STEM2) / 37 / 0; GV trường 494/1/30; RB 0, verify 0, kéo lại khớp. Quy trình: sửa riêng lớp bị
  ảnh hưởng (`--free`, 5′) → toàn trường 25′ → LNS 3×8 → toàn trường 20′ (`r3.json`). `model7_before_abn.py` = bản trước lượt 4.
- `run_tests.py` 22/11: 7 test báo "mới hỏng" (6 js-e2e đọc `web/pages/phanmon.js`, vd. không tìm thấy kết thúc `tkbAdoptRemoteData`,
  + `test_engine_v3_edge_pair_rule`) — có sẵn trên nhánh, không do thay đổi tài liệu này; chưa điều tra.

## 2026-11-23 THCS Hồ Văn Long (Chính) TKB 7 — LẦN 3: chia nhóm liên kết theo thống kê HS từng lớp, lớp ít HS học ghép — ĐÃ GHI vào kho

- Nguồn: `phancong/hovanlongchinh/moi3/THỐNG KÊ SỐ LƯỢNG HS HỌC MÔN HỌC THEO NHU CẦU (Câu trả lời).xlsx` (số HS TATC/TABN/Tin QT/STEM theo lớp chủ nhiệm):
  lớp nào cũng có HS học liên kết (kể cả 6/7, 7/8, 8/6–8/8, 9/5–9/11 mà lần 2 không có tiết LK), 9/1–9/4 và 8/1 rất ít. Chủ dự án chọn
  **"ghép lớp ít HS"**: lớp có HS thì có tiết LK trong TKB lớp đó; lớp ít HS học ghép cùng giờ (dòng Dạy ghép nhiều lớp, `ten "<môn>-<lớp>+<lớp>"`).
- Nhóm (`scratch/hvl7/build9.py`): TATC+TABN 23 nhóm — K6 mỗi lớp (6/7 → TA.Vương), K7: 7/3+7/4 (TA.Hảo), 7/8 (TA.Ni), K8: 8/1+8/7 (TA.Vương), 8/4+8/6 (TA.Mỹ),
  8/8 (TA.Hảo — không giao TA.Mỹ vì cô chỉ dạy chiều, 18 tiết/19 ô), K9: 9/10 (TA.Quỳnh), 9/6+9/7 (TA.Vũ2), 7 lớp 9/1–9/5+9/9+9/11 (TA.Nghi); TA.My hết TATC.
  Tin QT: K6/K7 mỗi lớp, K8 8/1+8/7 và từng lớp 8/2–8/6, 8/8. STEM: K6 mỗi lớp; 7/1+7/2, 7/3+7/4, 7/5+7/8, 7/6, 7/7; 8/2, 8/3, 8/5, 8/4+8/6, 8/1+8/7+8/8; 9/5+9/6+9/7+9/11.
  9/8, 9/12 không có LK. Bỏ điều kiện tự đặt "2 lớp STEM không cùng giờ" (file chỉ ghi mỗi buổi 2 GV STEM, không trùng nhau).
- Gốc = kho sống 23/11 17:26 (chủ dự án đã tự bỏ `Tự học (ghép)` K9, dời vài ô 6/7, gỡ GDCD 7/3): giữ nguyên các sửa đó.
- Kết quả đã ghi (`_updatedAt` 1795435387169, `final12.json` = `live_f12.json`): 1253 tiết-lớp, RB Node 0, 0 tiết vào ô nghỉ GV, lớp nào cũng đủ 10 buổi ≥2 tiết;
  GV 427 buổi / 1 buổi 1 tiết / 36 trống 1 / 0 trống 2. CÒN: buổi sáng 3 tiết ở K9 (9/1–9/4, 9/9 mỗi lớp 2 buổi; 9/5, 9/11, 9/8, 9/12 1 buổi) và 7/4 một buổi sáng 2 tiết —
  K9 bỏ Tự học nên chỉ còn 29 tiết CK: 9 tiết CK buổi chiều < 10 cần (mỗi chiều ≥2 tiết, LK sau 2 tiết CK) ⇒ ≥1 buổi sáng 3 tiết/lớp là bắt buộc; buổi thứ 2 chưa gỡ được.
  **Chủ dự án chốt 23/11: "Không, giữ vậy"** — KHÔNG thêm lại Tự học K9, chấp nhận các buổi sáng thiếu tiết này; bản `final12` là bản dùng.
- Công cụ mới: `h4lib.py` (dòng ghép nhiều lớp không tính trùng GV: `S.joint`, `S.jcls`), `h9_lns.py` (ghim dòng ghép khi không mở đủ lớp; `P_CLOSE` mở cả nhóm ghép),
  `h9_finalize.py`, `export8.py` (cột "ghép"). Excel: `phancong/hovanlongchinh/moi3/TKB LIEN KET - TKB7 lan 3 (23-11-2026).xlsx`.

## 2026-11-22 (tối) THCS Hồ Văn Long (Chính) TKB 7 — LẦN 2: làm lại môn liên kết theo đúng file, ngày nghỉ GV = TKB 6 — ĐÃ GHI vào kho

- Chủ dự án bác bản ghi 11:43 (mục dưới): "phân công liên kết bị sai". Làm lại: phân công LK theo ĐÚNG `moi2/21.11-...xlsx`
  (không thêm GV; GV TATC lớp nào trợ giảng TABN lớp đó; Tin QT Thảo K6 / Dũng K7 / TQT.3 K8; STEM Duy 6/1-6/5, ST.3 7/1-7/4, Khải 8/1-8/3 + 9/1);
  chốt thêm: cô Mỹ 8/4, 7/1, 7/2; thầy Đoàn Quốc Vũ 9/3; cô Anh Vũ bỏ TATC; TATC không bắt buộc tiết đôi.
- Luật khung mới (mỗi lớp): LK chỉ buổi chiều, sau 2 tiết chính khoá (cuối buổi) hoặc trọn buổi chiều LK; không giới hạn chiều T2-T4.
  Mở tiết 4 chiều T5, T6 (GV nghỉ tiết 3 chiều hôm đó nghỉ luôn tiết 4). "Học sinh không được nghỉ buổi nào": lớp nào cũng đủ 10 buổi, mỗi buổi ≥2 tiết.
- Ngày nghỉ GV phục hồi theo TKB 6 (`fiwemj2uyk6`; khác bản TKB 7 09:51 đúng 1 chỗ: không có "SĐ.Thy nghỉ các chiều"); KHÔNG còn tiết nào
  trong buổi chuyên môn tổ. Luật "số buổi tối đa" của 14 GV do chủ dự án tự bỏ trên web 19:29 — giữ theo bản đó.
- Kết quả đã ghi (`_updatedAt` 1795351827402, `scratch/hvl7/final8.json` = `live_f8.json`): 1203/1203 tiết, 0 tiết vào ô nghỉ GV, STEM không đụng tiết,
  GV 417 buổi / 2 buổi 1 tiết / 33 trống 1 / 0 trống 2. RB Node 27 dòng CÒN LẠI (chưa gỡ được, đã báo chủ dự án): VA.Cảnh 3 buổi sáng (luật 2, 15 dòng),
  GDTC thiếu tiết đôi 7/1, 7/6, 8/2, 9/9; TATC+TABN 7/3 cùng chiều T5; KHTN 6/5 sáng+chiều T3; KHTN 6/6 liền tiết 2-3 sáng; 6/7 có 2 buổi sáng 3 tiết.
- **Cập nhật 20:06** (`_updatedAt` 1795355202423, `final9.json` = `live_f9.json`): chủ dự án yêu cầu GDTC phải tiết đôi, mỗi môn ≤2 tiết/buổi
  (N Văn 8/6, 8/7, 9/3, 9/8 giới hạn 3 → 2). Đã gỡ: GDTC đủ tiết đôi, 7/3 tách TATC/TABN, VA.Cảnh 2 sáng/2 chiều. RB Node còn 5 dòng (KHTN 6/5 sáng+chiều T3,
  KHTN 6/6 liền tiết 2-3). CÒN MỞ: lớp 8/7 trống cả sáng T3 — nghẽn cấu trúc: sáng T3 tổ Toán, LS-ĐL, Tin (+GDCD) cùng nghỉ, sức chứa GV 144 ô/140 cần
  (MT.Phát 4 ô chỉ dạy 2 tiết) nên luôn có ~1 lớp thiếu; cần chủ dự án cho 1 GV tổ nghỉ T3 dạy sáng T3 hoặc chấp nhận. Bài học LNS: vùng 13-15 lớp không hội tụ trong 100s;
  vùng 3-5 lớp quanh lớp lỗi (12-15s) mới ra OPTIMAL.
- **BẢN CUỐI 22/11 ~21:40** (`_updatedAt` 1795358437102, `final11.json` = `live_f11.json`): 1203/1203, RB Node **0**, `h8_finalize` 0 cảnh báo; GV 420 buổi / 1 buổi 1 tiết /
  27 trống 1 / 0 trống 2. Gỡ được lỗ sáng T3 nhờ làm như TKB 6: cho **trọn buổi SÁNG liên kết (Tin QT 2 + TATC 2)** — TKB 6 lấp sáng T3 bằng 16 tiết LK;
  bản mới có 7 buổi sáng như vậy (6/4, 6/6, 7/3 sáng T3; 6/5, 7/4, 7/6 sáng T4; 8/5 sáng T5). Bỏ `allowMorning:false` của TATC/THQT (giữ TABN, STEM chỉ chiều theo luật trường).
  Giữ ô chủ dự án tự dời 21:03: STEM 9/1 → chiều T4 tiết 4 (mở riêng ô đó cho 9/1).
- Công cụ `scratch/hvl7/`: `build8.py`, `h8_lns.py` (giải cả trường K=35 rồi LNS; `FORCE=` nhắm lớp), `h8_finalize.py [--preview]`, `export8.py`, `lk8_check.py`.
  Excel: `phancong/hovanlongchinh/moi2/TKB LIEN KET - TKB7 lan 2 (22-11-2026).xlsx` (file lần 1 cùng thư mục đã lỗi thời).

## 2026-11-22 THCS Hồ Văn Long (Chính) TKB 7 (sid fiwemj2uyk7) — môn liên kết dồn vào khung chiều T2-T4 t2-4, thêm 9 GV liên kết — ĐÃ GHI vào kho

- Yêu cầu: xếp TKB 7 theo `phancong/hovanlongchinh/moi2` (PCCM 21.11 + `XẾP LIÊN KẾT 20-11-2026.xlsx` + PDF danh sách HS); môn
  liên kết xếp riêng trong khung chiều T2 t2-4, chiều T3/T4 t2-3, "giống Quang Trung, cần thì tăng GV liên kết"; sau đó "tối ưu, phải xếp được".
- Dữ liệu: HS đăng ký TA (TATC 3 + TABN 2; K8 TATC 2) / Tin QT 2 / STEM 1, gom thành danh sách `6A1-6A6, 7A1-7A7, 8A1-8A6, 9A1-9A4`
  trộn HS nhiều lớp (mỗi HS đúng 1 mã; mọi lớp chính khoá đều có HS đi LK) ⇒ cả khối trống chính khoá khi LK học. Chính khoá PCCM 21.11 = kho.
- Chủ dự án chốt (hỏi trong phiên): khung 7 ô bất khả (nhóm 8 tiết) → **8 ô, thêm tiết 4 chiều T3**; trợ giảng TABN được là GV TATC
  khác, giữ tiết đôi TABN/Tin QT/TATC → **thêm 9 GV**: `TA.LK1-4`, `GVBN8`, `TQT.4-7` (`TQT.3` có trong bảng phân công). Giữ đủ luật cũ
  thì +15; bớt 1 GV TATC: 10′ UNKNOWN. Tin QT tiết đôi ⇒ 7 lớp Tin QT cùng lúc (cần đủ phòng máy).
- **Lần ghi đầu (10:17) để 23 nhóm thành lớp riêng "6A1.."** — chủ dự án bác ("tách ra dãy lớp A làm gì, để các lớp như cũ ghép chung");
  web còn coi "6A1" ≡ "6/1" nên lần tự lưu 10:30 làm rối khoá phân công. **Bản cuối: tiết LK của danh sách xAy đặt vào lớp x/y**
  (đúng cách bảng phân công ghi "TATC 6/1"), ô khung của lớp không có danh sách (6/7, 7/8, 8/7, 8/8, 9/5-9/12) = nghỉ. Khi gộp, luật cũ
  "Anh–TATC–TABN không cùng buổi" (34 lớp) và "Tin–THQT" có hiệu lực → xếp lại khung LK với TATC/TABN khác buổi (vẫn 9 GV thêm).
- Bất khả do mất chiều T2-T4 (đếm ô, `cap.py`): CN.Dung −6, GD.Loan −5, TI.Thảo −4, TN.Hằng1 −3, TN.Quang −3, AN.Vân −1, TO.Thảo1 −1
  → chủ dự án duyệt dạy vào buổi chuyên môn của tổ (thầy Quang thêm chiều T5); kho mở đúng các ô dùng trong `fixedOff.teacher`.
  Cùng nguyên tắc (báo sau; chủ dự án đồng ý GIỮ, 22/11): SĐ.Thy (trường thêm luật 09:51 hôm nay: nghỉ mọi chiều) tự thiếu 1 ô → 1 tiết sáng T3; VA.Cảnh
  `maxMorningAfternoon` 2/2 → tối đa 14/15 tiết → 2 sáng/3 chiều; GDTC 8/6 bỏ luật tiết đôi (TC.Dương 9 lớp, chỉ còn chỗ 8 tiết đôi).
- K8 học chính khoá ở T2 t2 (GDĐP cô Hương chỉ chiều T2, ghim lại 8/1 t2, 8/2 t1 chiều T2), K9 ở T2 t2 + T3 t2; Tự học K9 (ghép 12 lớp)
  ghim chiều T4 t1 + sáng T5 t4. STEM 6/1, 6/2, 6/3 cùng giờ (11 HS STEM của danh sách 6A6 học ghép).
- **ĐÃ GHI 22/11 11:43** (`_updatedAt` 1795322607504, sao lưu kho trước mỗi lần ghi `scratch/hvl7/backup_fiwemj2uyk7_*_truoc-ghi.json`): 35 lớp,
  1203 tiết, RB Node 0, kéo lại khớp. GV trường (bỏ GV LK/thỉnh giảng TA): 383→383 buổi, trống 1 tiết 49→30, trống 2 tiết 3→0,
  buổi 1 tiết 31→47 (mỗi lớp chỉ còn 1 tiết chính khoá đầu chiều T2-T4). File cho trường: `phancong/hovanlongchinh/moi2/TKB LIEN KET - TKB7 (22-11-2026).xlsx`.
- Lưu ý: "cả khối trống khi LK học" và 9 GV thêm chỉ có trong mô hình; tiết LK đều ghim nên bấm Cherry không phá khung LK.
  RB Node không bắt lệch giờ dòng dạy ghép nhiều lớp (Tự học) — `h7m_finalize.py` tự kiểm. Công cụ `scratch/hvl7/` (`lk_model.py`
  `--pair loose --k8core M2 --nosame 1`, `build_base7.py` → `merge_back.py`, `h7_lns.py` + `SOFTFO=softfo.json`, `cap.py`, `h7m_finalize.py`,
  `apply.py` dùng `connect_vps` từ worktree `claude/ssh-key-auth`). Test `run_tests.py`: 6 test planner FAIL như mục 21/11 (CRLF), không liên quan.

## 2026-11-21 BẢO MẬT — máy quét lỗ hổng 143.246.203.109 + SSH bị dò mật khẩu: chặn IP ở nginx, cài fail2ban

- **Sự việc**: chủ dự án thấy tài khoản lạ ở Super Admin (`marcusjreed`, trường "Reedline Analytics" `schbfc44ad803`, IP
  143.246.203.109, SĐT/email giả). Đọc log VPS (chỉ đọc): IP này là **máy quét tự động** (HeadlessChrome + UA giả), ~850 request
  ngày 09/11, 16/11, 18/11, 21/11, thử 152 đường dẫn (`/.env`, `/.git/config`, `/.ssh/id_rsa`, `/.aws/credentials`,
  `/terraform.tfstate`, swagger/openapi, `/actuator`, `/api/admin/*`, đường ngẫu nhiên `__xxxx` dò route bắt-tất).
  **Không lọt gì**: mọi đường nhạy cảm 404 (cả 14 ngày log, mọi IP); `/api/admin/solver-usage|solver-infrastructure` và
  `/api/auth/hash-password` 401/403; `/api/auth/registry` chỉ trả phần trường của họ (~1 KB); kho `school_92aeb8fb981` 236 byte.
  Đăng ký 16/11 23:50 UTC (trường đó bị xoá 17/11 → `ip_registered` giải phóng IP) rồi đăng ký lại 18/11 10:58 UTC.
  Chủ dự án đã **Khoá** trường 21/11 15:17 UTC → IP vào `blockedIps`.
- **SSH**: 16.836 lần đăng nhập sai/24 h từ 110 IP (14.539 lần `root`); `permitrootlogin yes`, `passwordauthentication yes`,
  0 `authorized_keys`, chưa có fail2ban. Mọi lần đăng nhập thành công từ 18/10 (auth.log) đều từ IP nhà mạng VN khớp phiên làm
  việc — không thấy xâm nhập. Không có user nào khác có shell / uid 0.
- **Đã áp (chủ dự án duyệt)**:
  - nginx: `/etc/nginx/conf.d/tkb-blocklist.conf` = `deny 143.246.203.109;` (nginx.conf include `conf.d/*.conf` trong khối
    http → 403 mọi server block). Công cụ mới `tools/vps-deploy/block-ip-nginx.py <ip> [--apply|--remove]` (mặc định chỉ xem;
    `nginx -t` hỏng thì khôi phục file cũ, không reload; reload không restart `tkb-app`).
  - fail2ban 1.0.2-3ubuntu0.1 (Ubuntu 24.04), jail `/etc/fail2ban/jail.d/tkb-sshd.local`: `backend=systemd`, `maxretry=5`,
    `findtime=10m`, `bantime=1h` tăng gấp đôi tới 1 tuần; chặn qua nftables (`inet f2b-table`). Phút đầu đã cấm 3 IP.
    Đăng nhập đúng mật khẩu (script deploy) không bị tính. Thêm cùng cấu hình vào `tools/vps-deploy/install-server.sh`.
  - Kiểm sau khi áp: `https://tkbcherry.com/` 200, `/api/health` 200.
- **Lệnh hữu ích**: `fail2ban-client status sshd`; gỡ cấm nhầm: `fail2ban-client set sshd unbanip <ip>` (vào qua console nhà
  cung cấp VPS nếu chính IP mình bị cấm); tắt hẳn: `systemctl disable --now fail2ban`.
- **Vá phiên của tài khoản bị khoá (cùng ngày)**: `auth::session_account_locked(reg, session)` — từ chối khi registry ghi
  RÕ user `active:false`, trường `active:false`, hoặc user/trường nằm trong `deletedUsers`/`deletedSchools` mà chưa được tạo
  lại; Super Admin `suadmin` không bao giờ bị khoá; tài khoản role `superadmin` khác bỏ qua cờ khoá của trường (giống login).
  Registry rỗng/hỏng ⇒ không chặn ai (fail-open, tránh đăng xuất cả hệ thống). Gọi ở `require_session` (mọi API), 
  `session_json` (401 `account_locked`, "Tài khoản hoặc trường đã bị khóa. Liên hệ quản trị.") và `require_agent_credential`
  (khoá Agent 90 ngày; không xoá credential nên mở khoá là dùng lại). `web/shared/runtime.js` hiện thông báo khoá ở trang đăng
  nhập như `session_replaced`. Mỗi lần kiểm phiên đọc thêm một lần `auth_registry`. Test: 5 test mới trong `auth::tests`
  (`locking_a_school_ends_its_open_sessions_until_unlocked`, `deleted_accounts_lose_their_sessions_but_recreated_logins_do_not`,
  `missing_registry_does_not_log_everyone_out`, `super_admin_session_ignores_registry_locks`,
  `locking_a_school_suspends_its_agent_credential`); `cargo test --locked` 374/374 (chạy trong `/tmp` trên VPS);
  `e2e_tests/auth_session_persistence_node` 9/9. Trước deploy: `auth.rs`/`runtime.js` trên VPS = HEAD; `main.rs` trên VPS
  khác HEAD (lệch sẵn, không thuộc commit nào trong 25 commit gần nhất) — bản vá không đổi API công khai của `auth`.
  **ĐÃ DEPLOY 21/11 ~15:53 UTC**: `deploy-files.py deploy session-lock-20261121 --no-restart rust_api/src/auth.rs
  web/shared/runtime.js` + `build-rust.py --apply` (build release 2m32s, đổi binary khi solver rảnh; binary cũ ở
  `/root/tkb-backups/rust-bin-20261121-225059/`). Sau deploy: `tkb-app` active, journal không cảnh báo, 17/17 request `/api/*`
  trả 200 (không có 401/403 bất thường), token giả → 401, trang chủ 200. Chưa thử đầu-cuối bằng phiên thật của trường bị khoá
  (không có token của họ) — phần đó do unit test phủ. Rollback: `deploy-files.py rollback session-lock-20261121
  rust_api/src/auth.rs web/shared/runtime.js` rồi `build-rust.py --apply`.
- **Còn mở**:
  1. `blockedIps` của app vẫn chỉ chặn login/register (chặn toàn site thì dùng `block-ip-nginx.py`).
  2. SSH vẫn cho root đăng nhập bằng mật khẩu. Chuyển sang khoá SSH + `PasswordAuthentication no` cần sửa `vps_credentials.py`
     và mọi script paramiko trước — làm riêng.
  3. Chưa có giới hạn tốc độ nginx (`limit_req`) cho `/api/auth/*`; khoá đăng nhập sai hiện là bộ đếm trong RAM của Rust.
- Lưu ý: **Khoá** chứ đừng **Xoá** trường giả — xoá gỡ luôn `blockedIps` của trường và cho IP đăng ký lại.
- `python run_tests.py` (21/11, cây chính): 6 test planner báo [MOI HONG] (`planner_constraint_audit_stale_class`,
  `planner_fixed_chao_co_survives_load`, `planner_ghep_stale_pin`, `planner_lesson_block_impossible_min`,
  `planner_lesson_block_standard_periods`, `planner_teacher_code_nfc`) — **không do thay đổi này**: bản làm việc
  `web/pages/phanmon.js` của cây chính là CRLF (`git ls-files --eol`: `i/lf w/crlf`, mtime 30/10) trong khi test tìm `"\n}\n"`;
  chạy trên worktree sạch của HEAD cả 6 test đều qua. `py-infra/test_vps_credentials` là mục mới (chưa có trong mốc), FAIL.

## 2026-11-20 ĐỒNG BỘ XẾP TKB TRƯỜNG TỪ MÁY MAC VỀ WINDOWS + GHI BÙ NHẬT KÝ AN NHƠN TÂY TKB 2 (15/11 & 18/11)

- **Đồng bộ từ `G:\Other computers\Máy Mac của tôi\Desktop\TKBCherry`** (0 thay đổi mã nguồn):
  - Fast-forward 15 commit `docs/PROJECT_HANDOFF.md` (`cd3ad1e..11ef8ae`) từ máy Mac (Quang Trung TKB 4 & 5, Củ Chi TKB 6, Tăng Bạt Hổ TKB 3, Phạm Văn Hai TKB 4); dọn `desktop.ini` do Google Drive sinh trong `.git/` để khôi phục `git fetch`/`push`.
  - Chép 5 thư mục trường trong `scratch/` từ Mac sang Windows (240 file): `scratch/quangtrung/` (59), `scratch/af5ldw/` (79), `scratch/pvh/` (39), `scratch/qt5/` (24), `scratch/qt5b/` (39); chuyển bộ thử CP-SAT độc lập ở gốc Mac (`solve_cpsat.py`, `data/school.json`, `output/*` của kho `1aabcab4ec1` ngày 12/11) vào `scratch/cpsat_1aabcab4ec1_20261112/` để giữ sạch thư mục gốc theo `AGENTS.md`.
  - Giữ nguyên `scratch/tbh5/` (53 file đã khớp SHA-1 hai máy) và giữ nguyên `scratch/annhontay2/` mới hơn trên máy Windows.
- **Ghi bù nhật ký THCS An Nhơn Tây TKB số 2 (`sid 6c5p6ewusv2`, làm trên máy Windows trong `scratch/annhontay2/`)**:
  - **15/11** (`change_tran_6a1.py` → `store_rules3.json` → `u1..u5` → `store_final3.json`, ĐÃ GHI kho ~08:34, sao lưu `backup_6c5p6ewusv2_20261115-083433_truoc-ghi.json`, `live_after3.json`, RB 0): `CN.Trân` (con nhỏ) nghỉ tiết 1 buổi sáng (T2–T4, T6–T7) + nghỉ sáng T5, mở dạy chiều T5; chốt khung cố định lớp `6A1` (chiều T2 4 tiết, T3–T5 3 tiết, T6 nghỉ). Kết quả `u5`: GV trường `(311 buổi, 1 lẻ, 20 trống 1, 0 trống 2)`, trung tâm `(7, 0, 0, 0)`, max 8 tiết/ngày, đổi 59 ô / 16 lớp.
  - **18/11** (`change_tg.py` → `store_rules4.json` → `v1..v4` → `store_final4.json`, ĐÃ GHI kho ~13:04 qua `apply.py`, sao lưu `backup_6c5p6ewusv2_20261118-130440_truoc-ghi.json`, `live_after4.json`, RB 0): đổi lịch GV thỉnh giảng — chuyển `6A7|LSĐL` sang `LSĐL.An` (7A2–7A5, 7A8 + 6A7); `LSĐL.Thủy` (6A1, 6A5, 6A6) chỉ dạy chiều T2, T3, T4. Kết quả `v4` (OPTIMAL/LNS): GV trường `(312 buổi, 1 lẻ, 22 trống 1, 0 trống 2)`, trung tâm `(7, 0, 0, 0)`, max 8 tiết/ngày, đổi 12 ô / 3 lớp so với bản 15/11.

## 2026-11-18 THCS Quang Trung TKB số 5 — VA.Trường nghỉ hưu, chuyển lớp + gom lịch cô Chung — ĐÃ GHI vào kho

- Yêu cầu: thầy Phạm Nhật Trường (VA.Trường) nghỉ hưu → Văn 6A2 cho VA.T Phương, Văn 7A3 cho VA.Trang, GDĐP 6A3/8A2/8A4
  cho TN.An (cô Dương Thị Bình An). Thêm: cô Điêu Thị Thủy Chung (CN.Chung, 10 tiết CN khối 7–8) "không dạy chiều t4, đi cả ngày
  cho tiện; không được thì thôi".
- Làm trong `scratch/qt5b/` (solve_qt5.py chép từ qt5 + `--wmove N` phạt mỗi ô khác lịch gợi ý, `--tnogap GV` cấm tiết trống
  của GV đó). Cùng cờ như TKB 5: `--extra --max2 --nogap2 --nosingle --contig --ck7 --ck7soft --pair64 --pair64-tcta --nopair 6A2:TCTA`.
- Cô Chung bỏ chiều t4: KHÔNG làm — CN vốn bị `fixedOff.subject` cấm t4 chiều T3–T7, CN T2 t4 là một trong ít môn chính khóa
  lấp được t4 chiều T2 (16 lớp, thiếu GV liên kết); ép bỏ → đổi ~150 ô và 4 ngày-lớp 8 tiết (cận dưới chứng minh). Làm phần
  "đi cả ngày": `maxDays 2` + không tiết trống → T2 chiều t1–t4, T3 sáng t2–4 + chiều t1–3 (trước 3 ngày, 2 buổi có trống).
- Đã ghi (35 ô ở 9 lớp, `_updatedAt` 1794967854366, hash tkb 495192473) + đổi `pccmMatrix`/`tkbLessonTeachers` 5 lớp-môn +
  thêm `tkbConstraints.teacher['CN.Chung'].maxDaysSessions.maxDays = 2`. GV 272 buổi (trước 269); tăng 1 buổi: CN.Hiền, MT.An,
  TN.Kiệt, TO.Hòa (chạy phạt di chuyển thấp vẫn 272 — tối ưu). VA.Trường vẫn trong danh sách GV, 0 tiết.
  Web "Kiểm tra ràng buộc": 286 luật, 0 chưa đạt. Sao lưu: `TKB_BACKUP_BEFORE_QT5c::obo2ow4q6d5` (trước mọi thay đổi).
- **Bài học ghi kho (2):** (1) Hash phải tính trên dữ liệu web đã vá theo ĐÚNG thứ tự khoá của web (ở đây ô buổi là
  `chieu` trước `sang`); file solver xuất `sang` trước → hash khác dù nội dung giống → script dừng "MISMATCH". (2) MISMATCH
  dừng TRƯỚC saveStore nhưng DATA trong trang ĐÃ bị vá; người dùng bấm chuyển trang → trang tự lưu bản vá (thiếu phần pccm).
  Sau MISMATCH phải tải lại trang ngay; tốt hơn: vá trên bản sao (`structuredClone`) và chỉ gán vào DATA khi hash khớp.
  Trang `/pages/sapxep` không có `schoolParam` — dùng `/api/school/store?id=<sid>`.

## 2026-11-17 THCS Quang Trung TKB số 5 (sid obo2ow4q6d5) — xếp theo phân công HK1-30.12 + 3 ghi chú — ĐÃ GHI vào kho

- Nguồn: `/Users/cherry/Desktop/AI/phancong/quangtrung/PHÂN CÔNG HK1-30.12.26.xlsx` (sheet phân công, "phan tiet 30.12" = số tiết
  sáng-chiều từng ngày theo khối/lớp TCTA, "giao duc" = đơn vị liên kết). TKB 5 là bản sao y hệt TKB 4 (đã xếp 12/11); phân công
  trên web đã khớp Excel (phần "dự kiến tháng 12" chưa áp). Khung ngày từng lớp đã đúng bảng phân tiết.
- Ghi chú trường: (1) 6A2 các tiết cuối cho HS 6A4 sang học TCTA/AVNN; (2) tiết đôi bị tách 1-3; (3) lớp học 8 tiết chính khóa.
- Mô hình `scratch/qt5/solve_qt5.py` (chép từ `scratch/quangtrung/solve_qt.py`) — **phải chạy với `--extra`** như lần 12/11
  (không có cờ này thì luật "liên kết cuối buổi" áp riêng nhóm PARTNER và lịch hiện tại cũng không thỏa). Thêm: `--contig`
  (cùng môn trong buổi liền nhau), `--ck7` [`--ck7soft`] (≤7 tiết chính khóa/ngày; ngoài chính khóa = AVNN, IC3, KNS, STEM, TCTA,
  AI, TS10), `--pair64 --pair64-tcta` (ô 6A2 học mà 6A4 nghỉ phải là TCTA 6A2), `--nopair 6A2:TCTA`, `--fixcur` (dò lỗi mô hình).
- Phát hiện: (1) AV.Hưng (TCTA/AVNN 6A2) nghỉ cả thứ Sáu → chỉ 3 ô dùng được (t4 chiều T2, T3, T4); chủ dự án chọn đặt cả 3 tiết
  TCTA 6A2 vào đó (TCTA 6A2 thành 3 tiết lẻ, đã XOÁ luật lessonBlocks TCTA của 6A2 trên web). (3) Web có `fixedOff.subject` cấm
  hầu hết môn chính khóa ở t4 chiều, trừ CN thứ Hai và MT thứ Ba/Tư → các lớp 8 tiết. Chiều T2 có 16 lớp 4-4 nhưng không đủ GV
  ngoài chính khóa cùng lúc → tối thiểu vẫn 1 ngày-lớp 8 tiết (chứng minh INFEASIBLE khi ép cứng, kể cả cho dời ghim).
- Đã ghi (552 ô, `_updatedAt` 1794903056335, hash tkb 994302393): 0 môn tách, 0 >2 tiết/buổi, 0 xen liên kết, ngày 8 tiết chính
  khóa 6 → 1 (9A1 T2, có CN t4), GV 269 buổi (cũ 265), 22 tiết trống, 0 buổi 1 tiết, 0 trống đôi. Dời 12 ghim (chủ dự án duyệt):
  6A1 TCTA, 6A2 AVNN, 6A3 CN, 7A4 IC3, 8A2 AVNN (t4 chiều T2); 7A1 IC3, 7A2 KNS, 8A2 IC3, 9A1 MT, 9A3 STEM (t4 chiều T3);
  7A2 AVNN ×2 (chiều T6). Chỉ dời 9 ghim duyệt ban đầu thì INFEASIBLE.
  Web "Kiểm tra ràng buộc": 286 luật, 0 chưa đạt. Sao lưu: localStorage `TKB_BACKUP_BEFORE_QT5::obo2ow4q6d5`.
- Luật "≤7 tiết chính khóa", "liên kết cuối buổi", "6A2-6A4" CHƯA có trong engine Cherry — bấm xếp lại trên web có thể phá.

## 2026-11-16 (lượt 2) THCS Phạm Văn Hai TKB số 4 — "SAU KHI XEM TKB": 5 GV giảm buổi — ĐÃ GHI vào kho

- Yêu cầu thêm (cuối file `/Users/cherry/Downloads/30.11.2026_ YÊU CẦU XẾP TKB.docx`): TN.An bỏ chiều T2; TN.Hảo bỏ sáng
  T5 hoặc T7; AV.Linh bỏ chiều T2 hoặc T7; TO.Trang bỏ sáng T5 hoặc T6 (nếu được); TO.Gái bỏ sáng T6 (nếu được).
  Hiểu "giảm thêm 1 buổi" = buổi đó trống VÀ tổng số buổi/tuần giảm 1 (không bù buổi khác).
- `solve_pvh.py` thêm `--sess "GV=buổi/buổi:tối_đa_buổi:H|S"` và `--capsess web_tkb_B.json` (GV khác tăng buổi so với bản
  đang trên web bị phạt `--wover` 80; GV có tên trong --sess thì cấm tăng). Bài học: lần chạy đầu không chặn tăng buổi
  → 5 cô giảm nhưng ~15 GV khác tăng 1–2 buổi; chặn cứng thì cô Gái không giảm được → dùng phạt.
  Lệnh: `solve_pvh.py 1500 --w 14 --in cur2.json --gdtc-cap 4 --wmove 2 --hint web_tkb_C.json --capsess web_tkb_B.json --sess "..."`.
- Kết quả đã ghi (427 ô, `_updatedAt` 1794843398395, hash tkb 374824338): đủ 5 yêu cầu (An bỏ chiều T2, Hảo bỏ sáng T7,
  Linh bỏ chiều T2, Trang bỏ sáng T6, Gái bỏ sáng T6); không GV nào tăng buổi, thêm 4 GV giảm 1 buổi. 385 buổi dạy
  (trước 394), 20 tiết trống, 0 buổi 1 tiết. Đã thêm 5 buổi trên vào `fixedOff.teacher` để giữ luật.
  Web "Kiểm tra ràng buộc": 220 luật, 0 chưa đạt. Sao lưu: localStorage `TKB_BACKUP_BEFORE_PVH4b::ry7gvvz7vk4`.
  Ghi bằng `saveStore({force:true, syncRemote:true})` + đọc lại máy chủ + tải lại trang: khớp.

## 2026-11-16 THCS Phạm Văn Hai TKB số 4 (sid ry7gvvz7vk4) — xếp theo "YÊU CẦU XẾP TKB LẦN 4 (áp dụng 30/11/2026)" — ĐÃ GHI vào kho

- Nguồn yêu cầu: `/Users/cherry/Desktop/AI/phancong/phamvanhai/30.11.2026_ YÊU CẦU XẾP TKB.docx` (+ yêu cầu lần 1 01/9 cùng thư mục).
  44 lớp; buổi chính: khối 7, 9 sáng, khối 6, 8 chiều; GDTC/IC3/Toán khoa… học trái buổi (ô ghim).
- Áp dụng (`scratch/pvh/prep.py` → `cur.json`): bỏ TATC 9A1/9A2 (2 tiết ghim chiều → nghỉ, 3 tiết sáng → mô hình dồn
  buổi sáng, ô trống ở cuối buổi); ÂN.Công nghỉ sáng T2 + cả T7; TI.Luật, TI.Thương nghỉ T3, T5; phân công lại LSĐL
  (cô Đức nghỉ hộ sản: 6A7→SĐ.Dung, 8A10→SĐ.Anh, 7A2→SĐ.Vinh, 7A3/7A4→SĐ.Khương, 8A1/2/3/8→GV mới `SĐ.Giang`
  Huỳnh Thị Lệ Giang, chỉ chiều T3 t2–5, chiều T6 t2–5, chiều T7); lịch trực giám thị = GV nghỉ (SĐ.Tài, TC.Tâm,
  TN.Tuấn, GD.Mai).
- GDTC: bỏ ghim toàn bộ 88 tiết, xếp lại trái buổi (khối 2 tiết, chỉ ở vị trí bắt đầu đang dùng: sáng t1/t3, chiều
  t2/t4), phạt sáng T2 t1–2 và chiều T2 t4–5. **Mâu thuẫn**: "tối đa 3 GV/buổi" + cô Tươi không dạy t5 chiều + thầy
  Tâm trực T3 & chiều T6 → không xếp được 23 lớp khối 7, 9 buổi chiều. Trường trả lời: **cho phép 4 GV/buổi nếu khó**
  → cứng ≤4, phạt mỗi GV thứ 4. Kết quả: chỉ chiều T3 có 4 GV.
- Mô hình `scratch/pvh/solve_pvh.py` (chép từ `scratch/af5ldw/solve_cc.py`, thêm: bỏ ghim tự động, ô FREE, phòng ≤26 lớp/tiết
  trừ GDTC, Tin/Nhạc/IC3 ≤2/tiết, GDTC ≤N GV/buổi). Lệnh: `solve_pvh.py 1200 --w 14 --gdtc-cap 4 --hint web_tkb_t.json`.
  Kiểm độc lập `scratch/pvh/verify_pvh.py <web_tkb>`. Lịch cũ trên web vốn đúng luật cùng môn liền nhau → giữ luật đó.
- Kết quả đã ghi (666 ô, `_updatedAt` 1794802835740, hash tkb 554459314): 394 buổi dạy (cũ 386), 16 tiết trống (cũ 65),
  0 buổi 1 tiết, 0 trống 2 liền. Ngoại lệ: TN.Tuấn trực chiều T2 nhưng giữ 2 tiết HĐTN ghim của 8A8 (GVCN). TI.Quyên
  1 ngày 10 tiết (như cũ, chỉ dạy T5). Web "Kiểm tra ràng buộc": **220 luật, 0 chưa đạt**.
- Sao lưu trước khi ghi: localStorage trình duyệt trong app `TKB_BACKUP_BEFORE_PVH4::ry7gvvz7vk4` (cả DATA).
- **Bài học ghi kho (quan trọng)**: lần ghi đầu bằng `await saveStore()` (lưu bất đồng bộ) bị ghi đè ~0,9 s sau bằng
  đúng bản cũ (trang tự nạp lại kho khi ẩn/hiện khung trình duyệt trong lúc lệnh lưu còn treo, rồi lưu lại). Máy chủ
  `/api/school/store` không có chống ghi đè. Cách đúng: `saveStore({force:true, syncRemote:true})` (XHR đồng bộ) rồi
  `fetch` lại kho từ máy chủ và so hash; đợi vài giây, tải lại trang, so hash lần nữa.

## 2026-11-13/14 THCS Tăng Bạt Hổ TKB 3 (sid i350pgr8o93) — xếp lại theo phân công mới + môn liên kết buổi chiều — làm trên MÁY KHÁC (Windows), có dấu hiệu ĐÃ GHI kho

> Mục này viết lại ngày 16/11 từ bản sao thư mục dự án của máy kia trên Google Drive (`scratch/tbh5/`), vì máy kia
> không ghi handoff cho việc này. Git máy kia dừng ở `cd3ad1e` (đã có ở đây); `scratch/tbh5/` KHÔNG có trên máy Mac này.
> Giờ dưới đây là giờ Việt Nam (Drive lưu UTC, +7).

- **Trường**: 53 lớp (CS1 34 lớp `6A1A..9A11A`, CS2 19 lớp `6A1B..9A6B`), 140 GV (kể cả GV ngoài trường), 1.919 tiết.
  Nguồn phân công: `C:\Users\Cherry\Documents\Codex\phancong\tangbacho\dulieumoi2.xlsx` (sheet " CS1+2") trên máy kia.
- **Thay đổi dữ liệu 13/11** (`tbh5_data.py`, `tbh5_store.py`):
  - "GV-TCTA" (mã `GV.TCTA`) nay là cô Trương Thị Ngọc Trâm (thỉnh giảng) → mã `TA.Trâm` ở mọi nơi, kể cả luật.
  - Thêm môn `TOKH` "Toán - Khoa học" (khối 6, 4 tiết, ≤2/buổi; có trợ giảng TO-KH); IC3 khối 6 = 2 tiết.
  - 9A4B bỏ KNS, vẫn học STEM (thêm `9A4B|STEM` → `ST.KDI.K9B`, 1 tiết).
  - Sửa lỗi file: cô Kim Cúc dạy 9A5 (không phải 9A2); thầy Liêm dạy 9A2 (CS2) — chủ dự án xác nhận.
- **Mô hình** `tbh5_model.py` + `tbh5_solve.py` (CP-SAT toàn trường rồi LNS theo nhóm lớp, 20 luồng): khung buổi chiều
  theo nhóm, GV ngoài trường gom buổi, không buổi 1 tiết, không trống 2 tiết, GVCN, STEM/KNS không sáng…
  Ghi kho bằng `write.py` (SSH thẳng sqlite trên VPS, mặc định DRY-RUN, `--apply` mới ghi, huỷ nếu `_updatedAt` khác,
  sao lưu trước/sau vào `/root/tkb-recovery/tbh3-<sid>-<giờ>/`); `finalize.py` = kho live + tkb/phân công/ô nghỉ mới.
- **Lượt 1 (13/11)**: chạy a1→e1. e1 obj 5280: 0 buổi 1 tiết, 0 trống 2 tiết, 36 trống 1 tiết, thiếu TATC 10.
  Bản chụp trước/sau ghi: `live93_1113b.json` → `live93_after.json` (≈23:41 13/11).
- **Lượt 2 (14/11, yêu cầu cô An)**: môn liên kết (STEM, KNS, TCTA, AVBN, IC3, TOKH) xuống buổi chiều, cuối buổi,
  KHÔNG xen kẽ tiết chính khoá; CS2 lớp 6–7 thì TCTA và AV bản ngữ bắt buộc buổi chiều (`patch4.py`, `patch5.py`).
  Chạy f1→f3; f3 obj 5742: 0 buổi 1 tiết, 0 trống 2 tiết, 36 trống 1 tiết, còn 42 chỗ liên kết xen tiết chính khoá,
  41 tiết TCTA/AVBN/IC3 buổi sáng (1 tiết CS2 lớp 6–7), 11 IC3 buổi sáng.
  Bản chụp `live93_1114b.json` → `live93_after2.json` (≈15:27 14/11), `rb_out.txt` = "RB messages: 0".
  Hai bản chụp cùng kích thước (đổi chỗ tiết trong lớp không đổi độ dài) nên chưa xác nhận được bằng số liệu là f3 đã
  vào kho — **kiểm trên web TKB 3 trước khi làm tiếp**.
- **Việc còn mở**: còn 42 chỗ liên kết xen tiết chính khoá và tiết liên kết buổi sáng (mềm, chưa ép cứng; có cờ
  `--lk-hard`).
- **16/11: đã chép `scratch/tbh5/` từ Drive về máy Mac này** (53 file, khớp kích thước từng file, bỏ `__pycache__`;
  gitignored vì chứa kho thật của trường). Chạy lại được `tbh5_solve.py` / `tbh5_verify.py` / `write.py`
  (`tools/vps-deploy/vps_credentials.py` có sẵn). CHƯA chạy lại được `tbh5_data.py` từ file Excel: đường dẫn XLSX
  là đường dẫn Windows của máy kia và file `phancong/tangbacho/dulieumoi2.xlsx` không có trên máy này.
  Mẹo tải: file .py/.js trên Drive bị trang "Virus scan warning" chặn → dùng
  `https://drive.usercontent.google.com/download?id=<id>&export=download&confirm=t`.

## 2026-11-13 THCS Củ Chi TKB số 6 (af5ldw7i8y6) — lượt 4: gom lịch TD.Quí và TD.Tiền — ĐÃ GHI vào kho

- Chủ dự án thấy thầy Quí và thầy Tiền (thể dục) còn gom được: mỗi thầy có 1 tiết HĐTN lẻ riêng một buổi (6A6 chiều thứ 4,
  8A4 sáng thứ 6). Giữ ≤8 tiết/ngày thì KHÔNG gom được (thể dục đã ghim; thứ 2 lớp đã đủ 2 HĐTN ghim; ô trống khác là buổi
  nghỉ của lớp) → chủ dự án ĐỒNG Ý cho hai thầy có 1 ngày 9 tiết (Quí thứ 3, Tiền thứ 4).
- Lệnh: `solve_cc.py 1500 --rooms --wmove 0 --w 14 --wsingle 200 --cap "T.Trung=8,A.Dung=8,TD.Quí=9,TD.Tiền=9" --nosingle
  --single-ok "$(cat single_ok.txt)"` (single_ok.txt = mọi GV trừ hai thầy → luật "không buổi 1 tiết" chỉ cứng với hai thầy).
- Đã ghi 368 ô (`_updatedAt` 1794586301386, hash tkb 1297629211): 708 buổi dạy / 24 tiết trống / 8 buổi 1 tiết / 0 tách môn.
  Quí chỉ dạy thứ 2–3, Tiền thứ 2–4. Web kiểm lại: 542 luật, 38 chưa đạt (vẫn là 38 luật AI tiết đôi có sẵn).
- Sao lưu: `TKB_BACKUP_BEFORE_OPT4::af5ldw7i8y6`. Script ghi nén: `scratch/af5ldw/mkwrite3.py <web_tkb> <out.js> <base.json> <KEY>`;
  xem lưới lịch 1 GV: `scratch/af5ldw/tt.py <web_tkb> <tên>`. Kho hiện tại trên web = `scratch/af5ldw/cur_web7.json`.

## 2026-11-13 THCS Củ Chi TKB số 6 (af5ldw7i8y6) — lượt 3: sửa luật "cùng môn trong buổi phải liền nhau" — ĐÃ GHI vào kho

- Chủ dự án báo bản lượt 2 vi phạm nhiều luật "2 tiết cùng môn trong 1 buổi phải liền nhau": bản lượt 2 có 26 buổi-lớp tách
  môn (TKB gốc có 0). Mô hình `scratch/af5ldw/solve_cc.py` trước đó KHÔNG có luật này. Đã thêm: cùng môn trong một buổi phải
  liền nhau và ≤ max(2, số tiết ghim) tiết/buổi (trừ HĐTN). Kiểm bằng `scratch/af5ldw/split.py <web_tkb>` (phải = 0).
  **Bài học: mọi mô hình CP-SAT local cho trường khác phải có luật này ngay từ đầu.**
- Chủ dự án nhắc: chỉ xếp lịch, KHÔNG sửa phần mềm. Không có mã nguồn nào bị đổi; chỉ dữ liệu kho của trường + file này.
- Chạy 60 phút (14 worker, hint từ bản sửa) rồi giải lại 15 phút vì giữa chừng có người ghim thêm ô 9A18 thứ 2 sáng tiết 3 (KHTN)
  trên web (script ghi tự dừng do `_updatedAt` đổi → chụp lại kho `cur_web5.json`, giải lại, ô ghim giữ nguyên).
- Kết quả đã ghi (1.314 ô, `_updatedAt` 1794582486821, hash tkb 398591931): 712 buổi dạy / 23 tiết trống / 10 buổi 1 tiết /
  0 hai tiết trống liền / 0 buổi tách môn. T.Trung ≤8, A.Dung ≤7 tiết/ngày; Tin QT Ti.Thuận né đúng giờ; phòng Tin ≤3/tiết.
  Ngày >8 tiết chỉ còn Nhạc.Minh/Hòa/Hiền (tiết ghim). Bộ giải chưa chứng minh tối ưu (bound 4817 so với 6532).
- Kiểm trên web sau khi tải lại: "542 luật, 38 chưa đạt" — vẫn đúng 38 luật "AI tiết đôi" có sẵn từ trước.
- Sao lưu trước khi ghi: localStorage trình duyệt trong app, khoá `TKB_BACKUP_BEFORE_OPT3::af5ldw7i8y6`.
- Ghi chú kỹ thuật: trang chặn fetch tới 127.0.0.1, nên script ghi phải gửi thẳng; dùng dạng nén (6 ký tự/ô + bảng nhãn,
  kiểm hash trước và sau khi áp) để script chỉ ~9KB.

## 2026-11-13 THCS Củ Chi TKB số 6 (af5ldw7i8y6) — tối ưu lượt 2 (bỏ phạt đổi ô) — ĐÃ GHI vào kho

- User: "chưa tối ưu lắm". Nguyên nhân: lượt trước phạt mỗi ô đổi (`--wmove 1`, chiếm ~350 điểm mục tiêu) + chỉ chạy 15 phút/8 luồng.
- Chạy `solve_cc.py 1800 --rooms --wmove 0 --w 14` (từ lịch đang trên web: `cur.json` = live2 + C2) → D; rồi `--wsingle 200 --hint web_tkb_D.json` → E (`web_tkb_E.json`). Mục tiêu web (menu "Tối ưu"): buổi dạy 721→697, 1 tiết trống 48→24, 2 tiết trống 0, buổi 1 tiết 9→8. 789 ô đổi.
- 8 buổi 1 tiết còn lại: Nhạc.Dương ×4 bắt buộc (fixedOff chiều tiết 2–5), TPT.Ngân ×1 bắt buộc (HĐTN 8A15 có 2 tiết ghim cùng buổi), A.Hải/A.Lan/A.Nga ×1 (cấm cứng `--nosingle` → INFEASIBLE cùng Nhạc.Dương+TPT.Ngân miễn trừ; chưa rõ nguyên nhân).
- Ghi bằng `write_E2.js`: chặn theo `_updatedAt` + dấu vân tay djb2 của JSON.stringify(DATA.tkb) (Python tính trùng: dumps ensure_ascii=False, separators=(',',':'), băm theo UTF-16). Sao lưu `TKB_BACKUP_BEFORE_OPT2::af5ldw7i8y6`. Sau tải lại: vân tay = bản E, web đếm 8 buổi 1 tiết, "542 luật, 38 chưa đạt" (chỉ AI tiết đôi, có từ trước).
- Trình duyệt trong app hay bị đăng xuất tkbcherry.com sau khi app/khung trình duyệt mở lại — cần user đăng nhập lại.

## 2026-11-12 THCS Củ Chi TKB số 6 (af5ldw7i8y6) — tối ưu toàn trường + GV ≤8 tiết/ngày + Tin QT Ti.Thuận + phòng Tin — ĐÃ GHI vào kho

- Yêu cầu: tối ưu chỗ chưa tốt; T.Trung, A.Dung ≤8 tiết/ngày; Tin QT của Ti.Thuận né sáng thứ 2 và tiết 3–5 sáng thứ 3, thứ 5; thống kê phòng Tin.
- Mô hình `scratch/af5ldw/solve_cc.py` (CP-SAT, .venv): giữ mọi ghim, ô nghỉ lớp/GV/môn, giới hạn tiết/ngày (pccmGioihan/mon; không tạo thêm ngày vượt so với lịch gốc vì vài ngày khối 9 đã vượt do ô ghim), tiết đôi, avoidBreakPair, oneSessionPerDay, Tin ≤3/tiết (timeLimit), noMorningP5AfternoonP1, oneLocationPerSession, maxOneMovePerSession/gapBetweenLocations, maxSessions; dayGhep nhiều lớp tính GV 1 lần + cùng giờ. Thêm: không 2 tiết trống liền; GV khác không vượt mức tối đa hiện có; `--rooms` = Tin+Tin QT ≤3 phòng/tiết, buổi chính Điểm 1 ≤2, Điểm 2 ≤1 (tkbSubjectRooms: P1,P2 Điểm 1; P3 Điểm 2); `--release "7A5|THQT,7A9|THQT"` bỏ ghim xếp lại trái buổi; TFORBID cho Ti.Thuận. `--fixcur` kiểm tra mô hình nhận lịch hiện tại (khớp 726 buổi/78 trống/8 buổi 1 tiết).
- Kiểm tra độc lập: `verify_cc.py`, `stats.py`, `rooms.py` (thống kê phòng Tin theo tiết).
- Kết quả ghi (web_tkb_C2.json, 422 ô): buổi GV 726→721, tiết trống 78→48, buổi 1 tiết 8→9, T.Trung max 8, A.Dung max 8; Tin QT 7A5 → sáng thứ 6 t4–5, 7A9 → sáng thứ 4 t4–5 (ô cũ khoá lại, ô mới mở khoá); phòng Tin: 0 tiết cần >3 phòng (trước 1). Còn 7 lượt GV-ngày 9–10 tiết (Nhạc.Minh/Hòa/Hiền, TD.Quí, T.Nhơn, SĐ.Ngân) do nhiều tiết ghim.
- Lúc ghi, kho đã bị đổi nhãn THQT ↔ "THQT (ghép)" trên web (dayGhep/pccm/tkb, chỉ đổi tên) → áp lại theo nhãn mới (live2.json) rồi ghi, có chặn `_updatedAt`. Sao lưu localStorage `TKB_BACKUP_BEFORE_OPT::af5ldw7i8y6`.
- Web sau khi tải lại: 2381 tiết, 687 ghim; "542 luật, 38 chưa đạt" — vẫn chỉ là AI tiết đôi khối 8/9 có từ trước.
- Lưu ý: luật né giờ Ti.Thuận, phòng Tin theo điểm, ≤8 tiết/ngày chỉ có trong mô hình local, chưa có trong Yêu cầu web — bấm Cherry trên web có thể phá. teacherLocation (Ti.Thuận Điểm 1 thứ 2, 6) chưa mô hình hoá.

## 2026-11-12 THCS Củ Chi TKB số 6 (af5ldw7i8y6) — xếp lại TATC / Bản ngữ / THQT trái buổi — ĐÃ GHI vào kho

- Yêu cầu: các môn liên kết TATC, Bản ngữ (GV TABN), THQT/Tin QT tạm ngưng nay học lại; lấy phân công từ TKB số 4 (af5ldw7i8y4), xếp vào TKB số 6, nguyên tắc trái buổi.
- Công cụ: `scratch/af5ldw/solve_re2.py` (CP-SAT, .venv) + `build_verify.py` (kiểm tra độc lập). Giữ nguyên lịch chính; chỉ cho đổi chỗ tiết đơn cùng lớp/ngày/buổi (phạt). Mỗi lớp ≤1 khối liên kết/ngày, buổi trái liền mạch, GV liên kết ≤6 tiết loại này/ngày, ưu tiên gộp vào buổi trái đã có tiết, ít buổi GV mới, ít tiết trống, gần vị trí TKB 4.
- Kết quả: 95 tiết (31 khối, gồm 7 nhóm dayGhep THQT DG032–DG039) ghim trái buổi; đổi 1 cặp tiết chính 6A10 thứ 3 sáng (Anh t3 ↔ Văn t4) để cô A.Linh có chỗ cho TATC 7A2. 0 trùng GV / 0 vi phạm giờ nghỉ / 0 t5 sáng+t1 chiều / phòng Tin ≤3; tiết trống GV 77→78; buổi trái HS 181→202.
- Ghi web: thêm ô ghim, xoá khoá ô (fixedOff.class + tkbUserOff) ở các ô đó, chỉ THÊM khoá còn thiếu từ TKB 4 vào pccmMatrix/pccmTietMatrix/pccmGioihanMatrix/tkbLessonTeachers/tkbLessonRooms + 7 dayGhep. Có chặn nếu `_updatedAt` khác bản đã tải. Sao lưu localStorage (trình duyệt trong app) `TKB_BACKUP_BEFORE_RELINK::af5ldw7i8y6`.
- Kiểm tra web sau khi tải lại: 2381 tiết, 95 tiết liên kết; "Kiểm tra ràng buộc — 542 luật, 38 chưa đạt" — cả 38 là "AI tiết đôi ≥ 1" khối 8/9 (TKB 6 chưa có tiết AI nào, có từ trước, không liên quan).

## 2026-11-12 THCS Quang Trung (obo2ow4q6d4) — CP-SAT local, môn liên kết cuối buổi — ĐÃ GHI vào kho

- **Yêu cầu chủ dự án**: giữ mọi luật cũ; thêm luật "môn liên kết gom buổi hoặc nằm cuối buổi, không xen giữa chính khoá".
  Nhóm ngoài chính khoá: AVNN, IC3, KNS, STEM, TCTA, AI, TS10 (trong mỗi buổi các môn này phải là đoạn cuối liền nhau hoặc cả buổi).
- **Script**: `scratch/quangtrung/` — `solve_qt.py` (CP-SAT, đọc `live.json` = DATA trang; luật: ô nghỉ lớp/GV/môn, ghim, giới hạn/ngày,
  allowMorning, oneSessionPerDay, tiết đôi min, nhóm không chung buổi, ghép 2 GV, GV maxPeriods/maxDays/maxSessions), `verify_qt.py` (kiểm độc lập).
- **Kết quả**: giữ đủ 95 ghim thì tối thiểu 3 buổi xen (chứng minh OPTIMAL); thêm 1 GV liên kết bất kỳ nhóm vẫn ≥2. Chủ dự án đồng ý
  BỎ 7 ghim (`scratch/quangtrung/unpin.json`: 6A2 TCTA, 6A3 TCTA, 7A4 MT, 7A5 AVNN, 9A1 AI, 9A1 CN, 9A6 AI) → 0 buổi xen.
- **Đã ghi kho 12/11**: 749 tiết, 88 ghim; GV 272 buổi, 8 buổi 1 tiết, 17 tiết trống, 0 trống đôi (lịch cũ: 264/0/20/0, 30 buổi xen).
  Web "Kiểm tra ràng buộc": 287 luật, 0 chưa đạt. Sao lưu lịch cũ: localStorage `TKB_BACKUP_BEFORE_CPSAT::obo2ow4q6d4` (trình duyệt trong app)
  + `scratch/quangtrung/backup_before_cpsat_*.json`.
- **Ghi lại lần 2 (12/11, cùng ngày)** — gỡ buổi GV 1 tiết: bỏ thêm ghim 7A2 STEM thu2|chieu|3 (`unpin8.json`), phạt buổi 1 tiết ×1000
  (`--wsingle 1000 --hint`). Kết quả: 0 buổi 1 tiết, 265 buổi, 15 tiết trống, 0 trống đôi, 0 buổi xen; 749 tiết, 87 ghim; web 287 luật 0 chưa đạt.
  Sao lưu bản lần 1: localStorage `TKB_BACKUP_BEFORE_CPSAT2::obo2ow4q6d4`. Giữ ghim 7A2 STEM thì tốt nhất còn 2 buổi 1 tiết (GEMS1).
- **Ghi lại lần 3 (12/11)** — thêm luật "mỗi môn tối đa 2 tiết/buổi" (`--max2`); bỏ thêm ghim 7A2 IC3 thu4|chieu|3 + 8A1 MT thu4|chieu|3
  (`unpin10.json`; giữ 2 ghim này thì tối thiểu 2 buổi xen). Kết quả `web_tkb_G.json`: 0 lỗi, 0 xen, 0 buổi 1 tiết, 262 buổi, 19 trống,
  1 trống đôi; 749 tiết, 85 ghim; web 287 luật 0 chưa đạt. Sao lưu bản lần 2: `TKB_BACKUP_BEFORE_CPSAT3::obo2ow4q6d4`.
  Luật 2 tiết/buổi cũng CHƯA có trong Yêu cầu của kho.
- **Ghi lại lần 4 (12/11)** — cấm cứng 2 tiết trống liền (`--nogap2`) và buổi GV 1 tiết (`--nosingle`), giữ `--max2`, `unpin10.json`.
  `web_tkb_I.json`: 0 lỗi, 0 xen, 0 buổi 1 tiết, 0 trống đôi, 265 buổi, 20 trống; 749 tiết, 85 ghim; web 287 luật 0 chưa đạt.
  Sao lưu bản lần 3: `TKB_BACKUP_BEFORE_CPSAT4::obo2ow4q6d4`.
- Luật "môn liên kết cuối buổi" CHƯA có trong engine Cherry/Yêu cầu của kho — bấm Cherry trên web có thể xếp xen lại.

## 2026-11-09 CHỮA CHÁY: TẢI Cherry.zip THAY Cherry.exe — ĐÃ DEPLOY (Netlify + tkbcherry.com)

- **Chủ dự án**: "chữa cháy bằng cách thay vì tải trực tiếp exe thì đóng gói nó vào zip thử" (Cherry.exe chưa ký số, nhiều máy/trình duyệt
  chặn tải .exe). Hướng lâu dài là Microsoft Store (MSIX do Microsoft ký): đăng ký nhà phát triển cá nhân bị lỗi 400 phía Microsoft ở bước
  cuối (`PartnerIntegrationService … 400`, nhiều nước gặp từ cuối 10/2026) — đã gửi thư `storesupport@service.microsoft.com` 09/11, chờ trả lời.
- **`Cherry.zip`** chỉ chứa đúng `Cherry.exe` đang đăng (build 20261030-014806-b014f8da, sha1 `ddc252fa…`); zip 93.644.214 byte, sha1 `27d214c5…`.
  `/download/Cherry.exe` + `cherry-latest.json` + gói app tự cập nhật GIỮ NGUYÊN (máy đã cài vẫn tự cập nhật như cũ).
- **Bridge** (`web/pages/tkb-rust-bridge.js`): `AGENT_DOWNLOAD_URL` + `LOCAL_SOLVER_DOWNLOAD_URL_DEFAULT` → `…/download/Cherry.zip`, thuộc tính
  `download` = `Cherry.zip`, hướng dẫn "Mở file Cherry.zip vừa tải, bấm đúp Cherry.exe bên trong. Windows hỏi thì chọn Run…". Nút vẫn ghi
  "Tải về Cherry.exe". Test `planner_solver_target_toggle_node` 39/39. `run_tests.py`: 6 test JS "mới hỏng" (`planner_ghep_stale_pin`,
  `planner_teacher_code_nfc`, `planner_constraint_audit_stale_class`, `planner_fixed_chao_co_survives_load`, `planner_lesson_block_*`) hỏng y hệt
  trên HEAD trước khi sửa — không do thay đổi này.
- **Netlify** (site `tkbcherry`): bản NHÁP `6af1e5fe276f5d5f3d347615` = 69 file bản đang đăng (`6ae40727…`, 30/10) + `/download/Cherry.zip` + bridge
  Netlify (bản đang đăng sửa đúng 4 chuỗi như trên) + `_redirects`/`_headers` dựng lại từ `build_netlify.py` ở `de07534` (thư mục build `cmnweb19`
  đã mất). Đã so nháp với trang thật: chuyển hướng `/`, `/login`, `/super-admin`… → `/app`, `/api/health` proxy, header bảo mật, `/download/*`
  attachment — giống hệt. Tạo bằng API Netlify (`scratch/cherry-zip/nf.py`, token từ đăng nhập `netlify` CLI, không in). Auto mode CHẶN Claude
  publish (restore) bản nháp.
- **tkbcherry.com**: stage `scratch/cherry-zip/stage/` = bridge live (tải bằng curl, bỏ CR) ghép 3 chiều với phần sửa; kiểm
  diff(bản mới, bản deploy) == diff(HEAD, live) (live vẫn thiếu f3679c3).
- **Chủ dự án chạy**: `python scratch/cherry-zip/run.py` → (1) publish nháp Netlify + kiểm sha1 zip/bridge trên trang thật, (2) `deploy-files.py`
  preflight + deploy bridge (backup `cherry-zip-20261109`, `--no-restart`). Rollback tkbcherry.com:
  `python deploy.py files rollback cherry-zip-20261109 web/pages/tkb-rust-bridge.js`; rollback Netlify: restore deploy `6ae4072712ca1de0088e922a`.
- **ĐÃ DEPLOY 09/11** (chủ dự án chạy `! python scratch/cherry-zip/run.py`): Netlify đăng `6af1e5fe…`, sha1 Cherry.zip + bridge Netlify
  trên trang thật khớp bản dựng; tkbcherry.com bridge remote trước `f323d790…` (= bản 08/11) → `bd3998d5…`, sha256 live == stage. `/` → `/app`,
  `/api/health` 200 trên Netlify sau khi đăng.
- **Giới hạn**: zip chỉ tránh được chặn TẢI file .exe (bộ lọc trình duyệt/mạng/diệt virus chặn theo đuôi). Giải nén ra vẫn mang Mark of the Web
  → SmartScreen vẫn hỏi (More info → Run anyway); máy bật Smart App Control vẫn chặn exe/.pyd chưa ký. Hết hẳn chỉ khi ký số (Store/OV).

## 2026-11-08 (lượt 2) TRANG CHỦ = TRANG GIỚI THIỆU + THẺ ĐĂNG NHẬP; /about CHUYỂN VỀ / — ĐÃ DEPLOY

- **Chủ dự án**: "trang chủ là trang about luôn chứ ta :D" (sau khi deploy lượt 1 bên dưới).
- **`web/index.html`** ghép bằng script (scratchpad `build_home.py`): head + thân của `/about` lượt 1, hero đổi thành 2 cột (`.ab-hero--home`,
  `.ab-hero-grid`): trái chữ + nút "Đăng ký trường" / "Nhắn Zalo", phải **thẻ đăng nhập cũ** (so từng dòng sau khi bỏ thụt lề: 76/76 dòng giống hệt),
  bọc `<div class="auth-home ab-login">` để các rule `.auth-home .auth-card…` của `auth.css` vẫn áp; KHÔNG đặt `auth-body` lên body (rule đó khoá
  `height:100dvh; overflow:hidden`). Nạp lại đủ 4 CSS + 6 script của trang đăng nhập cũ (khoá `?v=` không đổi). Liên kết `/#authCard` → `#authCard`;
  script nhỏ cuối trang: bấm phần tử `[data-auth-tab]` thì click tab tương ứng của thẻ (auth.js không đổi). Ảnh màn Sắp xếp nằm dưới hero.
- **`web/about/index.html`** = trang chuyển hướng về `/` (meta refresh 0 + `location.replace`, canonical `/`, `noindex`). `web/auth.css` trả về bản
  02/11 (sha `6aab167a…`, gỡ rule `.auth-about-link` của lượt 1). `about.css`: CSS hero 2 cột, tab thẻ `nowrap` (Be Vietnam Pro rộng hơn Outfit làm
  "Đăng ký trường" xuống dòng ở 390 px), menu ≤380 px thu nhỏ (logo + chữ đè nút Đăng nhập ở 320 px — lỗi có cả ở /about lượt 1).
- **Kiểm (máy chủ thử cổng 2399, Chrome headless)**: 1254×700 + 390×844 + 320×700 không tràn ngang; nút hero "Đăng ký trường" → tab Đăng ký, nút menu
  "Đăng nhập" → tab Đăng nhập, Quên mật khẩu ↔ Quay lại đúng; **đăng nhập thật** tài khoản trường mẫu từ trang chủ mới → `/school-portal`;
  `/about` → `/`. `node --test` `auth_activation_grant_one_year_node` 4/4; `auth_mobile_layout_node` 2/3 — ý hỏng là khoá `auth.css?v=` cũ, đã hỏng
  trong `docs/test-baseline.json`.
- **Deploy**: `python scratch/about-deploy/run2.py` (4 file, backup `home-20261108`, `--no-restart`). Rollback về lượt 1:
  `python deploy.py files rollback home-20261108 web/index.html web/auth.css web/about/index.html web/about/about.css` (có restart).
- **ĐÃ DEPLOY 08/11** (chủ dự án chạy `!`): preflight remote = bản lượt 1 (index `44df393f…`, auth.css `6096ad48…`, about `d1d96daf…`,
  about.css `f92c83af…`); live khớp local cả 4 (index `819b2da8…`, auth.css `6aab167a…`, about `5e3b1780…`, about.css `c2af0bb2…`).
  Chrome hồ sơ mới: `/about` → `/`, không tràn ngang (1280/390), font + 4 số đúng, nút Đăng ký/Đăng nhập đổi tab đúng (không gửi form
  trên production). `/school-portal`, `/privacy`, `/terms`, ảnh 200.

## 2026-11-08 TRANG GIỚI THIỆU /about LÀM LẠI THEO BỐ CỤC qtm.vn + LINK "GIỚI THIỆU" Ở TRANG CHỦ — ĐÃ DEPLOY (rollback rồi deploy lại cùng ngày)

- **Chủ dự án**: "tham khảo qtm.vn thiết kế lại web chúng ta biết đâu đăng ký được startup". Đã nói rõ: đơn Claude Startups bị
  từ chối vì chưa có pháp nhân để xác minh, trang đẹp hơn không đổi được điều đó (qtm.vn cũng không ghi MST). Chủ dự án chọn:
  **trang chủ giữ trang đăng nhập gọn (02/11)**, làm lại `/about` theo bố cục qtm.vn; chỉ dùng số liệu thật, ý kiến thầy cô thật
  (chưa gửi → chưa có mục này), ảnh chụp phần mềm với dữ liệu mẫu; **chưa có pháp nhân** → ghi "dự án độc lập của người sáng lập,
  tự đầu tư", không ghi "startup thành lập 12/2025", JSON-LD bỏ `foundingDate`.
- **`web/about/index.html`** (viết lại, tiếng Việt + khối "In English") + **`web/about/about.css`** (mới, lớp `ab-*`, font Be Vietnam Pro
  vì Outfit thiếu bộ chữ tiếng Việt): thanh liên hệ trên cùng → menu dính → hero + ảnh màn Sắp xếp → dải số liệu → 6 thẻ tính năng →
  ảnh phần mềm theo tab (Yêu cầu / Phân công / In TKB, không JS thì hiện cả 3) → 4 bước bắt đầu → Về chúng tôi + bảng thông tin →
  lời mời liên hệ → chân trang 3 cột. `public-site.css` không đổi (privacy/terms vẫn dùng).
- **Số liệu trên trang đều kiểm được**: 27 loại yêu cầu (đếm menu Yêu cầu: 11 GV + 12 môn + 3 cố định + 1 giới hạn số tiết/thời điểm),
  75 lớp / ~2.200 tiết/tuần (trường lớn nhất, đã ghi từ 07/10), ⏱ 1–3 phút/lượt. **Số dùng thật** (classifier chặn Claude đọc kho
  production → chủ dự án chạy `! python scratch/about-deploy/stats.py`, chỉ đọc sqlite `mode=ro`): 79 tài khoản trường, 65 kho có ≥1 tiết
  (2.293 lớp, 61.338 tiết). Bỏ 5 kho < 10 tiết/lớp (`510b6f8ac81`, `f93cab980e1`, `4afb620fa41`, `0vt12dq6431`, `5fe3d1177b1`),
  `claudetest30` (bản sao thử), `default` (TKB 1 của Tân Phú Trung, trùng `af5ldw7i8y`) → 58 trường / 2.040 lớp / 58.532 tiết.
  Chủ dự án duyệt **số làm tròn** đăng lên dải số liệu: "Hơn 50 trường", "~2.000 lớp", "Hơn 55.000 tiết mỗi tuần" + "27 loại yêu cầu"
  (chừa chỗ cho kho thử chưa nhận ra, vd `7ff06d42ec1` 6 lớp/38 GV, `a31c3ff6fd1`, `c1619c9a521`). Bẫy của script: tên trường
  trống vì mã kho ≠ khoá registry; nhóm phiên bản bằng cắt mọi chữ số cuối (đúng hơn là `id[:10]`); đếm ô chuỗi nên là cận dưới.
- **Ảnh** `web/assets/about/tkb-{planner,rules,assignment,print}.jpg` (JPEG vì Rust `is_public_static_file` không phục vụ .webp):
  chụp từ app thật chạy cục bộ — `rust_api/target/release/tkb_rust_api.exe` (bản 17/08) với `TKB_APP_ROOT`=repo, `TKB_DB_PATH` ở
  scratchpad, cổng 2399; trường mẫu = `rust_api/fixtures/sample-data.json` (22 lớp) **đổi toàn bộ 43 tên/mã GV sang tên giả**
  (kiểm 0 mã/tên cũ còn sót), xếp bằng ▶ FET trong trình duyệt (627/627 tiết); chụp Chrome headless 2x qua CDP.
- **Trang chủ** `web/index.html`: nút "Giới thiệu phần mềm →" dưới khẩu hiệu + "Giới thiệu" ở chân trang; CSS `.auth-home .auth-about-link`
  trong `web/auth.css` (chỉ thêm). Thẻ đăng nhập/đăng ký không đổi.
- **Kiểm**: Chrome headless 1254×700 (2x) và 390×844 mobile: không tràn ngang (scrollWidth = 390), tab ảnh đổi đúng, font tiếng Việt nạp.
  `run_tests.py` cây chính: đúng 6 [MOI HONG] cũ của 02/11 (phanmon.js CRLF); worktree sạch HEAD + đúng các file này: 145 pass / 22 fail,
  "Khong co test nao moi hong so voi moc chuan". Không test nào đọc `web/about/` (chỉ `auth_mobile_layout_node` đọc `auth.css`, fail sẵn).
- **ĐÃ DEPLOY 08/11** (chủ dự án chạy `! python scratch/about-deploy/run.py`): preflight remote = đúng bản 02/11 (index `434217f1…`,
  about `6a45ee44…`, auth.css `6aab167a…`), 5 file mới MISSING → NEW; `--no-restart`, backup `/root/tkb-backups/about-20261108/`.
  Live (curl GET) khớp sha local cả 8 file (index `44df393f…`, auth.css `6096ad48…`, about `d1d96daf…`, about.css `f92c83af…`).
  Chrome hồ sơ mới: `/about` không tràn ngang (1280 và 390), Be Vietnam Pro nạp, 4 số đúng, tab hiện; trang chủ có nút Giới thiệu,
  thẻ đăng nhập còn, h1 không bị cắt. Rollback 3 file sửa: `python deploy.py files rollback about-20261108 web/index.html web/auth.css web/about/index.html`.
- **ROLLBACK 08/11** (chủ dự án tự chạy đúng lệnh rollback trên, có restart, `active`): live lại đúng bản 02/11 (index `434217f1…`,
  auth.css `6aab167a…`, about `6a45ee44…`, đã curl đối chiếu). 5 file mới (`web/about/about.css`, `web/assets/about/*.jpg`) vẫn nằm trên
  VPS nhưng không trang nào trỏ tới. Chủ dự án không nói lý do.
- **DEPLOY LẠI 08/11** (chủ dự án chạy lại `! python scratch/about-deploy/run.py`): preflight remote = bản 02/11 cho 3 file sửa, 5 file mới
  đã có sẵn (sha = local). Cùng tên backup `about-20261108` nên `cp -p` ghi lại đúng bản 02/11 vào backup → lệnh rollback ở trên vẫn đúng.
  Live khớp sha local (index `44df393f…`, auth.css `6096ad48…`, about `d1d96daf…`). **Live = repo HEAD.**

## 2026-11-08 CHERRY AGENT TRÊN MÁY KHÁC: CHROME CHẶN/HỎI QUYỀN "ỨNG DỤNG TRÊN THIẾT BỊ" (ĐÃ DEPLOY) + KÝ SỐ CHERRY.EXE

- **Chủ dự án**: "Cherry.exe trên máy khác: Chrome chặn cài đặt và đường dẫn check theo máy của tôi" → "dùng chứng chỉ ký số
  ký được không? máy khác thấy Cherry bật mà web không nhận".
- **Đường dẫn**: KHÔNG ghi cứng — `install.ps1` cài vào `%LOCALAPPDATA%\Cherry` của từng người dùng, `cherry-local://` + lối tắt
  theo thư mục đó, `cherry_local_solver.py` dò đường dẫn tương đối. `C:\Users\Cherry\…` chỉ nằm trong `co_filename` của .pyc
  (dựng ở `%TEMP%\cmnb21`), không dùng khi chạy; Cherry.exe phát trên Netlify (sha `1dc678a5…`) không chứa chuỗi đó.
- **Ký số**: Cherry.exe `NotSigned`, .pyd ortools cũng không ký → Chrome cảnh báo tải, SmartScreen, Smart App Control (Win 11 bật)
  chặn hẳn. Chứng chỉ của chủ dự án trên máy (Ban Cơ yếu Chính phủ, cá nhân công vụ THCS Củ Chi) chỉ có EKU Client Auth /
  Secure Email / Smart Card Logon — KHÔNG ký mã được. Cần chứng thư Code Signing (Azure Trusted Signing / OV-EV) — chờ chủ dự án.
- **Web không nhận Cherry**: Cherry trả đúng (GET health + preflight `Access-Control-Request-Private-Network` → 200/204 với ACAO
  tkbcherry.com + `Allow-Private-Network`). Nguyên nhân: Chrome Local Network Access — trang https phải được cho phép "truy cập
  ứng dụng và dịch vụ trên thiết bị" mới gọi 127.0.0.1; probe huỷ sau 1,5 s làm mất hộp hỏi, hộp thoại báo nhầm "hãy mở Cherry".
  Sửa bridge: `localNetworkPermissionState()` (thử `loopback-network`, `local-network-access`, `local-network`); `prompt` → probe
  127.0.0.1 chờ tới 45 s + dòng "bấm Cho phép" trong hộp; `denied` → hộp `blocked` "Chrome đang chặn Cherry Agent" chỉ đường Cài
  đặt trang web (không nút tải/mở). Test toggle 39/39, `run_tests.py` không mới hỏng. Commit 2a44ae2 (nhánh agent 071e20c). CHƯA
  thử trên Chrome thật (extension mất kết nối). Deploy `scratch/agent-deploy/run.py`: preflight `fbd346db…`, live `f323d790…`,
  backup `/root/tkb-backups/agent-lna-20261108/`.

## 2026-11-02 ĐẨY NỐT 17 FILE SỬA DỞ LÊN GITHUB (CHƯA DEPLOY gì thêm)

- **Chủ dự án**: "tôi muốn đưa dự án này lên github". Repo đã có sẵn (`thoikhoabieucherry/TKBCherry`, riêng tư),
  nhánh làm việc `cursor/cherry-v3-speed-teacher-stats-a03d` đã đẩy đủ; chủ dự án chọn commit 17 file sửa dở của các phiên
  trước và đẩy lên nhánh này. **Không đụng `main`** (main trên GitHub dừng ở 20/08, sau nhánh này 61 commit; 28 commit FET
  19–20/08 chỉ nằm trên main, chưa từng được gộp).
- Nội dung commit (không phải viết mới phiên này):
  - `tools/cloud-run/*` + `solver_runtime/tests/test_cloud_run_deploy_assets.py`: mặc định đổi sang project
    `project-8ce8bf36-3ba7-430f-8f7`, service `cherry-solver`, repo ảnh `cherry-images`, SA `cherry-invoker@…`/`cherry-runtime@…`,
    nhãn `app=cherry`; `deploy.ps1` không còn vùng phụ mặc định, lần tạo service đầu bỏ `--no-traffic`, cấp quyền invoker
    TRƯỚC canary; `deploy-and-pin.ps1` đọc URL từng vùng bằng `gcloud run services list` thay vì ghi cứng.
    **Phiên này KHÔNG xác minh** service đó đang chạy hay VPS đã ghim sang project này — `CURRENT_STATE.md` vẫn ghi project
    `29291bde` (bị đình chỉ 23/10). Kiểm tra trước khi chạy bất kỳ script deploy nào.
  - `web/pages/tkb-constraints.js` (+ cache-bust trong `sapxep.html`): Yêu cầu cố định của lớp không còn "vay" số tiết
    từ khối khác khi Tiết chuẩn đúng khối = 0 (lớp 9/10 trường `0adf9782362`: CNghệ khối 9 = 0 → tổng 31 thay vì 30), có test
    mới trong `planner_subject_limit_semantics_node.test.js`. **Chưa rõ đã deploy** — so bản live trước khi deploy.
  - 2 test mới `planner_ghep_session_limit_node` (01/10) và `planner_ghep_teacher_grade_label_node` (30/09);
    `.gitignore` chặn `/scratch_*`, `/cloud_e2e_result*.json`, `/cloud_run_profiles*.json` ở gốc; AGENTS.md thêm luật giữ
    gốc repo sạch; archive tháng 9 bổ sung các mục 30/09 bị sót.
- Đổi 6 file từ CRLF về LF trước khi commit (chỉ mục là LF) để diff chỉ còn thay đổi thật (904+/59−).
- **Bẫy test trên máy này**: `run_tests.py` ở thư mục làm việc báo 6 "MỚI HỎNG" (`planner_constraint_audit_stale_class`,
  `planner_fixed_chao_co_survives_load`, `planner_ghep_stale_pin`, `planner_lesson_block_impossible_min`,
  `planner_lesson_block_standard_periods`, `planner_teacher_code_nfc`) vì `web/pages/phanmon.js` trên đĩa là CRLF
  (`git ls-files --eol` = `i/lf w/crlf`). Kiểm chứng: worktree sạch của HEAD + áp đúng 17 file này → "Khong co test nao moi
  hong so voi moc chuan".

## 2026-11-02 TRANG CHỦ TRỞ LẠI TRANG ĐĂNG NHẬP GỌN (như trước 07/10) — ĐÃ DEPLOY (cả vá tiêu đề bị cắt)

- **Chủ dự án**: "tôi đã thiết kế trang chủ để xin startup của claude ko được, giờ trang chủ rối quá thiết kế lại cho tôi như cũ cũng được".
- **`web/index.html`** = bản `9637942` (trước landing 07/10: logo + khẩu hiệu + hình minh hoạ bên trái, thẻ đăng nhập bên phải, chân trang
  một dòng). Thẻ đăng nhập/đăng ký/quên mật khẩu giống hệt từng byte (đã `cmp`), cùng script + CSS, chỉ bớt `public-site.css`; `auth.css` không
  đổi từ 08/2026 nên giao diện đúng bản cũ. Bỏ nav, hero tiếng Anh, chip, 4 mục Product/About/Technology/Contact, JSON-LD.
- **Khác bản cũ, cố ý**: (1) giữ meta description/canonical/OG bằng tiếng Việt (ẩn; để Google và xem trước link Zalo không mất mô tả);
  (2) chân trang thêm "Bảo mật · Điều khoản" vì form đăng ký thu email + SĐT.
- **`/about`, `/privacy`, `/terms` giữ nguyên**, chỉ đổi thanh trên: bỏ `/#product`, `/#technology`, `/#contact` (sẽ thành link chết), thêm
  Privacy/Terms; "Đăng nhập" `/#authCard` vẫn đúng vì trang cũ có `id="authCard"`. `/about` không còn link từ trang chủ, vẫn trong sitemap.
- **Lệch key live**: live đang nạp `shared/auth.js?v=20260823-default-first-v1`, repo `?v=20260904-grant-1year-v1` (test
  `auth_activation_grant_one_year_node` cần key mới). Deploy bản repo vẫn nhận đúng file `auth.js` đang có trên VPS (query chỉ để bust cache,
  static `no-store`). `auth.js` live KHÁC local (sha `dc379744…` vs `3e3d833b…`) — chuyện cũ, phiên này không đụng.
- **Kiểm**: Chrome headless qua `http.server` cổng 8799: 1366×768, 1920×1080, và 390×1400 trong iframe (`--window-size` dưới ~500 px bị Chrome
  chạy ẩn nới rộng rồi cắt ảnh, không phải lỗi trang). Live `/about`, `/privacy`, `/terms` đối chiếu `curl` + bỏ CR khớp HEAD (about = HEAD + "Team").
- **Test** (lượt vá tiêu đề chạy lại nhóm `js-e2e`, nhóm duy nhất đọc `auth.css`: cùng 6 test, không thêm): `run_tests.py` 140 pass / 27 fail, báo 6 [MOI HONG] (`planner_constraint_audit_stale_class`, `planner_fixed_chao_co_survives_load`,
  `planner_ghep_stale_pin`, `planner_lesson_block_impossible_min`, `planner_lesson_block_standard_periods`, `planner_teacher_code_nfc`): KHÔNG do việc này —
  `web/pages/phanmon.js` ở cây chính là CRLF, bộ cắt hàm của test cần LF ("khong thay ket thuc ham"). Worktree sạch HEAD + đúng 4 file HTML mới: cả 6 pass,
  `auth_activation_grant_one_year` pass. `auth_mobile_layout` (key `auth.css`) fail sẵn theo `docs/test-baseline.json`.
- **Lỗi cũ thấy trên cả bản live, KHÔNG sửa**: ô tick "Ghi nhớ đăng nhập" nằm tách dòng với nhãn của nó và "Quên mật khẩu?" xuống dòng riêng
  (`.auth-form label{display:grid;width:100%}` thắng `.auth-remember`). Trên điện thoại phải vuốt qua hình minh hoạ mới tới thẻ đăng nhập (đúng bản cũ;
  landing 07/10 từng đưa thẻ lên màn đầu).
- **ĐÃ DEPLOY 02/11** (chủ dự án chạy `!` — classifier chặn Claude, kể cả `preflight`): `python scratch/homepage-deploy/run.py`, 4 file HTML,
  `--no-restart`, backup `/root/tkb-backups/homepage-20261102/`. Rollback `python deploy.py files rollback homepage-20261102 <4 file>` (có restart).
  Preflight remote khớp bản đã đối chiếu; live sha = local cả 4 (index `434217f1704d45e9`, about `6a45ee44b697a2a9`, privacy `5c60cf2d58f59b6b`,
  terms `be9467f0fb4ba661`); `/`, `/about`, `/privacy`, `/terms`, `/robots.txt`, `/sitemap.xml`, `/api/health` 200.
- **Kiểm live bằng CDP** (Chrome chạy riêng, không gửi form; `scratchpad/live_check.mjs`): 1366×768, 1920×1080, 390×844 mobile thật: 0 phần tử landing, không tràn
  ngang, tab Đăng ký/Đăng nhập + Quên mật khẩu/Quay lại đổi đúng, `/#authCard` cuộn tới thẻ, 3 trang phụ hết link chết, 0 JS exception. Log lỗi duy nhất: 401
  `/api/auth/registry` khi chưa đăng nhập (`shared/auth.js` gọi; script không đổi so với trước).
- **LỖI PHÁT HIỆN SAU DEPLOY — tiêu đề "Cherry Schedule" mất chữ r** ở LẦN TẢI ĐẦU, mọi màn ≥1100 px (tái hiện chắc chắn: hồ sơ Chrome mới + tắt cache; 1366: khung 330 / chữ 365,4).
  `auth.css` `@media ≥1100` có `.auth-home .auth-panel-brand h1 { max-width: 12ch }`: `ch` tính theo font dự phòng khi Outfit (Google Fonts, `display=swap`) chưa về và Chrome
  giữ nguyên số đó sau khi font về; chữ gradient (`background-clip: text`) không vẽ ngoài khung nên mất chữ cuối. Có font trong cache hoặc đổi cỡ cửa sổ thì đúng — vì vậy ảnh thử đầu
  (1366, 1920) không lộ. Có sẵn từ 08/2026; landing 07/10 che đi bằng `.auth-landing .auth-panel-brand h1` trong `public-site.css`, khôi phục trang cũ làm nó lộ lại.
  **Vá**: `max-width: none` (h1 vốn `nowrap` + `width: max-content`, rule chỉ áp `.auth-home` = trang chủ, không đụng school-portal/super-admin, `?v=` không cần đổi vì static `no-store`).
  Sau vá, cold load bản local: 1100/1366/1536/1920 khung = chữ. Test mới trong `auth_mobile_layout_node`: "homepage title width never depends on ch units" (bắt đúng CSS cũ, pass CSS mới).
  **ĐÃ DEPLOY 02/11** (chủ dự án chạy `!`): `python scratch/homepage-deploy/run2.py`, `web/auth.css`, `--no-restart`, backup `/root/tkb-backups/homepage-title-20261102/`,
  remote trước `5f0e12ec…` (= local trước khi vá), live sau `6aab167aa96e5281` khớp. Cold load live (hồ sơ mới, tắt cache): 1100/1366/1536/1920 khung = chữ, `max-width: none`;
  chạy lại `live_check.mjs` không đổi; `/school-portal`, `/super-admin`, `/api/health` 200. Rollback `python deploy.py files rollback homepage-title-20261102 web/auth.css` (có restart).
- **Handoff**: chuyển 28 mục tháng 10 sang `docs/archive/PROJECT_HANDOFF_2026-10-01_2026-10-31.md`, gồm mục 26/10 trước đó chưa từng được commit.
- **Còn trong cây làm việc** (có từ 26/10, không phải việc phiên này, chưa commit): `.gitignore`, `AGENTS.md`, `tools/cloud-run/*`,
  `web/pages/sapxep.html`, `web/pages/tkb-constraints.js`, 2 test ghép; mục 26/10 ghi là đã commit nhưng không thấy trong lịch sử nhánh.

## 2026-11-01 TKBCHERRY.COM: Ô ⏱ 1 / 2 / 3 PHÚT CHO CHERRY + TỐI ƯU (ĐÃ DEPLOY) + DỪNG = DỪNG HẲN

- **Chủ dự án**: "thêm yếu tố thời gian: mặc định 2 phút, tùy chọn 1 đến 3 phút… bấm dừng thì dừng hẳn hay CP-SAT vẫn tối ưu?".
- **Bridge** (`initSolveBudgetUi`, chỉ trang có máy chủ — Netlify có ô riêng trong overlay `local-planner.js`): `<label
  #tkbSolveBudgetWrap.tkb-solve-budget>` "⏱" + `<select #tkbSolveBudget>` 60/120/180 s ngay sau `#plannerTestWrap` (menu Tối ưu);
  đặt `window.__TKB_ENGINE_BUDGET_SECONDS` + `__TKB_ENGINE_FOCUS_BUDGET_SECONDS` (bridge đã đọc sẵn — override thắng mặc định
  Cherry 180 s / Tối ưu 120 s), nhớ ở `localStorage.TKB_ENGINE_BUDGET_SECONDS_V1` (giá trị lạ làm tròn về 1/2/3 phút). Áp cả Agent
  lẫn máy chủ, cả Mac; ẩn trong lưới nút điện thoại (vẫn 2 phút). **Cherry mặc định 180 → 120 s** theo chủ dự án.
- **Dừng**: engine đọc `TKB_SOLVER_STOP_FILE` mỗi 0,5 s (`Constructor._stop_requested`), lượt CP-SAT hỏi `stop_check` ở
  callback lời giải (lượt chưa có lời giải chạy hết `time_limit` 2–3,2 s) → dừng trong ~1–3 s, trả lịch tốt nhất; bridge chỉ áp
  khi tốt hơn. KHÔNG tối ưu tiếp sau khi Dừng.
- **Test**: toggle 37/37 (harness thêm `plannerTestWrap`, `fire(type)`; đếm riêng công tắc bằng `switchInserted`), `run_tests.py`
  không test mới hỏng. Commit bdd9b89 (nhánh agent 2d48513). Deploy `scratch/agent-deploy/run.py`: preflight remote
  `4b48ce53…`, live `fbd346db…` khớp, backup `/root/tkb-backups/agent-budget-20261101/`.
- **Đề xuất chờ chủ dự án chọn**: (1) vùng CP-SAT lớn khi còn buổi 1 tiết (sửa yếu điểm xếp mới trường > 60 lớp), (2) nhiều vùng
  CP-SAT song song (8 vs 16 luồng không khác → lõi rảnh), (3) nháp FET cho cả chế độ máy chủ.

