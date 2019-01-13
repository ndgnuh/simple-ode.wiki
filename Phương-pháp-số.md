## Cách giải bằng phương pháp số (Euler, hình thang, RK, Adams,...)

### Lưu ý:
Có 2 loại phương pháp ẩn, 1 là dự báo hiệu chỉnh, 1 là dùng Newton Raphson (tiếp tuyến). Bài toán mà yêu cầu hệ thì Newton Raphson giãy chết (không có ai làm Newton hệ, mà bm thì hết thời gian rồi :smiley: ). Còn nếu bài toán có stiff thì dự báo hiệu chỉnh giãy chết.

### Khai báo đầu vào
Khai báo đầu vào bằng `numpy` nhé, cú pháp khai báo kiểu gì xem lại bài trước. Bài này chỉ nói về cách khai báo cho bài toán bậc cao và cách goi hàm, in kết quả thôi. 

#### Khai báo cho bài toán bậc 1 (hàm số, phương trình vi phân cấp 1)
Thằng này không có vấn đề gì rồi.
```python
f = lambda x,y: <biểu thức>
x0 = <giá trị x0>
y0 = <giá trị y0>
x = <cần tính tại x bao nhiêu thì ghi>
stepnum = <số bước nhảy>
```

Ví dụ y' = 1 - y với y(0) = 0, tìm y(2) và dùng 8 bước nhảy (mỗi bước nhảy sẽ là (x-x0)/số bước nhảy)
```python
f = lambda x,y: 1 - y
x0 = 0; y0 = 0
x = 2; stepnum = 8
```

#### Khai báo với bài toán ptvp cấp cao, hệ, hàm vector
Chắc là trong bài thi sẽ có ptvp cấp 2 hay gì đó, nhưng ở dạng nào trong mấy cái dạng trên thì cứ đưa hết nó về dạng vector là xử được, đưa kiểu gì thì đọc trong báo cáo hoặc xem sách giải tích 3. Khai báo hàm f thì sẽ khai báo ở dạng vector:
```python
f = lambda x,y: np.asarray([thành phần 1, thành phần 2, thành phần 3])
```

Vì là dạng vector nên thằng `y` cũng sẽ có dạng dạng kiểu như kia, quy ước `y[0]` là thành phần thứ 1, `y[1]` là thành phần thứ 2, ..., `y[i]` là thành phần thứ i+1 (vì chỉ số nó bắt đầu từ 0 :man_shrugging:)

Ví dụ với hệ <img src="https://latex.codecogs.com/gif.latex?\left\{\begin{array}{rcl}&space;y'_1&space;&=&&space;y_2\\&space;y'_2&space;&=&&space;-y_2-y_1\end{array}&space;\right." title="\left\{\begin{array}{rcl} y'_1 &=& y_2\\ y'_2 &=& -y_2-y_1\end{array} \right." /> và các giá trị ban đầu là <img src="https://latex.codecogs.com/gif.latex?\left\{\begin{array}{rcl}&space;y_1(0)&space;&=&&space;1\\&space;y_2(0)&space;&=&&space;2\end{array}&space;\right." title="\left\{\begin{array}{rcl} y_1(0) &=& 1\\ y_2(0) &=& 2\end{array} \right." />. Khai báo như sau:

```python
f = lambda x,y: np.asarray([    y[1]     ,   -y[1]-y[0]    ]) # Viết cách ra cho dễ nhìn rồi đấy
x0 = 0
y0 = np.asarray([1, 2])
x = 3
stepnum = 12
```
Ok thế là xong khai báo nhé. Giờ sang phần chạy.

### Chạy chương trình.

#### Đối với phương pháp 1 bước.

Các phương pháp 1 bước có 2 loại là ẩn và hiện, cả 2 loại đều dược cài đặt trong `ode/schemes.py`, import là dùng được
```python
from ode import schemes
```

Cú pháp sử dụng
```python
# phương pháp hiện
[x, y] = schemes.explicit(f, x0, y0, x, stepnum, <phương pháp hiện muốn dùng>)
# phương pháp ẩn (dự đoán hiệu chỉnh)
[x, y] = schemes.implicit(f, x0, y0, x, stepnum, <phương pháp ẩn>, <phương pháp dự đoán>, <số lần hiệu chỉnh>)
# mặc định là 50 lần hiệu chỉnh và dùng RK4 hiện để dự đoán.
```

Mấy cái phương pháp là gì? Nó chính là các cái hàm ở trong mỗi file thuộc thư mục `ode` ấy. Ví dụ RK4 hiện nằm trong file `ode/rk.py`. Muốn dùng đương nhiên phải import.

```python
from ode import rk, schemes
# khai báo đầu vào 
# dùng pp hiện (RK4)
[x,y] = schemes.explicit(f, x0, y0, x, stepnum, rk.erk4)
# dùng pp ẩn (RK3 ân/Simpson), ở đây 2 cái tham số cuối có mặc định nên không cần phải đưa vào cũng được.
[x,y] = schemes.implicit(f, x0, y0, x, stepnum, rk.irk3)
```

#### Các phương pháp 1 bước và nơi tìm ra chúng
Hiện tại thì có 

| Tên file       	| Tên khai báo 	| Tên phương pháp           	|
| ---	| ---	| ---	|
| euler.py       	| ex_euler     	| Euler hiện, AB1, RK1 hiện 	|
| euler.py       	| im_euler     	| Euler ẩn, AM1, RK1 ẩn     	|
| trapezoidal.py 	| trapezoidal  	| Hình thang, AM2, RK2 ẩn   	|
| rk.py          	| erk3         	| RK hiện 3                 	|
| rk.py          	| erk4         	| RK hịện 4                 	|
| rk.py          	| irk3         	| RK ẩn 3                   	|

Có thể sẽ update sau. 

**Note**: Khi chạy pp ẩn với dự báo hiệu chỉnh thì nên dùng pp hiện có tốc độ hội tụ tương ứng.

### Phương pháp đơn bước ẩn với Newton
Cú pháp như này:
```python 
[x1, y1] = schemes.implicit_newton(f, x0, y0, x, stepnum, <phương pháp dùng cho newton>)
```

Các phương pháp đơn bước ẩn với newton và nơi tìm ra chúng


| Tên file       	| Tên khai báo 	| Tên phương pháp           	|
| ---	| ---	| ---	|
| euler.py       	| im_euler_sub  | Euler ẩn, AM1, RK1 ẩn     	|
| trapezoidal.py 	| trapezoidal_sub | Hình thang, AM2, RK2 ẩn   	|
| rk.py          	| irk3_sub         	| RK ẩn 3               |

#### Phương pháp đa bước

Dùng phương pháp đa bước, trước hết vẫn phải import
```python
from ode import adams
```

Sau đó nếu muốn dùng cái nào thì gọi ra thôi :)
```python
# khai báo hàm f, x0, y0, x, stepnum, s
# s ở đây là cấp của AM/AB, dùng ab4 thì nhập s = 4
[x, y] = adams.moulton(f, x0, y0, x, stepnum, s)
[x, y] = adams.bashforth(f, x0, y0, x, stepnum, s)
# in ra kết quả với 
rprint.result(x,y,12)
```

Nếu muốn dùng Adams moulton với bài toán stiff thì dùng Newton:
```python 
[x, y] = adams.moulton_newton(f, x0, y0, x, stepnum, s)
```

#### in ra công thức của phương pháp đa bước
Import các thứ, rồi gọi hàm.
```python
adams.get_formula(s, type)
```
`s` ở đây là số bậc của Adams, ví dụ s = 4 thi nó sẽ tạo AB4, AM4. `type` là loại công thức cần lấy, dùng `type='am'` để lấy công thức AM, `'ab'` để lấy công thức AB. Trong khi lấy công thức chương trình sẽ in ra một đoạn latex, copy đoạn đấy, mở file `adams.html` bằng trình duyệt, copy công thức latex đó vào để được công thức toán đẹp lung linh :v 