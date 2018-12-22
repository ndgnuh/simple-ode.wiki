## Cách giải bằng phương pháp số (Euler, hình thang, RK, Adams,...)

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