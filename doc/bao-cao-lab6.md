# Bao cao Lab 6 - mul16 tu RTL den GDSII

Họ tên: Nguyễn Duy Quý
MSSV: 77482403203

## Buoc 1 - Tong hop nhanh bang Yosys

- Trước khi sửa, Yosys báo `Latch inferred for signal ... tong` ở khối `always_comb` bắt đầu tại dòng 50.
- Dòng 51 bỏ qua phép gán khi `mplier[0] = 0`, nên `tong` phải giữ giá trị cũ. Bản sửa luôn gán `tong = acc + mcand;`.
- Hai testbench vẫn PASS trên RTL gốc vì `acc` chỉ đọc `tong` khi `mplier[0] = 1`, đúng lúc `tong` đã được tính.
- Sau khi sửa, Yosys tổng hợp được 299 cell generic, gồm 87 flip-flop và 0 latch.
- Theo RTL, datapath có 84 bit thanh ghi và FSM có 2 bit, tổng cộng 86 bit. Yosys mã hóa FSM thành 3 bit one-hot, nên kết quả tổng hợp là 87 flip-flop.
- Kiểm tra bằng Verilator 5.055: lint RTL sạch, smoke test PASS 206/206 và testbench đầy đủ PASS 308/308.

## Buoc 3 - Chay flow

- Run thành công: `runs/RUN_2026-12-19_08-47-53`.
- Thời gian chạy: khoảng 1 phút 47 giây.
- Flow kết thúc với dòng: `Flow complete.`
- Các bước kiểm tra DRC Magic, DRC KLayout, LVS và timing đều đạt trong lần chạy 20 ns.

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---:|
| So cell (instance count) | 735 |
| Dien tich cell (um^2) | 5793.06 |
| Dien tich die (um^2) | 14202.6 |
| Setup worst slack (ns) | +13.2830 |
| Hold worst slack (ns) | +0.1033 |
| So vi pham setup / hold | 0 / 0 |

Thu chu ky ngan (CLOCK_PERIOD = 3 ns):

| Chi so | Gia tri |
|---|---:|
| Setup worst slack (ns) | -2.7164 |
| Setup TNS (ns) | -67.7448 |
| So vi pham setup | 256 |
| Hold worst slack (ns) | +0.1022 |
| So vi pham hold | 0 |
| Goc PVT xau nhat (setup) | max_ss_100C_1v60 |

- Kết quả thử nghiệm 3 ns không đạt timing setup. Có 256 vi phạm setup, nhưng không có vi phạm hold.
- Tần số tối đa ước lượng: khoảng 149 MHz, tính gần đúng từ chu kỳ 20 ns trừ setup slack 13.283 ns. Đây là ước lượng theo kết quả STA, không phải tần số hoạt động được bảo đảm.

## Buoc 5 - Layout

- Kích thước die: 113.935 x 124.655 um.
- Kích thước core: khoảng 102.58 x 100.64 um.
- Các standard cell được bố trí trong vùng core. Hệ thống phân phối nguồn được tạo bằng các đường nguồn và rail trong layout. Clock tree được tổng hợp và phân phối đến các phần tử tuần tự.
- Các file GDSII:
  - `final/gds/mul16.gds`
  - `final/mag_gds/mul16.magic.gds`
  - `final/klayout_gds/mul16.klayout.gds`

## Buoc 6 - DRC va LVS

Kết quả lần chạy thành công 20 ns:

- So loi DRC Magic: 0.
- So loi DRC KLayout: 0.
- Netgen LVS: PASS, không có sai khác netlist.
- So vi pham antenna: 0.

Kết quả thử nghiệm 3 ns:

- DRC và LVS đạt.
- Có 1 antenna net violation và 1 antenna pin violation trên net `req_valid`, pin `input33/A`, layer `met3`.
- Lần chạy 3 ns không hoàn tất flow do vi phạm antenna và timing setup.

## Ket luan

Thiết kế `mul16` đã được sửa lỗi latch, kiểm tra mô phỏng đạt và hoàn thành OpenLane flow với chu kỳ 20 ns. Kết quả layout đạt DRC, LVS và không có vi phạm antenna. Thử nghiệm giảm chu kỳ xuống 3 ns cho thấy thiết kế chưa đáp ứng timing setup ở góc PVT xấu nhất.
