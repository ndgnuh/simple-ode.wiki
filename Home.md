# Wiki của simple-ode

## Yêu cầu:
- Python 3.x
- numpy
- sympy 
- scipy
- matplotlib (Để vẽ đồ thị)

Cài bằng cách chạy cái này trong cmd:
```
pip install --user tên-thư-viện
```
## Cách sử dụng cơ bản
Cài đặt:
1. Cài đặt 3 cái yêu câù ở trên, hướng dẫn thì có ở [đây](https://drive.google.com/drive/folders/1ILWp06P31Y080r89bjJgHtHp60oGN50N) rồi.
2. ***Tải nguyên cả cái repo code*** về, link tải ở [đây](https://github.com/ndgnuh99/simple-ode) , đừng có thanh niên nào ***copy lẻ 1 - 2 file trong này (:hankey:)*** rồi chạy nhé. Tải kiểu gì xem ảnh ở duới
![Hướng dẫn tải](https://i.imgur.com/LgWIi2q.png)

Cách chạy: 
- chỉnh sửa đầu vào và chạy file `main.py` thôi, ***đừng có sửa vào những thứ khác :)***
- Lúc chạy thì tốt nhất chạy bằng cmd ấy. Cái Python console hay bị lỗi import.

Đầu vào bao gồm:
- hàm `f`
- mốc ban đầu `x0`, giá trị ban đầu `y0`
- điểm cần tính `x`
- số bước nhảy `stepnum`

Đầu vào chỉ có điều kịện là `f` liên tục Lipschitz với `y`, điều kiện này có thể kiểm tra bằng tiêu chuẩn là <a href="https://www.codecogs.com/eqnedit.php?latex=f'_y(x,y)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?f'_y(x,y)" title="f'_y(x,y)" /></a> bị chặn. Vì đụng đến tính liên tục nên máy không xử được, tính tay nhé :+1: 

Nhập dữ liệu và chạy kiểu gì: (nó là link đấy, ấn vào)
- [Nhập dữ liệu](https://github.com/ndgnuh99/simple-ode/wiki/Nh%E1%BA%ADp-d%E1%BB%AF-li%E1%BB%87u)
- [Giải bằng phương pháp giải tích (Picard, lũy thừa)](https://github.com/ndgnuh99/simple-ode/wiki/Nh%E1%BA%ADp-d%E1%BB%AF-li%E1%BB%87u)
- [Giải bằng phương pháp số (Euler, RK, Adams, ...)](https://github.com/ndgnuh99/simple-ode/wiki/Ph%C6%B0%C6%A1ng-ph%C3%A1p-s%E1%BB%91)