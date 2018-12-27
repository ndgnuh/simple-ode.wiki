## Cách để xuất dữ liệu vừa tính toán ra màn hình

### "Lằng nhằng, tại sao không cho chương trình vừa tính vừa in?"
1. Để dùng lại code, chẳng có lý do gì đi nhét code in kết quả vào trong hàm tính toán cả, đã thế cái đống đấy nó cũng dài chứ không ngắn
2. Để tiện debug.
3. Mỗi hàm chỉ thực hiện một chức năng.

### In ra kết quả với phương pháp số
In ra rất dễ, đầu tiên import cái module để in kết quả:
```python
from misc import rprint
```
Sau đó gán kết quả tính được vào 2 biến:
```python
[x, y] = adams.moulton(f, 0, 0, 1, 20, 4)
# Phương pháp hiện hay ẩn, 1 bước hay đa bước cũng làm như này
```

Rồi gọi hàm in kết quả:
```python 
rprint.result(x,y, <làm tròn = 6>)
# cái làm tròn không bắt buộc, mặc định là 6
```

Nó sẽ ra một đống như này:
```
xk      yk
------------------------
0.0    0.0
0.05   0.028571440707
...    ...
0.95   0.066666624829
1.0    0.066666647153
------------------------
```

Thế thôi :)
### Phương pháp giải tích và bài toàn biên thì chưa xong... :sob:

