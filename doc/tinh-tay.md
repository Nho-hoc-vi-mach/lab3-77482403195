# Tinh tay 13 x 11, W = 4

| cnt | mplier | mplier[0] |  mcand  |acc truoc| acc sau |
|-----|--------|-----------|---------|---------|---------|
| 0   | 1011   |      1    |0000 1101|0000 0000|0000 1101|
| 1   | 0101   |      1    |0001 1010|0000 1101|0010 0111|
| 2   | 0010   |      0    |0011 0100|0010 0111|0010 0111|
| 3   | 0001   |      1    |0110 1000|0010 0111|1000 1111|
Ket qua p = 1000 1111 (143)

Cau 1: phải 8bit thì mới biển diễn đủ khi dịch trái nếu chỉ 4 bit thì dịch trái sẽ bị mất bit gây tính sai.
Cau 2: cnt chạy từ 0-3 thì cần 2 bit do nó cần 4 trường hợp là 00 01 10 11. với w là 16 thì cần 4 bit để biểu diễn 16 trường hợp (2 mũ 4).
