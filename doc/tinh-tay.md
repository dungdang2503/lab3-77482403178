# Tinh tay 13 x 11, W = 4

| cnt | mplier | mplier[0] | mcand | acc truoc | acc sau |
|---|---|---|---|---|---|
| 0 | 1011 | 1 | 0000 1101 | 0000 0000 | |
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

Ket qua p =

## Cau hoi

1. Vi sao mcand phai rong 2W bit?
2. Voi W = 4 va W = 16, cnt can bao nhieu bit?

## Doi chieu dang song 3 x 0x8001, W = 16

- Canh len nhan yeu cau: 925 ns
- Canh len lam resp_valid len 1: 1085 ns
- So canh clock giua hai thoi diem tren: 16
- Canh len nhan yeu cau ke tiep: 1105 ns
- acc khi cnt = 0, cnt = 1, cnt = 15: 0x00000000 0x00000003 0x00000003
- p khi resp_valid = 1: 0x00018003
- Khop voi make trace tung chu ky: co

