<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.3.26.1215.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32612151-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32612151-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32612151-NasDHSolutions.json)</sup></sup></sub>
- ✨: Helper dùng chung `MonitorTiepNhanOptionHelper.MonitorHasIdColumn(conn)` / `MonitorIdSelect` / `MonitorOrderBy` cho `FrmShow_MainV2` và `FrmMainV2` (chỉ cache kết quả kiểm tra cột `id` khi truy vấn thành công); `HasServedListChanged` so sánh toàn bộ danh sách phục vụ theo thứ tự.
- 🐛: Sửa lỗi sắp xếp sai danh sách phục vụ trên CSDL không có cột `id` (bỏ `ORDER BY mt.ctid`, dùng `mt.ngay DESC NULLS LAST, mt.sott DESC`); lỗi `42703` do `FrmMainV2` còn hardcode `mt.id`; lỗi cache nhầm "không có cột id" khi rớt mạng lần đầu; lỗi cột `STT` bị cắt và bị Janus co lại ở font 36–48pt Bold trên TV 1366px chia 2 khu (đo đúng `"0000"`, trần `0.34`/`0.40`, giữ `ColumnAutoResize = false`).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1118#issuecomment-62133 (hdhiswork/YEUCAU#1118)
- 📗: Zero-DDL; giữ đúng 2 câu `SELECT` / 10 giây (không `JOIN current.pstiepnhan`); tương thích DB có cột `id` (`binh_vienydhdt_11_13_122026`) và không có cột `id` (`nghia_db_vienydhdt_112026`). Thực hiện theo mô tả [MONITOR TIẾP NHẬN CHIA MÀN HÌNH PHÂN KHU – Cập nhật đợt 3 (review #62133)](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Ordinal/Mo-ta-yeucau-1118-monitor-chia-phan-khu-tiep-nhan.md) ([Local Relative](../../Mo-ta-he-thong/Ordinal/Mo-ta-yeucau-1118-monitor-chia-phan-khu-tiep-nhan.md)).
- 📕: TV hiển thị số vừa gọi lên đầu `ĐANG PHỤC VỤ` đúng thứ tự gọi, cột STT hiển thị trọn ở cỡ chữ lớn; khuyến nghị cỡ chữ theo [Hướng dẫn triển khai số Bàn/Quầy theo phân khu](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Ordinal/Huong-dan-trien-khai-yeucau-1118-monitor-phan-khu-so-ban.md) ([Local Relative](../../Mo-ta-he-thong/Ordinal/Huong-dan-trien-khai-yeucau-1118-monitor-phan-khu-so-ban.md)).
- Đã fix: cột STT hiển thị trọn `0000` ở font 48pt Bold trên TV 1366px chia 2 khu (Trước | Sau): ![stt48-truoc](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1118/debug-image-monitor-ucphankhumonitor-stt48pt-truoc.png) ![stt48-sau](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1118/debug-image-monitor-ucphankhumonitor-stt48pt-sau.png)
- Font 36pt Bold (Trước | Sau): ![stt36-truoc](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1118/debug-image-monitor-ucphankhumonitor-stt36pt-truoc.png) ![stt36-sau](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1118/debug-image-monitor-ucphankhumonitor-stt36pt-sau.png)

## [v.3.26.1215.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32612150-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32612150-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32612150-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung cơ chế kiểm tra 1 lần duy nhất sự tồn tại cột `id` của bảng `current.monitor` (`MonitorHasIdColumn()`) tại `FrmShow_MainV2.cs`, tự động fallback sang `CAST(mt.ctid AS varchar) AS id` / `ORDER BY mt.ctid DESC` trên các DB không có cột `id`.
- 🐛: Sửa lỗi cắt mất nửa chữ số `0` đầu (`)003`, `)004`...) ở cột `STT` lưới `CHỜ TIẾP NHẬN` (`dgCho`) khi dùng cỡ chữ lớn trên `UcPhanKhuMonitor.cs` & `FrmShow_MainV2.cs` bằng cách đo bù độ rộng GDI+ (`MeasureGridTextWidth`) và nới trần tỷ lệ cột `wSott` (`0.22` có cột Quầy / `0.28` không cột Quầy).
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1118#issuecomment-61955 (hdhiswork/YEUCAU#1118)
- 📗: Zero-DDL 100%; giữ nguyên đúng **2 câu `SELECT / 10s`** (không `JOIN current.pstiepnhan`); tương thích 100% cả DB có cột `id` (`binh_vienydhdt_11_13_122026`) lẫn DB không có cột `id` (`nghia_db_vienydhdt_112026`, 0 lỗi `42703`).
- 📕: Kết hợp với `HosReg.Monitor` & `HosReg.Code` (`HospitalRegister.exe`), sau khi tiếp nhận lưu đăng ký xong dòng bệnh nhân tự động mất khỏi `DANH SÁCH PHỤC VỤ` trên TV trong `<= 10` giây và cột `STT` hiển thị tròn nét ở cỡ chữ lớn.
- Ảnh kiểm chứng E2E (Đối chiếu Trước vs Sau): ![compare_before_after_yeucau_1118_pa1a](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1118/202612150140-031_compare_before_after_yeucau_1118_pa1a.png)

## [v.3.26.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32612140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32612140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32612140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Mở rộng `Monitor.exe` hỗ trợ chia màn hình phân khu tiếp nhận động (`UcPhanKhuMonitor`, `TableLayoutPanel` `1x1`/`2x1`/`2x2`/`3x2`), lớp cấu hình `EMonitorTiepNhanOption`/`EMonitorPhanKhuOption`/`MonitorTiepNhanOptionHelper`, hộp thoại 6-Tab `XFrmOptionMonitorTiepNhan` (Tiêu đề/Logo/Đồng hồ, Bố cục/Vận hành, Style mặc định, Video split/luân phiên & Marquee Ticker 40ms, Cấu hình theo phân khu + override 3 tầng theo `Environment.MachineName`, Preview live) và mở nhanh từ `FrmShow_MainV2` qua `Ctrl+Shift+O` / chuột phải `mnuTv` với `ApplyDynamicOption()`.
- 🐛: Sửa lỗi khóa `<AllowSize>False</AllowSize>` và `ColumnAutoResize` làm cắt chữ `"79 T..."` ở cột `tuoi` trên `FrmShow_MainV2.resx`/`UcPhanKhuMonitor`, khử vòng lặp `O(R^2)` trong `FormattingRow`, bổ sung gọi `setCauHinh()` khi bấm `btnShow` và cơ chế fallback mở trên màn hình chính trên `FrmMainV2` khi không có màn phụ, đồng thời khôi phục Z-order khi đóng hộp thoại cấu hình nhanh trên `FrmShow_MainV2`.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1118
- ☑: https://i.dh-his.com/code-dh-hospital/dh-hos-code-only/issues/620
- 📗: Không tạo mới DDL (Zero-DDL 100%); đọc/ghi JSON cấu hình tại bảng `current.coderun` (`code = 'monitor_tiepnhan_tv_option'`) qua `OTH.Adapter.Common.coderun`, nạp `current.dmphankhu` & `LOCALTIMESTAMP` 1 lần khi mở form, tối ưu `getDanhSachPhucVu()` (`current.monitor`) và `getDanhSachCho()` (`current.pstiepnhan` điều kiện ngày sargable `ngaydk >= :tuNgay AND ngaydk < :denNgay`) giữ đúng **2 câu SELECT / chu kỳ 10 giây** rồi phân phối tại RAM client.
- 📕: Trên `FrmMainV2` bấm nút `⚙ Cấu hình TV Tiếp nhận` hoặc nhấn `Ctrl+Shift+O` / chuột phải ngay trên màn hình Tivi `FrmShow_MainV2` để chỉnh màu/font/Ticker/chia phân khu theo thời gian thực.
- Thực hiện theo mô tả [MONITOR TIẾP NHẬN CHIA MÀN HÌNH PHÂN KHU, CẤU HÌNH CODERUN 6-TAB VÀ TỐI ƯU HIỆU NĂNG](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/Ordinal/Mo-ta-yeucau-1118-monitor-chia-phan-khu-tiep-nhan.md).
- Ảnh kiểm chứng E2E thực tế (`binh_vienydhdt_11_13_122026`):
  - Đối chiếu Trước vs Sau (`93 | 94` 50/50, trọn `"79 Tuổi"`): ![compare-before-after-yeucau-1118](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1118/202612141312-483_compare-before-after-yeucau-1118.png)
  - UI 6-Tab (Tab 5 Phân khu & Tab 6 Preview): ![tab5-phankhu](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1118/202612141311-479_case2-tab5-phankhu.png) | ![tab6-preview](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1118/202612141311-480_case2-tab6-preview.png)
  - Đổi nóng `Ctrl+Shift+O` & Lưới `2x2` (`N=4`): ![hot-apply](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-1118/202612141312-482_case3-after-hot-apply.png) | ![n4-grid2x2](https://toaphtkusnojnfctgvnz.supabase.co/storage/v1/object/public/ohau27.08/issues/issue-1118/202612141315-491_case5-boundary-n4-grid2x2.png)

## [v.3.26.1007.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32610071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32610071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32610071-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32610071-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32610071-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32610071-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chuẩn hóa 6 forms hiển thị gọi số/màn hình hàng đợi (`FrmMain_GoVap2.cs`, `FrmMain_NhiDong.cs`, `FrmMain_Omon.cs`, `FrmShow_NB_GoVap.cs`, `FrmShow_NB_NhiDong.cs`, `FrmShow_NB_OMon.cs`) sang dùng `OTH.Common.ClsSqlOidHelper.CastOid()`.
- 🐛: Khắc phục triệt để lỗi tràn số Int32 khi nạp danh sách bệnh nhân chờ gọi số tại các phân hệ màn hình Monitor khi số lượng bản ghi bảng hàng đợi vượt ngưỡng 2 tỷ bản ghi.
- ☑: https://i.dh-his.com/hdhiswork/TOLAPTRINH/issues/161
- 📗: Bảng `current.dmbenhnhan_hangdoi` truy vấn cột `oid` dạng `CAST(oid AS bigint) AS oid`.
- 📕: Phân hệ Màn hình Monitor hàng đợi gọi số bệnh nhân - Đảm bảo nạp dữ liệu màn hình liên tục không bị gián đoạn do lỗi OverflowException. Chi tiết: [Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md](../../Mo-ta-he-thong/PGDATABASE/Mo-ta-chuan-hoa-cast-oid-sang-bigint-toan-he-thong.md)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-chuan-hoa-cast-oid-direct.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-chuan-hoa-cast-oid-fullflow.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-check-ton-cuoi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-check-trung-lo.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-monitor-goi-so.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu-vtyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmeditchungtu-chung-tu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-admin-xfrmmau192021-mau-21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-frmbctonghop-ngoaitru-mau21.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-bhxh-xfrmbkxuatxml4750-thuoc-bhyt.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-cls-chidinhcls-xet-nghiem.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-bang-ke-bien-lai.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-chi-tiet-hoa-don-thu-phi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-1.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-fees-dong-bo-hoa-don-2.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmdoituong.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-list-frmdanhmuc-dmphankhu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktoncuoi-ton-cuoi.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmchecktrunglo-trung-lo.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-medicine-frmtkthekho-the-kho-duoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmcanlamsang-chi-dinh-cls.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-prescription-frmratoa-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frminphieukcb-kcb-ngoaitru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmketoa-ke-toa-tong-hop.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmphucvu-phuc-vu.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-printer-frmxacnhan-xac-nhan-toa-thuoc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-secondstore-frmtkthekhotutruc-tu-truc.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-chungtu-noi-tru.png)
![](https://qbsuhafypjhbdmwkygfy.supabase.co/storage/v1/object/public/nguyenvietvinh/issues/issue-161/debug-image-treatment-thtoant-du-tru.png)

## [v.3.26.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32610070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chuẩn hóa giao diện bản quyền DH.HIS Monitor (Màn hình hàng đợi & Monitor TV) khi kích hoạt DHHIS_BANQUYEN
- 🐛: Đồng bộ nhận diện thương hiệu DH.HIS, thanh trạng thái 4 ô logoDH và tiêu đề Form Home
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-47093 (hdhiswork/DUAN#34)
- 📗: Không thay đổi CSDL
- 📕: Chuẩn hóa nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN = 1
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)

## [v.3.26.0928.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609281-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609281-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609281-NasDHSolutions.json)</sup></sup></sub>
- ✨: Bổ sung nút [Bỏ TV] trên danh sách bệnh nhân Xét nghiệm và Chẩn đoán hình ảnh; hỗ trợ nạp nhãn nút động từ cấu hình Monitor CLS (coderun monitor_cls_tv_option)
- 🐛: Sửa lỗi nút [Bỏ TV] bị ẩn do điều kiện cứng theo mã bệnh viện; sửa lỗi không chuyển trạng thái "Đang thực hiện" trên Monitor Tivi khi lấy mẫu/chẩn đoán; sửa lỗi trả kết quả 1 dịch vụ đã tự xóa bệnh nhân khỏi Tivi; sửa lỗi vỡ form trả kết quả CT Scanner (FrmChupCT) do lệch DPI
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/938
- 📗: current.pscls_lcd (trangthai, tong_cls, hoantat_cls), current.chidinhcls (dath), current.cauhinh_phong_cls
- 📕: 1. Tại FrmDanhSach (Lab & Diagnose): Luôn hiển thị nút [Bỏ TV] và nạp nhãn động từ cấu hình coderun; khi lấy mẫu đủ tất cả dịch vụ hoặc bấm Chẩn đoán/Gửi PACS tự động kích hoạt trạng thái "Đang thực hiện".
  2. Tại FrmXetNghiem, FrmChupCT, FrmXQuang, FrmSieuAmNoiSoi, FrmSieuAmTim*: Bổ sung kiểm tra đa dịch vụ CheckAndClearDanhSachKhiTraKQ khi lưu kết quả; chỉ xóa khỏi màn hình Tivi khi tất cả dịch vụ của bệnh nhân thuộc phòng đã có kết quả.
  3. Khôi phục AutoScaleDimensions chuẩn 6F, 13F cho FrmChupCT.Designer.cs, căn chỉnh lại toolbar và nút [Lưu].
  - Thực hiện theo mô tả [Cập nhật hiển thị danh sách bệnh nhân tại phòng Xét nghiệm và Chẩn đoán hình ảnh trên Monitor Tivi](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-cap-nhat-hien-thi-danh-sach-benh-nhan-phong-xet-nghiem-va-cdha-tren-monitor-tivi.md)
  ![](https://images-worker.tlt43.workers.dev/i/01a0e6b2-a8bc-7f24-80e2-cc7bb37abcd6)
![](https://images-worker.tlt44.workers.dev/i/01a0e6b2-d4a8-7a89-a2e5-e13c007f386d)
![](https://images-worker.tlt31.workers.dev/i/01a0e6cd-2ed7-708c-ab96-9cd88f7d7e62)

## [v.3.26.0928.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609280-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609280-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609280-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Monitor & OTH.Entity, OTH.XForms] Đọc trạng thái DANG_THUC_HIEN từ current.pscls_lcd trên màn hình Monitor Tivi CLS; nạp chuỗi text trạng thái động từ EMonitorClsOption (current.coderun code monitor_cls_tv_option); highlight dòng đang thực hiện màu cam/vàng nổi bật
- 🐛: Đồng bộ trạng thái thực tế phục vụ bệnh nhân tại phòng XN/CĐHA ra màn hình Tivi điều phối ngoài cửa phòng
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/938
- 📗: current.pscls_lcd (trangthai)
- 📕: Giao diện FrmShow_OMon_CDHA, FrmMain_Omon, FrmShow_PhuSanCT_CDHA, FrmMain_PhuSanCT
- Thực hiện theo mô tả [Cập nhật việc hiển thị danh sách bệnh nhân tại phòng Xét nghiệm và Chẩn đoán hình ảnh trên Monitor Tivi](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/CHANDOANHINHANH/Mo-ta-cap-nhat-hien-thi-danh-sach-benh-nhan-phong-xet-nghiem-va-cdha-tren-monitor-tivi.md)

![](https://images-worker.tlt43.workers.dev/i/01a0e6b2-a8bc-7f24-80e2-cc7bb37abcd6)
![](https://images-worker.tlt44.workers.dev/i/01a0e6b2-d4a8-7a89-a2e5-e13c007f386d)
![](https://images-worker.tlt31.workers.dev/i/01a0e6cd-2ed7-708c-ab96-9cd88f7d7e62)

## [v.3.26.0903.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609032-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609032-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609032-NasDHSolutions.json)</sup></sup></sub>
- ✨: [Monitor & OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Xây dựng và nâng cấp hệ thống Màn hình Tivi Cận lâm sàng động (FrmShow_OMon_CDHA):
  - Tự động kích hoạt nút [⚙ Cấu hình TV CLS] (btnOptionCLS) khi chọn phân hệ Cận lâm sàng (optCLS).
  - Hỗ trợ cấu hình tên phòng hiển thị theo combo phòng CLS trên màn hình chính (chọn giữa: Tên phòng danh mục, Text riêng tùy chỉnh, hoặc Tên khoa mặc định).
  - Nạp động giao diện Tivi theo thời gian thực (Tiêu đề, Màu nền Header, Màu chữ, Cỡ chữ, Logo Base64, Chiều cao Header).
  - Tùy biến chuỗi trạng thái Đang gọi / Chờ theo từng phòng và hiển thị nổi bật dòng bệnh nhân đang gọi.
  - Tích hợp Dải băng chữ chạy thông báo chân trang (Marquee Ticker Banner) cuộn chữ mượt mà.
  - Hỗ trợ 3 chế độ bố cục: Toàn màn hình danh sách, Luân phiên video khi nhàn rỗi, và Chia đôi màn hình song song (Split Screen 60/40) giữa danh sách chờ và video truyền thông.
  - Thêm nút bấm [🖥 Mở Form Tivi xem thử (Nhấn Esc để đóng)] kích thước chuẩn kèm nhãn phím tắt thoát (ESC, Alt+F4, nút [✕ Đóng (Esc)], menu chuột phải).
  - Bổ sung khối nhãn hướng dẫn quy chuẩn đường dẫn video chung vs riêng và lưu ý đồng nhất file trên các máy trạm.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/903
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/886
- 📗: Đọc và ghi nhận dữ liệu cấu hình JSON qua bảng current.coderun (code = 'monitor_cls_tv_option'). Nạp danh sách phòng từ current.cauhinhmay và current.dmphong_cls.
- 📕: Trên màn hình Monitor.FrmMainV2, chọn phân hệ "Cận lâm sàng", chọn phòng CLS tương ứng rồi nhấp nút [⚙ Cấu hình TV CLS] để thiết lập giao diện và mở xem thử bằng nút [🖥 Mở Form Tivi xem thử]. Hoặc nhấp chuột phải / nhấn Ctrl+Shift+O ngay trên màn hình Tivi để cấu hình.
  ![](https://images-worker.tlt32.workers.dev/i/01a06699-0d46-75a0-8284-4bf59456874f)

## [v.3.26.0903.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609031-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609031-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609031-NasDHSolutions.json)</sup></sup></sub>
﻿- ✨: [Monitor & OTH.Entity, OTH.Adapter, OTH.XForms.v.1.0] Xây dựng và nâng cấp hệ thống Màn hình Tivi Cận lâm sàng động (FrmShow_OMon_CDHA):
  - Tự động kích hoạt nút [⚙ Cấu hình TV CLS] (btnOptionCLS) khi chọn phân hệ Cận lâm sàng (optCLS).
  - Hỗ trợ cấu hình tên phòng hiển thị theo combo phòng CLS trên màn hình chính (chọn giữa: Tên phòng danh mục, Text riêng tùy chỉnh, hoặc Tên khoa mặc định).
  - Nạp động giao diện Tivi theo thời gian thực (Tiêu đề, Màu nền Header, Màu chữ, Cỡ chữ, Logo Base64, Chiều cao Header).
  - Tùy biến chuỗi trạng thái Đang gọi / Chờ theo từng phòng và hiển thị nổi bật dòng bệnh nhân đang gọi.
  - Tích hợp Dải băng chữ chạy thông báo chân trang (Marquee Ticker Banner) cuộn chữ mượt mà.
  - Hỗ trợ 3 chế độ bố cục: Toàn màn hình danh sách, Luân phiên video khi nhàn rỗi, và Chia đôi màn hình song song (Split Screen 60/40) giữa danh sách chờ và video truyền thông.
  - Thêm nút bấm [🖥 Mở Form Tivi xem thử (Nhấn Esc để đóng)] kích thước chuẩn kèm nhãn phím tắt thoát (ESC, Alt+F4, nút [✕ Đóng (Esc)], menu chuột phải).
  - Bổ sung khối nhãn hướng dẫn quy chuẩn đường dẫn video chung vs riêng và lưu ý đồng nhất file trên các máy trạm.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/886
  https://i.dh-his.com/tolaptrinh-ai/loi/issues/17
- 📗: Đọc và ghi nhận dữ liệu cấu hình JSON qua bảng current.coderun (code = 'monitor_cls_tv_option'). Nạp danh sách phòng từ current.cauhinhmay và current.dmphong_cls.
- 📕: Trên màn hình Monitor.FrmMainV2, chọn phân hệ "Cận lâm sàng", chọn phòng CLS tương ứng rồi nhấp nút [⚙ Cấu hình TV CLS] để thiết lập giao diện và mở xem thử bằng nút [🖥 Mở Form Tivi xem thử]. Hoặc nhấp chuột phải / nhấn Ctrl+Shift+O ngay trên màn hình Tivi để cấu hình.
  ![](https://images-worker.tlt32.workers.dev/i/01a06699-0d46-75a0-8284-4bf59456874f)

## [v.3.26.0903.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609030-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609030-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32609030-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thực hiện theo mô tả [THAM_SO_HE_THONG
  /Hau-mota-them-thamso-cauhinh_phong_cls.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/THAM_SO_HE_THONG/Hau-mota-them-thamso-cauhinh_phong_cls.md)
- ✨: Mở chức năng hiển thị hàng chờ Tivi Cận lâm sàng (optCLS) trên FrmMainV2 và FrmShow_OMon_CDHA, tự động khởi động FrmMainV2 khi bật tham số cauhinh_phong_cls = 1.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/903
  https://i.dh-his.com/hdhiswork/YEUCAU/issues/886
- 📗: Đọc dữ liệu hàng chờ gọi bệnh nhân từ current.pscls_lcd, nạp danh sách phòng từ current.cauhinhmay và current.dmphong_cls.
- 📕: Chạy Monitor.exe trên PC kết nối Tivi phòng CLS (Extend screen), chọn Cận lâm sàng -> Chọn phòng CLS -> Bấm [Hiển thị] để chiếu danh sách gọi bệnh nhân và video truyền thông.
  ![](https://images-worker.tlt36.workers.dev/i/01a06633-b4e8-7682-91b3-1965c27c14fa)
  ![](https://images-worker.tlt26.workers.dev/i/01a06630-e46b-788d-95bf-daa43345ddc0)
  ![](https://images-worker.tlt34.workers.dev/i/01a06638-20a8-7a50-a75c-cf82caa80003)
  ![](https://images-worker.tlt43.workers.dev/i/01a0663e-51a3-7023-a271-d9540ce0e432)
  ![](https://images-worker.tlt41.workers.dev/i/01a0663d-9378-7656-ae22-bcaa5f265be7)
  ![](https://images-worker.tlt44.workers.dev/i/01a06641-5b79-7e58-94ce-8fb5a6055414)

## [v.3.26.0716.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607162-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607162-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607162-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Monitor chỉnh lại tên Bệnh viện Gò Vấp #806 (không tải được nên push lại)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/806
- 📕: Hiện tại các form monitor sử dụng tại BV Gò Vấp đang bắt theo riêng và gán cứng tên bệnh viện
- Chỉnh sửa lại lấy tên bệnh viện theo key
![](https://i.vgy.me/4uKmWi.png)

## [v.3.26.0716.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607161-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607161-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607161-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Monitor chỉnh lại tên Bệnh viện Gò Vấp #806 (không tải được nên push lại)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/806
- 📕: Hiện tại các form monitor sử dụng tại BV Gò Vấp đang bắt theo riêng và gán cứng tên bệnh viện
- Chỉnh sửa lại lấy tên bệnh viện theo key
![](https://i.vgy.me/4uKmWi.png)

## [v.3.26.0716.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607160-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607160-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607160-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Monitor chỉnh lại tên Bệnh viện Gò Vấp #806 (không tải được nên push lại)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/806
- 📕: Hiện tại các form monitor sử dụng tại BV Gò Vấp đang bắt theo riêng và gán cứng tên bệnh viện
- Chỉnh sửa lại lấy tên bệnh viện theo key
![](https://i.vgy.me/4uKmWi.png)

## [v.3.26.0706.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607060-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607060-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32607060-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Monitor chỉnh lại tên Bệnh viện Gò Vấp #806
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/806
- 📕: Hiện tại các form monitor sử dụng tại BV Gò Vấp đang bắt theo riêng và gán cứng tên bệnh viện
- Chỉnh sửa lại lấy tên bệnh viện theo key
![](https://i.vgy.me/4uKmWi.png)

## [v.3.25.0930.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32509300-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32509300-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32509300-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Monitor: Bổ sung cấu hình chọn phân khu cho quầy tiếp nhận
![](https://i.vgy.me/6PAEVQ.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/478

## [v.3.25.0609.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32506090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32506090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32506090-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Yêu cầu - Monitor: Tùy chỉnh size chữ dòng Tiêu đề
![](https://i.vgy.me/UAxHMU.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/262

## [v.3.25.0513.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32505130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32505130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32505130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Tùy chỉnh giao diện KIOS Ordinal, Monitor, Speaker(Gọi bệnh) TTYT huyện Châu Thành - Đồng Tháp
- ✨: Thêm cấu hình màu tiêu đề.
![](https://i.imgur.com/cpj4Pjo.gif)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/197

## [v.3.25.0418.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32504180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32504180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32504180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Monitor: Không cập nhật được chức năng check chọn Nhân bệnh
![](https://i.imgur.com/ujOwYeZ.png)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/243

## [v.3.25.0414.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32504140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32504140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32504140-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Fix lỗi không Enble nút showTV khi đã có key dhkios

## [v.3.25.0402.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32504020-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32504020-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32504020-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Trà Cú: Âm thanh gọi loa quầy phát thuốc bị mất âm gọi bệnh nhân số vào quầy khi có tiếng tintintin phát lên loa
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/206

## [v.3.25.0326.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32503260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32503260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32503260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Monitor hiển thị thông tin bệnh nhân tại phòng khám bỏ cột Tuổi.
- ✨: Tại phòng khám Bác sĩ: Bác sĩ khám bệnh nhân nào thì trên Monitor hiển thị bệnh nhân đó ở trạng thái đang khám. Hiện tại đang lấy bệnh nhân đang khám+1 nên đơn vị không chịu.
![](https://i.imgur.com/nVF3wmt.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/129

## [v.3.25.0319.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32503190-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32503190-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32503190-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Trà Cú: Phần mềm Monitor không trình chiếu clip ra màn hình TV sau thời gian chờ được cấu hình
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/142

## [v.3.25.0318.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32503180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32503180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32503180-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - BV Trà Cú: Phần mềm Monitor không trình chiếu clip ra màn hình TV sau thời gian chờ được cấu hình
![](https://i.imgur.com/W9hKc3e.gif)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/142

## [v.3.25.0227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32502270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32502270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32502270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Gọi bệnh vào phòng khám và hiển thị thêm thông tin đối với bệnh nhân ưu tiên
- 🐛: Bổ sung chuỗi (Ưu tiên) phía sau tên bệnh nhân đối với bệnh nhân ưu tiên tại danh sách phòng khám
![](https://i.imgur.com/ufSyQaD.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/38

## [v.3.25.0226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32502260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32502260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32502260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Gọi bệnh vào phòng khám và hiển thị thêm thông tin đối với bệnh nhân ưu tiên
![](https://i.imgur.com/xewD7i6.png)
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/38

## [v.3.25.0122.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501220-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501220-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501220-NasDHSolutions.json)</sup></sup></sub>
- ✨: Sử dụng chức năng kiểm tra chức năng riêng để mở chức năng theo yêu cầu: `OTH.Adapter.Common.HisPrivateCode.MabvIsUsePrivateCodeBy` với key là `dhkios`
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/31

## [v.3.25.0120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501200-NasDHSolutions.json)</sup></sup></sub>
- ✨: Đổi cách lấy danh sách phòng theo dmphong, dựa vào `makv` là `loai`
![](https://i.imgur.com/wUQo8TY.png)
- ✨: Cảnh báo yêu cầu chọn phòng khi chưa chọn phòng mà ấn show.
![](https://i.imgur.com/T5RUuTd.png)
- 🐛: Fix - lỗi khi ấn show ra màn hình LCD mà không có dữ liệu
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/1

## [v.3.25.0112.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501121-NasDHSolutions.json)</sup></sup></sub>
- ✨: BV Phụ Sản - Cập nhật hiển thị theo khu vực 
- 🐛: Danh sách phòng bị trùng

## [v.3.25.0112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501120-NasDHSolutions.json)</sup></sup></sub>
- ✨: BV Phụ Sản - Cập nhật hiển thị theo khu vực

## [v.3.25.0111.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501110-NasDHSolutions.json)</sup></sup></sub>
- ✨: BV Phụ Sản - Cập nhật hiển thị theo khu vực
![](https://i.imgur.com/Iy58ueE.gif)

## [v.3.25.0110.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501100-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501100-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32501100-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hiển thị danh sách bệnh nhân tại phòng khám (BV Trà Cú)

## [v.3.24.1226.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412260-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412260-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412260-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ hiển thị danh sánh bệnh nhân tại khu tiếp nhận (BV Tâm Phúc)

## [v.3.24.1225.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412252-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hỗ trợ hiển thị danh sánh bệnh nhân tại phòng khám (BV Cái Răng)

## [v.3.24.1225.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412251-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hiệu chỉnh cú pháp hiện thị bệnh nhân thu phí (Bệnh nhân --> Khách hàng) - BV Tâm Phúc

## [v.3.24.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412250-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hiệu chỉnh cú pháp hiện thị bệnh nhân thu phí (Bệnh nhân --> Khách hàng) - BV Tâm Phúc

## [v.3.24.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412180-NasDHSolutions.json)</sup></sup></sub>
✨: Yêu cầu - Triển khai Kios TTYT quận Cái Răng
✨: Mở chức năng Hiển thị trên Monitor với mabvbh = 92006
☑: https://github.com/dhhiswork/YeuCau/issues/42

## [v.3.24.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412140-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thể hiện logo đơn vị, tên phân khu được chọn lên tivi.
- ☑: https://github.com/dhhiswork/YeuCau/issues/44

## [v.3.24.1211.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412111-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412111-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412111-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Mở khóa nút show ra màn hình - mabvbh = 60152
![](https://i.imgur.com/c50A1TR.png)
- ☑: https://github.com/dhhiswork/YeuCau/issues/34

## [v.3.24.1211.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412110-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412110-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FMonitorexe%2F32412110-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Triển khai Kios và phát thuốc hiển thị ra Tivi Bệnh viện Tâm Phúc
- ✨: Mở chức năng hiển thị danh sách tiếp nhận trên Monitor với mabvbh = 60152
- ☑: https://github.com/dhhiswork/YeuCau/issues/34

## [v.3.24.1002.0]()
- ✨: Mở chức năng hiển thị tại phòng khám - BV Thốt Nốt
![](https://i.imgur.com/tbCpgXY.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/649

## [v.3.24.0930.0]()
🐛: Fix lỗi khi ấn nút show ra TV thì báo lỗi
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/660

## [v.3.24.0926.1]()
- ✨: Mở chức năng hiển thị thông tin bệnh nhân lên TV tại phòng khám Bác sĩ - BV Sa Đéc (push lại)
![](https://i.imgur.com/8RLG37U.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/660

## [v.3.24.0926.0]()
- ✨: Mở chức năng hiển thị thông tin bệnh nhân lên TV tại phòng khám Bác sĩ - BV Sa Đéc
![](https://i.imgur.com/8RLG37U.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/660

## [v.3.24.0920.0]()
- ✨: Mở chức năng hiển thị thông tin lên màn hình LCD Tại Quầy Tiếp nhận BV Thốt Nốt
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/649

## [v.3.24.0919.0]()
- ✨: Mở chức năng hiển thị thông tin lên màn hình LCD Tại Quầy Tiếp nhận BV Sa Đéc
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/648

## [v.3.24.0805.0]()
- 🐛: Fix lỗi không show ra được tivi - BV Tâm Phúc
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/526

## [v.3.24.0801.0]()
- 🐛: fix lỗi khi chọn nhìu phòng khám. Cảnh báo khi chọn nhìu phòng khám
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/526
![](https://i.imgur.com/atYdnh3.png)

## [v.3.24.0730.0]()
- 🐛: Tiêu đề hiển thị tivi lấy theo tên phòng cấu hình - BV Tâm Phúc
- ☑:https://github.com/dh-hos/To_Lap_Trinh/issues/526

## [v.3.24.0611.0]()
- 🐛: fix lỗi hiển thị tên khoa tại quầy thuốc -> Sửa thành KHOA DƯỢC
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.3.24.0607.1]()
- 🐛: Fix lỗi không hiển thị được danh sách chờ tại quầy thuốc
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.3.24.0607.0]()
- 🐛: Fix lỗi hiển thị ra màn hình bị thiếu đơn vị 'Tuổi' phía sau số tuổi
![](https://i.imgur.com/Dk4YPhw.png)

## [v.3.24.0606.0]()
- ✨: Cập nhật điều kiện lấy danh sách chờ và danh sách phục vụ đối với hiển thị tại quầy thuốc
- 📕: set điều khiện chỉ load danh sách chờ và danh sách phục vụ tại quầy thuốc khi chọn phân khu từ 96 trở lên, và chọn duy nhất 1 phân khu

## [v.3.24.0605.1]()
- ✨: Thêm chức năng hiển thị đối với quầy thuốc
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.3.24.0605.0]()
- 🐛: Fix lỗi load sai danh sách phục vụ
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.3.24.0604.0]()
- 🐛: Fix lại cách load danh sách phục vụ - BV Trà Cú
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.3.24.0525.0]()
- ✨: Thêm chức năng hiển thị danh sách nhận bệnh tại Trà Cú
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.3.24.0521.3]()
- ✨: Cập nhật giao diện - thay đổi chiều cao logo - PK BS Bắc
![image](https://i.imgur.com/i2fbfQa.png)

## [v.3.24.0521.2]()
- ✨: Cập nhật gia diện - thay đổi kích thước logo - PK BS Bắc
![image](https://i.imgur.com/m3zB2wx.png)

## [v.3.24.0521.1]()
- ✨: Cập nhật gia diện - PK BS Bắc

## [v.3.24.0521.0]()
- ✨: Cập nhật giao diện - PK BS Bắc

## [v.3.24.0520.0]()
- ✨: chỉnh sửa giao diện hiển thị ra màn hình - phòng khám bác sĩ Bắc