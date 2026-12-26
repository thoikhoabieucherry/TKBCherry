# Quy trình xếp TKB theo yêu cầu của trường (sổ tay cho agent)

*Viết 12/12/2026 cho agent bên ngoài (Dot / Codex / agent khác) nhận việc "xếp lại TKB cho trường X".
Rút ra từ các đợt đã làm: Tân Phú Trung, Hòa Phú, An Nhơn Tây, Phạm Văn Hai, Củ Chi 2, Nguyễn Huệ (chi tiết từng đợt nằm trong
`docs/PROJECT_HANDOFF.md`).*

> **Bản giao cho Dot**: [`DOT_XEP_TKB.md`](DOT_XEP_TKB.md) là tài liệu tự đủ (quy trình + bộ script dùng chung `solve.py`/`verify.py`/…
> nằm ngay trong file, luật riêng của trường để trong `truong.json`). Sổ tay này giữ lịch sử và các script cũ theo từng trường trong `scratch/`.

---

## 0. Tóm tắt

```
Yêu cầu của trường (Excel PCCM / văn bản yêu cầu / trường tự sửa rồi xuất .cherry)
  → lấy kho nền (.cherry mới nhất)            → base.json
  → áp thay đổi bằng script prepN.py          → curN.json
  → giải CP-SAT ngoài app (solve_*.py)        → web_tkb_X.json   (chỉ lưới TKB)
  → kiểm tra độc lập (verify.py)              → 0 lỗi + bảng số liệu
  → đóng gói (finalize.py)                    → store_X.json + <sid>_<Trường>_<việc>_<dd-mm>.cherry
  → chủ dự án tự nhập bằng nút "File .cherry" trong app
  → ghi một mục vào docs/PROJECT_HANDOFF.md
```

Agent **không** sửa mã nguồn app, **không** deploy, **không** ghi lên máy chủ. Thứ giao cho chủ dự án là **một file `.cherry`** kèm báo cáo.

---

## 1. Quy tắc bắt buộc

1. **Dữ liệu trường là dữ liệu thật** (tên giáo viên, lớp). Mọi file làm việc để trong `scratch/<trường>_<việc>/` (đã gitignore).
   Không commit kho hay `.cherry`, không tải lên dịch vụ ngoài. Không để file trong thư mục gốc của repo.
2. **Không ghi thẳng vào kho sống.** Chỉ giao file `.cherry`. Nút nhập `.cherry` **thay toàn bộ kho** của trường,
   nên phải nói rõ cho chủ dự án biết file được dựng từ bản kho nào.
3. **Giữ 100% ô ghim** (`{"fixed": true, ...}`), trừ những ô mà chủ dự án cho phép thả. Ghi rõ từng ô được thả trong báo cáo.
4. **Không tự nới luật của trường**: ô nghỉ của giáo viên, luật trong "Yêu cầu", giới hạn tiết. Nếu bài toán vô nghiệm thì tìm đúng
   nguyên nhân (mục 8), đưa ra 2–3 phương án rồi hỏi chủ dự án.
5. **Chỉ đổi phần được yêu cầu.** "Giữ nguyên tắc cũ" nghĩa là giữ mọi luật trong kho, cộng với các luật nằm ngoài app đã ghi
   trong mục handoff gần nhất của trường.
6. **Việc làm file Excel PCCM chỉ sửa Excel.** Không giải lại TKB và cũng không đề nghị giải lại để khớp với Excel. Chỗ nào Excel khác TKB
   thì ghi vào sheet rà soát.
7. **Số liệu trong báo cáo phải lấy từ script verify**, không ước lượng.
8. **Giữ đủ dấu vết của mỗi lượt** (`prepN.py`, `curN.json`, log, `web_tkb_X.json`, `stats_X.json`, `store_X.json`) để làm lại được.
   Đặt tên lần lượt A, B, C… và ghi rõ bản nào là bản cuối.

---

## 2. Môi trường

```bash
cd TKBCherry
python3 -m venv scratch/venv                     # python3 của hệ thống KHÔNG có ortools
scratch/venv/bin/pip install ortools openpyxl
PY=scratch/venv/bin/python
```

- Không tạo venv trong scratchpad hay `/tmp` vì các thư mục đó có thể bị dọn giữa phiên.
- Máy Mac của chủ dự án **không có node** (không chạy được `web/pages/tkb-constraints.js`), **không có LibreOffice**
  (không tính lại công thức Excel) và **không có quyền SSH/VPS**, nên không đọc được kho sống. Muốn có bản mới nhất thì nhờ chủ dự án
  xuất `.cherry`.
- Mỗi lượt giải chạy 600–2400 giây với 8–16 luồng (`--w`). Chạy nền và ghi log (`> run_X.log 2>&1`).

---

## 3. Đầu vào và nơi tìm

| Thứ | Nơi thường gặp |
|---|---|
| Yêu cầu / PCCM của trường | `../phancong/<trường>/moi/*.xlsx`, `*.docx`; `~/Downloads/`; hoặc ghi thẳng trong tin nhắn |
| Kho nền tốt nhất | file `.cherry` chủ dự án vừa xuất từ kho sống (`~/Downloads/<sid>.cherry`) |
| Kho nền dự phòng | bản đã giao lần trước: `scratch/<trường>…/store_*.json`. **Phải ghi rõ giả định** "trường chưa sửa kho từ ngày …" |
| Luật cũ, công cụ cũ | `grep -n "<sid>\|<tên trường>" docs/PROJECT_HANDOFF.md docs/archive/*.md`, rồi mở thư mục scratch mà mục đó nêu |

`sid` (mã kho của một TKB) có dạng `af5ldw7i8y6`: phần đầu là mã trường, ký tự cuối là số thứ tự TKB.
Mỗi TKB mới của trường là một sid khác (ví dụ `…y5` → `…y6`).

---

## 4. Dữ liệu: file `.cherry` và kho

### 4.1 File `.cherry`

```json
{"format": "tkbcherry", "version": 1, "app": "tkbcherry.com",
 "schoolId": "<sid>", "schoolName": "THCS …", "exportedAt": "2026-12-06T05:00:00Z",
 "summary": {"lop": 74, "giaovien": 140, "monhoc": 25, "pccm": 1032, "tkbCells": 2341},
 "data": { …KHO… }}
```

Mở file:

```python
import json
p = json.load(open('in.cherry', encoding='utf-8'))
D = p['data'] if p.get('format') == 'tkbcherry' else p        # app nhận cả kho thô không bọc
json.dump(D, open('base.json', 'w', encoding='utf-8'), ensure_ascii=False)
```

Khi đóng gói lại, `schoolId` phải là **sid đích**. Nếu dựng TKB mới từ kho của TKB cũ thì sửa luôn
`D['tkbConstraints']['meta']['scheduleSid']` (và `effectiveDate` nếu có ngày áp dụng).

### 4.2 Các khoá chính của kho (`D`)

| Khoá | Ý nghĩa |
|---|---|
| `lop[]` | `{id: "L001", ten: "6A1", khoi: "Khối 6", diadiem: "Địa điểm 1"}`. Lưới TKB đánh khoá theo **`id`**, PCCM đánh khoá theo **`ten`** |
| `giaovien[]` | `{magv: "T.An", hodem, ten}`. Mọi luật và PCCM dùng `magv`. Excel của trường thường ghi họ tên đầy đủ, phải tự đối chiếu |
| `monhoc[]` | `{ma: "CN", ten: "Công nghệ"}`: mã môn ↔ tên đầy đủ |
| `mon[]` | tiết chuẩn theo khối: `{khoi, ten: <mã môn>, sotiet, gioihan}` (`gioihan` = số tiết tối đa/ngày) |
| `pccmMatrix` | `"6A1|Toán" → "T.An"`. Hai giáo viên cùng dạy thì ghi `"GV1, GV2"` (cả hai cùng bận) |
| `pccmTietMatrix` / `pccmGioihanMatrix` | ghi đè số tiết / giới hạn tiết mỗi ngày cho từng `Lớp|Môn` (giá trị là chuỗi, ví dụ `"3"`) |
| `tkbLessonTeachers` | bản sao GV theo **nhãn** tiết: có cả `"6A1|CN"` lẫn `"6A1|Công nghệ"`. Đổi PCCM thì phải sửa cả hai |
| `tkbLessonRooms` | phòng theo nhãn, ít khi phải đụng |
| `dayGhep[]` | Dạy ghép: `{id, lop: [...], mon: [...], gv: [...], sotiet, gioihan, ten, viettat}`. **Nhiều lớp = một tiết học chung**: các lớp học cùng giờ, GV chỉ tính bận một lần. `gv: []` = tiết không có giáo viên |
| `tkb` | lưới TKB (xem 4.3) |
| `tkbUserOff` | `{lopId: ["thu2|chieu|0", ...]}`: ô nghỉ do người dùng khoá, luôn đi cùng `tkbConstraints.fixedOff.class` |
| `tkbConstraints` | toàn bộ "Yêu cầu" (xem 4.4) |

### 4.3 Lưới TKB

`D['tkb'][lopId][thu2..thu7][sang|chieu]` là mảng 5 phần tử. Vị trí 0..4 ứng với **tiết 1..5** trên màn hình.

| Giá trị ô | Nghĩa |
|---|---|
| `"OFF"` | lớp không học ô này |
| `""` / `null` | ô có học nhưng đang trống (tiết bị đưa về "Chưa phân"), **phải lấp** |
| `"Toán"`, `"Công nghệ"`, `"Toán 6A1"` | tiết thường. Nhãn có thể là **mã môn**, **tên đầy đủ** hoặc **nhãn Dạy ghép**; quy về mã bằng `{m['ten']: m['ma'] for m in D['monhoc']}` |
| `{"fixed": true, "mon": "HĐTN"}` | **ô ghim**, không được di chuyển |

Khoá ô dùng trong luật: `"thu2|sang|0"` (thứ|buổi|vị trí 0..4). Trong script giải, ô được đánh chỉ số
`t = ngày*10 + buổi*5 + vị trí` (ngày 0 = thứ 2, buổi 0 = sáng), tổng cộng 60 ô. Thứ 7 thường `OFF` hết.

Thứ tự tìm GV của một ô (giống `verify.py`): **dayGhep (theo lớp + `ten`/`viettat`) → `pccmMatrix["lớp|mã"]` → `pccmMatrix["lớp|nhãn"]` →
`tkbLessonTeachers["lớp|nhãn"]`**. So thẳng nhãn thô với mã môn sẽ sót tiết (đã gặp lỗi này).

Số tiết của một bài (lớp, môn): khi giải lại trên lưới có sẵn thì **đếm từ lưới hiện tại**; khi xếp mới thì lấy
`pccmTietMatrix`, nếu không có thì `mon.sotiet` của khối. Giới hạn tiết/ngày: `pccmGioihanMatrix`, nếu không có thì `mon.gioihan`.

**Buổi chính / trái buổi của lớp**: buổi nào có nhiều tiết hơn trong tuần là buổi chính, buổi còn lại là "trái buổi".

### 4.4 `tkbConstraints` (các "Yêu cầu" trong app)

| Khoá | Nội dung |
|---|---|
| `fixedOff.class[lopId]` / `.teacher[magv]` / `.subject[mã]` | `{"thu5|sang|0": true, ...}`: ô cấm (lớp không học / GV nghỉ / môn không xếp) |
| `teacher[magv]` | luật GV (bảng dưới) |
| `subject[mã].byClass[lopId]` | luật môn theo lớp (bảng dưới) |
| `subjectGroup`, `groups` | luật theo nhóm môn / nhóm GV / nhóm lớp |
| `subjectNoSameSession.byClass[lopId].sameSession.groups` | các nhóm môn không được học chung một buổi |
| `timeLimit[]` | số lớp tối đa học cùng một môn trong một tiết (ví dụ phòng Tin: `perSlotBySession.subjects.sang.thu2 = 3`) |
| `meta` | `scheduleSid`, `effectiveDate`, `schoolName`, … |

Luật GV (`teacher[magv]`; tên hiển thị lấy từ `web/pages/tkb-constraints.js`):

| Khoá | Tên trong app |
|---|---|
| `maxDaysSessions` `{maxDays, maxSessions}` | Giới hạn số ngày dạy & buổi dạy/1 tuần |
| `maxPeriods` (`.sang/.chieu/.day[thu]`) | Giới hạn số tiết dạy/1 buổi (và /ngày) |
| `maxMorningAfternoon` | Giới hạn số buổi dạy sáng & chiều |
| `oneSessionPerDay` | Giới hạn buổi dạy (mỗi ngày: chỉ sáng / chỉ chiều / sáng hoặc chiều) |
| `noMorningP5AfternoonP1` | Không dạy tiết 5 sáng & tiết 1 chiều (cùng ngày) |
| `oneLocationPerSession` | Chỉ dạy 1 địa điểm/1 buổi |
| `gapBetweenLocations` | Có tiết trống giữa 2 địa điểm |
| `maxOneMovePerSession` | Không di chuyển 2 lần/1 buổi |
| `moveAtBreak23` / `moveAtBreak34` | Đổi địa điểm ở giờ ra chơi (tiết 2-3 / 3-4) |
| `mustTeach` | Vị trí phải có tiết dạy |

Luật môn (`subject[mã].byClass[lopId]`):

| Khoá | Tên trong app |
|---|---|
| `lessonBlocks` `{"2": {min: 1}}` | Số buổi có tiết học liền (ít nhất `min` khối 2 tiết) |
| `avoidBreakPair23` / `avoidBreakPair34` | Tránh 2 tiết liền vắt qua giờ ra chơi |
| `sessionAllowed` `{allowMorning, allowAfternoon, oneSessionPerDay}` | Giới hạn buổi của môn; mỗi ngày chỉ học 1 buổi |
| `linkedDays`, `spacingDays`, `noSameDay`, `noSameSession`, `maxPeriods`, `maxPeriodsDay`, `maxSessions`, `weeklySessionPeriods` | như tên trong app |

Gặp khoá luật lạ thì **đọc cách app kiểm luật đó** trong `web/pages/tkb-constraints.js` (hàm validate) và cách engine đọc trong
`solver_runtime/src/tkb_optimizer_ref/rules.py` trước khi mô hình hoá. **Không được lờ luật đi.**

Ngoài luật trong app, mỗi trường thường có thêm **luật miệng** (sân GDTC tối đa 8 lớp/tiết, phòng Tin ≤ 3, trái buổi học ở Địa điểm 2,
GV chuyển cơ sở phải có tiết trống hoặc chuyển ở giờ ra chơi 2–3, Anh văn tổng ≤ 2 tiết/buổi…). Các luật này **chỉ có trong script giải
và trong handoff**, nên phải đọc mục handoff của trường.

---

## 5. Quy trình từng bước

### Bước 1 — Nhận việc
- Xác định: trường, **sid đích**, nguồn yêu cầu, ngày áp dụng, và loại việc:
  (a) PCCM mới → xếp lại toàn trường; (b) sửa nhỏ (GV đổi ngày nghỉ, thêm/bớt môn) → **giải ít thay đổi**;
  (c) trường đã tự sửa và xuất `.cherry` → giữ mọi ghim của trường, tối ưu phần còn lại; (d) chỉ làm file Excel PCCM (mục 12).
- Đọc mục handoff gần nhất của trường. Tạo `scratch/<trường>_<việc>/`, chép script của lần trước vào làm điểm xuất phát.

### Bước 2 — Lấy kho nền
- Mở `.cherry` thành `base0.json` (mục 4.1). Ghi lại số lớp, GV, tiết, số ô ghim, số ô `""`.
- Nếu kho có ô `""`: đó là tiết trường đã đưa về "Chưa phân". Lấp lại bằng đúng các bài còn thiếu so với bản trước
  (`scratch/af5ldw_pccm1205/prep8.py`); số ô trống phải khớp số tiết thiếu, không khớp thì in cảnh báo và hỏi.

### Bước 3 — Đọc yêu cầu → danh sách thay đổi
- Excel PCCM: mỗi trường một kiểu (ma trận lớp × môn; sheet từng môn với cột "LỚP DẠY" dạng chữ như `"CN 8 từ 8a11 → 8a18"`, `"9a10,11,12,13"`;
  sheet tổng). Viết `parse.py` ra `changes.json` gồm các dòng `[khoá "Lớp|Mã", GV cũ, GV mới, nguồn]`.
- **Đối chiếu chéo** (sheet môn ↔ sheet tổng ↔ Word) và tổng tiết từng GV. Chỗ nào lệch thì liệt kê ra và hỏi, hoặc theo đúng nguồn
  chủ dự án chỉ định. Lớp không tồn tại, GV không có trong `giaovien`, hay một ô có hai GV thì đều phải hỏi.
- In bảng thay đổi cho chủ dự án xem trước khi giải nếu thay đổi lớn hoặc có điểm mơ hồ.

### Bước 4 — Áp thay đổi (`prepN.py` → `curN.json`)
Mỗi lượt một script ngắn, đọc file vào và ghi file ra, **không sửa tay JSON**. Các thao tác thường gặp:

| Việc | Cách làm |
|---|---|
| Đổi GV dạy | `pccmMatrix["Lớp|Mã"]`, và `tkbLessonTeachers` cho **cả** `"Lớp|Mã"` lẫn `"Lớp|Tên đầy đủ"` |
| GV nghỉ ngày/buổi | đặt `fixedOff.teacher[magv]["thuN|buổi|p"] = true` cho từng ô. **"Đổi nghỉ T5 thành T3"** thì xoá ô T5 rồi thêm ô T3, không cộng dồn |
| Bỏ một môn | xoá các ô của môn trên lưới và khoá ô đó (`fixedOff.class` + `tkbUserOff`); xoá khoá trong `pccmMatrix`/`pccmTietMatrix`/`pccmGioihanMatrix`/`tkbLessonTeachers`/`tkbLessonRooms`; xoá dòng `mon` |
| Đổi số tiết / giới hạn | `pccmTietMatrix` / `pccmGioihanMatrix` (chuỗi) |
| Thêm luật app | ghi đúng cấu trúc ở 4.4 để app cũng kiểm được |
| Luật chỉ có ngoài app | thêm cờ cho script giải, ghi vào handoff |
| Xếp mới toàn trường | đổi mọi ô không ghim thành `""`; lưới cũ dùng làm **gợi ý (hint)**, không dùng làm ràng buộc |

### Bước 5 — Kiểm khả thi trước khi giải dài
- Đếm sức chứa: với mỗi GV, so tổng tiết phải dạy với số ô còn được dạy (trừ ô nghỉ, trừ ô lớp OFF, theo từng buổi).
  Ví dụ đã gặp: GV 24 tiết nghỉ trọn một ngày chỉ còn 23 ô; GV 16 tiết buổi sáng nhưng chỉ còn 15 ô sáng.
- `solve_cc.py --fixcur` cố định toàn bộ lưới hiện có. Kết quả phải FEASIBLE; nếu INFEASIBLE thì mô hình đang sai hoặc lưới cũ đã vi phạm
  luật mới. Khi đó tìm ra trước rồi mới giải.

### Bước 6 — Giải
Mẫu tốt nhất hiện có: `scratch/af5ldw_pccm1205/solve_cc.py` (đọc luật từ kho; luật riêng của trường bật bằng cờ). Chép script đó
rồi sửa phần luật riêng (tên GV, địa điểm, sân, phòng) cho trường mới. **Tên GV / địa điểm bị viết cứng trong script** (ví dụ `TFORBID`,
`'Địa điểm 1'`), phải rà lại cho đúng trường.

```bash
# xếp lại toàn trường, gợi ý từ lưới cũ
$PY solve_cc.py 1800 --in cur1.json --w 14 --wsingle 200 --nosingle --single-ok "GV.X,GV.Y" --out _A > run_A.log 2>&1
# giải tiếp từ kết quả trước (nối hint A → B → C …)
$PY solve_cc.py 1800 --in cur1.json --w 14 --hint web_tkb_A.json --out _B > run_B.log 2>&1
# sửa nhỏ, ít đổi ô (trường đã chỉnh tay)
$PY solve_cc.py 900 --in cur2.json --wmove 100 --out _C > run_C.log 2>&1
```

Ý nghĩa các cờ chính:

| Cờ | Ý nghĩa |
|---|---|
| `[giây]` (đối số đầu) | thời gian giải tối đa |
| `--in f.json` | kho đầu vào (mặc định `cur.json`) |
| `--w N` | số luồng CP-SAT |
| `--hint web_tkb_X.json` | gợi ý lời giải từ một lưới (mặc định gợi ý = lưới hiện tại trong kho) |
| `--wmove N` | phạt mỗi ô đổi so với lưới hiện tại. 100 = gần như giữ nguyên, 1–5 = cho phép xếp lại mạnh |
| `--wsingle N` | phạt buổi dạy 1 tiết (mặc định 15; 200 = gần như cấm) |
| `--nosingle --single-ok "a,b"` | **cấm cứng** buổi 1 tiết, trừ các GV trong danh sách. Danh sách gần đủ mọi GV thì cờ này vô tác dụng |
| `--maxgap1` | mỗi buổi GV ≤ 1 tiết trống (cấm "2 tiết trống không liền", ví dụ dạy t1, t3, t5) |
| `--cap "GV=9,..."` | trần tiết/ngày riêng cho từng GV (mặc định ≥ 8) |
| `--release "Lớp|nhãn,..."` | thả ghim một bài để xếp lại ở trái buổi, thành một khối liền (`RELDAY` = giới hạn ngày) |
| `--unpin "Lớp|Mã|thu|buổi|p"` / `--optcell` | thả một ô ghim lẻ / mở một ô tùy chọn cho đúng một bài |
| `--rooms` | trần phòng Tin (toàn trường ≤ 3; buổi chính theo địa điểm) |
| `--gdtc N` | trần sân GDTC mỗi tiết. **Chỉ có hiệu lực khi có bài `--release`**; còn lại sân chỉ được kiểm trong `verify.py` |
| `--tbedge` | lớp trái buổi không xếp tiết 5 sáng / tiết 1 chiều (trừ Âm nhạc) |
| `--locrule` / `--locall --wloc N` | luật chuyển cơ sở sát tiết: cứng / phạt (N = 5000 ≈ cứng) |
| `--avoidpair "GV1,GV2" --wpair N` | hạn chế hai GV dạy cùng giờ |
| env `CORE=1` | chế độ tìm nguyên nhân vô nghiệm (mục 8) |
| env `DBG=1` / `DBGT=<magv>` | in ô không ai dạy được / in các bài của một GV |

Kết quả: `web_tkb_X.json` (chỉ phần `tkb`) và `stats_X.json`. Log in `trang thai OPTIMAL|FEASIBLE|INFEASIBLE` và các chỉ số.

**Chọn bản**: chạy vài lượt (thay trọng số, nối hint), mỗi lượt verify rồi so bảng. Bản mới chỉ được chọn khi tốt hơn theo thứ tự ưu tiên ở
mục 6.3. Một bản đảo hàng trăm ô chỉ để bớt 1–2 tiết trống thì **bỏ**, trừ khi đang xếp lại toàn trường.

### Bước 7 — Kiểm tra độc lập
`VBASE=curN.json $PY verify.py web_tkb_X.json`. Script này **không dùng lại mô hình giải**, mà đọc lưới rồi đếm lại từ đầu. Xem mục 7.

### Bước 8 — Đóng gói và giao
```bash
VBASE=curN.json $PY finalize.py web_tkb_X.json store_X.json ~/Downloads/<sid>_<Truong>_<viec>_<dd-mm>.cherry
```
`finalize.py` thay lưới vào kho, rồi **mở khoá** ô lớp mà lưới mới có tiết và **khoá** ô lớp mà lưới mới bỏ trống.
**App khi lưu sẽ tự xoá tiết nằm trên ô bị khoá**, nên bước này không được bỏ. Sửa `schoolId`/`schoolName` trong `finalize.py` cho đúng
trường. Sau đó mở lại `store_X.json` và verify thêm một lần, rồi báo cáo (mục 10).

---

## 6. Mô hình CP-SAT chuẩn (nội dung `solve_cc.py`)

### 6.1 Biến
`x[bài, ô]` ∈ {0, 1}, với bài = (lớp, mã môn), mỗi ô trong 60 ô. Ô ghim là hằng số 1. Không tạo biến cho ô mà lớp OFF, GV nghỉ,
môn bị cấm hoặc `sessionAllowed` cấm buổi.

### 6.2 Ràng buộc cứng
- Mỗi bài đủ số tiết; mỗi ô học của lớp có **đúng 1** tiết (ô OFF thì ≤ 1, dành cho bài được thả ghim).
- GV không trùng giờ. Dạy ghép nhiều lớp: các lớp cùng giờ, GV chỉ tính một lần.
- Giới hạn tiết/ngày của bài (`pccmGioihanMatrix` / `mon.gioihan`), không tạo thêm ngày vượt giới hạn mà lưới cũ chưa có.
- Cùng môn trong một buổi phải **liền nhau**, tối đa 2 tiết/buổi (trừ HĐTN khi trường cho 3 tiết liền, và trừ phần đã ghim).
- `lessonBlocks.min`, `avoidBreakPair23/34`, `sessionAllowed.oneSessionPerDay`, `subjectNoSameSession`, `timeLimit`.
- Luật GV: `noMorningP5AfternoonP1`, `oneLocationPerSession`, `gapBetweenLocations`, `maxOneMovePerSession`, `maxDaysSessions`, trần tiết/ngày.
- Không có buổi GV với 2 tiết trống **liền nhau**. `--maxgap1` thì không quá 1 tiết trống/buổi.
- Luật riêng của trường bật bằng cờ (mục 5, bước 6).

### 6.3 Mục tiêu và thứ tự ưu tiên chất lượng
Hàm mục tiêu (cực tiểu): `6·buổi + wsingle·buổi1tiết + 10·tiết trống + 20·2 trống liền + 5·(tiết > 8/ngày) + wmove·ô đổi
(+ wloc·chuyển cơ sở + wpair·trùng giờ cặp GV)`.

Khi so hai bản, xét theo thứ tự (giống engine Cherry của app):
1. Đủ tiết, 0 vi phạm luật cứng, giữ 100% ghim.
2. Ít **buổi dạy 1 tiết** (chủ dự án rất ghét điều này; buổi lẻ "bắt buộc" phải chứng minh được, xem mục 8).
3. 0 buổi có ≥ 2 tiết trống.
4. Ít buổi dạy của GV.
5. Ít tiết trống.
6. Với việc sửa nhỏ: ít ô đổi so với bản của trường.

---

## 7. Kiểm tra bắt buộc trước khi giao

`verify.py` phải in `LOI: {}` cho tất cả các mục sau:

| Mục | Kiểm |
|---|---|
| `ghim doi` | ô ghim của kho nền bị đổi (chỉ được phép với bài đã `--release`) |
| `GV day o nghi` | GV dạy vào ô nghỉ (trừ ô ghim có sẵn) |
| `trung gio GV` | một GV hai lớp cùng giờ (tiết học chung của Dạy ghép tính là một) |
| `so tiet lop-mon` | số tiết mỗi lớp–môn khác bản nền |
| `tach mon trong buoi` | cùng môn trong một buổi không liền nhau |
| `2 tiet trong lien` | buổi GV có 2 tiết trống liền |
| riêng của trường | sân GDTC, phòng Tin, Anh ≤ 2 tiết/buổi, luật chuyển cơ sở (`loc.py`), buổi bị cấm (ví dụ chiều T6)… |

Bảng số liệu báo cáo (đọc từ dòng `GV toan truong:`): **buổi · tiết trống · buổi 1 tiết · ngày > 8 tiết · ô đổi so với bản nền**,
đặt cạnh số liệu của bản trước để so. Kèm danh sách GV còn buổi 1 tiết và lý do của từng người. `check12.py web_tkb_X.json base.json GV1 GV2`
in lịch từng GV để trả lời các câu hỏi kiểu "sao cô X lại lẻ tiết?".

Nếu có node: chạy thêm bộ kiểm luật thật của app (`scratch/hoaphu/rb_check.js` + `tkb-constraints.js`). Kết quả "RB 0" là chắc nhất.
Không có node thì ghi rõ trong báo cáo là **chưa kiểm bằng validator của app**.

---

## 8. Vô nghiệm và buổi lẻ "bắt buộc"

- **Tìm nguyên nhân**: `CORE=1 $PY solve_cc.py 300 --in curN.json`. Lệnh này gắn literal giả định cho từng (lớp, buổi) và (GV, buổi), rồi in
  `CORE (...)` là tập giả định đủ gây vô nghiệm. Thu hẹp bằng cách bỏ dần từng phần. Nếu core trả rỗng thì tách bài toán theo nhóm
  (`mksub.py`) và giải từng nhóm.
  Ví dụ đã gặp: một GV Văn có 16 tiết buổi chiều, nghỉ trọn T4, chiều T2 t4–5 ghim HĐTN, chiều T3 t2–3 ghim ôn thi, nên chỉ còn 15 chỗ.
- **Báo cáo vô nghiệm**: nêu đúng GV/lớp, phép đếm (cần bao nhiêu, còn bao nhiêu chỗ) và 2–3 cách gỡ (bỏ một giờ nghỉ, thả một ghim,
  cho thêm 1 tiết/ngày…). **Chờ chủ dự án chọn.** Có tiền lệ cùng trường cho trường hợp giống hệt thì được đề xuất theo tiền lệ, nhưng vẫn
  phải nói rõ là đang tự quyết.
- **Chứng minh buổi 1 tiết là bắt buộc**: với từng GV còn buổi lẻ, chạy `--nosingle` với `--single-ok` gồm mọi GV khác. Nếu INFEASIBLE thì
  buổi lẻ đó là bắt buộc theo luật hiện có. Giải thích ngắn, ví dụ: "Anh K9 3 tiết, tối đa 2 tiết/ngày, chỉ có 1 lớp học sáng nên tiết thứ 3
  đứng một mình". Nếu FEASIBLE thì phải gỡ được, chưa gỡ là chưa xong.

---

## 9. Bẫy đã gặp

1. **App xoá tiết nằm trên ô khoá** khi lưu (`fixedOff.class`/`tkbUserOff`). Luôn chạy `finalize.py`; sau khi trường nhập file thì nên
   xin bản xuất lại để verify.
2. **Nhập `.cherry` = thay toàn bộ kho.** Nếu trường đã sửa kho sau bản nền thì các sửa đó mất. Luôn ghi rõ bản nền là bản ngày nào.
3. **Nhãn ≠ mã môn** ("Công nghệ" và "CN"). Mọi phép đếm, mọi tra GV đều phải quy về mã. Dạy ghép dùng nhãn riêng.
4. **Đổi PCCM mà quên `tkbLessonTeachers`** thì app vẫn hiện GV cũ.
5. **Giới hạn theo từng bài không chặn được tổng nhóm môn** (TA + TABN cùng là Anh văn → 4 tiết/buổi). Phải thêm ràng buộc nhóm và ghi luật
   vào `subjectGroup` của app.
6. **Khung "linh hoạt" chỉ phạt mà không cấm** có thể mở buổi trường không học (đã xếp 8 tiết vào chiều T6). Buổi trường không học thì cấm
   cứng, và sau mỗi lượt so danh sách buổi có tiết với bản cũ.
7. **"Cấm 2 trống liền" không đủ**: t1, t3, t5 vẫn là 2 tiết trống trong buổi. Trường để ý điều này thì bật `--maxgap1`.
8. **Thả ghim** phải mô hình thành khối liền ở trái buổi, chỉ vào ô trống. Trần "≤ 2 tiết/buổi" làm bài 3 tiết thả ghim luôn vô nghiệm;
   bài thả ghim không được chiếm ô mà bài thả ghim khác cùng lớp vừa rời.
9. **`--wmove` thấp + hint** có thể đảo hàng trăm ô (đã gặp: đảo 677 ô). Với việc sửa nhỏ thì bắt đầu ở `--wmove 100`.
10. **Ghim do trường tự đặt có thể vi phạm luật miệng** (sân GDTC quá tải…). Báo lại, không tự dời.
11. **Excel của trường tự mâu thuẫn** (sheet môn vs sheet tổng vs Word; ô "x " có dấu cách làm COUNTIF đếm thiếu). Liệt kê ra, theo nguồn chủ
    dự án chọn.
12. **Luật mới phải thêm đúng ngày/buổi**: "nghỉ chuyên môn thứ 3" của cả tổ thì GV đang nghỉ T5 là **đổi** sang T3, không nghỉ cả hai ngày.
13. **Luật địa điểm** (`oneLocationPerSession`…) có thể là nguyên nhân gây buổi lẻ. Có thể tắt riêng một buổi của một GV nếu chủ dự án đồng ý.

---

## 10. Khi nào phải hỏi chủ dự án

- Nguồn yêu cầu mâu thuẫn, lớp hoặc GV không tồn tại, tên GV khớp nhiều người.
- Vô nghiệm (kèm phép đếm và phương án), hoặc muốn nới bất kỳ luật nào.
- Muốn thả ghim, đổi ngày nghỉ, hay đổi luật mà yêu cầu không nói.
- Không có kho mới nhất và phải dùng bản cũ làm nền.
- Kết quả có điểm xấu đi rõ so với bản cũ (tiết trống tăng gấp đôi, thêm buổi lẻ): nêu "giá" của yêu cầu mới.

Câu hỏi phải tự đứng được: nêu tên GV/lớp, con số, và các lựa chọn.

---

## 11. Báo cáo và bàn giao

**Tin nhắn cho chủ dự án** (ngắn, tiếng Việt):
```
Đã xếp TKB <trường> (<sid>) theo <nguồn>.
File: ~/Downloads/<sid>_<Truong>_<viec>_<dd-mm>.cherry — nhập bằng nút "File .cherry" (THAY toàn bộ kho).
Nền: <.cherry xuất ngày … / bản đã giao ngày …>.
Đã áp: <n> ô PCCM đổi, <các luật mới>. Quyết định cần anh/chị xác nhận: <…>.
Kiểm tra: 0 trùng giờ, 0 dạy ô nghỉ, đủ tiết, giữ 100% ghim, 0 buổi ≥2 tiết trống.
GV: <buổi> buổi · <trống> tiết trống · <lẻ> buổi 1 tiết (trước: …). Buổi lẻ còn lại: <GV — lý do bắt buộc>.
Đổi <k> ô so với bản nền. Chưa kiểm bằng validator của app (không có node) / RB 0.
```

**Mục handoff** (thêm lên đầu `docs/PROJECT_HANDOFF.md`, theo mẫu các mục 12/2026):
`## <ngày> <Trường> TKB <n> (sid …) — <việc> — CHƯA GHI vào kho (chờ nhập .cherry)`. Nội dung gồm: yêu cầu nguyên văn, nền, cách đọc nguồn,
quyết định của chủ dự án, luật mới (đánh dấu luật **chỉ có ngoài app**), lệnh giải, số liệu bản cuối, đường dẫn file giao, việc còn dở.
Commit **chỉ file docs** (`git add docs/PROJECT_HANDOFF.md`), không bao giờ commit `scratch/`.

---

## 12. Việc làm file Excel PCCM (không đụng TKB)

- Đầu vào: Excel của trường cùng kho/`store_X.json` đã chốt. Đầu ra: Excel mới (ví dụ ở `~/Desktop`).
- Sửa sheet từng môn cho khớp phân công trong kho. Sheet tổng nên dùng **công thức trỏ về sheet môn**. Ghi mọi điểm Excel khác TKB
  vào một sheet "RÀ SOÁT".
- Không có LibreOffice để tính lại công thức: tự tính rồi ghi giá trị cache `<v>` (xem `scratch/af5ldw_pccm1205/tonghop/inject_values.py`),
  sau đó đối chiếu với kho (`verify_xlsx.py`, `cmp3.py`) đến khi 0 lệch.

---

## 13. Script mẫu có sẵn (trong `scratch/`, không có trong git)

| Script | Dùng cho |
|---|---|
| `scratch/af5ldw_pccm1205/solve_cc.py` | **mẫu giải chính** (đọc luật từ kho, đủ cờ ở mục 5) |
| `scratch/af5ldw_pccm1205/verify.py` | kiểm tra độc lập (`VBASE=<kho nền>`) |
| `scratch/af5ldw_pccm1205/finalize.py` | lưới → kho → `.cherry`, khoá/mở ô lớp |
| `scratch/af5ldw_pccm1205/prep*.py`, `parse.py` | mẫu áp thay đổi / đọc Excel theo sheet môn |
| `scratch/af5ldw_pccm1205/check12.py`, `loc.py`, `diff.py` | lịch từng GV, đếm chuyển cơ sở, so hai lưới |
| `scratch/hoaphu/hp_cpsat.py` + `hp_verify.py` | mẫu **xếp mới từ lưới trống**, tối ưu nhiều bậc (`--plan busy:…,gap1:…`) |
| `scratch/hoaphu5/prep.py`, `to_cherry.py` | dựng lưới trống + hint từ kho cũ; bọc `.cherry` |
| `scratch/annhontay3/ant_model.py` | mẫu có LNS và trọng số chi tiết (`--W le=…,g2=…`), luật CBQL/tiết đôi |
| `scratch/pvh5/solve_pvh.py`, `verify_pvh.py` | mẫu sửa cục bộ ít ô (`--wmove 20 --maxgap1`) |
| `scratch/hoaphu/rb_check.js` | chạy validator thật của app (cần node) |

Nếu agent làm việc trên bản clone từ GitHub (không có `scratch/`) thì phải nhờ chủ dự án chép thư mục mẫu sang. Cũng có thể dựng lại
`solve_cc.py` theo mục 6, nhưng cách này lâu và dễ sai.

Engine trong app (nút 🍒 Cherry / Tối ưu, mã ở `solver_runtime/src/tkb_engine_v3`) là đường chính thức cho người dùng. Các việc theo yêu cầu
riêng của trường dùng CP-SAT ngoài app vì cần luật miệng mà app chưa có, cần giữ ít thay đổi, và cần chứng minh vô nghiệm. Không sửa
engine để làm việc của một trường.
