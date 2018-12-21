## Cách nhập liệu cơ bản

*Cái này thành cmn cái hướng dẫn dùng python rồi* :snake: 

### Cách import các thư viện, module
Không import dùng bằng niềm tin và hy vọng

#### Thư viện, module có sẵn
Để import các thư viện có sẵn, đơn giản là dùng:
```python
import <tên thư viện> 
import <tên thư viện> as <tên biến>
```
sau đó có thể dùng các hàm trong thư viện theo cú pháp:
```python 
<tên thư viện>.<tên hàm>
```

Ví dụ như:
```python
import numpy as np
np.polyval([1, -1], 4)
```
#### Thư viện module có sẵn hay dùng
- numpy: xử lý các vấn đề đại số, số học (ma trận, vector, đa thức,...)
- sympy: xử lý các vấn đề symbolic
- matplotlib: vẽ đồ thị 

Hình như mấy cái gói trên có cả code làm sẵn để giải mấy cái này cơ, nhưng làm thế thì hơi giống `cheating` =))

#### Các module nguời dùng viết (là mấy cái euler, picard, v.v... đấy)
Giờ ***ví dụ*** (sau này có thể khi dọn dẹp code, cấu trúc thư mục nó thay đổi, copy code không chạy được tự chịu :smiley_cat: ) có cái cấu trúc thư mục như thế này nhé: 
```bash
.
├── main.py
├── misc
│   ├── error_eval.py
│   └── rprint.py
├── ode
│   ├── adams
│   │   ├── ab.py
│   │   ├── adams-b.py
│   │   ├── am.py
│   │   ├── helper.py
│   ├── euler.py
│   ├── rk.py
│   ├── schemes.py
│   └── trapezoidal.py
└── README.md
```

trong file `main.py` muốn import các phương pháp runge - kutta. Các phương pháp Runge - kutta nằm trong `/ode/rk.py` thì cú pháp import của nó sẽ là một trong những cái dưới đây (dùng cái nào cũng được):
```python
import ode.rk as rk
from ode import rk
```
cái `ode` với `rk` ở đây chính là tên thư mục với tên file đấy. Cách dùng module như nào thì nói sau.

Tương tự, với cái thằng `ab.py` kia nó nằm trong thư mục `adams` thì
```python
from ode.adams import ab
```

Vậy lúc chạy cần import những module nào? Yên tâm, thằng hướng dẫn sau khi dọn dẹp code sẽ phải viết cái bảng ghi ra module nào dùng cho cái gì :crying_cat_face:.

#### Khai báo đầu vào
Phần quan trọng nhất đây rồi. Mấy cái thứ mà là hằng số thì khai báo rất đơn giản thôi:
```python
<tên biến> = <giá trị>
```
Chú ý ở đây không có `int`, `float` như kiểu C đâu nhé, Python là ngôn ngữ `dynamic typing` (nó là cái gì thì Google, nói chung đọc không kĩ viết theo kiểu C thì lỗi đừng có hỏi -_-). Ví dụ:
```python 
x0 = 0; y0 = 1; x = 4    # ờ đúng rồi đấy, Python 3.x có dấu ";" và có thể viết nhiều lệnh 1 dòng
stepnum = 16
```
Giờ thì khai báo hàm `f`. Khi khai báo hàm `f` **bắt buộc phải là hàm 2 biến** nhé (lý thuyết nó cũng là hàm 2 biến, đòi hỏi gì nữa :man_shrugging:). Giờ có 2 cách khai báo:
```python
f = lambda x, y: <biểu-thức-của-x-và-y>
# hoặc
def f(x, y):
  # tính toán một cái biểu thức gì đó
  return <biểu thức vừa tính được>

# ví dụ
f = lambda x, y: x + y   # tương đương với cách khai báo ở dưới
def f(x,y):
  return x + y
```
Rồi, giờ đến cú pháp của các hàm sơ cấp. 
- Các hàm cộng trừ nhân chia, chia lấy dư giống hệt trong C: `+ - * / %`. 
- Hàm mũ/lấy căn: `a**b` (`a` mũ `b`) (Đừng có nghịch ngu lấy căn bậc chẵn số âm, nó ra số phức chứ k báo lỗi đâu, lúc đó chạy đuợc code nhưng nhỡ kết quả có sai thì cũng chịu :100: )
- Hàm lượng giác: `<tên thư viện>.sin(x)`, `<tên thư viện>.cos(x)`, `<tên thư viện>.tan(x)` (không có `cot`, chả việc gì phải có `cot`)
- Hàm lượng giác ngược: giống lượng giác, chỉ thêm `arc` ở trước tên hàm, ví dụ `np.arctan(x)`
- Hàm hypebolic: giống lượng giác, chỉ thêm `h` ở sau tên hàm, ví dụ `np.sinh(x)`
- Hàm e mũ: `<tên thư viện>.exp(x)`, ví dụ `np.exp(x)`
- Hàm loga: `<tên thư viện>.log(x)` là loga cơ số e, `<tên thư viện>.log10(x)` là cơ số 10

*Thằng nào kêu lằng nhằng thì cũng ngồi nhai đi, các ngôn ngữ nó đều na ná như này*

Hiện tại phương pháp Picard, lũy thừa chỉ giải được bài toán cấp 1. Những thằng pp số thì giải được bậc cao hơn nó sẽ xuất hiện cả đạo hàm bậc cao hơn, khai báo kiểu gì thì vào phần phương pháp số hướng dẫn chi tiết (link cuối bài). Thằng pp sai phân thì chưa có cả lý thuyết, nên ... :-1: 

***Phần này quan trọng này:*** Khi khai báo hàm `f` để dùng với picard, lũy thừa thì dùng `sympy`, nếu không thì dùng `numpy`.

Tại sao phải như thế (viết cho những ai chăm chỉ mày mò thì đọc, mấy thằng lười không đọc hiểu thì thôi bỏ qua cũng dược)? 
Tại các thư viện cung cấp các hàm có vẻ giống nhau nhưng thực chất xử lý rất khác nhau. Phần này nó liên quan đến việc dữ liệu cần xử lý là cái gì. Nếu dùng Picard hoặc lũy thừa thì việc nguyên hàm là tính tay, thế nên cần xử lý với các biến symbolic (được hỗ trợ bởi `sympy`). Nếu dùng Euler, thang, Adams, RK thì mấy thằng đó là phương pháp số, xử lý về số nhiều hơn (lãnh địa của `numpy`). Giống kiểu matlab nó có inline function với symbolic function ấy. 

Vì các phương pháp số được thiết kể để xử lý cả *các bài toán dạng vector, hệ* nên mới dùng `numpy`. Còn thằng Picard, lũy thừa thì nó dùng symbolic đương nhiên phải có `sympy` rồi. Tuy tất cả các hàm phía trên của cả `sympy` và `numpy` đều có thể xử lý được số bình thường, nếu gọi `f` được khai báo bằng `sympy` với tham số là một vector của `numpy` thì nó sẽ lỗi lòi tòi phòi. Điều tương tự xảy ra nếu nhét biến Symbolic của `sympy` và một hàm khai báo từ `numpy`. Trên mạng chắc cũng có hướng dẫn để ghép nối 2 thằng này thôi, nhưng mà đến hơn nửa kì mới ngồi học python nên chưa kịp mò :disappointed: .



