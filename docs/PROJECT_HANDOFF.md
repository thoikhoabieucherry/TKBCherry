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

