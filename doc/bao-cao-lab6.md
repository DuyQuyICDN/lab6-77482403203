# Bao cao Lab 6 - mul16 tu RTL den GDSII

Họ tên: Nguyễn Duy Quý  MSSV: 77482403203

## Buoc 1 - Tong hop nhanh bang Yosys

- Trước khi sửa, Yosys báo `Latch inferred for signal ... tong` ở khối `always_comb` bắt đầu tại dòng 50.
- Dòng 51 bỏ qua phép gán khi `mplier[0] = 0`, nên `tong` phải giữ giá trị cũ. Bản sửa luôn gán `tong = acc + mcand;`.
- Hai testbench vẫn PASS trên RTL gốc vì `acc` chỉ đọc `tong` khi `mplier[0] = 1`, đúng lúc `tong` đã được tính.
- Sau khi sửa, Yosys tổng hợp được 299 cell generic, gồm 87 flip-flop và 0 latch.
- Theo RTL, datapath có 84 bit thanh ghi và FSM có 2 bit, tổng cộng 86 bit. Yosys mã hóa FSM thành 3 bit one-hot, nên kết quả tổng hợp là 87 flip-flop.
- Kiểm tra lại bằng Verilator 5.055: lint RTL sạch, smoke test PASS 206/206 và testbench đầy đủ PASS 308/308.

## Buoc 3 - Chay flow

- Ten thu muc run:
- Thoi gian chay (phut):
- Flow ket thuc voi dong nao:

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | |
| Dien tich cell (um^2) | |
| Dien tich die (um^2) | |
| Setup worst slack (ns) | |
| Hold worst slack (ns) | |
| So vi pham setup / hold | |

Thu chu ky ngan (CLOCK_PERIOD = .... ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | |
| So vi pham setup | |
| Goc PVT xau nhat (setup) | |

- Tan so toi da uoc luong (MHz):

## Buoc 5 - Layout

- Kich thuoc die (um x um):
- Mo ta ngan: cell dat o dau, duong nguon, cay clock:

## Buoc 6 - DRC va LVS

- So loi DRC Magic:
- So loi DRC KLayout:
- Dong ket luan cua Netgen LVS:
- So vi pham antenna:
