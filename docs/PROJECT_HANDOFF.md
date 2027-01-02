# PROJECT HANDOFF — TKBCherry

> Nhật ký bàn giao theo từng phiên làm việc, mục mới nhất ở trên cùng.
> Tóm tắt trạng thái hiện hành: xem [`CURRENT_STATE.md`](CURRENT_STATE.md).
> Các mục trước tháng 01/2027 đã chuyển vào `docs/archive/`:
> - [`2026-12`](archive/PROJECT_HANDOFF_2026-12-01_2026-12-31.md)
> - [`2026-11`](archive/PROJECT_HANDOFF_2026-11-01_2026-11-30.md)
> - [`2026-10`](archive/PROJECT_HANDOFF_2026-10-01_2026-10-31.md)
> - [`2026-09`](archive/PROJECT_HANDOFF_2026-09-01_2026-09-30.md)
> - [`2026-08-10 – 2026-08-31`](archive/PROJECT_HANDOFF_2026-08-10_2026-08-31.md)
> - [`2026-07-28 – 2026-08-09`](archive/PROJECT_HANDOFF_2026-07-28_2026-08-09.md)
> Chính sách: đầu mỗi tháng, chuyển các mục của tháng trước vào `docs/archive/`.

## 2027-01-02 (lần 3) THCS Lý Thường Kiệt TKB 5 (sid `b5ace32aec5`) — bỏ tiết Anh 8/13 ở sáng T3 — ĐÃ GHI vào kho 10:12

- **Trường**: "Lớp 8/13, học chính khoá buổi chiều nhưng sáng thứ 3 lại có 1 tiết tiếng Anh (tiết 4). Nhờ em xem lại". Tiết này do lần 2 đặt để TA.Linh hết buổi 1 tiết → từ nay coi **môn chính khoá lớp 8 KHÔNG nằm ở sáng ngày thường** là luật cứng (trừ Nhạc 8/11 đang bắt buộc).
- **Sửa**: buổi sáng thứ hai của 8/13 từ T3 (KNS, Anh) sang T6 (KNS t2, AVBN t3-4, GV AVBN.4→AVBN.2); sáng T7 còn CN, LSĐL, LSĐL (t3-5); Anh 8/13 = T4 chiều t5 + T5 chiều t4-5. KNS 6/3: T3 sáng t5 → T6 sáng t1.
  Chỉ 49 ô / 11 lớp khác bản lần 2 (6/1, 6/2, 6/3, 6/4, 6/5, 6/10, 6/13, 8/3, 8/10, 8/13, 8/17).
- **Kết quả** (`verify17.py` 0 lỗi, RB app 0): GV trường 590 buổi / 408 ngày / 32 tiết trống (không ai quá 1) / 0 trống ≥2 / **1 buổi 1 tiết: TA.Linh sáng T3 t5 (6/4)**; GV KNS/Stem 0 buổi 1 tiết; 15 lớp KNS không kề AVBN (8/13 nay kề, 6/3 thì không).
  Buổi lẻ của TA.Linh không tránh được khi cô nghỉ T6 + T7 (`linh.py` INFEASIBLE): chỉ có 6/4 (3 tiết) học buổi sáng. Muốn hết: mở sáng T7 cho cô, hoặc đổi phân công.
  Nhạc 8/11 vẫn ở T2 sáng t3: AN.My chỉ mở T2 + sáng T5, chiều T2 còn 3 ô cho 4 lớp K8.
- **Cách giải**: `build17.py --skel 1 --devlink m2.json --linh 1 --amax 1` (môn liên kết đổi ít nhất, OPTIMAL 2 s) → `fix813.py` → `lns813.py` / `lns813b.py` (phạt mỗi ô khác bản trường đang xem).
- **Ghi** `_updatedAt` 1798859575829, đọc lại khớp, TKB 4 không đổi. Sao lưu VPS `/root/tkb-backups/ltk6-20270102-031255/`; bản sao `../phancong/lythuongkiet/kho_b5ace32aec5_tkb5_HK2_lan3_20270102.json` + `saoluu_b5ace32aec5_truoc_lan3_20270102.json`. Chưa mở trang xem bằng mắt. Không đổi mã nguồn, không deploy.
- **Test** (chạy song song): không có lỗi mới; 6 test js-e2e đỏ như các phiên trước, `test_cloud_run_deploy_assets` đỏ sẵn trong mốc, `test_vps_deploy_packaging` pass 16/16. `tests/test_vps_credentials.py` KHÔNG chạy (quy tắc auto mode).

## 2027-01-02 THCS Trần Hưng Đạo TKB 3 (sid `cquz335tkr3`) — 4 yêu cầu bổ sung của trường — ĐÃ GHI vào kho

- **Yêu cầu** (chủ dự án dán): (1) thầy Hà, thầy Thái, Vân Anh, Thuỷ Tiên nghỉ T7; (2) cô Hậu, cô Tiên (Nhạc) nghỉ T7 họp CM; (3) cô Thuý canh bán trú vướng tiết 1 chiều T3;
  (4) cô Ngọc Duyên và cô Huyền "xếp cùng lớp" 11 lớp 6/4, 6/7, 6/8, 6/10, 6/14–6/17, 7/5, 7/9, 7/12, nghỉ tiết 5 chiều T4.
- **Đối chiếu mã**: `TO.Hà`, `VA.Thái`, `TN.Anh`, `VA.Tiên`, `AN.Hậu`, `AN.Tiên`, `GD.Thúy` (chặn cả t5 sáng + t1 chiều T2–T6 như người canh bán trú khác), `AV.NDuyên`, `AV.Huyền`.
- **Mục 4 hiểu là dạy chung**: 11 lớp = đúng 3 lớp của Ngọc Duyên + 8 lớp của Huyền. Ghi thành 11 dòng Dạy ghép `Anh-<lớp>` (DG004–DG014, như `Toán-6A3`), bỏ `<lớp>|Anh` trong phân công; mỗi cô 33 tiết/9 buổi.
  Tổ Anh nghỉ T6 + nghỉ t5 chiều T4 → tối thiểu 4 tiết Anh của lớp học chiều phải nằm trái buổi sáng (CP-SAT chứng minh).
- **Kết quả** (`scratch/thd3b/verify.py` 0 lỗi, `yc4.py` 0 lỗi đọc thẳng từ kho, RB 0): GV 610 → 615 buổi (riêng hai cô dạy chung +8), trống 2 → 7 tiết, trống ≥2: 0, buổi 1 tiết: 1 (MT.Mơ),
  phòng trái buổi T2–T6 vẫn ≤8, lớp 4 buổi trái 3 → 4 (thêm 7A6). 480/2152 ô đổi, 49 lớp. Chưa chứng minh tối ưu tuyệt đối.
- **Cách giải** (bài học): bỏ ô vướng rồi lấp lại → lưới trôi xa (887 ô, 630 buổi). Tốt hơn: giữ NGUYÊN lưới đang chạy, cho yêu cầu mới thành phạt mềm 1500/ô (`P["newoff"]`, `P["duo"]` trong `scratch/thd3b/m4.py`) rồi LNS `--q`
  → sau 10 phút còn 2 ô vướng, chỉ 323 ô đổi; gỡ nốt bằng `tg.py`.
- **Ghi** 08:58 (`_updatedAt` 1798855118202), đọc lại khớp, TKB 1 và TKB 2 không đổi. Sao lưu VPS `/root/tkb-backups/thd-school_cquz335tkr3-20270102-015838/`, máy `scratch/thd3b/live0.json`. Chưa mở trang xem bằng mắt; tab `sapxep` cũ phải Ctrl+F5, đừng Lưu.
- **Test** (từng nhóm song song): js-guard, py-solver, js-syntax không có lỗi mới; js-e2e đỏ đúng 6 test `planner_*_node` như các phiên trước. Nhóm py-infra chưa chạy đủ: bỏ `test_vps_credentials` (luật chặn) và `test_vps_deploy_packaging`. Phiên này không đổi mã nguồn.

## 2027-01-02 (lần 2) THCS Lý Thường Kiệt TKB 5 (sid `b5ace32aec5`) — gom hết buổi 1 tiết, kể cả GV KNS/Stem — ĐÃ GHI vào kho 08:43

- **Chủ dự án**: "tiết lẻ 1 tiết nhiều quá có thể tối ưu ko". Bản 00:27 (mục dưới) còn 14 buổi 1 tiết: 13 của GV giữ chỗ KNS/Stem + TA.Linh sáng T2. Nguyên nhân: mô hình phạt nhẹ nhóm KNS/Stem (trường từng cho phép 11/11) và ghim cứng ô KNS/Stem của phần lớn lớp.
- **Cách làm** (`scratch/ltk6/`): `build17.py` = build16 + `--kall 1` (thả KNS mọi lớp), `--sall 1` (thả Stem), `--adjmax N` (trần số lớp KNS không kề AVBN), `--skel 1` (bài rút gọn chỉ KNS/Stem/AVBN/GDTC + GV lịch chặt, giải tới OPTIMAL trong 10–50 s), `--devlink` (đổi ít ô nhất so với lưới có sẵn).
  `lns17.py` thêm vùng `lk` (lớp có GV KNS/Stem còn buổi lẻ), `gap17.py` ghép khung mới vào lưới tốt, `verify17.py` (= verify16 + cho đổi Stem.1/Stem.2), `singles.py` liệt kê buổi 1 tiết theo từng GV.
- **Đã chứng minh** (CP-SAT, bài rút gọn, giữ ≤2 tiết chính khoá ở sáng ngày thường): 0 buổi 1 tiết + 0 trống ≥2 cần **ít nhất 15** lớp KNS không kề AVBN (14 thì INFEASIBLE). TKB 4 cũng là 15.
- **Kết quả** (`verify17.py` 0 lỗi, RB app 0):

  | | TKB 4 | TKB 5 bản 00:27 | TKB 5 bản 08:43 |
  |---|---|---|---|
  | Buổi 1 tiết: GV trường / KNS, Stem | 1 / 11 | 1 / 13 | **0 / 0** |
  | Trống ≥2 (mọi GV) | 0 | 0 | 0 |
  | Tiết trống 1: GV trường / ngoài trường | 40 / 8 | 21 / 10 | 26 / 16 |
  | Buổi / ngày GV trường | 582 / 397 | 588 / 407 | 589 / 408 |
  | Lớp KNS không kề AVBN | 15 | 14 | 15 |

- **Đánh đổi**: KNS đổi ô so với TKB 4 ở 27 lớp (trước 15): thêm 6/4, 6/6, 6/9, 7/1, 8/7, 8/8, 8/9, 8/11, 8/15, 8/16, 9/9, 9/17, mọi lớp khác đã đổi từ bản trước; Stem 8/15; AVBN thêm 8/9. 2 tiết chính khoá ở sáng ngày thường: Nhạc 8/11 (T2 t3) và Anh 8/13 (T3 t4).
  >8 tiết/ngày: TI.Hùng ×3 (Tin/THQT ghim), AN.Sinh 10 (T4, GV chỉ dạy Nhạc, được phép). 709 ô khác bản 00:27. 9/17 chiều 1 tiết ngoài T6 nay là T5.
- **Ghi** `_updatedAt` 1798854235085, đọc lại khớp, TKB 4 không đổi. Sao lưu VPS `/root/tkb-backups/ltk6-20270102-014355/`; bản sao `../phancong/lythuongkiet/kho_b5ace32aec5_tkb5_HK2_lan2_20270102.json` + `saoluu_b5ace32aec5_truoc_lan2_20270102.json`. Chưa mở trang xem bằng mắt. Không đổi mã nguồn, không deploy.
- **Test** (chạy từng nhóm song song): 6 test js-e2e đỏ như các phiên trước; `test_engine_v3_edge_pair_rule` đỏ khi máy đang tải nặng, chạy riêng lại pass 8/8 (`test_engine_v3_co_teacher_shared_fixed` lần này pass). `tests/test_vps_credentials.py` KHÔNG chạy (quy tắc auto mode chặn), `test_vps_deploy_packaging` chạy quá 50 s bị cắt nên chưa có kết quả lần này (không có trong mốc; đỏ ở log phiên An Nhơn Tây và đêm 02/01).

## 2027-01-01 THCS Trần Hưng Đạo TKB 3 (sid `cquz335tkr3`, áp dụng 11/01/2027) — "Yêu cầu chỉnh TKB HKII (Lần 4)", xếp lại toàn trường — ĐÃ GHI vào kho

- **Chủ dự án**: "xem file phân công mới nhất từ trường xếp TKB mới … phải tối ưu … lưu ý căn phòng như HKI". Nguồn `../phancong/tranhungdao/moi/Yêu cầu xếp TKB 01.2027.docx`. Kho ban đầu = bản sao TKB 2 (chỉ khác `meta`).
- **Tiết**: bỏ 61 tiết AI của GVCN (giữ 17 tiết `AI-LK`); CN K8 1→2, K9 2→1; K9 Văn/Toán 4→6, Anh 3→5 (tuyển sinh); IC3 còn 1 tiết ở 6A1–5, 7A1–5, 8A1–8. Tổng vẫn 2152 tiết lớp.
- **Phân công**: 95 ô đổi (không kể AI của GVCN), mọi dòng "chuyển của X cho Y" đều khớp GV cũ trong kho. 3 GV mới: `TO.Nam` (Hải Nam, chỉ chiều T3 + T6), `TN.Quỳnh` (Thúy Quỳnh, sáng T2/5/6 + chiều T3/4),
  `MT.Dương` (Lê Thùy Dương, 27 lớp). Vy, Hà Nhung, MT.Nguyệt, MT.Tiên hết lớp nhưng vẫn còn trong danh sách GV.
- **Chủ dự án chốt 4 điểm**: (1) 9A1, 9A2 có 43 tiết > 40 ô bán trú → **học thêm 3 tiết sáng T7**; (2) "cô Mai canh bán trú" = `LĐ.Mai`; (3) thầy Thái (Văn) **được xếp dạy chiều T4**; (4) AVTC 8A4 của cô Vy → `AV.MDuyên`.
- **Phòng như HKI**: 8 phòng dự trữ → tối đa 8 lớp trái buổi cùng tiết T2–T6 (T7 không chặn vì phòng bán trú trống, HKI cũng vậy). Luật này chỉ nằm trong mô hình giải, **kho chưa có** nên nút Cherry/Tối ưu không biết.
- **Luật cứng khác**: liên kết không xen kẽ chính khóa, GDTC tiết đôi không vắt ra chơi, lớp ≤8 tiết/ngày, buổi lớp ≥2 tiết, môn ≤2 tiết/ngày, mọi GV 0 buổi 1 tiết (trừ MT.Mơ) và 0 trống 2, GV ≤8 tiết/ngày trừ MT/Nhạc/CN
  (luật cuối đã ghi vào Yêu cầu: `teacher[gv].maxPeriods.day`). Không giữ TKB HKI (1800 ô khác).
- **Cách giải** (`scratch/thd3/`): `thd.py` (áp yêu cầu) → `m4.py` (mô hình mới) → `feas2.py` (toàn trường, KHÔNG mục tiêu, tạm bỏ luật lịch GV: 47 s ra đủ tiết, gợi ý từ lưới còn ~20 chỗ thiếu) → `lns4.py --q` (song song, ghép kết quả) →
  `verify.py` (độc lập) → `store.py` → `apply.py`. Bài học: lấp dần bằng LNS có phạt thiếu tiết chậm hơn hẳn; vùng 13 lớp × 70 s × 7 luồng hiệu quả nhất ở giai đoạn cuối (620 → 610 buổi trong 10 phút).
- **Kết quả** (`verify.py` 0 lỗi, `rb_check.js` RB 0):

  | | TKB 2 (HKI) | TKB 3 (HKII) |
  |---|---|---|
  | Tiết GV dạy | 2156 | 2158 |
  | Buổi dạy GV | 644 | 610 |
  | Tiết trống | 19 | 2 |
  | Buổi trống ≥2 / buổi 1 tiết | 0 / 1 | 0 / 1 (MT.Mơ sáng T4) |
  | Lớp phải học 4 buổi trái/tuần | 12 | 3 (6A10, 6A14, 7A9) |
  | Môn chính khóa ở trái buổi | 41 | 43 (21 là Văn/Toán/Anh K9) |

  Dừng theo thời gian, chưa chứng minh tối ưu tuyệt đối (cận dưới rời từng GV: 520 buổi).
- **Ghi** 23:56 (`_updatedAt` 1798822606026, `BEGIN IMMEDIATE` + so toàn văn kho): đọc lại khớp, TKB 1 và TKB 2 không đổi. Sao lưu VPS `/root/tkb-backups/thd-school_cquz335tkr3-20270101-165646/`, máy `scratch/thd3/live0.json`; bản cuối `store_final.json`.
  Chưa mở trang trên trình duyệt để xem bằng mắt. Tab `sapxep` mở từ trước phải Ctrl+F5, đừng Lưu.
- `run_tests.py`: 6 test `js-e2e/planner_*_node` FAIL ("khong thay ket thuc ham …"), y hệt log hai phiên An Nhơn Tây và Phạm Văn Hai cùng ngày; phiên này không đổi mã nguồn. Chưa điều tra.

## 2027-01-02 THCS Lý Thường Kiệt TKB 5 (sid `b5ace32aec5`, áp dụng 11/01/2027) — điều chỉnh phân công HK2 — ĐÃ GHI vào kho

- **Nguồn** `../phancong/lythuongkiet/moi/01.01.27 - ĐIỀU CHỈNH PHÂN CÔNG CM HK2.docx`. Kho ban đầu = bản sao TKB 4 + ô nghỉ trường tự sửa (AN.My nghỉ sáng T7, mở sáng T5; GD.Sương mở chiều T6; KH.Trang nghỉ sáng T7 t1-4; TI.Thành nghỉ chiều T3).
- **Trường trả lời 01/01** (qua chủ dự án): (1) 8/5–8/13 thành 35 tiết do CN8 = 2, khung cũ chỉ chứa 34 → **thêm 1 buổi sáng trái buổi** ("thử"); (2) GDĐP 7/13 file bỏ sót → **cô Lan Nhi (`VA.Nhi`)**; (3) 9/16, 9/17 giữ chiều T6 chỉ tiết 3 (nên có thêm một chiều 1 tiết: 9/16 T3, 9/17 T4).
- **Phân công**: 31 ô PCCM (30 theo file + GDĐP 7/13); CN K8 1→2 (mỗi buổi 1 tiết, 2 ngày khác nhau), CN K9 2→1. LS.Nhi2 và GD.Hữu còn 0 tiết (vẫn để trong danh sách GV).
- **Ô trường chỉ định**: Tin 6/10, 6/11, 6/13 ở T3 sáng t3-5; TI.Thành trống chiều T6 (ghi thành ô nghỉ); GDCD 7/1–7/4 chiều T6; 9/19 GDTC T5 sáng t1-2, Stem + KNS (Stem.1, KNS.2) chiều T5 t4-5.
- **Khung**: 8/5–8/13 = 1 buổi sáng cũ (4 tiết) + buổi sáng mới 2-3 tiết (AVBN+KNS hoặc GDTC) + sáng T7 còn 3-4 tiết; 8/1–8/4 sáng T7 3→4 tiết; K9 thường bớt 1 tiết sáng T7 (9/5, 9/11 dời KNS sang chiều); bán trú K8 thêm / K9 bớt 1 tiết chiều.
- **Môn liên kết/Tin/GDTC dời ô** vì bắt buộc: Tin 6/9 (TI.Thắng trùng giờ), Tin 9/8 (T7 còn 3 tiết), KNS 7/6 (KNS.2 nhường 9/19), KNS của lớp đổi khung, AVBN/GDTC của 8/5–8/13. THQT và HĐTN không đổi ô nào.
- **Mô hình** `scratch/ltk6/`: `data16.py` → `build16.py` (`--mode A` = tiết 5 sáng, `--mode B` = buổi sáng thứ hai) → `lns16.py`/`runlns.sh` → `store16.py` → `verify16.py` (độc lập) + `rb_check.js` → `apply16.py`.
  Bài học: xuất phát từ lưới gần TKB cũ nhất (`--stay`) tốt hơn lưới khả thi bất kỳ; nạp hint bằng `proto.solution_hint.extend` nhanh hơn ~2 s/vòng; bước "mix" (chỉ thả các ô hai tiến trình khác nhau) ghép được cải tiến của các tiến trình song song.
- **Kết quả** (`verify16.py` 0 lỗi, RB app 0):

  | GV trường | TKB 4 | TKB 5 |
  |---|---|---|
  | Buổi dạy / ngày dạy | 582 / 397 | 588 / 407 |
  | Tiết trống (GV nhiều nhất) | 40 (2) | 21 (1) |
  | Buổi 1 tiết / trống ≥2 | 1 / 0 | 1 / 0 |
  | Lượt GV dạy >8 tiết/ngày | 17 | 4 |

  Buổi 1 tiết = TA.Linh sáng T2 (trường đã chấp nhận 27/10; `linh.py` chứng minh không tránh được nếu không đặt môn chính khoá lớp 8 vào sáng ngày thường). >8 tiết/ngày còn TI.Hùng ×3 (Tin/THQT ghim) và MT.Tùng 9 (GV chỉ dạy MT, được phép).
  GV giữ chỗ KNS/Stem: 13 buổi 1 tiết (TKB 4: 11), 0 trống ≥2. Luật ≤8 tiết/ngày đã ghi vào Yêu cầu GV (`maxPeriods.day`), trừ AN/MT/CN và TI.Hùng.
  Ngoại lệ: Nhạc 8/11 ở sáng T2 (AN.My nghỉ sáng T7 nên 4 lớp K8 chỉ còn 3 ô chiều T2); 14 lớp KNS không liền kề AVBN (TKB 4: 15). Chưa chứng minh tối ưu tuyệt đối (dừng khi LNS hết cải thiện).
- **Ghi** `_updatedAt` 1798824475004 (`BEGIN IMMEDIATE` + so toàn văn kho), đọc lại khớp, TKB 4 không đổi. Sao lưu VPS `/root/tkb-backups/ltk6-20270101-172755/`; bản sao `../phancong/lythuongkiet/kho_b5ace32aec5_tkb5_HK2_20270102.json` + `saoluu_b5ace32aec5_truoc_HK2_20270101.json`.
  Chưa mở trang trên trình duyệt xem bằng mắt. Tab `sapxep` mở từ trước phải Ctrl+F5, đừng Lưu. Không đổi mã nguồn, không deploy.
- **`run_tests.py`**: 7 test đỏ mới so mốc; 6 test js-e2e giống hệt lượt chạy phiên An Nhơn Tây 01/01, `test_engine_v3_co_teacher_shared_fixed` chạy riêng lại thì pass (3/3). `py-infra/test_vps_credentials` đỏ lượt này (phiên trước pass), chưa tìm nguyên nhân.

## 2027-01-01 THCS An Nhơn Tây TKB 4 (sid `6c5p6ewusv4`, áp dụng 11/01/2027) — PCCM HKII "lần 4", bỏ liên kết, xếp lại toàn trường — ĐÃ GHI vào kho

- **Chủ dự án** chuyển lời trường: xếp TKB HKII, "xem kĩ sheet 3 PPGD vì HKII bỏ các chương trình liên kết nên khối 6, 7, 8 còn 29 tiết; sheet 2 tô màu GV đổi phân công", "phải tối ưu".
  Nguồn `../phancong/annhontay/moi/PCCM HKII (LẦN 4).xlsx`. Kho ban đầu = bản sao TKB 3 (chỉ khác `meta`).
- **Tiết (PPGD)**: bỏ KNS, STEM, TABN (17 dòng dạy ghép), TATC; CN K8 2→1, K9 1→2; K9 tăng Toán 4→6, Văn 4→6, Anh 3→5 (ôn TS10, cùng GV bộ môn, khớp cột "BDHSG+PĐ l9") → K6–8 29, K9 36 tiết.
  Phần BDHSG dư ở cột đó KHÔNG đưa vào TKB lớp (như HKI).
- **Khung (PPGD dòng 18–21)**: sáng 4 tiết; chiều 3 tiết: K6 T2,3,4 · K7 T2,3,5 · K8 T2,4,5 · K9 T2–T6. K9 36 tiết > 35 ô (7 tiết × 5 ngày) → **mở tiết 4 chiều T2 cho cả 8 lớp K9**
  (Claude chọn vì cho kết quả tốt nhất trong T2/T3/T4/mỗi lớp một ngày; T5, T6 chưa đo riêng; chờ trường xác nhận).
- **Phân công đổi**: 13 ô, đúng 10 GV tô màu — Toán 6A4, 7A3 → `TO.Nhi`; Anh 7A2 → `TA.Tiên`; CN 7A3–7A8 → `CN.Trân`; HĐTN chủ đề 9A3, 9A4, 9A6, 9A7 → `TNHN.Trâm`.
  Lệch nguồn: CN 7A3–7A8 chỉ sheet PCCM ghi cô Trân, sheet BPC bỏ sót (lấy theo PCCM); BPC còn ghi "CN 6a8" (không có lớp).
  HĐTN 9A1/9A4/9A8 vẫn để GVCN dạy 2 tiết như TKB 3 (cột TNHN ghi GVCN 1 tiết, 3 tiết của Phong/Như Thảo/Liêm không ghi lớp).
- **Luật giữ từ TKB 3**: ngày nghỉ chuyên môn từng tổ, Trân không tiết 1 sáng + nghỉ sáng T5, Thủy chỉ chiều T2–T4, Như Thảo có tiết sáng T2, Phong chỉ T2, MT.Quyên nghỉ T2 + T5, Hà không trống sáng, CBQL gọn 1 buổi khác ngày,
  tiết đôi 1-2/3-4, GV ≤8 tiết/ngày. Ghim giữ 64 ô (HĐTN T2 sáng 1-2 cả trường, LSĐL 6A1 chiều T2 1-2); **thả ghim tiết 1 chiều T2 môn GVCN** vì chỉ có do KNS/STEM. Luật CN "2 ngày khác nhau" chuyển K8 → K9.
- **Mô hình** `scratch/annhontay4/`: `parse4.py` (đối chiếu chéo 2 sheet) → `prep4.py` → `model4.py` (viết lại; cứng: 0 buổi 1 tiết, 0 trống 2, ≤1 tiết trống/buổi cho MỌI GV, GDTC 2 ngày khác nhau) → `build4.py` → `check4.py` (độc lập) → `apply4.py`.
  Cách ra kết quả: `--feas` (bỏ mục tiêu, 11–25 s) rồi LNS; giải thẳng có mục tiêu 300 s thì UNKNOWN. Vùng LNS lớn (k=10–15, 30–45 s) hơn hẳn k=7–8 (286 so với 293 buổi sau 10 phút).
- **Kết quả** (`check4.py` 0 lỗi, `rb_check.js` RB 0):

  | | TKB 3 | TKB 4 |
  |---|---|---|
  | Tiết | 986 | 955 |
  | Buổi dạy GV (TKB 3 không tính TA.NN) | 312 | 285 |
  | Buổi 1 tiết / trống ≥2 | 1 / 0 | 0 / 0 |
  | Tiết trống | 14 | 14 (không GV nào quá 1/tuần) |

  Cùng số tiết cùng số buổi, trừ NV.Ba 7 (TA.Chuẩn 6), LSĐL.Họp và TO.Thu 6 (14 người còn lại 5). Dừng khi LNS hết cải thiện, chưa chứng minh tối ưu tuyệt đối (cận dưới rời từng GV: 270 buổi).
- **Ghi** 21:06 (`_updatedAt` 1798812410929, `BEGIN IMMEDIATE` + so toàn văn kho): đọc lại khớp, TKB 3 không đổi. Sao lưu VPS `/root/tkb-backups/annhontay4-20270101-210650/`, máy `scratch/annhontay4/live0.json`; bản cuối `store_final.json`.
  Chưa mở trang trên trình duyệt để xem bằng mắt.

## 2027-01-01 THCS Phạm Văn Hai TKB 6 (sid `ry7gvvz7vk6`, áp dụng 11/01/2027) — "YÊU CẦU XẾP TKB HỌC KÌ II (LẦN 1)" — ĐÃ GHI vào kho

- **Chủ dự án**: "xem file phân công mới nhất từ trường xếp TKB mới … lưu ý phải tối ưu nhé". Nguồn `../phancong/phamvanhai/hk2/`: Word yêu cầu + Excel `5. PCCM - TKB TỪ 11-01-2027 (HKII).xls`.
  File Excel có 7 sheet ẩn "XXXXXXXXX" là macro Excel 4.0 cũ → **chỉ đọc sheet `PCCM ` bằng xlrd `on_demand=True`, không mở bằng Excel**.
- Kho ban đầu = bản sao TKB 5 (chỉ khác `meta`). Mỗi GV trong sheet có thể có 2 dòng: dòng dưới là bản mới. Đối chiếu tự động: ngoài các chỗ ghi thay đổi, phân công kho khớp file.
- **Chủ dự án chốt 3 điểm**: (1) Văn 6A8 → **cô Hiền** (Word; Excel lại ghi thầy Thiên 28 tiết); (2) CN.Vân **mở sáng T3** (14 tiết sáng K9, nghỉ sáng T3 + T6 + cả T5 chỉ còn 11 ô →
  INFEASIBLE); (3) **6A1, 6A2 giữ 9 tiết thứ Hai** (trường chỉ nêu 7A5, 7A6).
- **Áp** (`scratch/pvh6/prep6.py`): GV mới `VA.Hiền` (Nguyễn Thị Hiền, chỉ chiều T2/T4/T6/T7) nhận Văn 6A8–10, 8A11; VA.Ly + TO.Hằng nghỉ thêm T6; Tin 6A6 → Thương; 14 ô GDĐP đổi GV (19 ô PCCM);
  CN K9 1→2 tiết, K8 2→1. Excel ghi Tin "6/11" của cô Quyên là gõ nhầm 6/10. Ghi chú Excel của thầy Phong ("nhận 7/8, 7/9, 7/10") lệch bảng; theo Word + cột phân công = 7/7, 7/8, 7/9.
- **Khung**: K9 sáng T7 học **3 tiết** (T2–T6 đã kín 25 ô); K8 còn 28 tiết chiều → mỗi lớp nghỉ tiết 5 một ngày T3–T6 (T7 giữ 4 tiết, vì TO.Hằng, TO.Tiến, SĐ.Giang cần ô tiết 4 T7).
  7A5, 7A6: GDTC rời T4 → tối đa 7 tiết/ngày. CN.Triết kín 22/22 ô sáng, TO.Thinh 17/17, TO.Hằng 19/19.
- **Mô hình mới** `scratch/pvh6/solve6.py` (viết lại, thay `solve_pvh.py`) + LNS song song `lns6.py`/`runlns.sh`. Cứng: 0 buổi 1 tiết và ≤1 tiết trống/buổi cho MỌI GV, `avoidBreakPair23` **cả buổi chiều**
  (solver cũ đọc nhầm `avoidBreakPair34` cho chiều nên lưới TKB 5 có 74 dòng RB), lớp ≤8 tiết/ngày, Nhạc ≤1 lớp/tiết, phòng ≤26. Mềm: buổi, tiết trống, cân bằng buổi, GV không đổi phân công không tăng buổi so với TKB 5.
  Lưu ý: `v.Proto().domain` của ortools 9.15 làm sập Python trên Windows (0xc0000374).
- **Kết quả** (`verify6.py` độc lập: 0 lỗi; RB của app **74 → 2**, 2 dòng là ngoại lệ cũ TN.Tuấn HĐTN 8A8 chiều T2):

  | | TKB 5 | TKB 6 |
  |---|---|---|
  | Tiết | 1360 | 1362 |
  | Buổi dạy GV | 379 | 367 |
  | Tiết trống | 28 | 19 |
  | Buổi 1 tiết / buổi ≥2 trống | 0 / 0 | 0 / 0 |
  | Buổi GDTC có 4 GV | 1 | 0 |
  | Tiết có 2 lớp Tin | 9 | 3 |

  Chỉ GV nhận thêm tiết mới tăng buổi: TI.Thương 4→5, GD.Nguyệt 5→6, CN.Triết 4→5 (và VA.Hiền mới, 4 buổi). Chưa chứng minh tối ưu tuyệt đối (LNS, dừng khi cải thiện nhỏ).
- **Ghi** (`apply6.py`, `BEGIN IMMEDIATE` + chốt toàn văn kho): `_updatedAt` 1798811622029, đọc lại khớp 100%. Sao lưu VPS `/root/tkb-backups/pvh6-20270101-135342/`, máy `scratch/pvh6/web0.json`; bản cuối `store_final.json`.
  Không đổi mã nguồn, không deploy. Tab `sapxep` mở từ trước phải Ctrl+F5, đừng Lưu.

