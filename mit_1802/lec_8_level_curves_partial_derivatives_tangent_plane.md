# Lec 8: Level Curves, Partial Derivatives, Tangent Plane

📊 **Progress:** `20` Notes | `22` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**22 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Functions of two variables and their graphs** · Hàm hai biến và đồ thị |
| 1 | [Graphs of f(x, y) — definition of functions of several variables](#node-fulo81a)<br><sub>Đồ thị của f(x, y) — định nghĩa hàm nhiều biến</sub> |
| 2 | [Graphs of f(x, y) — visualizing via surface z = f(x, y)](#node-vkb0x2y)<br><sub>Đồ thị của f(x, y) — trực quan hóa qua mặt z = f(x, y)</sub> |
| 3 | [Graphs of f(x, y) — example of a plane f(x, y) = -y](#node-nef2pf4)<br><sub>Đồ thị của f(x, y) — ví dụ mặt phẳng f(x, y) = -y</sub> |
| 4 | [Graphs of f(x, y) — example paraboloid via plane slices](#node-i85vok8)<br><sub>Đồ thị của f(x, y) — ví dụ paraboloid qua các mặt cắt phẳng</sub> |
| 5 | [Graphs of f(x, y) — computer visualization of paraboloid](#node-9givj1t)<br><sub>Đồ thị của f(x, y) — hình ảnh đồ thị paraboloid bằng máy tính</sub> |
| 6 | [Graphs of f(x, y) — example saddle surface f(x, y) = y² - x²](#node-ia7mhk4)<br><sub>Đồ thị của f(x, y) — ví dụ mặt yên ngựa f(x, y) = y² - x²</sub> |
| | **Level curves and contour plots** · Đường mức và giản đồ mức |
| 7 | [Level curves — motivation and concept of contour plots](#node-db1i5bh)<br><sub>Đường mức — động lực và khái niệm giản đồ mức</sub> |
| 8 | [Level curves — definition of level curves and contour plots](#node-si4p8xi)<br><sub>Đường mức — định nghĩa đường mức và giản đồ mức</sub> |
| 9 | [Level curves — interpreting constant height along contours](#node-bz60572)<br><sub>Đường mức — ý nghĩa độ cao không đổi dọc đường mức</sub> |
| 10 | [Level curves — example of linear contour lines](#node-e86b0xh)<br><sub>Đường mức — ví dụ các đường mức tuyến tính</sub> |
| 11 | [Level curves — example circular contours and slope spacing](#node-nf7pd9y)<br><sub>Đường mức — ví dụ đường mức tròn và khoảng cách thể hiện độ dốc</sub> |
| 12 | [Level curves — example saddle contours z = y² - x²](#node-oi765ux)<br><sub>Đường mức — ví dụ đường mức điểm yên ngựa z = y² - x²</sub> |
| 13 | [Level curves — visualization of saddle contour plot](#node-61kkau7)<br><sub>Đường mức — trực quan hóa giản đồ mức yên ngựa</sub> |
| 14 | [Level curves — observing rate of change from contours](#node-mhnlqd5)<br><sub>Đường mức — quan sát tốc độ biến thiên từ giản đồ mức</sub> |
| | **Review: single-variable derivative and approximation** · Ôn tập: đạo hàm và xấp xỉ tuyến tính một biến |
| 15 | [1-variable review — definition of single-variable derivative](#node-cn7o150)<br><sub>Ôn tập hàm 1 biến — định nghĩa đạo hàm của hàm một biến</sub> |
| 16 | [1-variable review — geometric meaning as tangent slope](#node-15cjn15)<br><sub>Ôn tập hàm 1 biến — ý nghĩa hình học là hệ số góc tiếp tuyến</sub> |
| 17 | [1-variable review — linear and quadratic approximations](#node-dz1q20f)<br><sub>Ôn tập hàm 1 biến — xấp xỉ tuyến tính và xấp xỉ bậc hai</sub> |
| | **Partial derivatives** · Đạo hàm riêng |
| 18 | [Partial derivatives — definition of partial derivatives w.r.t x and y](#node-d8c0m60)<br><sub>Đạo hàm riêng — định nghĩa đạo hàm riêng theo x và y</sub> |
| 19 | [Partial derivatives — geometric meaning via slice and tangent slope](#node-5m4iab1)<br><sub>Đạo hàm riêng — ý nghĩa hình học qua mặt cắt và tiếp tuyến</sub> |
| 20 | [Partial derivatives — geometric visualization on the surface](#node-kc47x9e)<br><sub>Đạo hàm riêng — trực quan hóa hình học trên mặt cong</sub> |
| 21 | [Partial derivatives — computation method and notation f_x](#node-3xpbro9)<br><sub>Đạo hàm riêng — phương pháp tính toán và ký hiệu f_x</sub> |
| 22 | [Partial derivatives — example of computing partial derivatives](#node-hld0sy6)<br><sub>Đạo hàm riêng — ví dụ tính các đạo hàm riêng</sub> |

---

<a id="node-21skkg2"></a>

<br>

<a id="node-fulo81a"></a>

## Graphs of f(x, y) — definition of functions of several variables
<sub>Đồ thị của f(x, y) — định nghĩa hàm nhiều biến</sub>

<p align="center"><kbd><img src="assets/4ojk1h8yc35.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là nói về function có **hơn một variable**, ví dụ với **2
> variables** **f(x, y)** với một số ví dụ như **f=x²+y²,** hoặc function
> dựa vào x,y để tra cứu một thông tin nào đó.
>
>
>
> Để đơn giản ta sẽ **tập trung chủ yếu vào function có 2 hoặc 3
> variable**

<br>

<a id="node-vkb0x2y"></a>

### Graphs of f(x, y) — visualizing via surface z = f(x, y)
<sub>Đồ thị của f(x, y) — trực quan hóa qua mặt z = f(x, y)</sub>

<p align="center"><kbd><img src="assets/ks4bsy2jwt.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là để visualize function f(x,y), thì ta sẽ có một plane tạo bởi
> các điểm <x, y, z=f(x,y)>

<br>

<a id="node-nef2pf4"></a>

#### Graphs of f(x, y) — example of a plane f(x, y) = -y
<sub>Đồ thị của f(x, y) — ví dụ mặt phẳng f(x, y) = -y</sub>

<p align="center"><kbd><img src="assets/n30io79rtxt.png" width="80%"></kbd></p>

> [!NOTE]
> ví dụ của f(x, y) = -y

<br>

<a id="node-i85vok8"></a>

##### Graphs of f(x, y) — example paraboloid via plane slices
<sub>Đồ thị của f(x, y) — ví dụ paraboloid qua các mặt cắt phẳng</sub>

<p align="center"><kbd><img src="assets/xgd0h65sup.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ khác với function f = 1 - x² - y². Đại khái là ta có thể làm từng
> bước để **dần hiểu dạng đồ thị của f** như thế nào. Bằng cách đầu tiên
> là xét trong **yz-plane**, tức x = 0. Khi đó f = 1 - y², như vậy giao của
> đồ thị hàm f với yz plane là parabola.
>
>
>
> Tương tự xét trong **xz plane** thì nó là parabola **f = 1 - x².**
>
>
>
> Và xét trong xy plane, tức z = 0 thì ta có **x²+y² = 1**, đây là phương
> trình **đường tròn unit.**

<br>

<a id="node-9givj1t"></a>

###### Graphs of f(x, y) — computer visualization of paraboloid
<sub>Đồ thị của f(x, y) — hình ảnh đồ thị paraboloid bằng máy tính</sub>

<p align="center"><kbd><img src="assets/v8nt6gbyo2.png" width="80%"></kbd></p>

> [!NOTE]
> hình ảnh bởi máy tính

<br>

<a id="node-ia7mhk4"></a>

###### Graphs of f(x, y) — example saddle surface f(x, y) = y² - x²
<sub>Đồ thị của f(x, y) — ví dụ mặt yên ngựa f(x, y) = y² - x²</sub>

<p align="center"><kbd><img src="assets/etbp9bdrz0o.png" width="80%"></kbd></p>

> [!NOTE]
> Còn đây là đồ thị của f = y² - x². có hình yên ngựa (saddle point), thì
> để ý rằng **xét trong plane yz** thì nó là **parabola ngửa lên**. Ngược lại
> trong **plane xz** thì nó là **parabola úp xuống**

<br>

<a id="node-db1i5bh"></a>

###### Level curves — motivation and concept of contour plots
<sub>Đường mức — động lực và khái niệm giản đồ mức</sub>

<p align="center"><kbd><img src="assets/yrhdkpd6smk.png" width="80%"></kbd></p>

> [!NOTE]
> Đây là gs nói qua **cách khác để visualize function** đó là **Contour**
> plot mà mình đã g**ặp nhiều lần trong ML class**.
>
>
>
> Nói chung là dễ hiểu khi các đường contour sẽ cho biết **giá trị của
> hàm f của mọi điểm trên đường** đó. Và nhờ vậy khi cần **xác định
> giá trị hàm f tại đâu đó**, ta có thể nhanh chóng biết được ví dụ điểm
> nào đó nằm giữa hai đường contour 1,2 thì sẽ có giá trị đâu đó ở giữa
> 1,2

<br>

<a id="node-si4p8xi"></a>

###### Level curves — definition of level curves and contour plots
<sub>Đường mức — định nghĩa đường mức và giản đồ mức</sub>

<p align="center"><kbd><img src="assets/8rukmnl763.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ta **định nghĩa chính thức của contour plot** là nó **show
> mọi điểm mà f(x, y) = fixed constant** nào đó, thường được chọn là
> tại các **regular intervals** ví dụ như 1,2,3 như ở đây.
>
>
>
> Và có thể **coi như ta cắt đồ thị hàm f bởi các plane nằm ngang**. Thì
> những đường cắt đó gọi là **LEVEL CURVE OF F**
>
>
>
> Và thể hiện hết các đường cắt đó thì ta có contour plot.

<br>

<a id="node-bz60572"></a>

###### Level curves — interpreting constant height along contours
<sub>Đường mức — ý nghĩa độ cao không đổi dọc đường mức</sub>

<p align="center"><kbd><img src="assets/wnlntrcate9.png" width="80%"></kbd></p>

> [!NOTE]
> Một **ví dụ về contour plot**. Khi ta di
> chuyển theo một đường contuour
> thì độ cao ko đổi

<br>

<a id="node-e86b0xh"></a>

###### Level curves — example of linear contour lines
<sub>Đường mức — ví dụ các đường mức tuyến tính</sub>

<p align="center"><kbd><img src="assets/f0lvarwowo.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ vẽ contour plot của function này. lần lượt cho f = 0,1,
> 2,-1,-2 thì ta có các line tạo nên contour plot

<br>

<a id="node-nf7pd9y"></a>

###### Level curves — example circular contours and slope spacing
<sub>Đường mức — ví dụ đường mức tròn và khoảng cách thể hiện độ dốc</sub>

<p align="center"><kbd><img src="assets/prdjx6sq01.png" width="80%"></kbd></p>

> [!NOTE]
> Tương tự là contour plot của function này. Cũng bằng cách **lần lượt
> cho f bằng các giá trị với regular interval** như 0,1,2,3 ta có các
> contour là các **phương trình đường tròn** với **bán kính khác
> nhau**.
>
>
>
> Thế thì đại ý cần chú ý là **các contour ngày càng sát nhau** khi ra xa
> thể hiện **độ dốc ngày càng lớn** (vì ta sẽ chỉ phải **đi ngày càng
> ngắn hơn** để  **tăng thêm một đơn vị của f**)
>
>
>
> Thì hình dạng 3D của nó là hình khi nãy

<br>

<a id="node-oi765ux"></a>

###### Level curves — example saddle contours z = y² - x²
<sub>Đường mức — ví dụ đường mức điểm yên ngựa z = y² - x²</sub>

<p align="center"><kbd><img src="assets/oqy8a4gddrq.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho xem contour plot của saddle point z = y² - x²

<br>

<a id="node-61kkau7"></a>

###### Level curves — visualization of saddle contour plot
<sub>Đường mức — trực quan hóa giản đồ mức yên ngựa</sub>

<p align="center"><kbd><img src="assets/tho0vx64vn.png" width="80%"></kbd></p>

<br>

<a id="node-mhnlqd5"></a>

###### Level curves — observing rate of change from contours
<sub>Đường mức — quan sát tốc độ biến thiên từ giản đồ mức</sub>

<p align="center"><kbd><img src="assets/f3ov4ub6vu.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là contour plot có thể cho ta câu trả lời rằng **khi x, y tăng
> lên hay giảm** (xét cái này thì giữ cái kia fix) thì function sẽ tăng
> hay giảm

<br>

<a id="node-cn7o150"></a>

###### 1-variable review — definition of single-variable derivative
<sub>Ôn tập hàm 1 biến — định nghĩa đạo hàm của hàm một biến</sub>

<p align="center"><kbd><img src="assets/jmkteooouq.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì để biết **khi tăng hay giảm x, y** thì **function tăng hay
> giảm nhanh hay chậm như thế nào** (tức là độ dốc của hàm số) thì
> ta sẽ **cần derivative**
>
>
>
> gs review lại với hàm đơn biến thì **derivative** được định nghĩa là:
>
>
>
> **limit của [f(x+Δx) - f(x)] /Δx khi Δx → 0**

<br>

<a id="node-15cjn15"></a>

###### 1-variable review — geometric meaning as tangent slope
<sub>Ôn tập hàm 1 biến — ý nghĩa hình học là hệ số góc tiếp tuyến</sub>

<p align="center"><kbd><img src="assets/0cke218s8qo.png" width="80%"></kbd></p>

> [!NOTE]
> Về mặt **hình học** thì derivative của function là function mang
> giá trị là **độ dốc của tiếp tuyến** (**tangent** line) của hàm số, nên
> **f'(x)** là giá trị của **độ dốc của tiếp tuyến tại x**
>
>
>
> **Không phải function nào cũng có derivative** tại **mọi điểm** nhưng
> trong class này ta sẽ k**hông care vấn đề differentiability**

<br>

<a id="node-dz1q20f"></a>

###### 1-variable review — linear and quadratic approximations
<sub>Ôn tập hàm 1 biến — xấp xỉ tuyến tính và xấp xỉ bậc hai</sub>

<p align="center"><kbd><img src="assets/8p6rxvek6oa.png" width="80%"></kbd></p>

> [!NOTE]
> Ta có function ước lượng **xấp xỉ hàm số f**: f(x) ≈ f(x0) + f'(x0)(x-x0) 
> và gs cho biết nếu ta có thêm các higher order term nữa thì 
> đó chính là Taylor series
>
>
>
> Sau khi học bài 9 của 1801, ta đã có thể hiểu đây chính là **LINEAR**
> **APPROXIMATION**: f(x) ≈ f(x0) + f'(x0)(x-x0), xuất phát từ lập luận
> khi limit Δx → 0 của Δf / Δx = f'(x)
>
>
>
> Thì ta có thể cho rằng khi Δx ≈ 0, tức x-x0≈0, hay x≈x0
> thì Δf / Δx ≈ f'(x0) từ đó f(x)-f(x0)≈f'(x0)(x-x0)
> ⇔ **f(x) ≈ f(x0) + f'(x0)(x-x0)**
>
>
>
> Còn nếu có thể quadratic term f''(x0)(x-x0)²/2 thì ta sẽ có 
> **QUADRATIC** **APPROXIMATION**: 
>
>
>
> f(x) ≈ f(x0) + f'(x0)(x-x0) + f''(x0)(x-x0)²/2

<br>

<a id="node-d8c0m60"></a>

###### Partial derivatives — definition of partial derivatives w.r.t x and y
<sub>Đạo hàm riêng — định nghĩa đạo hàm riêng theo x và y</sub>

<p align="center"><kbd><img src="assets/2qwcghh2teq.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là gs nói về khái niệm và kí hiệu của **partial derivative.** Đối
> với **function đa biến** thì nó **không có derivative thông thường** mà
> **chỉ có partial derivative với mỗi biến**.
>
>
>
> mang cái tên **partial**: từng phần / một phần là **bởi nó chỉ đối với một
> biến nào đó,** chứ **không phải toàn bộ**.
>
>
>
> Và định nghĩa của nó là ví dụ **partial derivative của f w.r.t x** tại **(x0, y0)**
> là **limit của  [f(x0+Δx, y0) - f(x0, y0)] / Δx**. Trong đó ta sẽ **treat
> y như constant**
>
>
>
> Tương tự với partial derivative của f w.r.t y
>
>
>
> **Nếu hai function này tồn tại thì f gọi là differentiable**
>
>
>
> Tuy nhiên gs nói **ta sẽ không tính bằng định nghĩa**, mà ta sẽ tính bằng
> các **phương pháp tính đạo hàm** mà ta đã biét

<br>

<a id="node-5m4iab1"></a>

###### Partial derivatives — geometric meaning via slice and tangent slope
<sub>Đạo hàm riêng — ý nghĩa hình học qua mặt cắt và tiếp tuyến</sub>

<p align="center"><kbd><img src="assets/c8zcoagfkne.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là **về mặt hình học**, ý nghĩa của partial derivative của f w.r.t x
> là:
>
>
>
> Ta sẽ **giữ y constant**, khi đó giống như ta **dùng plane y = constant** để
> **cắt** đồ thị của f(x) tại **một đường intersection màu vàng**.
>
>
>
> Và **partial derivative của f w.r.t x** chính là **FUNCTION THỂ HIỆN GIÁ
> TRỊ CỦA ĐỘ DỐC TIẾP TUYẾN CỦA ĐƯỜNG MÀU VÀNG NÀY**

<br>

<a id="node-kc47x9e"></a>

###### Partial derivatives — geometric visualization on the surface
<sub>Đạo hàm riêng — trực quan hóa hình học trên mặt cong</sub>

<p align="center"><kbd><img src="assets/qcqua1i9v1i.png" width="80%"></kbd></p>

<br>

<a id="node-3xpbro9"></a>

###### Partial derivatives — computation method and notation f_x
<sub>Đạo hàm riêng — phương pháp tính toán và ký hiệu f_x</sub>

<p align="center"><kbd><img src="assets/esl77gz4734.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy **để tính partial derivative**, ví dụ của partial f / partial x, ta sẽ
> **coi y như constant** và **x là variable** và **tính derivative của f đối với
> x như với hàm 1 biến**
>
>
>
> Ở đây gs nói thêm **partial derivative** của f đối với x có thể được kí hiệu 
> là **f_x**

<br>

<a id="node-hld0sy6"></a>

###### Partial derivatives — example of computing partial derivatives
<sub>Đạo hàm riêng — ví dụ tính các đạo hàm riêng</sub>

<p align="center"><kbd><img src="assets/rrck8zwyr1.png" width="80%"></kbd></p>

> [!NOTE]
> Một ví dụ

<br>

