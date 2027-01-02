# Giao việc cho Dot: xếp thời khóa biểu theo yêu cầu của trường (TKB Cherry)

*Tài liệu tự đủ, viết ngày 12/12/2026. Bạn (Dot) không cần đọc mã nguồn app hay thư mục nào khác: mọi script cần dùng đều nằm ở
**Phụ lục**. Nếu có quyền đọc repo TKBCherry thì `docs/PROJECT_HANDOFF.md` ghi lịch sử từng trường.*

---

## 1. Việc của bạn

Chủ dự án (người giao việc) quản lý phần mềm xếp thời khóa biểu **TKB Cherry** (tkbcherry.com) cho các trường THCS. Khi một trường
gửi yêu cầu, bạn:

1. nhận **file `.cherry`** (bản xuất toàn bộ dữ liệu của một TKB) cùng yêu cầu: Excel phân công chuyên môn (PCCM), văn bản yêu cầu,
   hoặc tin nhắn kiểu "cô X nghỉ thứ 3";
2. áp yêu cầu lên dữ liệu bằng script;
3. giải lại TKB bằng CP-SAT (OR-Tools) với `solve.py`;
4. kiểm tra độc lập bằng `verify.py`;
5. đóng gói thành file `.cherry` mới và báo cáo ngắn bằng tiếng Việt.

Chủ dự án tự nhập file `.cherry` vào app (nút "File .cherry"). Bạn **không** sửa mã app, **không** đăng nhập máy chủ,
**không** gửi dữ liệu trường cho dịch vụ nào khác.

---

## 2. Quy tắc bắt buộc

1. **Dữ liệu trường là dữ liệu thật** (họ tên giáo viên, lớp). Chỉ để trong thư mục làm việc, không đưa lên dịch vụ ngoài, không commit vào git.
2. **Giữ 100% ô ghim** (`{"fixed": true, ...}`). Chỉ thả ghim khi chủ dự án cho phép, và ghi rõ từng ô đã thả trong báo cáo.
3. **Không tự nới luật**: ô nghỉ của giáo viên, luật "Yêu cầu" trong kho, giới hạn tiết. Nếu bài toán vô nghiệm, tìm đúng nguyên nhân (mục 8),
   đưa 2–3 phương án rồi **hỏi**.
4. **Chỉ đổi phần được yêu cầu.** "Giữ nguyên tắc cũ" nghĩa là giữ mọi luật trong kho và mọi luật riêng đã có trong `truong.json` của trường.
5. **Số liệu báo cáo phải lấy từ `verify.py`**, không ước lượng. Chưa có `LOI: khong co` thì chưa giao.
6. **Nhập `.cherry` sẽ THAY TOÀN BỘ kho** của trường. Luôn ghi rõ file nền là bản xuất ngày nào. Nếu trường đã sửa sau đó, các sửa đó sẽ mất.
7. **Việc chỉ làm file Excel PCCM thì chỉ sửa Excel.** Không giải lại TKB và cũng không đề nghị giải lại.
8. **Lưu đủ dấu vết từng lượt** (`prepN.py`, `curN.json`, log, `grid_X.json`, `store_X.json`) để làm lại được. Ghi rõ bản nào là bản cuối.

---

## 3. Cài đặt

```bash
mkdir -p ~/tkb_work/dot_kit && cd ~/tkb_work/dot_kit
# chép 7 file ở Phụ lục vào đây: solve.py verify.py finalize.py cherry_io.py prep_lib.py suc_chua.py lich_gv.py
python3 -m venv venv && venv/bin/pip install ortools openpyxl
PY="$HOME/tkb_work/dot_kit/venv/bin/python"
```

- Python ≥ 3.9 và `ortools` (đã chạy thử với ortools 9.15). Mỗi việc dùng một thư mục riêng, ví dụ `~/tkb_work/<truong>_<viec>/`.
  Chạy script bằng đường dẫn đầy đủ: `$PY ~/tkb_work/dot_kit/solve.py ...`.
- Lượt giải dài (600–2400 giây) thì chạy nền và ghi log: `... > run_A.log 2>&1`.
- `finalize.py` import `cherry_io.py`, nên hai file phải nằm chung thư mục. Trong `prepN.py`, thêm
  `sys.path.insert(0, '<đường dẫn dot_kit>')` để import `prep_lib`.

---

## 4. Dữ liệu

### 4.1 File `.cherry`
```json
{"format": "tkbcherry", "version": 1, "app": "tkbcherry.com", "schoolId": "<sid>", "schoolName": "THCS …",
 "exportedAt": "…", "summary": {…}, "data": { …KHO… }}
```
`sid` là mã kho của một TKB (ví dụ `abc12def3g6`). Mỗi TKB mới của trường có sid riêng. File `.cherry` giao lại phải mang **sid đích**.

### 4.2 Kho (`data`)

| Khoá | Ý nghĩa |
|---|---|
| `lop[]` | `{id: "L001", ten: "6A1", khoi: "Khối 6", diadiem: "Địa điểm 1"}`. Lưới TKB đánh khoá theo `id`, PCCM theo `ten` |
| `giaovien[]` | `{magv: "T.An", hodem, ten}`. Mọi luật và PCCM dùng `magv`. Excel của trường thường ghi họ tên, phải tự đối chiếu |
| `monhoc[]` | `{ma: "CN", ten: "Công nghệ"}`: mã môn ↔ tên đầy đủ |
| `mon[]` | tiết chuẩn theo khối: `{khoi, ten: <mã môn>, sotiet, gioihan}` (`gioihan` = số tiết tối đa/ngày) |
| `pccmMatrix` | `"6A1|Toán" → "T.An"`; `"GV1, GV2"` = hai GV cùng dạy (cả hai cùng bận) |
| `pccmTietMatrix` / `pccmGioihanMatrix` | ghi đè số tiết / giới hạn tiết mỗi ngày theo `Lớp|Môn` (giá trị là chuỗi) |
| `tkbLessonTeachers` | GV theo nhãn tiết: có cả `"6A1|CN"` lẫn `"6A1|Công nghệ"`. **Đổi PCCM thì phải sửa cả đây** (`prep_lib.set_teacher` đã lo) |
| `dayGhep[]` | Dạy ghép `{id, lop[], mon[], gv[], sotiet, gioihan, ten, viettat}`. **Nhiều lớp = một tiết học chung**: các lớp học cùng giờ, GV tính bận một lần. `gv: []` = tiết không có GV |
| `tkb` | lưới (4.3) |
| `tkbUserOff` | `{lopId: ["thu2|chieu|0", …]}`: ô lớp bị khoá, luôn đi cùng `tkbConstraints.fixedOff.class` |
| `tkbConstraints` | luật "Yêu cầu" (4.4) |

### 4.3 Lưới TKB
`tkb[lopId][thu2..thu7][sang|chieu]` là mảng 5 phần tử. **Vị trí 0..4 ứng với tiết 1..5** trên màn hình.

| Ô | Nghĩa |
|---|---|
| `"OFF"` | lớp không học |
| `""` / `null` | ô học đang trống (tiết bị đưa về "Chưa phân"). **`solve.py` từ chối lưới còn ô này**; lấp bằng `prep_lib.fill_holes` |
| `"Toán"`, `"Công nghệ"`, `"Toán 6A1"` | tiết thường. Nhãn có thể là mã môn, tên đầy đủ hoặc nhãn Dạy ghép |
| `{"fixed": true, "mon": "HĐTN"}` | **ô ghim** |

Khoá ô dùng trong luật: `"thu2|sang|0"` (thứ|buổi|vị trí 0..4). **Buổi chính** của lớp là buổi có nhiều tiết hơn trong tuần;
buổi còn lại là **trái buổi**. Thứ 7 thường `OFF` hết.

### 4.4 Luật trong kho (`tkbConstraints`) — `solve.py` và `verify.py` đều đọc

| Khoá | Tên trong app | Có trong solve/verify |
|---|---|---|
| `fixedOff.class/teacher/subject` | ô cấm của lớp / GV nghỉ / môn không xếp | ✔ |
| `teacher[gv].maxDaysSessions` | Giới hạn số ngày & buổi dạy/tuần | ✔ |
| `teacher[gv].maxPeriods` (`.sang/.chieu/.day`) | Giới hạn số tiết/buổi, /ngày | ✔ |
| `teacher[gv].maxMorningAfternoon` | Giới hạn số buổi sáng & chiều | ✔ |
| `teacher[gv].oneSessionPerDay` | Giới hạn buổi dạy (chỉ sáng / chỉ chiều / sáng hoặc chiều) | ✔ |
| `teacher[gv].noMorningP5AfternoonP1` | Không dạy cả tiết 5 sáng lẫn tiết 1 chiều cùng ngày | ✔ |
| `teacher[gv].oneLocationPerSession` | Chỉ dạy 1 địa điểm/buổi (địa điểm = `lop.diadiem`) | ✔ |
| `teacher[gv].gapBetweenLocations`, `moveAtBreak23/34` | Đổi địa điểm phải có tiết trống / chỉ ở giờ ra chơi | ✔ |
| `teacher[gv].maxOneMovePerSession` | Không di chuyển 2 lần/buổi | ✔ |
| `teacher[gv].mustTeach` | Vị trí phải có tiết dạy | ✔ |
| `subject[mã].byClass[lopId].lessonBlocks` | Số buổi có tiết liền (`{"2": {"min": 1}}`) | ✔ |
| `…avoidBreakPair23/34` | Tránh 2 tiết liền vắt qua giờ ra chơi | ✔ |
| `…sessionAllowed` | Giới hạn buổi của môn; mỗi ngày chỉ 1 buổi | ✔ |
| `…maxPeriods`, `maxPeriodsDay` | Giới hạn tiết/buổi, /ngày của môn | ✔ |
| `subjectGroup[nhóm].byClass[lopId].maxPeriods` | Nhóm môn tối đa N tiết/buổi (ví dụ Anh văn = TA + TABN) | ✔ |
| `subjectNoSameSession` | Các môn không học chung buổi | ✔ |
| `timeLimit[]` | Giới hạn theo thời điểm. **Lưu ý: `subjects` = số MÔN khác nhau, không phải số lớp** | ✔ (classes, subjects) |
| `subject[mã].globalLimit`, `subjectGroup[nhóm].globalLimit` | Số lớp học môn đó cùng tiết / cùng buổi | ✔ (classes) |
| `linkedDays`, `spacingDays`, `noSameDay`, `weeklySessionPeriods`, `maxSessions` của môn | | ✘ `solve.py` in `CANH BAO: luat chua mo hinh hoa` → phải kiểm tay hoặc bổ sung |

Luật **riêng của trường mà app chưa có** (sân GDTC, phòng Tin, luật chuyển cơ sở…) đặt trong file cấu hình `truong.json` (mục 6).

---

## 5. Quy trình

Ví dụ cho trường mẫu, sid đích `abc12def3g6`, việc "PCCM mới tháng 12":

```bash
W=~/tkb_work/mau_pccm1212 && mkdir -p $W && cd $W
K=~/tkb_work/dot_kit
```

**Bước 1. Nhận việc.** Xác định trường, **sid đích**, nguồn yêu cầu, ngày áp dụng, và loại việc:
(a) PCCM mới → xếp lại toàn trường (`--wmove 0..1`); (b) sửa nhỏ (đổi ngày nghỉ, thêm/bớt môn) → **ít thay đổi** (`--wmove 100`);
(c) trường tự sửa rồi xuất `.cherry` → giữ mọi ghim của trường, tối ưu phần còn lại; (d) chỉ làm Excel PCCM.
Nếu trường đã có `truong.json` từ lần trước thì dùng lại.

**Bước 2. Mở file nền.**
```bash
$PY $K/cherry_io.py unpack ~/Downloads/abc12def3g6.cherry base0.json
```
In ra số lớp, GV, ô ghim và **số ô trống `""`**. Có ô trống thì phải lấp ở bước 4.

**Bước 3. Kiểm bản nền.**
```bash
$PY $K/verify.py base0.json base0.json --cfg truong.json
```
Bước này liệt kê các vi phạm **có sẵn** trong lịch đang dùng (ví dụ 31 chỗ "vắt qua giờ ra chơi" mà trường vẫn chấp nhận). Báo cho chủ dự án.
Nếu chủ dự án muốn giữ thì thêm luật đó vào `bo_qua_luat` trong `truong.json`; muốn sửa thì để nguyên và solve sẽ sửa.

**Bước 4. Đọc yêu cầu → `prep1.py` → `cur1.json`.**
- Excel PCCM: tự viết `parse.py` đọc bằng openpyxl (mỗi trường một kiểu: ma trận lớp × môn, sheet từng môn với cột "LỚP DẠY" kiểu
  `"CN 8 từ 8a11 → 8a18"`, `"9a10,11,12"`). Ra danh sách `[Lớp|Mã, GV cũ, GV mới]`. **Đối chiếu chéo** các sheet và tổng tiết từng GV.
  Chỗ lệch, lớp không có, tên GV khớp nhiều người: **hỏi**.
- Áp bằng `prep_lib` (không sửa tay JSON):
```python
import sys; sys.path.insert(0, '/Users/<bạn>/tkb_work/dot_kit')
from prep_lib import *
D = load('base0.json')
set_teacher(D, '6A1', 'Toán', 'GV.A')            # đổi GV (pccmMatrix + tkbLessonTeachers)
teacher_off(D, 'GV.B', 'thu3')                   # nghỉ trọn thứ 3
teacher_off(D, 'GV.C', 'thu5', buoi='sang', tiet=(1, 2))
move_day_off(D, 'GV.D', 'thu5', 'thu3')          # "đổi nghỉ T5 thành T3" — không cộng dồn
remove_subject(D, 'ÔnTSAnh', lops=['9A1', '9A2'])# bỏ môn: xoá + khoá ô, xoá khoá PCCM
# fill_holes(D, load('store_lan_truoc.json'))    # lấp ô "" bằng tiết còn thiếu so với bản giao trước
teacher_rule(D, 'GV.E')['maxDaysSessions'] = {'maxSessions': 5}
save(D, 'cur1.json'); print_log()
```
- **Thêm tiết / tăng số tiết** (`solve.py` lấy số tiết từ số ô trên lưới): mở đúng số ô theo khung buổi của lớp bằng
  `add_lesson(D, '6A1', 'Tin', ['thu4|chieu|2'])` rồi để solve sắp lại. **Giảm tiết**: khoá ô (`lock_class_cell`).
- **Xếp lại toàn trường cũng KHÔNG xoá trắng lưới**: giữ nhãn cũ (chỉ đổi GV), rồi giải với `--wmove 0`.

**Bước 5. Kiểm khả thi nhanh.**
```bash
$PY $K/suc_chua.py cur1.json                     # GV cần nhiều tiết hơn số ô dạy được => chắc chắn vô nghiệm
```
Báo `VO NGHIEM` thì dừng, sang mục 8.

**Bước 6. Giải.**
```bash
$PY $K/solve.py 1200 --in cur1.json --cfg truong.json --w 12 --wmove 1 --nosingle --out A > run_A.log 2>&1
$PY $K/solve.py 1200 --in cur1.json --cfg truong.json --w 12 --wmove 1 --nosingle --hint grid_A.json --out B > run_B.log 2>&1
```

| Cờ | Ý nghĩa |
|---|---|
| `<giây>` | thời gian tối đa |
| `--in`, `--cfg`, `--out X` | kho đầu vào, cấu hình trường, hậu tố file ra (`grid_X.json`, `stats_X.json`) |
| `--w N` | số luồng CP-SAT (≈ số nhân CPU) |
| `--hint f` | gợi ý từ lưới khác (nối A → B → C để cải thiện dần) |
| `--wmove N` | phạt mỗi ô đổi so với lưới đầu vào: 100 ≈ giữ nguyên, 1 = cho xếp lại mạnh, 0 = không quan tâm |
| `--wsingle N` | phạt buổi dạy 1 tiết (mặc định 15; 200 ≈ cấm) |
| `--nosingle` | cấm cứng buổi 1 tiết, trừ GV trong `cho_phep_buoi_1_tiet` của cfg |
| `--maxgap1` | mỗi buổi GV tối đa 1 tiết trống (mặc định chỉ cấm 2 tiết trống **liền**) |
| `--release "Lớp|Mã"` | thả ghim một bài để xếp lại thành khối liền ở trái buổi (thứ 2–6); `--release-days "Lớp|Mã=0,2"` giới hạn ngày |
| `--free "Lớp|thu2|sang|0"` | bỏ ghim một ô (tiết thành tự do) |
| `--fixcur` | cố định cả lưới hiện tại: kiểm mô hình chấp nhận lịch đang có (phải ra OPTIMAL) |
| env `CORE=1` | tìm nguyên nhân vô nghiệm (mục 8) |
| env `DBG=1` / `DBGT=<magv>` | in ô lớp không ai dạy được / in các bài của một GV |

Log in `trang thai OPTIMAL|FEASIBLE|INFEASIBLE` và `ket qua {...}`. Mọi dòng `CANH BAO` phải được xử lý hoặc nêu trong báo cáo.

**Bước 7. Kiểm tra độc lập.**
```bash
$PY $K/verify.py cur1.json grid_B.json --cfg truong.json [--maxgap1] [--allow-pin "6A1|GDTC"]
```
- `LOI:` phải là `khong co`.
- `CO SAN TRONG BAN NEN`: vi phạm đã có từ trước, không do lượt giải gây ra. Báo lại.
- `DO GHIM`: vi phạm chỉ gồm ô ghim giữ nguyên (ví dụ trường tự ghim 8 lớp GDTC cùng tiết). Báo lại, **không tự dời**.
- `THONG KE` và `BUOI 1 TIET` dùng cho báo cáo. Dòng `(ban nen: …)` để so với trước.
- `lich_gv.py cur1.json grid_B.json GV.A GV.B` in lịch tuần của từng GV, dùng để trả lời các câu hỏi kiểu "sao cô X lẻ tiết?".

**Chọn bản** theo thứ tự ưu tiên ở mục 7. Một bản đảo hàng trăm ô chỉ để bớt 1–2 tiết trống thì bỏ, trừ khi đang xếp lại toàn trường.

**Bước 8. Đóng gói.**
```bash
$PY $K/finalize.py cur1.json grid_B.json store_B.json --cherry ~/Downloads/abc12def3g6_<Truong>_<viec>_<dd-mm>.cherry --sid abc12def3g6 --name "THCS …"
$PY $K/verify.py cur1.json store_B.json --cfg truong.json     # kiểm lại đúng file sẽ giao
```
`finalize.py` khoá/mở ô lớp cho khớp lưới mới. **Bước này không được bỏ**: app khi lưu sẽ TỰ XOÁ tiết nằm trên ô lớp bị khoá.

**Bước 9. Báo cáo** (mục 10).

---

## 6. File cấu hình `truong.json` (luật riêng của trường)

Mọi khoá đều tùy chọn. Viết `{}` nếu trường không có luật riêng.

```json
{
  "bo_qua_luat": ["subject.avoidBreakPair23"],
  "toi_da_tiet_mon_buoi": 2,
  "ngoai_le_toi_da_tiet_buoi": ["HĐTN"],
  "ngoai_le_lien_tiet": [],
  "cho_phep_buoi_1_tiet": ["Nhac.A", "GV.B"],
  "tran_tiet_ngay": {"GV.C": 9},
  "nguong_phat_tiet_ngay": 8,
  "cam_o": [{"gv": "GV.D", "mon": ["THQT"], "o": ["thu2|sang|*", "thu3|sang|2"]}],
  "trai_buoi_tranh_t5_sang_t1_chieu": {"ngoai_le": ["Nhạc", "Âm nhạc"]},
  "gioi_han_lop_cung_tiet": [
    {"mon": ["GDTC"], "toan_truong": 8, "theo_dia_diem": {"Địa điểm 1": 7, "Địa điểm 2": 2}},
    {"mon": ["Tin", "Tin học", "THQT"], "toan_truong": 3},
    {"mon": ["Tin", "Tin học", "THQT"], "chi_buoi_chinh": true, "theo_dia_diem": {"Địa điểm 1": 2, "Địa điểm 2": 1}}
  ],
  "chuyen_co_so": {"dia_diem_trai_buoi": "Địa điểm 2", "mon_bo_qua": ["Tin", "THQT"], "cho_phep_sau_tiet": [2],
                   "che_do": "phat", "trong_so": 5000},
  "han_che_cung_gio": [["GV.E", "GV.F", 2000]]
}
```

| Khoá | Nghĩa |
|---|---|
| `bo_qua_luat` | bỏ qua luật app (`teacher.<khoá>` / `subject.<khoá>`) cả khi giải lẫn khi kiểm. **Chỉ khi chủ dự án đồng ý** giữ vi phạm cũ |
| `toi_da_tiet_mon_buoi` | một môn tối đa N tiết/buổi (mặc định 2; ô ghim vượt được giữ) |
| `ngoai_le_toi_da_tiet_buoi` / `ngoai_le_lien_tiet` | môn được vượt N tiết/buổi / được học không liền nhau trong buổi |
| `cho_phep_buoi_1_tiet` | GV được phép có buổi 1 tiết khi chạy `--nosingle` (người đã chứng minh là bắt buộc, mục 8) |
| `tran_tiet_ngay` | trần cứng tiết/ngày riêng cho từng GV (mặc định = max(8, ngày nhiều nhất hiện có)) |
| `nguong_phat_tiet_ngay` | trên ngưỡng này bị phạt (mặc định 8) |
| `cam_o` | cấm bài (lọc theo `gv`/`lop`/`mon`) vào các ô; `*` là ký tự đại diện; vị trí 0..4 |
| `trai_buoi_tranh_t5_sang_t1_chieu` | lớp học trái buổi không xếp tiết 5 sáng / tiết 1 chiều (trừ môn ngoại lệ) |
| `gioi_han_lop_cung_tiet` | số lớp tối đa cùng học nhóm môn trong một tiết: toàn trường / theo địa điểm lớp / chỉ tính buổi chính. Tiết Dạy ghép tính 1. Trần thực tế = max(trần, số ô ghim) |
| `chuyen_co_so` | GV không được dạy 2 tiết liền ở 2 cơ sở, trừ giữa tiết k và k+1 trong `cho_phep_sau_tiet`. Tiết trái buổi tính ở `dia_diem_trai_buoi`. `che_do`: `phat` (trọng số) hoặc `cung` |
| `han_che_cung_gio` | phạt mỗi tiết hai GV dạy cùng giờ |

---

## 7. Mô hình và thứ tự ưu tiên

`solve.py` tạo biến `x[bài, ô]` (bài = lớp × mã môn, 60 ô/tuần). Ô ghim là hằng số; không tạo biến ở ô lớp OFF, ô GV nghỉ, ô môn bị cấm.
**Ràng buộc cứng**: đủ tiết; mỗi ô học có đúng 1 tiết; GV không trùng giờ; Dạy ghép nhiều lớp cùng giờ; giới hạn tiết/ngày của môn
(ngày đã vượt sẵn trong bản nền thì không vượt thêm); cùng môn trong buổi liền nhau, tối đa N tiết; mọi luật ✔ ở 4.4 và luật trong cfg;
không có 2 tiết trống liền trong buổi GV.
**Hàm mục tiêu** (cực tiểu): `6·buổi + wsingle·buổi 1 tiết + 10·tiết trống + 20·2 trống liền + 5·(tiết > ngưỡng/ngày) + wmove·ô đổi
(+ trọng số chuyển cơ sở, trùng giờ cặp GV)`.

So hai bản theo thứ tự:
1. Đủ tiết, `LOI: khong co`, giữ 100% ghim.
2. Ít **buổi dạy 1 tiết** (chủ dự án rất ghét; buổi nào còn lại phải chứng minh là bắt buộc).
3. 0 buổi có ≥ 2 tiết trống.
4. Ít buổi dạy.
5. Ít tiết trống.
6. Việc sửa nhỏ: ít ô đổi so với bản của trường.

---

## 8. Vô nghiệm và buổi 1 tiết "bắt buộc"

- `suc_chua.py` bắt được ca đơn giản. Ví dụ thật: một GV cần 18 tiết buổi chiều nhưng chỉ còn 17 ô chiều, vì nghỉ trọn một ngày,
  các lớp đã ghim HĐTN ở 2 ô, và chính GV đó có 2 tiết ôn thi ghim.
- Ca khó: `CORE=1 $PY $K/solve.py 300 --in cur1.json --cfg truong.json`. Lệnh in các dòng `CORE ('gv', 'GV.X', 'thu3|chieu')` /
  `CORE ('lop', '6A1', 'thu2|sang')`, là tập ràng buộc đủ để gây vô nghiệm. Thu hẹp bằng cách bỏ dần từng phần. Core rỗng thì thử bỏ
  từng nhóm luật trong cfg.
- **Báo cáo vô nghiệm**: nêu GV/lớp, phép đếm (cần bao nhiêu, còn bao nhiêu), và 2–3 cách gỡ (bỏ một giờ nghỉ, thả một ghim, nới 1 tiết/ngày…).
  **Chờ chủ dự án chọn.**
- **Chứng minh buổi 1 tiết là bắt buộc**: với từng GV còn buổi lẻ, chạy `--nosingle` với `cho_phep_buoi_1_tiet` = mọi GV khác (60–300 giây).
  INFEASIBLE thì là bắt buộc; ghi lý do ngắn, ví dụ "Anh K9 3 tiết, tối đa 2 tiết/ngày, chỉ 1 lớp học sáng → tiết thứ 3 đứng một mình".
  FEASIBLE thì gỡ được, chưa gỡ là chưa xong.

---

## 9. Bẫy đã gặp

1. App **xoá tiết nằm trên ô lớp bị khoá** khi lưu → luôn chạy `finalize.py`.
2. **Nhãn ≠ mã môn** ("Công nghệ" và "CN"). Mọi phép đếm phải quy về mã (các script đã làm). Script tự viết thì nhớ điều này.
3. **Đổi PCCM mà quên `tkbLessonTeachers`** thì app vẫn hiện GV cũ → dùng `set_teacher`.
4. **Giới hạn theo từng môn không chặn tổng nhóm** (TA + TABN = 4 tiết Anh/buổi) → thêm `subjectGroup` + `groups.subject` vào kho.
5. **Đừng mở buổi trường không học** (chiều thứ 6, thứ 7). Sau mỗi lượt, so buổi có tiết với bản cũ (`o_lop_mo_them` trong verify phải = 0,
   trừ khi bạn chủ động `add_lesson`).
6. **"Cấm 2 trống liền" không cấm t1, t3, t5** → bật `--maxgap1` khi trường để ý.
7. **`--wmove` thấp + hint có thể đảo hàng trăm ô.** Việc sửa nhỏ thì bắt đầu ở `--wmove 100`.
8. **Ghim do trường tự đặt có thể vi phạm luật** (sân GDTC quá tải) → `DO GHIM`, báo lại, không tự dời.
9. **Excel của trường tự mâu thuẫn** (sheet môn vs sheet tổng vs Word; ô "x " có dấu cách làm COUNTIF đếm thiếu) → liệt kê và hỏi.
10. **Luật đổi ngày**: "cả tổ nghỉ chuyên môn thứ 3" thì GV đang nghỉ T5 sẽ **đổi** sang T3, không nghỉ cả hai.
11. **`timeLimit.subjects` đếm số môn, không phải số lớp**: giới hạn "Tin ≤ 3/tiết" khai kiểu này trong app không có tác dụng.
    Muốn giới hạn số lớp thì dùng `gioi_han_lop_cung_tiet`.
12. **Luật địa điểm** (`oneLocationPerSession`…) có thể gây buổi lẻ. Có thể tắt riêng một buổi của một GV trong kho nếu chủ dự án đồng ý.
13. **Lưới xếp mới không được để trắng**: `solve.py` cần nhãn tiết trên lưới để biết số tiết.

---

## 10. Khi nào hỏi chủ dự án, và mẫu báo cáo

**Phải hỏi khi**: nguồn mâu thuẫn; lớp/GV không tồn tại hoặc tên khớp nhiều người; vô nghiệm; muốn nới luật, thả ghim, đổi ngày nghỉ
mà yêu cầu không nói; không có file nền mới nhất; kết quả xấu đi rõ so với bản cũ (nêu rõ "giá" của yêu cầu mới).
Câu hỏi phải tự đứng được: nêu tên, con số và các lựa chọn.

**Mẫu báo cáo:**
```
Đã xếp TKB <trường> (<sid>) theo <nguồn>.
File: ~/Downloads/<sid>_<Truong>_<viec>_<dd-mm>.cherry — nhập bằng nút "File .cherry" (THAY toàn bộ kho).
Nền: .cherry xuất ngày …
Đã áp: <n> ô PCCM đổi; <luật mới>. Cần anh/chị xác nhận: <…>.
Kiểm tra: LOI = 0 (đủ tiết, 0 trùng giờ, 0 dạy ô nghỉ, giữ 100% ghim, 0 buổi ≥2 tiết trống).
Có sẵn từ bản nền / do ghim của trường: <…>.
GV: <buổi> buổi · <trống> tiết trống · <lẻ> buổi 1 tiết (trước: …). Buổi lẻ còn lại: <GV — lý do bắt buộc>.
Đổi <k> ô so với bản nền.
```
Gửi kèm `truong.json` (nếu mới/đổi) và các script `prepN.py` để lần sau dùng lại.

---

## 11. Kết quả chạy thử bộ script (12/12/2026, trên kho thật của 4 trường)

| Thử | Kết quả |
|---|---|
| `verify.py` trên bản đã giao của trường A (74 lớp, 2.313 tiết, 625 ghim, 3 nhóm dạy ghép) | `LOI: khong co`; số liệu **trùng khớp** báo cáo cũ (717 buổi · 102 tiết trống · 8 buổi 1 tiết · 14 lượt chuyển cơ sở). Bắt thêm 1 lỗi **có sẵn từ bản của trường** (một lớp 3 tiết Toán/ngày, giới hạn 2) và tách đúng các vi phạm "do ghim" (sân GDTC 8 lớp, TATC 3 tiết liền) |
| `solve.py --fixcur` trên 4 trường (A, B 26 lớp, C 31 lớp, D 44 lớp) | OPTIMAL, thống kê trùng với `verify.py`. Riêng trường D phải dùng `bo_qua_luat` vì lịch đang dùng tự vi phạm 31 chỗ `avoidBreakPair23` buổi chiều và 1 GV 10 tiết/ngày (luật 8) |
| `solve.py` giải lại một lượt thật của trường A (`--wmove 100 --wsingle 200 --nosingle`, 600 s, 12 luồng) | `LOI: khong co`, giữ 100% ghim: **718 buổi · 99 tiết trống · 9 buổi 1 tiết · 36 ô đổi** · 14 lượt chuyển cơ sở. Bản làm tay bằng script cũ: 717 · 102 · 8 · 38 ô đổi, tức chất lượng tương đương |
| Cùng lượt đó với `--wsingle` mặc định 15 | 0 lỗi nhưng **18 buổi 1 tiết**. Muốn ít buổi lẻ thì phải dùng `--wsingle 200` |
| Trọn quy trình trên trường B (`prep_lib` hoán đổi GV 2 lớp + 1 GV nghỉ chiều T4 → `suc_chua` → `solve` 240 s, 3 luồng → `verify`) | 0 lỗi, 0 buổi 1 tiết, nhưng 249 buổi (bản nền 228). **Lượt ngắn chưa hội tụ**: phải chạy ≥ 1200 s và nối `--hint` qua vài lượt |
| `--release "6A2|GDTC"` (180 s, 3 luồng) | GDTC được dời thành khối 2 tiết liền ở trái buổi và ghim lại, không lủng lỗ, 0 lỗi; lượt ngắn đảo nhiều ô, phải chạy lâu hơn |
| `suc_chua.py` | Bắt đúng ca thật đã gặp (GV cần 18 tiết chiều, còn 17 ô), không báo sau khi gỡ; bắt đúng ca dồn 8 tiết cho một GV (28 tiết / 21 ô) |
| `finalize.py` → `.cherry` → `cherry_io.py info` → `verify.py` trên chính file `.cherry` | đúng sid, đủ 2.313 tiết, `LOI: khong co` |

---

## Phụ lục — mã nguồn

Chép mỗi khối vào đúng tên file trong `dot_kit/`.

### `solve.py` (590 dòng)

```python
# -*- coding: utf-8 -*-
"""Giải lại TKB một trường bằng CP-SAT. Đọc luật từ kho (tkbConstraints) + file cấu hình trường (truong.json).

python solve.py <giây> --in cur.json [--cfg truong.json] [--out A] [--w 8] [--hint grid_X.json]
                [--wmove 1] [--wsingle 15] [--nosingle] [--maxgap1] [--fixcur]
                [--release "6A1|GDTC,..."] [--release-days "6A1|GDTC=0,2;..."] [--free "6A1|thu2|sang|0,..."]

Số tiết của mỗi bài (lớp, môn) = số ô đang có trên lưới của kho đầu vào. Lưới không được còn ô "" (chạy prep trước).
Biến môi trường: CORE=1 tìm nguyên nhân vô nghiệm · DBG=1 in ô lớp không ai dạy được · DBGT=<magv> in các bài của một GV.
Ra: grid_<out>.json (lưới D['tkb'] mới) và stats_<out>.json.
"""
import os, sys, json, argparse, collections, fnmatch
from ortools.sat.python import cp_model

ap = argparse.ArgumentParser()
ap.add_argument('tl', type=float, nargs='?', default=300, help='giây giải tối đa')
ap.add_argument('--in', dest='inp', default='cur.json')
ap.add_argument('--cfg', default='', help='file cấu hình luật riêng của trường')
ap.add_argument('--out', default='X')
ap.add_argument('--w', type=int, default=8, help='số luồng CP-SAT')
ap.add_argument('--hint', default='', help='lưới gợi ý (grid_X.json hoặc kho)')
ap.add_argument('--wmove', type=int, default=1, help='phạt mỗi ô đổi so với lưới đầu vào')
ap.add_argument('--wsingle', type=int, default=15, help='phạt mỗi buổi dạy 1 tiết')
ap.add_argument('--nosingle', action='store_true', help='cấm cứng buổi 1 tiết (trừ cfg.cho_phep_buoi_1_tiet)')
ap.add_argument('--maxgap1', action='store_true', help='mỗi buổi GV tối đa 1 tiết trống')
ap.add_argument('--fixcur', action='store_true', help='cố định toàn bộ lưới hiện tại để kiểm mô hình')
ap.add_argument('--release', default='', help='thả ghim bài "Lớp|Mã" để xếp lại thành khối liền ở trái buổi')
ap.add_argument('--release-days', default='', help='giới hạn ngày cho bài thả ghim: "Lớp|Mã=0,1;..." (0 = thứ 2)')
ap.add_argument('--free', default='', help='bỏ ghim từng ô: "Lớp|thu2|sang|0,..." (vị trí 0..4 = tiết 1..5)')
A = ap.parse_args()

DAYS = ['thu2', 'thu3', 'thu4', 'thu5', 'thu6', 'thu7']; BS = ['sang', 'chieu']
def key(t): return f'{DAYS[t // 10]}|{BS[(t % 10) // 5]}|{t % 5}'
def tof(k): d, b, p = k.split('|'); return DAYS.index(d) * 10 + BS.index(b) * 5 + int(p)
def val(e): return e.get('mon') if isinstance(e, dict) else e
def blank(v): return v is None or v == ''
def toint(v, d=0):
    try: return int(float(v))
    except (TypeError, ValueError): return d
def truthy(v): return v is True or v in ('true', 1, '1', 'on')
def per_day(raw, thu):          # giá trị giới hạn dạng số hoặc {thu2: n}
    return toint(raw.get(thu) if isinstance(raw, dict) else raw, 0)

D = json.load(open(A.inp, encoding='utf-8'))
if D.get('format') == 'tkbcherry': D = D['data']
CFG = json.load(open(A.cfg, encoding='utf-8')) if A.cfg else {}
C = D['tkbConstraints']; FO = C.get('fixedOff', {})
F2C = {m['ten']: m['ma'] for m in D['monhoc']}
def code_of(L): return F2C.get(L, L)
cname = {l['id']: l['ten'] for l in D['lop']}; cid_of = {v: k for k, v in cname.items()}
khoi = {l['id']: l.get('khoi') for l in D['lop']}
loc = {l['id']: (l.get('diadiem') or '').strip() for l in D['lop']}
LOCS = sorted(set(loc.values()) - {''})
P = D.get('pccmMatrix', {}); LT = D.get('tkbLessonTeachers', {}); PG = D.get('pccmGioihanMatrix', {})
mon_lim = {(m.get('khoi'), m['ten']): m.get('gioihan') for m in D.get('mon', [])}
offc = {c: {k for k, v in FO.get('class', {}).get(c, {}).items() if v} for c in cname}
offt = {g: {k for k, v in vv.items() if v} for g, vv in FO.get('teacher', {}).items()}
offs = {s: {k for k, v in vv.items() if v} for s, vv in FO.get('subject', {}).items()}
GRID = D['tkb']
SKIP = set(CFG.get('bo_qua_luat', []))           # vd ["subject.avoidBreakPair23", "teacher.maxPeriods"] — chỉ khi chủ dự án đồng ý
def T_RULE(g): return {k: v for k, v in C.get('teacher', {}).get(g, {}).items() if f'teacher.{k}' not in SKIP}

# ---- kiểm lưới đầu vào
holes, locked_lessons = [], []
for cid in cname:
    for t in range(60):
        e = GRID[cid][DAYS[t // 10]][BS[(t % 10) // 5]][t % 5]
        L = val(e)
        if blank(L): holes.append((cname[cid], key(t)))
        elif L == 'OFF': offc[cid].add(key(t))
        elif key(t) in offc[cid] and not (isinstance(e, dict) and e.get('fixed')):
            locked_lessons.append((cname[cid], key(t), L)); offc[cid].discard(key(t))
if holes:
    sys.exit(f'DUNG: luoi con {len(holes)} o trong (tiet o "Chua phan"), vd {holes[:6]}. Lap bang prep_lib.fill_holes hoac khoa o roi chay lai.')
if locked_lessons: print('CANH BAO: o lop bi khoa nhung dang co tiet (giu lai, finalize se mo khoa):', locked_lessons[:10])

# ---- bài học = (lớp, mã môn)
cells = collections.defaultdict(list)          # (cid, code) -> [(t, nhãn, ghim)]
for cid in cname:
    for t in range(60):
        e = GRID[cid][DAYS[t // 10]][BS[(t % 10) // 5]][t % 5]; L = val(e)
        if L == 'OFF': continue
        cells[cid, code_of(L)].append((t, L, isinstance(e, dict) and bool(e.get('fixed'))))
def teachers(cl, code, labels):
    v = P.get(f'{cl}|{code}')
    for L in labels: v = v or P.get(f'{cl}|{L}') or LT.get(f'{cl}|{L}')
    if v: return [s.strip() for s in v.split(',') if s.strip()]
    for g in D.get('dayGhep', []):
        if cl in g['lop'] and set(labels) & {g.get('ten'), g.get('viettat')}: return list(g.get('gv') or [])
    return None
lessons, missing = [], []
for (cid, code), cs in sorted(cells.items()):
    labels = sorted({L for _, L, _ in cs}); cl = cname[cid]
    gv = teachers(cl, code, labels)
    if gv is None: missing.append(f'{cl}|{code}'); continue
    lim = toint(PG.get(f'{cl}|{code}')) or toint(mon_lim.get((khoi[cid], code))) or len(cs)
    lessons.append(dict(cid=cid, code=code, labels=labels, n=len(cs), lim=lim, gv=gv,
                        pins={t: L for t, L, pn in cs if pn}, cur={t for t, _, _ in cs}))
if missing: sys.exit(f'DUNG: {len(missing)} bai khong tim duoc GV (pccmMatrix/tkbLessonTeachers/dayGhep): {missing[:10]}')
def names(l): return {l['code'], *l['labels']}

grp_of = {}                                     # Dạy ghép nhiều lớp = 1 tiết học chung
for g in D.get('dayGhep', []):
    if len(g['lop']) > 1:
        for i, l in enumerate(lessons):
            if cname[l['cid']] in g['lop'] and set(l['labels']) & {g.get('ten'), g.get('viettat')}: grp_of[i] = g['id']
grp_members = collections.defaultdict(list)
for i, gid in grp_of.items(): grp_members[gid].append(i)
def counted(i): gid = grp_of.get(i); return not gid or grp_members[gid][0] == i
print('lop', len(cname), '| bai', len(lessons), '| tiet', sum(l['n'] for l in lessons),
      '| ghim', sum(len(l['pins']) for l in lessons), '| nhom ghep', len(grp_members), flush=True)

# ---- luật cần báo nếu chưa mô hình hoá
known_t = {'maxDaysSessions', 'maxPeriods', 'maxMorningAfternoon', 'oneSessionPerDay', 'noMorningP5AfternoonP1',
           'oneLocationPerSession', 'gapBetweenLocations', 'maxOneMovePerSession', 'moveAtBreak23', 'moveAtBreak34', 'mustTeach'}
known_s = {'lessonBlocks', 'avoidBreakPair23', 'avoidBreakPair34', 'sessionAllowed', 'maxPeriods', 'maxPeriodsDay'}
unk = collections.Counter()
for g, r in C.get('teacher', {}).items(): unk.update(f'teacher.{k}' for k, v in r.items() if v and k not in known_t)
for s, r in C.get('subject', {}).items():
    for k, v in r.items():
        if k == 'byClass':
            for bc in v.values(): unk.update(f'subject.{kk}' for kk, vv in bc.items() if vv and kk not in known_s)
        elif k != 'globalLimit' and v: unk[f'subject.{k}'] += 1
for s, r in C.get('subjectGroup', {}).items():
    for k, v in r.items():
        if k == 'byClass':
            for bc in v.values(): unk.update(f'subjectGroup.{kk}' for kk, vv in bc.items() if vv and kk != 'maxPeriods')
        elif k != 'globalLimit' and v: unk[f'subjectGroup.{k}'] += 1
if unk: print('CANH BAO: luat chua mo hinh hoa trong solve.py (phai kiem tay / bo sung):', dict(unk))

def srule(l):
    for nm in [l['code'], *l['labels']]:
        r = C.get('subject', {}).get(nm, {}).get('byClass', {}).get(l['cid'])
        if r: return {k: v for k, v in r.items() if f'subject.{k}' not in SKIP}
    return {}
def mainsess(cid):
    n = [sum(1 for d in DAYS for e in GRID[cid][d][b] if val(e) != 'OFF') for b in BS]
    return 0 if n[0] >= n[1] else 1
MS = {cid: mainsess(cid) for cid in cname}

# ---- cấu hình riêng của trường
FORBID = CFG.get('cam_o', [])                 # [{gv?, lop?, mon?: [...], o: ["thu2|sang|*", ...]}]
def forbidden(l, k):
    for f in FORBID:
        if f.get('gv') and f['gv'] not in l['gv']: continue
        if f.get('lop') and f['lop'] != cname[l['cid']]: continue
        if f.get('mon') and not names(l) & set(f['mon']): continue
        if any(fnmatch.fnmatchcase(k, pat) for pat in f['o']): return True
    return False
TB = CFG.get('trai_buoi_tranh_t5_sang_t1_chieu')   # {ngoai_le: [...]} hoặc null
def tbedge(l, t):
    return bool(TB) and (t % 10) // 5 != MS[l['cid']] and t % 10 in (4, 5) and not names(l) & set(TB.get('ngoai_le', []))
MAXSESS = toint(CFG.get('toi_da_tiet_mon_buoi', 2)); MAX_EX = set(CFG.get('ngoai_le_toi_da_tiet_buoi', []))
CONTIG_EX = set(CFG.get('ngoai_le_lien_tiet', []))
SINGLE_OK = set(CFG.get('cho_phep_buoi_1_tiet', []))
TCAP = CFG.get('tran_tiet_ngay', {}); SOFT8 = toint(CFG.get('nguong_phat_tiet_ngay', 8))

RELEASE = {p for p in A.release.split(',') if p}
RELDAY = dict(p.split('=') for p in A.release_days.split(';') if p)
REL = set()
for i, l in enumerate(lessons):
    if any(f"{cname[l['cid']]}|{nm}" in RELEASE for nm in names(l)): REL.add(i); l['pins'] = {}
for i in REL:
    for t in lessons[i]['cur']: offc[lessons[i]['cid']].add(key(t))
for f in [p for p in A.free.split(',') if p]:
    cl, k = f.split('|', 1); t = tof(k)
    hit = [l for l in lessons if cname[l['cid']] == cl and t in l['pins']]
    if not hit: sys.exit(f'DUNG: --free {f}: khong co o ghim o day')
    del hit[0]['pins'][t]
print('tha ghim bai:', [(cname[lessons[i]['cid']], lessons[i]['code']) for i in REL], '| bo ghim o:', A.free or '-')

TOSD = {}                                       # GV -> {thu: mode} của "Giới hạn buổi dạy"
def osd_mode(v):
    if truthy(v): return 'either'
    if isinstance(v, str): return {'morning': 'morning', 'sang': 'morning', 'afternoon': 'afternoon', 'chieu': 'afternoon', 'either': 'either', 'both': 'either'}.get(v.lower(), '')
    if not isinstance(v, dict): return ''
    if any(k in v for k in ('morning', 'sang', 'afternoon', 'chieu')):
        mm = truthy(v.get('morning')) or truthy(v.get('sang')); aa = truthy(v.get('afternoon')) or truthy(v.get('chieu'))
        return 'either' if mm and aa else 'morning' if mm else 'afternoon' if aa else ''
    return 'either' if truthy(v.get('either')) or truthy(v.get('both')) else ''
for g in C.get('teacher', {}):
    for thu, v in (T_RULE(g).get('oneSessionPerDay') or {}).items():
        md = osd_mode(v)
        if md: TOSD.setdefault(g, {})[thu] = md

# ---- biến
m = cp_model.CpModel(); x = {}; CONST = set()
for i, l in enumerate(lessons):
    sa = srule(l).get('sessionAllowed') or {}; cid = l['cid']
    for t in range(60):
        k = key(t); d = DAYS[t // 10]; b = (t % 10) // 5
        if A.fixcur:
            if t in l['cur']: x[i, t] = m.NewConstant(1); CONST.add((i, t))
            continue
        if t in l['pins']: x[i, t] = m.NewConstant(1); CONST.add((i, t)); continue
        if forbidden(l, k) or tbedge(l, t): continue
        if any(k in offt.get(g, ()) for g in l['gv']): continue
        if any(TOSD.get(g, {}).get(d) == ('afternoon' if b == 0 else 'morning') for g in l['gv']): continue
        if i in REL:
            if b == MS[cid] or t // 10 == 5: continue           # chỉ trái buổi, thứ 2-6
            rd = RELDAY.get(f"{cname[cid]}|{l['code']}")
            if rd is not None and str(t // 10) not in rd.split(','): continue
            cv = val(GRID[cid][d][BS[b]][t % 5])
            if cv != 'OFF' and t not in l['cur'] and f'{cname[cid]}|{cv}' not in RELEASE and f'{cname[cid]}|{code_of(cv)}' not in RELEASE: continue
            x[i, t] = m.NewBoolVar(''); continue
        if k in offc[cid] or k in offs.get(l['code'], ()): continue
        if sa.get('allowMorning') is False and b == 0: continue
        if sa.get('allowAfternoon') is False and b == 1: continue
        x[i, t] = m.NewBoolVar('')
byL = collections.defaultdict(dict); byCS = collections.defaultdict(list); byTS = collections.defaultdict(list)
byTSloc = collections.defaultdict(list)
for (i, t), v in x.items():
    l = lessons[i]; byL[i][t] = v; byCS[l['cid'], t].append(v)
    if not counted(i): continue
    for g in l['gv']: byTS[g, t].append(v); byTSloc[g, t, loc[l['cid']]].append(v)
if os.environ.get('DBG'):
    for cid in cname:
        for t in range(60):
            if key(t) not in offc[cid] and not byCS.get((cid, t)): print('O KHONG AI DAY DUOC', cname[cid], key(t))
if os.environ.get('DBGT'):
    for i, l in enumerate(lessons):
        if os.environ['DBGT'] in l['gv']:
            print('GVBAI', cname[l['cid']], l['code'], 'n', l['n'], 'lim', l['lim'], 'ghim', sorted(key(t) for t in l['pins']),
                  'o', sorted(key(t) for t in byL[i] if t not in l['pins']))
CORE = bool(os.environ.get('CORE')); CL_ = {}
def clit(k):
    if k not in CL_: CL_[k] = m.NewBoolVar(str(k))
    return CL_[k]

# ---- lớp, GV, ghép
for gid, mem in grp_members.items():
    for i in mem[1:]:
        for t in set(byL[i]) | set(byL[mem[0]]):
            a = byL[i].get(t); b = byL[mem[0]].get(t)
            m.Add((a if a is not None else 0) == (b if b is not None else 0))
for i, l in enumerate(lessons):
    m.Add(sum(byL[i].values()) == l['n'])
    r = srule(l); mp = r.get('maxPeriods') or {}
    for d in range(6):
        vs = [v for t, v in byL[i].items() if t // 10 == d]
        npin = sum(1 for t in l['cur'] if t // 10 == d)      # ngày đã vượt sẵn trong bản nền: không vượt thêm
        lim = l['lim']
        if per_day(mp.get('day'), DAYS[d]): lim = min(lim, per_day(mp.get('day'), DAYS[d]))
        if per_day(r.get('maxPeriodsDay'), DAYS[d]): lim = min(lim, per_day(r.get('maxPeriodsDay'), DAYS[d]))
        lim = max(lim, npin)
        if len(vs) > lim: m.Add(sum(vs) <= lim)
        for b in range(2):
            ls = per_day(mp.get(BS[b]), DAYS[d])
            vb = [v for t, v in byL[i].items() if t // 10 == d and (t % 10) // 5 == b]
            if ls and len(vb) > ls: m.Add(sum(vb) <= max(ls, sum(1 for t in l['pins'] if t // 10 == d and (t % 10) // 5 == b)))
for cid in cname:
    for t in range(60):
        vs = byCS.get((cid, t), [])
        if key(t) not in offc[cid]:
            c_ = m.Add(sum(vs) == 1)
            if CORE: c_.OnlyEnforceIf(clit(('lop', cname[cid], key(t).rsplit('|', 1)[0])))
        elif len(vs) > 1: m.Add(sum(vs) <= 1)
for (g, t), vs in byTS.items():
    if len(vs) > 1:
        c_ = m.Add(sum(vs) <= 1)
        if CORE: c_.OnlyEnforceIf(clit(('gv', g, key(t).rsplit('|', 1)[0])))

# ---- giới hạn số lớp cùng lúc: timeLimit + globalLimit của app, cfg.gioi_han_lop_cung_tiet
def group_items(gid): return set((C.get('groups', {}).get('subject', {}).get(gid) or {}).get('items') or [])
def cap_slot(idx, cap, ts=range(60), once=False):     # once: tiết học chung (Dạy ghép) tính 1 lần
    for t in ts:
        vs = [byL[i][t] for i in idx if t in byL[i] and (counted(i) or not once)]
        npin = sum(1 for i in idx if t in lessons[i]['pins'] and (counted(i) or not once))
        if len(vs) > cap: m.Add(sum(vs) <= max(cap, npin))
for rule in C.get('timeLimit', []):
    tt, tid = rule.get('targetType'), rule.get('targetId')
    items = group_items(tid) if tt == 'subjectGroup' else {tid}
    if tt not in ('subjectGroup', 'subject'): print('CANH BAO: timeLimit targetType', tt, 'chua mo hinh hoa'); continue
    idx = [i for i, l in enumerate(lessons) if names(l) & items]
    pss = rule.get('perSlotBySession') or {}
    for t in range(60):
        b, d = BS[(t % 10) // 5], DAYS[t // 10]
        for field in ('classes', 'subjects', 'teachers', 'rooms'):
            raw = (pss.get(field) or {}).get(b, {}).get(d) if isinstance(pss.get(field), dict) else None
            if raw is None: raw = (pss.get(b) or {}).get(d) if isinstance(pss.get(b), dict) else None
            L = toint(raw) or toint((rule.get('perSlot') or {}).get(field))
            if not L: continue
            if field == 'classes': cap_slot(idx, L, [t])
            elif field == 'subjects':           # số MÔN khác nhau trong 1 tiết (không phải số lớp)
                ind = []
                for code in {lessons[i]['code'] for i in idx}:
                    vs = [byL[i][t] for i in idx if lessons[i]['code'] == code and t in byL[i]]
                    if vs: z = m.NewBoolVar(''); m.AddMaxEquality(z, vs); ind.append(z)
                if len(ind) > L: m.Add(sum(ind) <= L)
            elif t == 0: print('CANH BAO: timeLimit', field, 'chua mo hinh hoa')
    if any((rule.get('perSession') or {}).values()): print('CANH BAO: timeLimit.perSession chua mo hinh hoa:', rule.get('name'))
gl_rules = [({s}, r['globalLimit']) for s, r in C.get('subject', {}).items() if r.get('globalLimit')]
gl_rules += [(group_items(gid), r['globalLimit']) for gid, r in C.get('subjectGroup', {}).items() if r.get('globalLimit')]
for items, gl in gl_rules:
    idx = [i for i, l in enumerate(lessons) if names(l) & items]
    if toint((gl.get('perSlot') or {}).get('classes')): cap_slot(idx, toint(gl['perSlot']['classes']))
    for f in ('teachers', 'rooms'):
        if toint((gl.get('perSlot') or {}).get(f)) or toint((gl.get('perSession') or {}).get(f)): print('CANH BAO: globalLimit', f, 'chua mo hinh hoa', items)
    pc = toint((gl.get('perSession') or {}).get('classes'))
    if pc:
        for k in range(12):
            ind = []
            for cid in cname:
                vs = [byL[i][t] for i in idx if lessons[i]['cid'] == cid for t in range(k * 5, k * 5 + 5) if t in byL[i]]
                if vs: z = m.NewBoolVar(''); m.AddMaxEquality(z, vs); ind.append(z)
            if len(ind) > pc: m.Add(sum(ind) <= pc)
for cap in CFG.get('gioi_han_lop_cung_tiet', []):    # sân GDTC, phòng Tin… (tính cả ô ghim: trần = max(trần, số ghim))
    idx = [i for i, l in enumerate(lessons) if names(l) & set(cap['mon'])]
    main_only = cap.get('chi_buoi_chinh')
    def sel(i, t): return not main_only or (t % 10) // 5 == MS[lessons[i]['cid']]
    if cap.get('toan_truong'):
        for t in range(60): cap_slot([i for i in idx if sel(i, t)], int(cap['toan_truong']), [t], once=True)
    for L, n in (cap.get('theo_dia_diem') or {}).items():
        for t in range(60): cap_slot([i for i in idx if loc[lessons[i]['cid']] == L and sel(i, t)], int(n), [t], once=True)

# ---- bài thả ghim: 1 khối liền trong 1 buổi trái; buổi trái của lớp không lủng lỗ
def no_holes(cid, ob):
    for d in range(5):
        occ = [sum(byCS.get((cid, d * 10 + ob * 5 + p), [])) for p in range(5)]
        for p in range(5):
            for q in range(p + 1, 5):
                for r_ in range(q + 1, 5): m.Add(occ[p] + occ[r_] - occ[q] <= 1)
for i in REL:
    l = lessons[i]; st_ = []
    for t in byL[i]:
        if t % 5 + l['n'] <= 5 and all(t + j in byL[i] for j in range(l['n'])): st_.append((t, m.NewBoolVar('')))
    if not st_: sys.exit(f"DUNG: bai tha ghim {cname[l['cid']]}|{l['code']} khong co cho dat {l['n']} tiet lien")
    m.AddExactlyOne([b for _, b in st_])
    for t, v in byL[i].items(): m.Add(v == sum(b for t0, b in st_ if t0 <= t < t0 + l['n']))
for cid in {lessons[i]['cid'] for i in REL}: no_holes(cid, 1 - MS[cid])

# ---- luật môn
u = {}
for i in range(len(lessons)):
    for k in range(12):
        vs = [byL[i][t] for t in range(k * 5, k * 5 + 5) if t in byL[i]]
        if vs: b = m.NewBoolVar(''); m.AddMaxEquality(b, vs); u[i, k] = b
for i, l in enumerate(lessons):
    r = srule(l); sa = r.get('sessionAllowed') or {}
    if sa.get('oneSessionPerDay'):
        for d in range(6):
            if (i, 2 * d) in u and (i, 2 * d + 1) in u: m.Add(u[i, 2 * d] + u[i, 2 * d + 1] <= 1)
    for size, spec in (r.get('lessonBlocks') or {}).items():
        size = int(size); need = toint((spec or {}).get('min'))
        if not need or l['n'] < size: continue
        starts = []
        for t in range(60):
            if t % 5 + size > 5 or not all(t + j in byL[i] for j in range(size)): continue
            b = m.NewBoolVar('')
            for j in range(size): m.AddImplication(b, byL[i][t + j])
            starts.append(b)
        m.Add(sum(starts) >= need)
    for nm, p in (('avoidBreakPair23', 1), ('avoidBreakPair34', 2)):
        for bi, sess in enumerate(('morning', 'afternoon')):
            if (r.get(nm) or {}).get(sess):
                for d in range(6):
                    a, b = d * 10 + bi * 5 + p, d * 10 + bi * 5 + p + 1
                    if a in byL[i] and b in byL[i] and not (a in l['pins'] and b in l['pins']): m.Add(byL[i][a] + byL[i][b] <= 1)
    for k in range(12):                          # cùng môn trong 1 buổi: liền nhau, tối đa MAXSESS tiết
        ts = [t for t in range(k * 5, k * 5 + 5) if t in byL[i]]
        if len(ts) < 2: continue
        npin = sum(1 for t in ts if t in l['pins'])
        if len(ts) > MAXSESS and not names(l) & MAX_EX: m.Add(sum(byL[i][t] for t in ts) <= max(MAXSESS, npin, l['n'] if i in REL else 0))
        if names(l) & CONTIG_EX: continue
        full = [byL[i].get(k * 5 + p) for p in range(5)]
        for p in range(5):
            for q in range(p + 1, 5):
                for r_ in range(q + 1, 5):
                    if full[p] is None or full[r_] is None: continue
                    m.Add(full[p] + full[r_] - (full[q] if full[q] is not None else 0) <= 1)
for gid, rr in C.get('subjectGroup', {}).items():          # nhóm môn: tối đa N tiết/buổi/lớp
    items = group_items(gid)
    for cid, bc in (rr.get('byClass') or {}).items():
        mp = bc.get('maxPeriods') or {}
        idx = [i for i, l in enumerate(lessons) if l['cid'] == cid and names(l) & items]
        for d in range(6):
            for b in range(2):
                n = per_day(mp.get(BS[b]), DAYS[d])
                vs = [byL[i][t] for i in idx for t in range(d * 10 + b * 5, d * 10 + b * 5 + 5) if t in byL[i]]
                if n and len(vs) > n: m.Add(sum(vs) <= n)
            n = per_day(mp.get('day'), DAYS[d])
            vs = [byL[i][t] for i in idx for t in range(d * 10, d * 10 + 10) if t in byL[i]]
            if n and len(vs) > n: m.Add(sum(vs) <= n)
for cid, rr in (C.get('subjectNoSameSession') or {}).get('byClass', {}).items():
    for grp in ((rr.get('sameSession') or {}).get('groups') or {}).values():
        ids = [i for i, l in enumerate(lessons) if l['cid'] == cid and names(l) & set(grp)]
        for k in range(12):
            us = [u[i, k] for i in ids if (i, k) in u]
            if len(us) > 1: m.AddAtMostOne(us)

# ---- luật GV
teachers_all = sorted({g for (g, t) in byTS})
ys, zs = {}, {}
for g in teachers_all:
    for t in range(60):
        vs = byTS.get((g, t), [])
        if vs: y = m.NewBoolVar(''); m.Add(y == sum(vs)); ys[g, t] = y
    for k in range(12):
        a = [ys[g, t] for t in range(k * 5, k * 5 + 5) if (g, t) in ys]
        if a: z = m.NewBoolVar(''); m.AddMaxEquality(z, a); zs[g, k] = z
def locv(g, t, L):
    vs = byTSloc.get((g, t, L), [])
    if not vs: return 0
    if len(vs) == 1: return vs[0]
    b = m.NewBoolVar(''); m.Add(b == sum(vs)); return b
for g in teachers_all:
    rule = T_RULE(g)
    for d in range(6):
        dn = DAYS[d]; nm = rule.get('noMorningP5AfternoonP1') or {}
        if (truthy(nm.get(dn)) or truthy((nm.get('sang') or {}).get(dn)) or truthy((nm.get('chieu') or {}).get(dn))) \
                and (g, d * 10 + 4) in ys and (g, d * 10 + 5) in ys:
            m.Add(ys[g, d * 10 + 4] + ys[g, d * 10 + 5] <= 1)
        if TOSD.get(g, {}).get(dn) == 'either' and (g, 2 * d) in zs and (g, 2 * d + 1) in zs:
            m.Add(zs[g, 2 * d] + zs[g, 2 * d + 1] <= 1)
        mp = rule.get('maxPeriods') or {}
        n = per_day(mp.get('day'), dn); a = [ys[g, t] for t in range(d * 10, d * 10 + 10) if (g, t) in ys]
        if n and len(a) > n: m.Add(sum(a) <= n)
        for bi, b in enumerate(BS):
            ts = range(d * 10 + bi * 5, d * 10 + bi * 5 + 5)
            n = per_day(mp.get(b), dn); a = [ys[g, t] for t in ts if (g, t) in ys]
            if n and len(a) > n: m.Add(sum(a) <= n)
            if len(LOCS) < 2: continue
            lv = {L: [locv(g, t, L) for t in ts] for L in LOCS}
            if truthy(((rule.get('oneLocationPerSession') or {}).get(b) or {}).get(dn)):
                Ls = []
                for L in LOCS:
                    vs = [v for t in ts for v in byTSloc.get((g, t, L), [])]
                    if vs: z = m.NewBoolVar(''); m.AddMaxEquality(z, vs); Ls.append(z)
                if len(Ls) > 1: m.Add(sum(Ls) <= 1)
            brk = {p for nm2, p in (('moveAtBreak23', 1), ('moveAtBreak34', 2)) if truthy(((rule.get(nm2) or {}).get(b) or {}).get(dn))}
            if brk or truthy(((rule.get('gapBetweenLocations') or {}).get(b) or {}).get(dn)):
                for p in range(4):
                    if p in brk: continue
                    for L1 in LOCS:
                        for L2 in LOCS:
                            if L1 != L2: m.Add(lv[L1][p] + lv[L2][p + 1] <= 1)
            if truthy(((rule.get('maxOneMovePerSession') or {}).get(b) or {}).get(dn)):
                for p in range(5):
                    for q in range(p + 1, 5):
                        for r_ in range(q + 1, 5):
                            for L1 in LOCS:
                                for L2 in LOCS:
                                    for L3 in LOCS:
                                        if L1 != L2 and L2 != L3: m.Add(lv[L1][p] + lv[L2][q] + lv[L3][r_] <= 2)
    mds = rule.get('maxDaysSessions') or {}
    if toint(mds.get('maxSessions')): m.Add(sum(z for (gg, k), z in zs.items() if gg == g) <= toint(mds['maxSessions']))
    dz = []
    for d in range(6):
        a = [zs[g, k] for k in (2 * d, 2 * d + 1) if (g, k) in zs]
        if a: z = m.NewBoolVar(''); m.AddMaxEquality(z, a); dz.append(z)
    if toint(mds.get('maxDays')): m.Add(sum(dz) <= toint(mds['maxDays']))
    mma = rule.get('maxMorningAfternoon') or {}
    for bi, f in ((0, 'morning'), (1, 'afternoon')):
        if toint(mma.get(f)): m.Add(sum(zs[g, k] for k in range(bi, 12, 2) if (g, k) in zs) <= toint(mma[f]))
    for sk, on in (rule.get('mustTeach') or {}).items():
        if on:
            t = tof(sk)
            if (g, t) in ys: m.Add(ys[g, t] == 1)
            else: print('CANH BAO: mustTeach khong the dat (khong bai nao vao duoc o)', g, sk)

# ---- luật chuyển cơ sở sát tiết (cfg.chuyen_co_so; luật miệng, không có trong app)
LOCPEN = []
CS = CFG.get('chuyen_co_so')
if CS:
    skip_mon = set(CS.get('mon_bo_qua', [])); off_loc = CS.get('dia_diem_trai_buoi')
    ok_after = {int(p) - 1 for p in CS.get('cho_phep_sau_tiet', [2])}      # 2 = được đổi giữa tiết 2 và 3
    def lloc(i, t):
        l = lessons[i]
        if names(l) & skip_mon: return None
        return off_loc if off_loc and (t % 10) // 5 != MS[l['cid']] else loc[l['cid']]
    TL_ = collections.defaultdict(lambda: collections.defaultdict(list))     # (GV, ô) -> địa điểm -> biến
    for (i, t), v in x.items():
        if not counted(i): continue
        L = lloc(i, t)
        if L:
            for g in lessons[i]['gv']: TL_[g, t][L].append(v)
    hard = CS.get('che_do', 'phat') == 'cung'
    for (g, t), here in list(TL_.items()):
        if t % 5 in ok_after or t % 5 == 4 or (g, t + 1) not in TL_: continue
        for L1, va in here.items():
            for L2, vb in TL_[g, t + 1].items():
                if L1 == L2: continue
                if hard: m.Add(sum(va) + sum(vb) <= 1)
                else: pz = m.NewBoolVar(''); m.Add(sum(va) + sum(vb) <= 1 + pz); LOCPEN.append(pz)

# ---- trần tiết/ngày của GV
cur_day = collections.Counter()
for i, l in enumerate(lessons):
    if not counted(i): continue
    for t in l['cur']:
        for g in l['gv']: cur_day[g, t // 10] += 1
over = []
for g in teachers_all:
    for d in range(6):
        a = [ys[g, t] for t in range(d * 10, d * 10 + 10) if (g, t) in ys]
        if not a: continue
        if not A.fixcur:
            cap = int(TCAP.get(g, max(SOFT8, max(cur_day[g, dd] for dd in range(6)))))
            if len(a) > cap: m.Add(sum(a) <= cap)
        o = m.NewIntVar(0, 10, ''); m.Add(o >= sum(a) - SOFT8); over.append(o)

# ---- mục tiêu
obj = []; st = collections.defaultdict(list)
for g in teachers_all:
    for k in range(12):
        if (g, k) not in zs: continue
        yy = [ys.get((g, k * 5 + p), 0) for p in range(5)]
        z = zs[g, k]; tot = sum(yy)
        single = m.NewBoolVar(''); m.Add(single >= 2 * z - tot)
        if A.nosingle and g not in SINGLE_OK: m.Add(tot >= 2 * z)
        gaps = []
        for p in range(1, 4):
            bef = [y for y in yy[:p] if not isinstance(y, int)]; aft = [y for y in yy[p + 1:] if not isinstance(y, int)]
            if not bef or not aft: continue
            B = m.NewBoolVar(''); Aa = m.NewBoolVar('')
            m.AddMaxEquality(B, bef); m.AddMaxEquality(Aa, aft)
            gp = m.NewBoolVar(''); m.Add(gp >= B + Aa - yy[p] - 1); gaps.append((p, gp))
        g2s = []
        for (p1, a), (p2, b) in zip(gaps, gaps[1:]):
            if p2 == p1 + 1:
                g2 = m.NewBoolVar(''); m.Add(g2 >= a + b - 1); g2s.append(g2)
                if not A.fixcur: m.Add(a + b <= 1)                   # không để 2 tiết trống liền
        if A.maxgap1 and len(gaps) > 1 and not A.fixcur: m.Add(sum(gp for _, gp in gaps) <= 1)
        obj += [6 * z, A.wsingle * single] + [10 * gp for _, gp in gaps] + [20 * q for q in g2s]
        st['buoi'].append(z); st['buoi1tiet'].append(single); st['tiettrong'] += [gp for _, gp in gaps]; st['trong2lien'] += g2s
moved = [v for i, l in enumerate(lessons) for t, v in byL[i].items() if t not in l['cur'] and (i, t) not in CONST]
obj += [5 * o for o in over] + [A.wmove * v for v in moved]
st['tiet>nguong'] = over; st['o_doi'] = moved
if LOCPEN: obj += [int(CS.get('trong_so', 300)) * v for v in LOCPEN]; st['chuyen_co_so'] = LOCPEN
for pair in CFG.get('han_che_cung_gio', []):          # ["GV1", "GV2", trọng số]
    g1, g2 = pair[0], pair[1]; w = int(pair[2]) if len(pair) > 2 else 40; PB = []
    for t in range(60):
        if (g1, t) in ys and (g2, t) in ys:
            pb = m.NewBoolVar(''); m.Add(ys[g1, t] + ys[g2, t] <= 1 + pb); PB.append(pb)
    obj += [w * v for v in PB]; st[f'trung_gio_{g1}_{g2}'] = PB
m.Minimize(sum(obj))

HT = None
if A.hint:
    HT = json.load(open(A.hint, encoding='utf-8'))
    if HT.get('format') == 'tkbcherry': HT = HT['data']
    HT = HT.get('tkb', HT)
for (i, t), v in x.items():
    if (i, t) in CONST: continue
    if HT is not None:
        hv = val(HT[lessons[i]['cid']][DAYS[t // 10]][BS[(t % 10) // 5]][t % 5])
        m.AddHint(v, 1 if not blank(hv) and code_of(hv) == lessons[i]['code'] else 0)
    else:
        m.AddHint(v, 1 if t in lessons[i]['cur'] else 0)

s = cp_model.CpSolver(); s.parameters.max_time_in_seconds = A.tl; s.parameters.num_workers = A.w
print('bien', len(x), '| giai toi da', A.tl, 's', flush=True)
if CORE:
    m.ClearObjective(); m.AddAssumptions(list(CL_.values())); s.parameters.num_workers = 1
    r = s.Solve(m); print('trang thai', s.StatusName(r))
    idx = {v.Index(): k for k, v in CL_.items()}
    for i_ in s.SufficientAssumptionsForInfeasibility(): print('CORE', idx.get(i_))
    sys.exit(0)
r = s.Solve(m)
print('trang thai', s.StatusName(r), flush=True)
if r not in (cp_model.OPTIMAL, cp_model.FEASIBLE): sys.exit(1)
stats = {k: int(sum(s.Value(v) for v in vs)) for k, vs in st.items()}
stats.update(objective=s.ObjectiveValue(), bound=s.BestObjectiveBound())
print('ket qua', stats, flush=True)
if A.fixcur: sys.exit(0)

# ---- xuất lưới mới: giữ ô ghim, giữ nhãn hiển thị của từng bài
web = json.loads(json.dumps(GRID))
freed = {(f.split('|', 1)[0], f.split('|', 1)[1]) for f in A.free.split(',') if f}
for cid in cname:
    for d in DAYS:
        for b in BS:
            row = web[cid][d][b]
            for p, e in enumerate(row):
                keep = isinstance(e, dict) and e.get('fixed') and (cname[cid], f'{d}|{b}|{p}') not in freed \
                    and f"{cname[cid]}|{e.get('mon')}" not in RELEASE and f"{cname[cid]}|{code_of(e.get('mon'))}" not in RELEASE
                row[p] = e if keep else 'OFF'
for i, l in enumerate(lessons):
    ts = sorted(t for t, v in byL[i].items() if s.Value(v))
    pool = collections.Counter(L for t, L, pn in cells[l['cid'], l['code']] if t not in l['pins'])
    for t in ts:
        if t in l['pins']: continue
        cell = web[l['cid']][DAYS[t // 10]][BS[(t % 10) // 5]]
        if i in REL: cell[t % 5] = {'fixed': True, 'mon': l['labels'][0]}; continue
        Lb = next(iter(pool.elements())); pool[Lb] -= 1
        if pool[Lb] == 0: del pool[Lb]
        cell[t % 5] = Lb
json.dump(web, open(f'grid_{A.out}.json', 'w', encoding='utf-8'), ensure_ascii=False)
json.dump(stats, open(f'stats_{A.out}.json', 'w', encoding='utf-8'))
print('da ghi', f'grid_{A.out}.json')
```

### `verify.py` (296 dòng)

```python
# -*- coding: utf-8 -*-
"""Kiểm tra ĐỘC LẬP một lưới TKB (không dùng lại mô hình giải): đếm lại từ đầu trên lưới.

python verify.py <kho_nen.json> <grid_X.json | store_X.json | X.cherry> [--cfg truong.json] [--allow-pin "6A1|GDTC,..."] [--maxgap1]

kho_nen = kho đầu vào của lượt giải (luật + ô ghim + số tiết chuẩn để so).
In: LOI (phải = 0 trước khi giao), DO GHIM (vi phạm chỉ gồm ô ghim giữ nguyên — báo lại, không tự sửa), THONG KE.
Ghi <lưới>.gv.json: số liệu từng GV.
"""
import sys, json, argparse, collections, fnmatch

ap = argparse.ArgumentParser()
ap.add_argument('base'); ap.add_argument('grid')
ap.add_argument('--cfg', default='')
ap.add_argument('--allow-pin', default='', help='bài được phép đổi ô ghim (đã --release): "Lớp|Mã,..."')
ap.add_argument('--maxgap1', action='store_true', help='coi buổi có >= 2 tiết trống là lỗi')
A = ap.parse_args()

def load(p):
    d = json.load(open(p, encoding='utf-8'))
    return d['data'] if d.get('format') == 'tkbcherry' else d
B = load(A.base); W = load(A.grid); W = W.get('tkb', W)
CFG = json.load(open(A.cfg, encoding='utf-8')) if A.cfg else {}
SKIP = set(CFG.get('bo_qua_luat', []))
C = B['tkbConstraints']; FO = C.get('fixedOff', {})
DAYS = ['thu2', 'thu3', 'thu4', 'thu5', 'thu6', 'thu7']; BS = ['sang', 'chieu']; SN = {'sang': 'morning', 'chieu': 'afternoon'}
def val(e): return e.get('mon') if isinstance(e, dict) else e
def toint(v, d=0):
    try: return int(float(v))
    except (TypeError, ValueError): return d
def truthy(v): return v is True or v in ('true', 1, '1', 'on')
def per_day(raw, thu): return toint(raw.get(thu) if isinstance(raw, dict) else raw, 0)
F = {m['ten']: m['ma'] for m in B['monhoc']}
def code(L): return F.get(L, L)
cn = {l['id']: l['ten'] for l in B['lop']}; khoi = {l['id']: l.get('khoi') for l in B['lop']}
loc = {l['id']: (l.get('diadiem') or '').strip() for l in B['lop']}
P = B.get('pccmMatrix', {}); LT = B.get('tkbLessonTeachers', {}); PG = B.get('pccmGioihanMatrix', {})
mon_lim = {(m.get('khoi'), m['ten']): m.get('gioihan') for m in B.get('mon', [])}
ALLOW = {p for p in A.allow_pin.split(',') if p}
grp = {}
for g in B.get('dayGhep', []):
    for l in g['lop']:
        for lab in (g.get('ten'), g.get('viettat')): grp[l, lab] = (g['id'] if len(g['lop']) > 1 else None, tuple(g.get('gv') or []))
def teachers(c, lab):
    v = P.get(f'{c}|{code(lab)}') or P.get(f'{c}|{lab}') or LT.get(f'{c}|{lab}')
    if v: return None if (c, lab) not in grp else grp[c, lab][0], tuple(s.strip() for s in v.split(',') if s.strip())
    if (c, lab) in grp: return grp[c, lab]
    return None, None

def analyze(W):
    """Trả về lỗi (đủ danh sách), vi phạm chỉ do ghim, thống kê của một lưới."""
    err = collections.defaultdict(list); pinned_only = collections.defaultdict(list)
    def bad(kind, msg, cells=()):
        """cells: [(lopId, thu, buoi, p)]. Nếu mọi ô liên quan là ô ghim giữ nguyên -> 'DO GHIM'."""
        (pinned_only if cells and all(PIN.get(c) for c in cells) else err)[kind].append(msg)
    PIN = {}; LES = []                       # tiết: dict(cid, d, b, p, lab, code, gv, gid, cell)
    cnt0 = collections.Counter(); cnt1 = collections.Counter(); changed = opened = closed = 0
    for cid in cn:
        c = cn[cid]
        for d in DAYS:
            for b in BS:
                for p in range(5):
                    e0 = B['tkb'][cid][d][b][p]; e1 = W[cid][d][b][p]; L0, L1 = val(e0), val(e1); cell = (cid, d, b, p)
                    if L0 not in ('OFF', '', None): cnt0[c, code(L0)] += 1
                    if code(L0) != code(L1): changed += 1
                    if L0 == 'OFF' and L1 not in ('OFF', '', None): opened += 1
                    if L0 not in ('OFF', '', None) and L1 == 'OFF': closed += 1
                    if isinstance(e0, dict) and e0.get('fixed'):
                        if isinstance(e1, dict) and e1.get('fixed') and code(L1) == code(L0): PIN[cell] = True
                        elif f'{c}|{L0}' not in ALLOW and f'{c}|{code(L0)}' not in ALLOW:
                            bad('ghim bi doi', (c, d, b, p + 1, L0, L1))
                    if L1 in ('', None): bad('o trong (chua xep)', (c, d, b, p + 1)); continue
                    if L1 == 'OFF': continue
                    cnt1[c, code(L1)] += 1
                    gid, gv = teachers(c, L1)
                    if gv is None: bad('khong tim duoc GV', (c, L1)); gv = ()
                    LES.append(dict(cid=cid, d=d, b=b, p=p, lab=L1, code=code(L1), gv=gv, gid=gid, cell=cell))
    for k in set(cnt0) | set(cnt1):
        if cnt0[k] != cnt1[k]: bad('so tiet lop-mon', (k, cnt0[k], cnt1[k]))
    def names(x): return {x['code'], x['lab']}

    # ---- GV: ô nghỉ, trùng giờ, luật
    TS = collections.defaultdict(list)           # (gv, d, b, p) -> [tiết]
    for x in LES:
        for g in x['gv']:
            TS[g, x['d'], x['b'], x['p']].append(x)
            if FO.get('teacher', {}).get(g, {}).get(f"{x['d']}|{x['b']}|{x['p']}"): bad('GV day o nghi', (g, cn[x['cid']], x['lab'], x['d'], x['b'], x['p'] + 1), [x['cell']])
    for k, xs in TS.items():
        units = {x['gid'] or (x['cid'], x['code']) for x in xs}
        if len(units) > 1: bad('trung gio GV', (k[0], k[1], k[2], k[3] + 1, sorted(f"{cn[x['cid']]}:{x['lab']}" for x in xs)), [x['cell'] for x in xs])
    teach = collections.defaultdict(dict)        # gv -> {(d,b,p): tiết đầu}
    for (g, d, b, p), xs in TS.items(): teach[g][d, b, p] = xs[0]
    def osd_mode(v):
        if truthy(v): return 'either'
        if isinstance(v, str): return {'morning': 'morning', 'sang': 'morning', 'afternoon': 'afternoon', 'chieu': 'afternoon', 'either': 'either'}.get(v.lower(), '')
        if not isinstance(v, dict): return ''
        if any(k in v for k in ('morning', 'sang', 'afternoon', 'chieu')):
            mm = truthy(v.get('morning')) or truthy(v.get('sang')); aa = truthy(v.get('afternoon')) or truthy(v.get('chieu'))
            return 'either' if mm and aa else 'morning' if mm else 'afternoon' if aa else ''
        return 'either' if truthy(v.get('either')) or truthy(v.get('both')) else ''
    st = collections.Counter(); per = collections.defaultdict(collections.Counter); singles = collections.defaultdict(list)
    TCAP = CFG.get('tran_tiet_ngay', {}); SOFT8 = toint(CFG.get('nguong_phat_tiet_ngay', 8))
    for g, S in teach.items():
        r = {k: v for k, v in C.get('teacher', {}).get(g, {}).items() if f'teacher.{k}' not in SKIP}
        sess_used = set()
        for d in DAYS:
            day_cells = [S[k]['cell'] for k in S if k[0] == d]
            n = len(day_cells)
            if n > SOFT8: st['ngay>nguong'] += 1; per[g]['ngay>nguong'] += 1
            if g in TCAP and n > int(TCAP[g]): bad('GV vuot tran tiet/ngay (cfg)', (g, d, n), day_cells)
            if per_day((r.get('maxPeriods') or {}).get('day'), d) and n > per_day(r['maxPeriods']['day'], d): bad('GV maxPeriods ngay', (g, d, n), day_cells)
            nm = r.get('noMorningP5AfternoonP1') or {}
            if (truthy(nm.get(d)) or truthy((nm.get('sang') or {}).get(d)) or truthy((nm.get('chieu') or {}).get(d))) and (d, 'sang', 4) in S and (d, 'chieu', 0) in S:
                bad('GV tiet 5 sang + tiet 1 chieu', (g, d), [S[d, 'sang', 4]['cell'], S[d, 'chieu', 0]['cell']])
            md = osd_mode((r.get('oneSessionPerDay') or {}).get(d))
            hs = [S[k]['cell'] for k in S if k[:2] == (d, 'sang')]; hc = [S[k]['cell'] for k in S if k[:2] == (d, 'chieu')]
            if (md == 'morning' and hc) or (md == 'afternoon' and hs) or (md == 'either' and hs and hc): bad('GV gioi han buoi day', (g, d, md), hs + hc)
            for b in BS:
                ps = sorted(p for (dd, bb, p) in S if dd == d and bb == b)
                if not ps: continue
                sess_used.add((d, b)); cells_s = [S[d, b, p]['cell'] for p in ps]
                st['buoi'] += 1; per[g]['buoi'] += 1
                if len(ps) == 1: st['buoi1tiet'] += 1; per[g]['buoi1tiet'] += 1; singles[g].append(f'{d} {b}')
                gaps = [p for p in range(ps[0], ps[-1] + 1) if p not in ps]
                st['tiettrong'] += len(gaps); per[g]['tiettrong'] += len(gaps)
                if len(gaps) >= 2:
                    st['buoi>=2trong'] += 1
                    if A.maxgap1: bad('buoi >=2 tiet trong', (g, d, b, [p + 1 for p in ps]), cells_s)
                if any(q + 1 in gaps for q in gaps): bad('2 tiet trong lien', (g, d, b, [p + 1 for p in ps]), cells_s)
                if per_day((r.get('maxPeriods') or {}).get(b), d) and len(ps) > per_day(r['maxPeriods'][b], d): bad('GV maxPeriods buoi', (g, d, b, len(ps)), cells_s)
                seq = [(p, loc[S[d, b, p]['cid']]) for p in ps if loc[S[d, b, p]['cid']]]
                if truthy(((r.get('oneLocationPerSession') or {}).get(b) or {}).get(d)) and len({L for _, L in seq}) > 1:
                    bad('GV >1 dia diem/buoi', (g, d, b, seq), cells_s)
                if truthy(((r.get('maxOneMovePerSession') or {}).get(b) or {}).get(d)):
                    segs = [L for i_, (_, L) in enumerate(seq) if i_ == 0 or seq[i_ - 1][1] != L]
                    if len(segs) > 2: bad('GV di chuyen 2 lan/buoi', (g, d, b, seq), cells_s)
                brk = {p for nm2, p in (('moveAtBreak23', 1), ('moveAtBreak34', 2)) if truthy(((r.get(nm2) or {}).get(b) or {}).get(d))}
                if brk or truthy(((r.get('gapBetweenLocations') or {}).get(b) or {}).get(d)):
                    for (p1, L1), (p2, L2) in zip(seq, seq[1:]):
                        if L1 != L2 and p2 - p1 <= 1 and p1 not in brk: bad('GV doi dia diem lien tiet', (g, d, b, p1 + 1, L1, L2), cells_s)
        mds = r.get('maxDaysSessions') or {}
        if toint(mds.get('maxSessions')) and len(sess_used) > toint(mds['maxSessions']): bad('GV vuot so buoi/tuan', (g, len(sess_used), mds['maxSessions']))
        if toint(mds.get('maxDays')) and len({d for d, _ in sess_used}) > toint(mds['maxDays']): bad('GV vuot so ngay/tuan', (g, mds['maxDays']))
        mma = r.get('maxMorningAfternoon') or {}
        for b, f in (('sang', 'morning'), ('chieu', 'afternoon')):
            if toint(mma.get(f)) and sum(1 for _, bb in sess_used if bb == b) > toint(mma[f]): bad('GV vuot so buoi sang/chieu', (g, b))
        for sk, on in (r.get('mustTeach') or {}).items():
            d, b, p = sk.split('|')
            if on and (d, b, int(p)) not in S: bad('GV thieu tiet o bat buoc', (g, sk))

    # ---- lớp - môn
    MAXSESS = toint(CFG.get('toi_da_tiet_mon_buoi', 2)); MAX_EX = set(CFG.get('ngoai_le_toi_da_tiet_buoi', [])); CONTIG_EX = set(CFG.get('ngoai_le_lien_tiet', []))
    byCM = collections.defaultdict(list)
    for x in LES: byCM[x['cid'], x['code']].append(x)
    def srule(cid, xs):
        for nm in {xs[0]['code']} | {x['lab'] for x in xs}:
            r = C.get('subject', {}).get(nm, {}).get('byClass', {}).get(cid)
            if r: return {k: v for k, v in r.items() if f'subject.{k}' not in SKIP}
        return {}
    for (cid, cd), xs in byCM.items():
        c = cn[cid]; r = srule(cid, xs); sa = r.get('sessionAllowed') or {}; mp = r.get('maxPeriods') or {}
        nm_ = {cd} | {x['lab'] for x in xs}
        for x in xs:
            if FO.get('subject', {}).get(cd, {}).get(f"{x['d']}|{x['b']}|{x['p']}"): bad('mon vao o cam', (c, cd, x['d'], x['b'], x['p'] + 1), [x['cell']])
            if (sa.get('allowMorning') is False and x['b'] == 'sang') or (sa.get('allowAfternoon') is False and x['b'] == 'chieu'): bad('mon sai buoi', (c, cd, x['d'], x['b']), [x['cell']])
        lim = toint(PG.get(f'{c}|{cd}')) or toint(mon_lim.get((khoi[cid], cd))) or 99
        for d in DAYS:
            dx = [x for x in xs if x['d'] == d]
            L = lim
            if per_day(mp.get('day'), d): L = min(L, per_day(mp['day'], d))
            if per_day(r.get('maxPeriodsDay'), d): L = min(L, per_day(r['maxPeriodsDay'], d))
            if len(dx) > L: bad('mon vuot gioi han tiet/ngay', (c, cd, d, len(dx), L), [x['cell'] for x in dx])
            if sa.get('oneSessionPerDay') and len({x['b'] for x in dx}) > 1: bad('mon hoc 2 buoi/ngay', (c, cd, d), [x['cell'] for x in dx])
            for b in BS:
                ps = sorted(x['p'] for x in dx if x['b'] == b); cells_s = [x['cell'] for x in dx if x['b'] == b]
                if not ps: continue
                if per_day(mp.get(b), d) and len(ps) > per_day(mp[b], d): bad('mon vuot tiet/buoi (luat app)', (c, cd, d, b, len(ps)), cells_s)
                if len(ps) > MAXSESS and not nm_ & MAX_EX: bad(f'mon > {MAXSESS} tiet/buoi', (c, cd, d, b, [p + 1 for p in ps]), cells_s)
                if ps[-1] - ps[0] + 1 != len(ps) and not nm_ & CONTIG_EX: bad('tach mon trong buoi', (c, cd, d, b, [p + 1 for p in ps]), cells_s)
                for nm2, p0 in (('avoidBreakPair23', 1), ('avoidBreakPair34', 2)):
                    if (r.get(nm2) or {}).get(SN[b]) and p0 in ps and p0 + 1 in ps: bad('mon vat qua gio ra choi', (c, cd, d, b, nm2), cells_s)
        for size, spec in (r.get('lessonBlocks') or {}).items():
            need = toint((spec or {}).get('min')); size = int(size)
            if not need or len(xs) < size: continue
            got = 0
            for d in DAYS:
                for b in BS:
                    ps = sorted(x['p'] for x in xs if x['d'] == d and x['b'] == b); run = best = 0
                    for i_, p in enumerate(ps): run = run + 1 if i_ and ps[i_ - 1] == p - 1 else 1; best = max(best, run)
                    if best >= size: got += 1
            if got < need: bad('thieu tiet lien (lessonBlocks)', (c, cd, size, got, need), [x['cell'] for x in xs])
    def gitems(gid): return set((C.get('groups', {}).get('subject', {}).get(gid) or {}).get('items') or [])
    for gid, rr in C.get('subjectGroup', {}).items():
        items = gitems(gid)
        for cid, bc in (rr.get('byClass') or {}).items():
            mp = bc.get('maxPeriods') or {}
            for d in DAYS:
                for b in BS + ['day']:
                    n = per_day(mp.get(b), d)
                    xs = [x for x in LES if x['cid'] == cid and x['d'] == d and (b == 'day' or x['b'] == b) and names(x) & items]
                    if n and len(xs) > n: bad('nhom mon vuot tiet', (cn[cid], gid, d, b, len(xs), n), [x['cell'] for x in xs])
    for cid, rr in (C.get('subjectNoSameSession') or {}).get('byClass', {}).items():
        for grp_ in ((rr.get('sameSession') or {}).get('groups') or {}).values():
            for d in DAYS:
                for b in BS:
                    xs = [x for x in LES if x['cid'] == cid and x['d'] == d and x['b'] == b and names(x) & set(grp_)]
                    if len({x['code'] for x in xs}) > 1: bad('mon khong cung buoi', (cn[cid], d, b, sorted({x['code'] for x in xs})), [x['cell'] for x in xs])

    # ---- giới hạn toàn trường
    MS = {}
    for cid in cn:
        n = [sum(1 for d in DAYS for e in W[cid][d][b] if val(e) not in ('OFF', '', None)) for b in BS]
        MS[cid] = 'sang' if n[0] >= n[1] else 'chieu'
    slot = collections.defaultdict(list)
    for x in LES: slot[x['d'], x['b'], x['p']].append(x)
    def units(xs, once): return {x['gid'] or x['cid'] for x in xs} if once else {x['cid'] for x in xs}
    for rule in C.get('timeLimit', []):
        items = gitems(rule.get('targetId')) if rule.get('targetType') == 'subjectGroup' else {rule.get('targetId')}
        pss = rule.get('perSlotBySession') or {}
        for (d, b, p), xs in slot.items():
            xs = [x for x in xs if names(x) & items]
            for field in ('classes', 'subjects'):
                raw = (pss.get(field) or {}).get(b, {}).get(d) if isinstance(pss.get(field), dict) else None
                if raw is None: raw = (pss.get(b) or {}).get(d) if isinstance(pss.get(b), dict) else None
                L = toint(raw) or toint((rule.get('perSlot') or {}).get(field))
                n = len({x['cid'] for x in xs}) if field == 'classes' else len({x['code'] for x in xs})
                if L and n > L: bad(f'timeLimit {field}', (rule.get('name'), d, b, p + 1, n, L), [x['cell'] for x in xs])
    gl = [({s}, r['globalLimit']) for s, r in C.get('subject', {}).items() if r.get('globalLimit')]
    gl += [(gitems(gid), r['globalLimit']) for gid, r in C.get('subjectGroup', {}).items() if r.get('globalLimit')]
    for items, g_ in gl:
        L = toint((g_.get('perSlot') or {}).get('classes'))
        for (d, b, p), xs in slot.items():
            xs = [x for x in xs if names(x) & items]
            if L and len({x['cid'] for x in xs}) > L: bad('globalLimit lop/tiet', (sorted(items), d, b, p + 1, len(xs), L), [x['cell'] for x in xs])
        L = toint((g_.get('perSession') or {}).get('classes'))
        if L:
            for d in DAYS:
                for b in BS:
                    xs = [x for x in LES if x['d'] == d and x['b'] == b and names(x) & items]
                    if len({x['cid'] for x in xs}) > L: bad('globalLimit lop/buoi', (sorted(items), d, b), [x['cell'] for x in xs])
    for cap in CFG.get('gioi_han_lop_cung_tiet', []):
        for (d, b, p), xs in slot.items():
            xs = [x for x in xs if names(x) & set(cap['mon']) and (not cap.get('chi_buoi_chinh') or MS[x['cid']] == b)]
            if cap.get('toan_truong') and len(units(xs, True)) > int(cap['toan_truong']):
                bad(f"tran lop/tiet {cap['mon'][0]}", (d, b, p + 1, len(units(xs, True)), cap['toan_truong']), [x['cell'] for x in xs])
            for L, n in (cap.get('theo_dia_diem') or {}).items():
                ys = [x for x in xs if loc[x['cid']] == L]
                if len(units(ys, True)) > int(n): bad(f"tran lop/tiet {cap['mon'][0]} {L}", (d, b, p + 1, len(units(ys, True)), n), [x['cell'] for x in ys])
    for f in CFG.get('cam_o', []):
        for x in LES:
            k = f"{x['d']}|{x['b']}|{x['p']}"
            if (not f.get('gv') or f['gv'] in x['gv']) and (not f.get('lop') or f['lop'] == cn[x['cid']]) and (not f.get('mon') or names(x) & set(f['mon'])) \
                    and any(fnmatch.fnmatchcase(k, pat) for pat in f['o']): bad('vao o cam (cfg)', (cn[x['cid']], x['lab'], k), [x['cell']])
    TB = CFG.get('trai_buoi_tranh_t5_sang_t1_chieu')
    if TB:
        for x in LES:
            if x['b'] != MS[x['cid']] and ((x['b'] == 'sang' and x['p'] == 4) or (x['b'] == 'chieu' and x['p'] == 0)) and not names(x) & set(TB.get('ngoai_le', [])):
                bad('trai buoi tiet 5 sang/tiet 1 chieu', (cn[x['cid']], x['lab'], x['d'], x['b']), [x['cell']])
    CS = CFG.get('chuyen_co_so')
    if CS:
        ok_after = {int(p) - 1 for p in CS.get('cho_phep_sau_tiet', [2])}; skip = set(CS.get('mon_bo_qua', [])); offL = CS.get('dia_diem_trai_buoi')
        moves = 0
        for g, S in teach.items():
            for (d, b, p), x in S.items():
                y = S.get((d, b, p + 1))
                if not y or p in ok_after or names(x) & skip or names(y) & skip: continue
                lx = offL if offL and x['b'] != MS[x['cid']] else loc[x['cid']]; ly = offL if offL and y['b'] != MS[y['cid']] else loc[y['cid']]
                if lx != ly:
                    moves += 1
                    if CS.get('che_do') == 'cung': bad('chuyen co so sat tiet', (g, d, b, p + 1), [x['cell'], y['cell']])
        st['chuyen_co_so_sat_tiet'] = moves
    for pair in CFG.get('han_che_cung_gio', []):
        st[f'trung_gio_{pair[0]}_{pair[1]}'] = sum(1 for k in teach[pair[0]] if k in teach.get(pair[1], {}))


    st['o_doi_so_voi_nen'] = changed; st['o_lop_mo_them'] = opened; st['o_lop_dong_bot'] = closed
    return dict(err=err, pinned=pinned_only, st=st, singles=singles, per=per)

R0 = analyze(B['tkb']); R = analyze(W)
seen0 = {(k, repr(m)) for k, ms in R0['err'].items() for m in ms}
new = collections.defaultdict(list); old = collections.defaultdict(list)
for k, ms in R['err'].items():
    for m_ in ms: (old if (k, repr(m_)) in seen0 else new)[k].append(m_)
print('LOI:', {k: len(v) for k, v in new.items()} or 'khong co')
for k, v in new.items(): print('  ', k, v[:6])
if old:
    print('CO SAN TRONG BAN NEN (khong do lan giai nay; bao lai, sua neu duoc yeu cau):', {k: len(v) for k, v in old.items()})
    for k, v in old.items(): print('  ', k, v[:4])
if R['pinned']:
    print('DO GHIM (chi gom o ghim giu nguyen, bao lai cho chu du an):', {k: len(v) for k, v in R['pinned'].items()})
    for k, v in R['pinned'].items(): print('  ', k, v[:4])
print('THONG KE:', dict(R['st']))
print('  (ban nen:', {k: R0['st'][k] for k in ('buoi', 'tiettrong', 'buoi1tiet', 'buoi>=2trong') if k in R0['st']}, ')')
print('BUOI 1 TIET:', {g: v for g, v in sorted(R['singles'].items())})
json.dump({g: dict(v) for g, v in R['per'].items()}, open(A.grid + '.gv.json', 'w', encoding='utf-8'), ensure_ascii=False)
sys.exit(1 if new else 0)
```

### `finalize.py` (38 dòng)

```python
# -*- coding: utf-8 -*-
"""Lưới mới -> kho hoàn chỉnh (+ file .cherry). Khoá/mở ô lớp cho khớp lưới: app TỰ XOÁ tiết nằm trên ô lớp bị khoá khi lưu.

python finalize.py <kho_nen.json> <grid_X.json> <store_X.json> [--cherry out.cherry --sid <sid> --name "THCS ..."]
"""
import sys, json, argparse
from cherry_io import pack

ap = argparse.ArgumentParser()
ap.add_argument('base'); ap.add_argument('grid'); ap.add_argument('out')
ap.add_argument('--cherry', default=''); ap.add_argument('--sid', default=''); ap.add_argument('--name', default='')
A = ap.parse_args()
D = json.load(open(A.base, encoding='utf-8'))
if D.get('format') == 'tkbcherry': D = D['data']
W = json.load(open(A.grid, encoding='utf-8')); W = W.get('tkb', W)
DAYS = ['thu2', 'thu3', 'thu4', 'thu5', 'thu6', 'thu7']
def val(e): return e.get('mon') if isinstance(e, dict) else e
FOC = D['tkbConstraints'].setdefault('fixedOff', {}).setdefault('class', {}); UO = D.setdefault('tkbUserOff', {})
opened = closed = 0
for cid, w in W.items():
    fo = FOC.setdefault(cid, {}); uo = UO.setdefault(cid, [])
    for d in DAYS:
        for b in ('sang', 'chieu'):
            for p in range(5):
                k = f'{d}|{b}|{p}'; old = val(D['tkb'][cid][d][b][p]); new = val(w[d][b][p])
                if new in ('', None): sys.exit(f'DUNG: luoi moi con o trong {cid} {k}')
                if new != 'OFF' and (fo.get(k) or k in uo):
                    fo.pop(k, None); uo[:] = [x for x in uo if x != k]; opened += 1
                if new == 'OFF' and old != 'OFF':
                    fo[k] = True
                    if k not in uo: uo.append(k)
                    closed += 1
D['tkb'] = W
json.dump(D, open(A.out, 'w', encoding='utf-8'), ensure_ascii=False)
print('da ghi', A.out, '| mo khoa', opened, 'o lop | khoa them', closed, 'o lop')
if A.cherry:
    if not A.sid: sys.exit('can --sid de dong goi .cherry')
    pack(D, A.cherry, A.sid, A.name or D['tkbConstraints'].get('meta', {}).get('schoolName', ''))
```

### `cherry_io.py` (53 dòng)

```python
# -*- coding: utf-8 -*-
"""Mở / đóng gói file .cherry và tóm tắt một kho.

python cherry_io.py unpack <in.cherry> <base.json>
python cherry_io.py info <file.cherry | kho.json>
python cherry_io.py pack <store.json> <out.cherry> --sid <sid> --name "THCS ..."
"""
import sys, json, datetime, argparse, collections

DAYS = ['thu2', 'thu3', 'thu4', 'thu5', 'thu6', 'thu7']; BS = ['sang', 'chieu']
def val(e): return e.get('mon') if isinstance(e, dict) else e

def load(p):
    d = json.load(open(p, encoding='utf-8'))
    return (d['data'], d) if d.get('format') == 'tkbcherry' else (d, None)

def info(D, wrap=None):
    if wrap: print('file .cherry: schoolId', wrap.get('schoolId'), '|', wrap.get('schoolName'), '| xuat luc', wrap.get('exportedAt'))
    meta = D.get('tkbConstraints', {}).get('meta', {})
    print('meta: scheduleSid', meta.get('scheduleSid'), '| TKB so', meta.get('scheduleNumber'), '| ap dung', meta.get('effectiveDate'))
    c = collections.Counter()
    for cid, g in D['tkb'].items():
        for d in DAYS:
            for b in BS:
                for e in g[d][b]:
                    v = val(e)
                    c['OFF' if v == 'OFF' else 'o trong ""' if v in ('', None) else 'ghim' if isinstance(e, dict) and e.get('fixed') else 'tiet thuong'] += 1
    print('lop', len(D['lop']), '| GV', len(D['giaovien']), '| mon', len(D['monhoc']), '| pccm', len(D.get('pccmMatrix', {})),
          '| day ghep', len(D.get('dayGhep', [])), '| o luoi', dict(c))

def pack(D, out, sid, name):
    cells = sum(1 for t in D['tkb'].values() for v in t.values() for arr in v.values() for x in arr if x and x != 'OFF')
    D.setdefault('tkbConstraints', {}).setdefault('meta', {})['scheduleSid'] = sid
    payload = {'format': 'tkbcherry', 'version': 1, 'app': 'tkbcherry.com', 'schoolId': sid, 'schoolName': name,
               'exportedAt': datetime.datetime.now(datetime.timezone.utc).isoformat(timespec='seconds').replace('+00:00', 'Z'),
               'summary': {'lop': len(D['lop']), 'giaovien': len(D['giaovien']), 'monhoc': len(D['monhoc']),
                           'pccm': len(D.get('pccmMatrix', {})), 'tkbCells': cells},
               'data': D}
    open(out, 'w', encoding='utf-8').write(json.dumps(payload, ensure_ascii=False))
    print('da ghi', out, payload['summary'])

if __name__ == '__main__':
    ap = argparse.ArgumentParser()
    ap.add_argument('cmd', choices=['unpack', 'info', 'pack']); ap.add_argument('src'); ap.add_argument('dst', nargs='?')
    ap.add_argument('--sid', default=''); ap.add_argument('--name', default='')
    A = ap.parse_args()
    D, wrap = load(A.src)
    if A.cmd == 'info': info(D, wrap)
    elif A.cmd == 'unpack':
        info(D, wrap); json.dump(D, open(A.dst, 'w', encoding='utf-8'), ensure_ascii=False); print('da ghi', A.dst)
    else:
        if not A.sid: sys.exit('can --sid (ma kho TKB dich)')
        pack(D, A.dst, A.sid, A.name or (wrap or {}).get('schoolName') or D.get('tkbConstraints', {}).get('meta', {}).get('schoolName', ''))
```

### `prep_lib.py` (109 dòng)

```python
# -*- coding: utf-8 -*-
"""Thao tác chuẩn để áp yêu cầu của trường lên kho. Dùng trong prepN.py, KHÔNG sửa tay JSON.

    from prep_lib import *
    D = load('base0.json')
    set_teacher(D, '6A1', 'Toán', 'T.An')            # đổi GV dạy (pccmMatrix + tkbLessonTeachers)
    teacher_off(D, 'GV.X', 'thu3')                   # nghỉ trọn thứ 3
    move_day_off(D, 'GV.Y', 'thu5', 'thu3')          # đổi ngày nghỉ T5 -> T3 (không cộng dồn)
    save(D, 'cur1.json'); print_log()
Tiết đánh số 1..5 như trên màn hình; khoá ô trong kho dùng vị trí 0..4.
"""
import json, collections

DAYS = ['thu2', 'thu3', 'thu4', 'thu5', 'thu6', 'thu7']; BS = ['sang', 'chieu']
LOG = []
def val(e): return e.get('mon') if isinstance(e, dict) else e
def load(p):
    d = json.load(open(p, encoding='utf-8'))
    return d['data'] if d.get('format') == 'tkbcherry' else d
def save(D, p): json.dump(D, open(p, 'w', encoding='utf-8'), ensure_ascii=False); print('da ghi', p)
def print_log():
    for x in LOG: print(' ', *x)
    print(len(LOG), 'thay doi')
def lop_id(D, ten):
    for l in D['lop']:
        if l['ten'] == ten: return l['id']
    raise KeyError(f'khong co lop {ten}')
def full_name(D, ma): return {m['ma']: m['ten'] for m in D['monhoc']}.get(ma, ma)
def code(D, L): return {m['ten']: m['ma'] for m in D['monhoc']}.get(L, L)
def labels_on_grid(D, lop, ma):
    g = D['tkb'][lop_id(D, lop)]
    return {val(e) for d in DAYS for b in BS for e in g[d][b] if val(e) not in ('OFF', '', None) and code(D, val(e)) == ma}
def magv_exists(D, gv): return any(t['magv'] == gv for t in D['giaovien'])

def set_teacher(D, lop, ma, gv):
    """Đổi GV của bài (lớp, mã môn). gv = 'GV1' hoặc 'GV1, GV2' (cùng dạy)."""
    for g in [s.strip() for s in gv.split(',')]:
        if not magv_exists(D, g): raise KeyError(f'khong co magv {g} trong giaovien')
    k = f'{lop}|{ma}'; old = D['pccmMatrix'].get(k)
    D['pccmMatrix'][k] = gv
    LT = D.setdefault('tkbLessonTeachers', {})
    for lab in {ma, full_name(D, ma)} | labels_on_grid(D, lop, ma): LT[f'{lop}|{lab}'] = gv
    LOG.append(('doi GV', k, old, '->', gv))

def _cells(thu, buoi, tiet):
    thus = [thu] if isinstance(thu, str) else list(thu)
    buois = [buoi] if isinstance(buoi, str) else list(buoi)
    return [f'{d}|{b}|{p - 1}' for d in thus for b in buois for p in tiet]
def teacher_off(D, gv, thu, buoi=('sang', 'chieu'), tiet=(1, 2, 3, 4, 5), on=True):
    """GV nghỉ (on=True) / bỏ nghỉ (on=False) các ô thu × buoi × tiet."""
    fo = D['tkbConstraints'].setdefault('fixedOff', {}).setdefault('teacher', {}).setdefault(gv, {})
    for k in _cells(thu, buoi, tiet):
        if on: fo[k] = True
        else: fo.pop(k, None)
    LOG.append(('GV nghi' if on else 'GV bo nghi', gv, thu, buoi, tiet))
def move_day_off(D, gv, from_thu, to_thu):
    teacher_off(D, gv, from_thu, on=False); teacher_off(D, gv, to_thu, on=True)
def teacher_rule(D, gv):
    """Trả về dict luật của GV để sửa trực tiếp, ví dụ teacher_rule(D,'GV.X')['maxDaysSessions'] = {'maxSessions': 5}."""
    return D['tkbConstraints'].setdefault('teacher', {}).setdefault(gv, {})
def set_so_tiet(D, lop, ma, n): D.setdefault('pccmTietMatrix', {})[f'{lop}|{ma}'] = str(n); LOG.append(('so tiet', lop, ma, n))
def set_gioi_han(D, lop, ma, n): D.setdefault('pccmGioihanMatrix', {})[f'{lop}|{ma}'] = str(n); LOG.append(('gioi han/ngay', lop, ma, n))

def lock_class_cell(D, lop, k):
    cid = lop_id(D, lop); d, b, p = k.split('|')
    D['tkb'][cid][d][b][int(p)] = 'OFF'
    D['tkbConstraints']['fixedOff'].setdefault('class', {}).setdefault(cid, {})[k] = True
    uo = D.setdefault('tkbUserOff', {}).setdefault(cid, [])
    if k not in uo: uo.append(k)
def add_lesson(D, lop, label, cells, fixed=False):
    """Thêm tiết vào các ô đang OFF của lớp (mở khoá ô). cells = ['thu2|chieu|3', ...] (vị trí 0..4)."""
    cid = lop_id(D, lop)
    for k in cells:
        d, b, p = k.split('|')
        if val(D['tkb'][cid][d][b][int(p)]) != 'OFF': raise ValueError(f'o {lop} {k} khong trong')
        D['tkb'][cid][d][b][int(p)] = {'fixed': True, 'mon': label} if fixed else label
        D['tkbConstraints']['fixedOff'].get('class', {}).get(cid, {}).pop(k, None)
        uo = D.get('tkbUserOff', {}).get(cid, [])
        if k in uo: uo.remove(k)
    LOG.append(('them tiet', lop, label, cells))
def remove_subject(D, ma, lops=None):
    """Bỏ hẳn một môn (của mọi lớp hoặc các lớp trong lops): xoá ô + khoá ô, xoá khoá PCCM/GV/phòng, xoá dòng 'mon' khi bỏ toàn trường."""
    names = {ma, full_name(D, ma)}; n = 0
    for l in D['lop']:
        if lops and l['ten'] not in lops: continue
        for d in DAYS:
            for b in BS:
                for p, e in enumerate(D['tkb'][l['id']][d][b]):
                    if val(e) in names or code(D, val(e)) == ma: lock_class_cell(D, l['ten'], f'{d}|{b}|{p}'); n += 1
        for key in ('pccmMatrix', 'pccmTietMatrix', 'pccmGioihanMatrix', 'tkbLessonTeachers', 'tkbLessonRooms', 'pccmRoomMatrix'):
            for lab in names: D.get(key, {}).pop(f"{l['ten']}|{lab}", None)
    if not lops: D['mon'] = [m for m in D['mon'] if m['ten'] != ma]
    LOG.append(('bo mon', ma, lops or 'toan truong', n, 'o'))

def holes(D):
    cn = {l['id']: l['ten'] for l in D['lop']}
    return [(cn[cid], f'{d}|{b}|{p}') for cid, g in D['tkb'].items() for d in DAYS for b in BS for p, e in enumerate(g[d][b]) if val(e) in ('', None)]
def fill_holes(D, ref):
    """Lấp ô "" (tiết trường đã đưa về Chưa phân) bằng đúng các tiết còn thiếu so với kho tham chiếu ref (bản đã giao trước)."""
    cn = {l['id']: l['ten'] for l in D['lop']}; done, warn = [], []
    def labs(g): return collections.Counter(val(e) for d in DAYS for b in BS for e in g[d][b] if val(e) not in ('OFF', '', None))
    for cid, g in D['tkb'].items():
        hs = [(d, b, p) for d in DAYS for b in BS for p in range(5) if val(g[d][b][p]) in ('', None)]
        if not hs: continue
        miss = list((labs(ref['tkb'][cid]) - labs(g)).elements())
        if len(miss) != len(hs): warn.append((cn[cid], 'thieu', miss, 'o trong', hs)); continue
        for (d, b, p), lab in zip(hs, miss): g[d][b][p] = lab; done.append((cn[cid], d, b, p + 1, lab))
    for w in warn: print('CANH BAO khong lap duoc (hoi chu du an):', *w)
    LOG.append(('lap o trong', len(done))); return done
```

### `suc_chua.py` (43 dòng)

```python
# -*- coding: utf-8 -*-
"""Kiểm sức chứa trước khi giải dài: GV nào cần nhiều tiết hơn số ô còn dạy được (toàn tuần / từng buổi) thì CHẮC CHẮN vô nghiệm.

python suc_chua.py <cur.json>
"""
import sys, json, collections
D = json.load(open(sys.argv[1], encoding='utf-8')); D = D.get('data', D) if D.get('format') == 'tkbcherry' else D
DAYS = ['thu2', 'thu3', 'thu4', 'thu5', 'thu6', 'thu7']; BS = ['sang', 'chieu']
def val(e): return e.get('mon') if isinstance(e, dict) else e
def key(t): return f'{DAYS[t // 10]}|{BS[(t % 10) // 5]}|{t % 5}'
F = {m['ten']: m['ma'] for m in D['monhoc']}; cn = {l['id']: l['ten'] for l in D['lop']}
FO = D['tkbConstraints'].get('fixedOff', {}); P = D['pccmMatrix']; LT = D.get('tkbLessonTeachers', {})
grp = {(l, lab): g for g in D.get('dayGhep', []) for l in g['lop'] for lab in (g.get('ten'), g.get('viettat'))}
need = collections.Counter(); cand = collections.defaultdict(set); need_s = collections.Counter(); seen_joint = set()
for cid, g in D['tkb'].items():
    c = cn[cid]; offc = {k for k, v in FO.get('class', {}).get(cid, {}).items() if v}
    open_ = [t for t in range(60) if val(g[DAYS[t // 10]][BS[(t % 10) // 5]][t % 5]) != 'OFF' and key(t) not in offc] + \
            [t for t in range(60) if isinstance(g[DAYS[t // 10]][BS[(t % 10) // 5]][t % 5], dict)]
    per = collections.Counter(val(g[DAYS[t // 10]][BS[(t % 10) // 5]][t % 5]) for t in range(60)
                              if val(g[DAYS[t // 10]][BS[(t % 10) // 5]][t % 5]) not in ('OFF', '', None))
    for lab, n in per.items():
        if (c, lab) in grp and len(grp[c, lab]['lop']) > 1:
            if grp[c, lab]['id'] in seen_joint: continue
            seen_joint.add(grp[c, lab]['id'])
        v = P.get(f'{c}|{F.get(lab, lab)}') or P.get(f'{c}|{lab}') or LT.get(f'{c}|{lab}') or ', '.join(grp.get((c, lab), {}).get('gv', []))
        def cell(t): return g[DAYS[t // 10]][BS[(t % 10) // 5]][t % 5]
        own_pin = {t for t in range(60) if isinstance(cell(t), dict) and cell(t).get('fixed') and val(cell(t)) == lab}
        free = {t for t in open_ if not (isinstance(cell(t), dict) and cell(t).get('fixed'))}   # ô ghim của bài khác không dùng được
        for gv in [s.strip() for s in v.split(',') if s.strip()]:
            offt = {k for k, vv in FO.get('teacher', {}).get(gv, {}).items() if vv}
            ts = {t for t in free if key(t) not in offt}
            need[gv] += n; cand[gv] |= ts | own_pin
            for t in own_pin: need_s[gv, (t % 10) // 5] += 1                  # tiết ghim nằm đúng buổi của nó
            sess = {(t % 10) // 5 for t in ts}
            if n > len(own_pin) and len(sess) == 1: need_s[gv, sess.pop()] += n - len(own_pin)
bad = 0
for gv in sorted(need):
    if need[gv] > len(cand[gv]): print(f'VO NGHIEM: {gv} can {need[gv]} tiet, chi con {len(cand[gv])} o'); bad += 1
    for s in (0, 1):
        av = len({t for t in cand[gv] if (t % 10) // 5 == s})
        if need_s[gv, s] > av: print(f'VO NGHIEM: {gv} can {need_s[gv, s]} tiet buoi {BS[s]}, chi con {av} o {BS[s]}'); bad += 1
    if 0 < len(cand[gv]) - need[gv] <= 2: print(f'sat: {gv} can {need[gv]} / {len(cand[gv])} o')
print('xong:', bad, 'GV chac chan vo nghiem' if bad else 'khong thay vo nghiem do suc chua (van co the vo nghiem vi luat khac)')
```

### `lich_gv.py` (30 dòng)

```python
# -*- coding: utf-8 -*-
"""In lịch tuần của một vài GV (trả lời "sao cô X lại lẻ tiết?") và so hai lưới.

python lich_gv.py <kho.json> [grid_X.json] GV1 GV2 ...     (không có grid -> dùng lưới trong kho)
"""
import sys, json
args = sys.argv[1:]
D = json.load(open(args.pop(0), encoding='utf-8')); D = D['data'] if D.get('format') == 'tkbcherry' else D
W = D['tkb']
if args and args[0].endswith(('.json', '.cherry')):
    W = json.load(open(args.pop(0), encoding='utf-8')); W = W.get('data', W); W = W.get('tkb', W)
DAYS = ['thu2', 'thu3', 'thu4', 'thu5', 'thu6', 'thu7']; BS = ['sang', 'chieu']
def val(e): return e.get('mon') if isinstance(e, dict) else e
F = {m['ten']: m['ma'] for m in D['monhoc']}; cn = {l['id']: l['ten'] for l in D['lop']}
grp = {(l, lab): tuple(g.get('gv') or []) for g in D.get('dayGhep', []) for l in g['lop'] for lab in (g.get('ten'), g.get('viettat'))}
def gv(c, lab):
    v = D['pccmMatrix'].get(f'{c}|{F.get(lab, lab)}') or D['pccmMatrix'].get(f'{c}|{lab}') or D.get('tkbLessonTeachers', {}).get(f'{c}|{lab}')
    return tuple(s.strip() for s in v.split(',')) if v else grp.get((c, lab), ())
diff = sum(1 for c in W for d in DAYS for b in BS for p in range(5) if F.get(val(D['tkb'][c][d][b][p]), val(D['tkb'][c][d][b][p])) != F.get(val(W[c][d][b][p]), val(W[c][d][b][p])))
print('o khac luoi trong kho:', diff)
for t in args:
    print('==', t, '(ô: Lớp:Môn, * = ghim, . = trống)')
    for d in DAYS:
        row = []
        for b in BS:
            for p in range(5):
                h = [f"{cn[c]}:{F.get(val(W[c][d][b][p]), val(W[c][d][b][p]))}{'*' if isinstance(W[c][d][b][p], dict) else ''}"
                     for c in W if val(W[c][d][b][p]) not in ('OFF', '', None) and t in gv(cn[c], val(W[c][d][b][p]))]
                row.append('/'.join(h) or '.')
        if any(x != '.' for x in row): print('  ', d, 'S:', ' '.join(row[:5]), '| C:', ' '.join(row[5:]))
```

