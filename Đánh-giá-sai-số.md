Sai số này dành cho phương pháp số giải bài toán Cauchy thôi nhé, chạy với phương pháp giải tích lỗi lòi tù và ra đừng kêu -_-

### import các module cần thiết
Trong file `main.py`, import hàm đánh giá sai số
```python
from misc.error import error_eval 
```

### Chạy chương trình
```python
f = lambda x, y: [
  y[1], 
  -y[1]-y[0]
]
y0 = [1, 2]
x0 = 0; x = 2.5; stepnum = 5;
[xk1, yk1] = schemes.implicit(f, x0, y0, x, stepnum, rk.irk3, rk.erk3)
```

### Đánh giá sai số
Trong lý thuyết nói sai số là cái mẹ mẹ gì đấy quên rồi, nói chung cách đấy chỉ là lý thuyết, không dùng được vì có biết chính xác y(x) đâu mà đạo hàm :smiley:. Cách đánh giá là chạy chương trình với bước nhảy nhỏ gấp đôi, ba gì đó, sau đó tính độ sai lệch của các cái yk là nó sẽ ra sai số.
```python
# Chạy thêm một lần nữa với số lần nhảy lớn gấp 3 (số bước nhảy nhỏ gấp 3)
n = 3
[xk2, yk2] = schemes.implicit(f, x0, y0, x, stepnum*n, rk.irk3, rk.erk3)

# Chạy hàm tính sai số
[x_e, err] = error_eval([xk, xk2], [yk, yk2])
rprint.result(x_e, err) # in ra sai số
```

Hàm error_eval sẽ tự tính xem ông `x` nào có mặt ở cả `xk` và `xk2` và tính sai lệch của các ông `yk` tại `x` đó. Nếu thích thì tính nhiều ông `xk`, `yk` hơn cũng được (dù nhiều quá cũng chả làm gì, 4 là cùng :v):
```python 
xs = []
ys = []
for n in [1,2,4,8,16]:
  [xk, yk] = schemes.implicit(f, x0, y0, x, stepnum*n, rk.irk3, rk.erk3)
  xs.append(xk); ys.append(yk)

""" 
Cho mấy con hàng lười nghĩ: xs = [xk1, xk2, xk3, ...], 
với xk1, xk2, ... là kết quả mỗi lần chạy với số bước nhảy khác nhau, còn ys tương tự -_- 
Dăm 3 cái lặp for với lệnh append, ko học python thì nó cũng khác gì mã giả đâu chứ -_-
"""
[x_e, err] = error_eval(xs, ys)
rprint.result(x_e, err) # in ra sai số
```