# Lec 16: Double Integrals

📊 **Progress:** `35` Notes | `37` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**35 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 35 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Definition and geometric interpretation of double integrals** · Định nghĩa và ý nghĩa hình học của tích phân kép |
| 1 | [Double integral definition — review of single-variable definite integrals](#node-gy7xpx2)<br><sub>Định nghĩa tích phân kép — ôn lại tích phân xác định đơn biến</sub> |
| 2 | [Double integral definition — geometric meaning as volume under a surface](#node-g5aydk6)<br><sub>Định nghĩa tích phân kép — Ý nghĩa hình học là thể tích dưới mặt cong</sub> |
| 3 | [Double integral definition — approximating volume with rectangular prisms](#node-9j9kyim)<br><sub>Định nghĩa tích phân kép — xấp xỉ thể tích bằng các hình hộp chữ nhật</sub> |
| 4 | [Double integral definition — formal definition as a limit of Riemann sums](#node-yuowf00)<br><sub>Định nghĩa tích phân kép — định nghĩa chính thức qua giới hạn tổng Riemann</sub> |
| | **Iterated integrals and the slicing method** · Tích phân lặp và phương pháp cắt lát |
| 5 | [Iterated integrals — reducing a double integral to two single integrals](#node-pvqq2db)<br><sub>Tích phân lặp — đưa tích phân kép về hai tích phân đơn</sub> |
| 6 | [Iterated integrals — slicing cross-sections parallel to the yz-plane](#node-rdcw9zz)<br><sub>Tích phân lặp — cắt lát các mặt cắt song song mặt phẳng yz</sub> |
| 7 | [Iterated integrals — expressing total volume as the integral of S(x)](#node-gnm5odt)<br><sub>Tích phân lặp — biểu diễn thể tích toàn phần qua tích phân của S(x)</sub> |
| 8 | [Iterated integrals — setting the outer bounds from x_min to x_max](#node-ykfz6c7)<br><sub>Tích phân lặp — xác định cận ngoài từ x_min đến x_max</sub> |
| 9 | [Iterated integrals — inner integral bounds depending on x](#node-ia73lr3)<br><sub>Tích phân lặp — cận của tích phân trong phụ thuộc vào x</sub> |
| 10 | [Iterated integrals — visualizing how y-limits vary with x](#node-v0p1nh0)<br><sub>Tích phân lặp — trực quan hóa giới hạn của y thay đổi theo x</sub> |
| 11 | [Iterated integrals — outer bounds must be constants, inner bounds functions](#node-uifm37h)<br><sub>Tích phân lặp — cận ngoài phải là hằng số, cận trong là hàm số</sub> |
| | **Example 1 — Volume under a paraboloid over a square** · Ví dụ 1 — Thể tích dưới paraboloid trên hình vuông |
| 12 | [Example 1 — introduction to the first example](#node-qw7xymb)<br><sub>Ví dụ 1 — giới thiệu ví dụ đầu tiên</sub> |
| 13 | [Example 1 — problem statement: volume under paraboloid on a square](#node-i6cmau7)<br><sub>Ví dụ 1 — đề bài: thể tích dưới paraboloid trên hình vuông</sub> |
| 14 | [Example 1 — setting up the iterated integral with constant bounds](#node-batbmxx)<br><sub>Ví dụ 1 — thiết lập tích phân lặp với các cận hằng số</sub> |
| 15 | [Example 1 — evaluating the inner integral with respect to y](#node-uajmhut)<br><sub>Ví dụ 1 — tính tích phân trong theo biến y</sub> |
| 16 | [Example 1 — evaluating the outer integral to find total volume](#node-bumffmg)<br><sub>Ví dụ 1 — tính tích phân ngoài để tìm thể tích toàn phần</sub> |
| 17 | [Example 1 — meaning of dA = dy dx and independence of order](#node-kkrr8gz)<br><sub>Ví dụ 1 — Ý nghĩa dA = dy dx và tính độc lập của thứ tự</sub> |
| | **Example 2 — Volume under a paraboloid over a circular region** · Ví dụ 2 — Thể tích dưới paraboloid trên miền tròn |
| 18 | [Example 2 — problem statement: volume over a quarter disk](#node-dkidtv8)<br><sub>Ví dụ 2 — đề bài: thể tích trên góc tư hình tròn</sub> |
| 19 | [Example 2 — determining the inner bounds for y in terms of x](#node-wurt3xz)<br><sub>Ví dụ 2 — xác định cận trong của y theo biến x</sub> |
| 20 | [Example 2 — geometric meaning of inner and outer limits](#node-ff8jjpi)<br><sub>Ví dụ 2 — Ý nghĩa hình học của cận trong và cận ngoài</sub> |
| 21 | [Example 2 — evaluating the inner integral with non-constant bounds](#node-ls630v4)<br><sub>Ví dụ 2 — tính tích phân trong với cận không là hằng số</sub> |
| 22 | [Example 2 — setting up the outer integral in terms of x](#node-gw2me0d)<br><sub>Ví dụ 2 — thiết lập tích phân ngoài theo biến x</sub> |
| 23 | [Example 2 — trigonometric substitution: setting x = sin θ](#node-w5bccmi)<br><sub>Ví dụ 2 — đổi biến lượng giác: đặt x = sin θ</sub> |
| 24 | [Example 2 — transforming the integral and changing bounds](#node-onsjjfl)<br><sub>Ví dụ 2 — chuyển đổi tích phân và đổi cận</sub> |
| 25 | [Example 2 — applying the half-angle formula for cos² θ](#node-2dr81o4)<br><sub>Ví dụ 2 — áp dụng công thức hạ bậc cho cos² θ</sub> |
| 26 | [Example 2 — expanding and evaluating the integral to π/8](#node-8li2ppn)<br><sub>Ví dụ 2 — khai triển và tính ra kết quả π/8</sub> |
| 27 | [Example 2 — motivation for polar coordinates in future lectures](#node-nv6plml)<br><sub>Ví dụ 2 — động lực chuyển sang tọa độ cực trong bài sau</sub> |
| | **Changing the order of integration** · Đổi thứ tự lấy tích phân |
| 28 | [Order of integration — concept of reversing the order of integration](#node-yenf4hg)<br><sub>Thứ tự tích phân — khái niệm hoán đổi thứ tự lấy tích phân</sub> |
| 29 | [Order of integration — an integral that cannot be solved in initial order](#node-t1cbyrk)<br><sub>Thứ tự tích phân — tích phân không thể tính theo thứ tự ban đầu</sub> |
| 30 | [Order of integration — sketching the integration region from existing bounds](#node-kneb6r3)<br><sub>Thứ tự tích phân — vẽ miền tích phân từ các cận đã cho</sub> |
| 31 | [Order of integration — finding new bounds by slicing horizontally](#node-26xrv04)<br><sub>Thứ tự tích phân — tìm cận mới bằng cách cắt lát theo phương ngang</sub> |
| 32 | [Order of integration — formulating the reversed iterated integral](#node-ryazklf)<br><sub>Thứ tự tích phân — thiết lập tích phân lặp sau khi đổi thứ tự</sub> |
| 33 | [Order of integration — evaluating the new inner integral with respect to x](#node-u9oizxn)<br><sub>Thứ tự tích phân — tính tích phân trong mới theo biến x</sub> |
| 34 | [Order of integration — finding the antiderivative for the outer integral](#node-62o4afw)<br><sub>Thứ tự tích phân — tìm nguyên hàm cho tích phân ngoài</sub> |
| 35 | [Order of integration — computing the final result e - 2](#node-aggf04u)<br><sub>Thứ tự tích phân — tính ra kết quả cuối cùng e - 2</sub> |

</details>

---

<a id="node-5vst46u"></a>

<br>

<a id="node-gy7xpx2"></a>

## Double integral definition — review of single-variable definite integrals
<sub>Định nghĩa tích phân kép — ôn lại tích phân xác định đơn biến</sub>

<p align="center"><kbd><img src="assets/sk1t0l73k7.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì từ bữa đến giờ là về **ĐẠO HÀM** (**DERIVATIVES**) bây giờ là về 
> **TÍCH PHÂN** (**INTEGRALS**)
>
>
>
> Thế thì gs ôn lại rằng nếu ta có **hàm f(x)** (function đơn biến) thì **tích phân
> từ a đến b** của **f(x)dx** có ý nghĩa là **DIỆN TÍCH** của **vùng bên dưới đồ
> thị hàm f trong khoảng từ a đến b**

<br>

<a id="node-g5aydk6"></a>

### Double integral definition — geometric meaning as volume under a surface
<sub>Định nghĩa tích phân kép — Ý nghĩa hình học là thể tích dưới mặt cong</sub>

<p align="center"><kbd><img src="assets/ktc021q7qai.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì nếu là **hàm 2 biến f(x,y)** thì ta có **double integral** mang ý nghĩa là
> **THỂ TÍCH (volume) của vùng bên dưới hàm f**
>
>
>
> Lấy ví dụ hàm **z = f(x,y)** thì cũng như ta cần tích diện tích của area bên 
> dưới hàm đơn biến f(x) trong đoạn [a, b] thì ở đây ta cần xác định một
> **VÙNG (AREA) R** để tính **TÍCH PHÂN KÉP (double integral)** trong vùng
> R này.
>
>
>
> Kí hiệu là **∫∫R f(x,y) × dA**
>
>
>
> Trong **dA** thì A đại diện cho **Area.**

<br>

<a id="node-9j9kyim"></a>

#### Double integral definition — approximating volume with rectangular prisms
<sub>Định nghĩa tích phân kép — xấp xỉ thể tích bằng các hình hộp chữ nhật</sub>

<p align="center"><kbd><img src="assets/sy7st8c1m2c.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì với **hàm đơn biến,** **∫ từ a đến b f(x)dx** mang ý nghĩa là
> ta sẽ 
>
>
>
> **chia vùng dưới hàm f(x)** thành **vô số các hình chữ nhật** bề rộng
> rất nhỏ **∆x** và **có chiều cao f(x)** để rồi **diện tích sẽ là tổng diện tích**
> tất cả các hình chữ nhật này. Và đúng hơn nữa là ta sẽ cho **∆x
> nhỏ vô cùng để thành dx**
>
>
>
> Thì đây cũng tương tự vậy, ta sẽ **chia thể tích thành vô số các hình
> hộp chữ nhật** có **đáy ∆A** và **chiều cao f(x,y)**
>
>
>
> Thì tổng của tất cả các thể tích của chúng với ∆A nhỏ → dA chính
> là ý nghĩa của tích phân kép mà ta đang nói đến

<br>

<a id="node-yuowf00"></a>

##### Double integral definition — formal definition as a limit of Riemann sums
<sub>Định nghĩa tích phân kép — định nghĩa chính thức qua giới hạn tổng Riemann</sub>

<p align="center"><kbd><img src="assets/w21blay8yn.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/c062bkgqtte.png" width="80%"></kbd></p>

> [!NOTE]
> Định nghĩa của double integrals: Ta sẽ **chia Area R thành các vùng nhỏ
> ∆A_i**, tại các coordinates (**x_i, y_i**)
>
>
>
> Khi đó ta sẽ **sum các thể tích của các hình hộp** có đáy ∆A_i và **chiều
> cao** **f(x_i, y_i)**
>
>
>
> Thế thì khi lấy **limit của sum này** khi cho ∆A_i → 0 thì ta sẽ có Double
> Integrals: ∫∫R f(x,y)dA

<br>

<a id="node-pvqq2db"></a>

###### Iterated integrals — reducing a double integral to two single integrals
<sub>Tích phân lặp — đưa tích phân kép về hai tích phân đơn</sub>

<p align="center"><kbd><img src="assets/1o5oqc28x1dh.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói **khi tính tích phân** ta sẽ **không làm theo kiểu chia ra thành
> các vùng nhỏ và sum**, và **lấy limit** như định nghĩa.
>
>
>
> Mà cũng như với **tích phân đơn biến**, ta sẽ dùng các **trick**, như
> **u-substitution**, itegration by part.... để tính
>
>
>
> Và cụ thể thì ta sẽ **đưa double integral thành tính 2 integral đơn**

<br>

<a id="node-rdcw9zz"></a>

###### Iterated integrals — slicing cross-sections parallel to the yz-plane
<sub>Tích phân lặp — cắt lát các mặt cắt song song mặt phẳng yz</sub>

<p align="center"><kbd><img src="assets/ukefg6qw6ym.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì để tính double integrals, như đã thật ra ta sẽ không chia R thành
> các ∆A và tính **limit ∆A → 0 của ∑ ∆A_i * f(x_i, y_i)**
>
>
>
> Mà thay vào đó ta sẽ **chuyển thành việc tính 2 cái integral đơn biến**
>
>
>
> Cụ thể là ta sẽ **cắt (slicing) đồ thị hàm f** bởi các **mặt phẳng song
> song** với **yz**.
>
>
>
> Tại mỗi slicing ở x = x0 như vậy thì ta sẽ **tính thể tích của một "miếng**"
> như hình là vùng gạch chéo **S(x0)**
>
>
>
> Miếng này có **độ dày δx** (hoặc với δx vô cùng nhỏ: dx)
>
>
>
> Và **diện tích S(x0) của nó có thể thấy chính là integral theo biến y của
> f(x0, y): ∫ f(x0, y)dy**
>
>
>
> Thế thì, t**hể tích của một miếng là S(x)*δx** thì **thể tích** cần tính sẽ là
> tổng thể tích của mọi miếng như vậy: 
>
>
>
> Tổng mọi S(x)*δx
>
>
>
> Và ta sẽ cho mỗi miếng có độ dày vô cùng nhỏ, từ đó thể tích cần tìm sẽ là
>
>
>
> **Limit δx → 0 của [Tổng mọi S(x)*δx]**
>
>
>
> Và đó chính là: **tích phân S(x) × dx**

<br>

<a id="node-gnm5odt"></a>

###### Iterated integrals — expressing total volume as the integral of S(x)
<sub>Tích phân lặp — biểu diễn thể tích toàn phần qua tích phân của S(x)</sub>

<p align="center"><kbd><img src="assets/ckvmsbrl6iv.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy ta gọi **S(x)** là **diện tích** của **"mặt cắt" bởi plane // yz**
>
>
>
> Thì t**hể tích** cần tìm (**∫∫ trên R f(x,y)dA) sẽ chính** là 
>
>
>
> **tích phân S(x)dx**

<br>

<a id="node-ykfz6c7"></a>

###### Iterated integrals — setting the outer bounds from x_min to x_max
<sub>Tích phân lặp — xác định cận ngoài từ x_min đến x_max</sub>

<p align="center"><kbd><img src="assets/c4s60nruhs.png" width="80%"></kbd></p>

> [!NOTE]
> Và trong tích phân này, limit của x
> sẽ từ **x_min** tới **x_max**

<br>

<a id="node-ia73lr3"></a>

###### Iterated integrals — inner integral bounds depending on x
<sub>Tích phân lặp — cận của tích phân trong phụ thuộc vào x</sub>

<p align="center"><kbd><img src="assets/481an1dabe.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, với một giá trị x từ **x_min** tới **x_max** đã xác định, thì ta có thể tính
> **S(x).** Như đã nói, nó là tích phân của f(x,y)dy với y từ đâu đến đâu
> **SẼ LÀ FUNCTION PHỤ THUỘC X**
>
>
>
> Bởi lẽ dễ thấy rằng **với x khác nhau**, **phạm vi của y sẽ khác nhau**
> hay nói cách khác y_min và y_max là function theo x: y_min(x), y_max(x)
>
>
>
> Từ đó S(x) sẽ là **tích phân từ y_min(x) : y_max(x) f(x,y)dy
>
>
>
> Để rồi ∫∫R f(x,y)dA sẽ bằng:
>
>
>
> tích phân x_min: xmax [ tích phân y_min(x): y_max(x) f(x,y)dy ] dx**
>
>
>
> Và đây được gọi là **ITERATED INTEGRAL** là bởi ta sẽ tích phân
> **lần lượt (iterated)** theo **y trước** sau đó tích phân theo **x sau**
>
> INTEGRATED INTEGRAL

<br>

<a id="node-v0p1nh0"></a>

###### Iterated integrals — visualizing how y-limits vary with x
<sub>Tích phân lặp — trực quan hóa giới hạn của y thay đổi theo x</sub>

<p align="center"><kbd><img src="assets/uqlbrzdwfnl.png" width="80%"></kbd></p>

> [!NOTE]
> Again, hình ảnh cho thấy limit của y (y_min, y_max) sẽ tùy
> thuộc theo giá trị cụ thể của x

<br>

<a id="node-uifm37h"></a>

###### Iterated integrals — outer bounds must be constants, inner bounds functions
<sub>Tích phân lặp — cận ngoài phải là hằng số, cận trong là hàm số</sub>

<p align="center"><kbd><img src="assets/8gx4x1q0b5i.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói **cái quan trọng nhất** cần chú ý là **bounds ở ngoài** (tức là cái
> range của tích phân ở ngoài) sẽ **PHẢI LÀ NUMBERS**: **x_min, x_max
> là numbers**
>
>
>
> Còn cái **bounds ở trong**, LÀ **FUNCTION PHỤ THUỘC VÀO X**:
> **y_min(x) y_max(x)**
>
>
>
> Trong **STAT110** ta cũng đã thấy gs **Blizstein** nhấn mạnh cái này
> nhiều lần trong các bài toán xác suất cần tính tích phân kép

<br>

<a id="node-qw7xymb"></a>

###### Example 1 — introduction to the first example
<sub>Ví dụ 1 — giới thiệu ví dụ đầu tiên</sub>

<p align="center"><kbd><img src="assets/mk0pdwnco98.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ này

<br>

<a id="node-i6cmau7"></a>

###### Example 1 — problem statement: volume under paraboloid on a square
<sub>Ví dụ 1 — đề bài: thể tích dưới paraboloid trên hình vuông</sub>

<p align="center"><kbd><img src="assets/bp0upmi0mdl.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ **tính thể tích** của **vùng bên dưới paraboloid** với
> **x, y trong range [0,1]**.
>
>
>
> Đại khái là ta có paraboloid (là cái parabol xoay quanh một trục),
> thì phần cần tính thể tích là phần **giới hạn bởi**: **paraboloid**,
> plane **xz, yz** với x, y trong đoạn [0,1]
>
>
>
> Chú ý là trong ví dụ này thì ta **không giới hạn bởi xy plane**,
> tức phần thể tích muốn tính chỉ là **phần ở dưới paraboloid mà
> có x và y thuộc  [0,1]** thôi (đây là lí do tiếp theo đây ta se thấy
> bound của tích phân chỉ việc lấy 0 đến 1 cho cả hai biến).
>
>
>
> Trong bài toán tích phân này R chính là hình vuông cạnh x từ
> 0:1, cạnh y từ 0:1

<br>

<a id="node-batbmxx"></a>

###### Example 1 — setting up the iterated integral with constant bounds
<sub>Ví dụ 1 — thiết lập tích phân lặp với các cận hằng số</sub>

<p align="center"><kbd><img src="assets/16wp6gqbrsd.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy thì bài toán này dễ vì **bound** (giới hạn) **của tích phân đều là [0,1]**
> vì yêu cầu đã xác định rõ giới hạn của y, x. Ta cứ việc theo đó mà làm.
>
>
>
> Thế thì ta sẽ cần tính: 
>
>
>
> **tích phân từ 0 đến 1** [t**ích phân từ 0 đến 1 f(x,y) dy**] **dx**
>
>
>
> hay ∫0:1 [ ∫0:1 f(x,y)dy ] dx
>
>
>
> Gs nói rằng ta **có thể tưởng tượng hoặc tự hiểu** là **có cái dấu ngoặc
> để ngăn cách tích phân** ở trong (làm theo **y trước**) với tích phân ở
> ngoài theo x sau

<br>

<a id="node-uajmhut"></a>

###### Example 1 — evaluating the inner integral with respect to y
<sub>Ví dụ 1 — tính tích phân trong theo biến y</sub>

<p align="center"><kbd><img src="assets/en3nesmitnh.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/l5nsbruujn9.png" width="80%"></kbd></p>

> [!NOTE]
> Tính cái **inner integra**l: tích phân từ 0 đến 1 (1-x² - y²) dy đơn giản  là làm theo việc tính
> tích phân 1 biến mà đã học hồi cấp 3 hoặc trong 18.01.
>
>
>
> Qua **Stat110** mình cũng đã ôn lại cách tính tích phân, về cơ bản là ta dùng **Fundamental
> Theorem of Calculus Part 2** nói rằng:
>
>
>
> **tích phân từ a đến b của f(x)dx = [nguyên hàm của f(x)](b) - [nguyên hàm của f(x)](a)** hay
> nói gọn hơn, nếu **F(x) là nguyên hàm của f(x)** thì:
>
>
>
> **∫a:b f(x)dx = F(b) - F(a)**
>
>
>
> Áp dụng vào ta có để có tích phân cần tính là [**nguyên hàm của f(x,y)**] | 0:1
>
>
>
> với f(x,y)  = 1 - x² - y² với x constant, thì nguyên hàm anti-derivative) của nó là y - y × x² -
> (1/3)y³
>
>
>
> Nên kết quả là [y - y × x² - (1/3)y³] từ 0 đến 1 = 1 - x² - 1/3 = 2/3 - x²
>
>
>
> Thế thì gs cho biết ta **có thể thấy kết quả là function theo x**, chứ **không còn theo  y nữa**.
> Và điều này là đương nhiên vì diện tích lát cắt phải chỉ còn phụ thuộc x chứ không còn phụ
> thuộc y nữa

<br>

<a id="node-bumffmg"></a>

###### Example 1 — evaluating the outer integral to find total volume
<sub>Ví dụ 1 — tính tích phân ngoài để tìm thể tích toàn phần</sub>

<p align="center"><kbd><img src="assets/de4m67dj7bi.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo ta **tính outer integrals**, hoàn toàn dễ hiểu, cách làm
> tương tự ta tính ra 1/3

<br>

<a id="node-kkrr8gz"></a>

###### Example 1 — meaning of dA = dy dx and independence of order
<sub>Ví dụ 1 — Ý nghĩa dA = dy dx và tính độc lập của thứ tự</sub>

<p align="center"><kbd><img src="assets/2zeh1ru0sl.png" width="80%"></kbd></p>

> [!NOTE]
> gs cho biết lúc nãy trong **định nghĩa (∫∫R f(x,y)dA) ta thấy có dA**, thì
> nó **chính là dydx** khi ta tính theo **iterated integrals**
>
>
>
> Và trong ví dụ này ta **có thể tính x trước hoặc y trước** đều được
> nhưng **trong các bài toán khác** ta **phải cẩn thận** **xác định cái
> bound** của tích phân để
>
>
>
> đảm bảo **outer integral có bound là numbers** còn **inner integral có
> bound là function theo biến kia**.
>
>
>
> **Theo lí thuyết** thì ta có thể **làm theo cái nào trước cũng được** nhưng
> sự thật thì **có khi làm theo cái này trước thì dễ hơn** mà làm theo cái kia
> trước thì khó hơn

<br>

<a id="node-dkidtv8"></a>

###### Example 2 — problem statement: volume over a quarter disk
<sub>Ví dụ 2 — đề bài: thể tích trên góc tư hình tròn</sub>

<p align="center"><kbd><img src="assets/5eyq47kh3bt.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ví dụ tiếp theo, cũng là function này nhưng ta cần tính
> **thể tích của phần ở dưới paraboloid** nhưng **Ở TRÊN MẶT XY**.
> Có nghĩa là lúc này hình chiếu từ trên xuống, thì R không phải là
> hình vuông 1x1 mà là **góc tư hình tròn này**

<br>

<a id="node-wurt3xz"></a>

###### Example 2 — determining the inner bounds for y in terms of x
<sub>Ví dụ 2 — xác định cận trong của y theo biến x</sub>

<p align="center"><kbd><img src="assets/f2a6fmouf5e.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì lúc này **bound** của tích phân **sẽ khác**. Đó là, **với giá trị
> cụ thể của x**, thì **bound của tích phân của y sẽ khác**, không **còn
> là 0 tới 1 nữa** mà là từ 0 **đến sqrt(1-x²)**
>
>
>
> Bởi x²+y² = 1 ⇒ y = +/- sqrt(1-x²), mà xét x, y dương (từ [0:1] nên
> y = sqrt(1-x²)

<br>

<a id="node-ff8jjpi"></a>

###### Example 2 — geometric meaning of inner and outer limits
<sub>Ví dụ 2 — Ý nghĩa hình học của cận trong và cận ngoài</sub>

<p align="center"><kbd><img src="assets/ciya7sauwit.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó **bound** của **inner integral phụ thuộc x**, còn **bound của x vẫn
> là number từ 0 đến 1**. Mang ý nghĩa là với gía trị của x, hay một lát cắt
> tại x, song song với plane yz, thì **bound của y từ 0 đến sqrt(1-x²)**.
>
>
>
> Còn các lát cắt sẽ kéo dài từ nơi có **x = 0** đến nơi có **x = 1**
>
>
>
> Hay với **inner integral** câu hỏi là với giá trị given x ứng với một slice
> thì **y sẽ từ đâu đến đâu**. Còn với **outer integral** thì câu hỏi là **slice đầu
> tiên ở đâu và slice cuối cùng ở đâu?**

<br>

<a id="node-ls630v4"></a>

###### Example 2 — evaluating the inner integral with non-constant bounds
<sub>Ví dụ 2 — tính tích phân trong với cận không là hằng số</sub>

<p align="center"><kbd><img src="assets/vb57fcy7opp.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta cũng chỉ đơn giản là **tính inner integral** trước: bằng các **xác định
> nguyên hàm** của **1 - x² - y²** đó là y - x² × y -(1/3)y³ và **thế y =
> sqrt(1-x²)** và **y = 0** vào
>
>
>
> Để có sqrt(1-x²) - x² × sqrt(1-x²) -(1/3)(sqrt(1-x²))³/2
>
>
>
> thu gọn thành (2/3)(1-x²)³/2

<br>

<a id="node-gw2me0d"></a>

###### Example 2 — setting up the outer integral in terms of x
<sub>Ví dụ 2 — thiết lập tích phân ngoài theo biến x</sub>

<p align="center"><kbd><img src="assets/5e6lmjak612.png" width="80%"></kbd></p>

> [!NOTE]
> và sau đó ta tính outer integral gs đề nghị tự tính xem có ra
> π/8 không

<br>

<a id="node-w5bccmi"></a>

###### Example 2 — trigonometric substitution: setting x = sin θ
<sub>Ví dụ 2 — đổi biến lượng giác: đặt x = sin θ</sub>

<p align="center"><kbd><img src="assets/jdmt0bgc2q.png" width="80%"></kbd></p>

> [!NOTE]
> gs giải luôn, ông cho rằng ta sẽ dùng **substitution trick** - là cái
> mà ông nói rằng ông chỉ biết đó là **cách duy nhất để giải tích
> phân này**
>
>
>
> Đặt **x = sin(θ)** thì (**1-x²)^1/2 = cos(θ)**

<br>

<a id="node-onsjjfl"></a>

###### Example 2 — transforming the integral and changing bounds
<sub>Ví dụ 2 — chuyển đổi tích phân và đổi cận</sub>

<p align="center"><kbd><img src="assets/wipq8ig20e.png" width="80%"></kbd></p>

> [!NOTE]
> Áp dụng vi phân: **dx = cos(θ)dθ** 
>
>
>
> (hoặc nói là: Đạo hàm hai vế theo θ: (d/dθ)x = (d/dθ) sin(θ)
>
>
>
> ⇔ dx/dθ = cos(θ) ⇔ dx = cos(θ)dθ)
>
>
>
> và **bound x từ 0 đến 1** sẽ ứng với bound **θ từ 0 đến π/2**
>
>
>
> thế vào ta có **tích phân 0:π/2 (2/3)cos(θ)³.cos(θ).dθ
>
>
>
> = tích phân 0:π/2 (2/3)cos(θ)^4.dθ**

<br>

<a id="node-2dr81o4"></a>

###### Example 2 — applying the half-angle formula for cos² θ
<sub>Ví dụ 2 — áp dụng công thức hạ bậc cho cos² θ</sub>

<p align="center"><kbd><img src="assets/wzxjvc1yzni.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp để tính tích phân này ta cần dùng công thức
> [cos(θ)]² = (1+cos(2θ))/2

<br>

<a id="node-8li2ppn"></a>

###### Example 2 — expanding and evaluating the integral to π/8
<sub>Ví dụ 2 — khai triển và tính ra kết quả π/8</sub>

<p align="center"><kbd><img src="assets/lcp6gu83zn.png" width="80%"></kbd></p>

> [!NOTE]
> Triển khai [(1+cos2θ)/2]² ra
>
>
>
> Và với cái [cos(2θ)]² ta tiếp tục dùng công thức cos(2θ)]² =
> [1+cos(4θ)]/2 để không còn lũy thừa nữa. Khi đó tính tích phân
> sẽ ra π/8 (gs không làm vì mất thời gian)

<br>

<a id="node-nv6plml"></a>

###### Example 2 — motivation for polar coordinates in future lectures
<sub>Ví dụ 2 — động lực chuyển sang tọa độ cực trong bài sau</sub>

<p align="center"><kbd><img src="assets/drwy9l8y3n8.png" width="80%"></kbd></p>

> [!NOTE]
> Và bài sau ta sẽ học **POLAR COORDINATE** sẽ
> gíup giải bài toán này dễ hơn

<br>

<a id="node-yenf4hg"></a>

###### Order of integration — concept of reversing the order of integration
<sub>Thứ tự tích phân — khái niệm hoán đổi thứ tự lấy tích phân</sub>

<p align="center"><kbd><img src="assets/1rxxcop96r8.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp gs nói về việc **thay đổi thứ tự tính tích phân**
>
>
>
> Ví dụ trong bài toán này ta có thể đổi: tính theo **y trước** hoặc
> tính theo **x trước**
>
>
>
> Bởi **với vị trí nào của y** thì **range của x cũng đều là 0:2** và **vị trí
> nào của x** thì **range của y đều từ 0:1**

<br>

<a id="node-t1cbyrk"></a>

###### Order of integration — an integral that cannot be solved in initial order
<sub>Thứ tự tích phân — tích phân không thể tính theo thứ tự ban đầu</sub>

<p align="center"><kbd><img src="assets/coyqe4anshs.png" width="80%"></kbd></p>

> [!NOTE]
> Ta qua ví dụ này, đại khái là gs cho biết **KHÔNG CÓ CÁCH NÀO ĐỂ
> TÍNH INNER INTEGRAL** (tích phân từ x: sqrt(x) **e^y/y dy**) hết
>
>
>
> Do đó **nếu tính y trước**, ta sẽ **stuck**.
>
>
>
> Vì vậy ta phải **EXCHANGE ORDER**. MÀ MUỐN VẬY TA **PHẢI HIỂU
> Ý NGHĨA CỦA BOUND CỦA TÍCH PHÂN HIỆN TẠI**

<br>

<a id="node-kneb6r3"></a>

###### Order of integration — sketching the integration region from existing bounds
<sub>Thứ tự tích phân — vẽ miền tích phân từ các cận đã cho</sub>

<p align="center"><kbd><img src="assets/1cn4j0n4738.png" width="80%"></kbd></p>

> [!NOTE]
> Ý nghĩa của cái bound trong ví dụ này đó là, với giá trị x cho trước thì y 
> sẽ từ y = **x** đến y = **sqrt(x)**. Và **x thì từ 0 đến 1**. Nên R trong bài toán
> tích phân này là vùng gạch sọc

<br>

<a id="node-26xrv04"></a>

###### Order of integration — finding new bounds by slicing horizontally
<sub>Thứ tự tích phân — tìm cận mới bằng cách cắt lát theo phương ngang</sub>

<p align="center"><kbd><img src="assets/ve15w62zlg.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì **để đổi vị trí** thành tính tích phân với **x trước** ta phải X**ÁC ĐỊNH
> LẠI BOUND**. VÀ BOUND CỦA **INNER** INTEGRAL SẼ CÓ Ý NGHĨA
> LÀ: **CHO TRƯỚC Y, THÌ X TỪ ĐÂU ĐẾN ĐÂU**
>
>
>
> Thế thì dễ thấy với given y, x sẽ từ **x = y² đến x = y**
>
>
>
> Còn **y** thì có range từ **0 đến 1** (outer integral bound)

<br>

<a id="node-ryazklf"></a>

###### Order of integration — formulating the reversed iterated integral
<sub>Thứ tự tích phân — thiết lập tích phân lặp sau khi đổi thứ tự</sub>

<p align="center"><kbd><img src="assets/t4up0a49wyj.png" width="80%"></kbd></p>

> [!NOTE]
> Và khi đó tích phân trở
> nên dễ tích hơn nhiều

<br>

<a id="node-u9oizxn"></a>

###### Order of integration — evaluating the new inner integral with respect to x
<sub>Thứ tự tích phân — tính tích phân trong mới theo biến x</sub>

<p align="center"><kbd><img src="assets/86lgvrvkgp4.png" width="80%"></kbd></p>

> [!NOTE]
> Inner integral: dễ thấy **nguyên hàm của e^y/y** (hàm theo x)
> sẽ chỉ là **(e^y/y)x (coi e^y/y là constant)**
>
>
>
> nên ta có [e^y/y]x | y² : y = **e^y - e^y × y**

<br>

<a id="node-62o4afw"></a>

###### Order of integration — finding the antiderivative for the outer integral
<sub>Thứ tự tích phân — tìm nguyên hàm cho tích phân ngoài</sub>

<p align="center"><kbd><img src="assets/dkqv8ov8949.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, tính **outer integral: ∫(e^y - y × e^y)dy = ∫e^ydy - ∫y × e^ydy**
>
>
>
> Thế thì dựa vào **product rule** (ye^y)' = y'e^y + y(e^y)' 
>
>
>
> = 1 × e^y + y × e^y = e**^y + y × e^y**
>
>
>
> nên: 
>
>
>
> \- (y × e^y)' = - e^y - y × e^y 
>
>
>
> Cộng 2 vế cho 2e^y: 2e^y - (y × e^y)' = e^y - y × e^y 
>
>
>
> thì 2e^y là derivative của 2e^y. Nên thành ra vế trái là 
>
>
>
> (2e^y)' - (y × e^y)' = e^y - y × e^y 
>
>
>
> ⇔ (2e^y - y × e^y)' = e^y - y × e^y 
>
>
>
> Do đó nguyên hàm của e^y - y × e^y là **2e^y - y × e^y**
>
>
>
> Gs cho rằng cũng có thể làm bằng **integration by part**  cũng ra kết quả trên

<br>

<a id="node-aggf04u"></a>

###### Order of integration — computing the final result e - 2
<sub>Thứ tự tích phân — tính ra kết quả cuối cùng e - 2</sub>

<p align="center"><kbd><img src="assets/ksjhxozwomh.png" width="80%"></kbd></p>

> [!NOTE]
> Kết quả ta có e-2

<br>

