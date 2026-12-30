# Lec 17: Double Integrals In Polar Coordinates

📊 **Progress:** `21` Notes | `21` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**21 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Review and motivation for polar coordinates** · Ôn tập và động lực cho tọa độ cực |
| 1 | [Motivation — review of Cartesian double integrals](#node-j6ts1cb)<br><sub>Động lực — ôn tập tích phân kép trong tọa độ Descartes</sub> |
| 2 | [Motivation — why polar coordinates are needed](#node-z42v88e)<br><sub>Động lực — vì sao cần dùng tọa độ cực</sub> |
| | **Area element in polar coordinates** · Vi phân diện tích trong tọa độ cực |
| 3 | [Area element — polar coordinate transformation equations](#node-miiyf5z)<br><sub>Vi phân diện tích — các phương trình đổi tọa độ cực</sub> |
| 4 | [Area element — standard integration order dr dθ](#node-7lobj4f)<br><sub>Vi phân diện tích — thứ tự tích phân chuẩn dr dθ</sub> |
| 5 | [Area element — determining radial and angular bounds](#node-ucx9vbt)<br><sub>Vi phân diện tích — xác định cận theo bán kính và góc</sub> |
| 6 | [Area element — why ΔA is not simply Δr Δθ](#node-f84bk49)<br><sub>Vi phân diện tích — vì sao ΔA không đơn thuần là Δr Δθ</sub> |
| 7 | [Area element — derivation 1: annular sector difference](#node-4zkt543)<br><sub>Vi phân diện tích — chứng minh 1: hiệu diện tích hình vành khuyên</sub> |
| 8 | [Area element — derivation 2: arc approximation dA = r dr dθ](#node-vdtavqe)<br><sub>Vi phân diện tích — chứng minh 2: xấp xỉ cung cong dA = r dr dθ</sub> |
| | **Example — volume under a paraboloid** · Ví dụ — thể tích dưới mặt paraboloid |
| 9 | [Paraboloid example — converting integrand to polar form](#node-01h1cc2)<br><sub>Ví dụ paraboloid — chuyển hàm dưới dấu tích phân sang tọa độ cực</sub> |
| 10 | [Paraboloid example — evaluating the inner integral](#node-4h4qtnd)<br><sub>Ví dụ paraboloid — tính tích phân bên trong theo r</sub> |
| 11 | [Paraboloid example — evaluating the outer integral](#node-xeo6e9f)<br><sub>Ví dụ paraboloid — tính tích phân bên ngoài theo θ</sub> |
| 12 | [Paraboloid example — general procedure for setting polar limits](#node-hh3vgax)<br><sub>Ví dụ paraboloid — quy trình tổng quát để xác định cận cực</sub> |
| | **Applications of double integrals — area, mass, and average value** · Ứng dụng của tích phân kép — diện tích, khối lượng và giá trị trung bình |
| 13 | [Applications — double integrals as total accumulation](#node-i3atjgx)<br><sub>Ứng dụng — tích phân kép như phép tính tổng tích lũy</sub> |
| 14 | [Applications — finding the area of a plane region](#node-o96m4hx)<br><sub>Ứng dụng — tính diện tích của một miền phẳng</sub> |
| 15 | [Applications — finding total mass with variable density](#node-8uiv5d5)<br><sub>Ứng dụng — tính khối lượng toàn phần với mật độ thay đổi</sub> |
| 16 | [Applications — average value of a function](#node-qq4otrj)<br><sub>Ứng dụng — giá trị trung bình của hàm số</sub> |
| 17 | [Applications — weighted average and probability connection](#node-q8bsnyd)<br><sub>Ứng dụng — trung bình có trọng số và liên hệ xác suất</sub> |
| 18 | [Applications — coordinates of the center of mass](#node-8twb2v4)<br><sub>Ứng dụng — tọa độ của trọng tâm</sub> |
| | **Applications of double integrals — moment of inertia** · Ứng dụng của tích phân kép — mômen quán tính |
| 19 | [Moment of inertia — physical motivation and rotational inertia](#node-g7gercg)<br><sub>Mômen quán tính — động lực vật lý và quán tính quay</sub> |
| 20 | [Moment of inertia — definition and kinetic energy formula](#node-7bz4tlh)<br><sub>Mômen quán tính — định nghĩa và công thức động năng quay</sub> |
| 21 | [Moment of inertia — conclusion and subsequent examples](#node-5n88svt)<br><sub>Mômen quán tính — kết luận và các ví dụ tiếp theo</sub> |

---

<a id="node-gmfgrsz"></a>

<br>

<a id="node-j6ts1cb"></a>

## Motivation — review of Cartesian double integrals
<sub>Động lực — ôn tập tích phân kép trong tọa độ Descartes</sub>

<p align="center"><kbd><img src="assets/7564xc9zy3l.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên gs review lại bài trước ta đã học về ý nghĩa của double integral
> trong vùng R của f(x,y)dA đó là ta chia vùng R thành các vùng nhỏ
> ΔA và ứng với mỗi vùng sẽ có chiều cao là f(x,y). Thì double
> integral sẽ là thể tích của vùng dưới đồ thị hàm f sẽ được tính bằng
> cách đầu tiên lấy sum các thể tích f(x,y)ΔA này và sau đó là ta lấy
> limit của nó khi cho ΔA → 0
>
>
>
> Sau đó ta cũng đã biết là khi tính ta sẽ chuyển nó thành iterated integral:
> tính lần lượt inner integral và sau đó là outer integral

<br>

<a id="node-z42v88e"></a>

### Motivation — why polar coordinates are needed
<sub>Động lực — vì sao cần dùng tọa độ cực</sub>

<p align="center"><kbd><img src="assets/sgolm0zrjga.png" width="80%"></kbd></p>

> [!NOTE]
> Thế rồi trong bài trước ta thử tính tích phân này. Và cho thấy ta phải
> dùng một số trick và vẫn khá dài dòng. Thì gs cho rằng lí do là bởi
> trong bài toán này việc dùng Cartesian coordinate x,y không phù
> hợp lắm.
>
>
>
> Nên nay ta sẽ dùng Polar coordinates

<br>

<a id="node-miiyf5z"></a>

#### Area element — polar coordinate transformation equations
<sub>Vi phân diện tích — các phương trình đổi tọa độ cực</sub>

<p align="center"><kbd><img src="assets/35iqvsqxs65.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, ta đã biết Polar coordinate một điểm (vector) sẽ
> được represent bởi r và θ. Và liên hệ giữa x, y và r,
> θ là: x = r × cos(θ), y = r × sin(θ)

<br>

<a id="node-7lobj4f"></a>

##### Area element — standard integration order dr dθ
<sub>Vi phân diện tích — thứ tự tích phân chuẩn dr dθ</sub>

<p align="center"><kbd><img src="assets/x0tk0ocz3p.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta sẽ tính double integral trong Polar coords tức
> là tích phân sẽ là ...dr d_θ
>
>
>
> Và gs cho biết đây là thứ tự mà người ta hay dùng khi
> dùng Polar coordinate

<br>

<a id="node-ucx9vbt"></a>

###### Area element — determining radial and angular bounds
<sub>Vi phân diện tích — xác định cận theo bán kính và góc</sub>

<p align="center"><kbd><img src="assets/lhw3nloxnto.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy đầu tiên ta cần xác định bound của tích phân. Thế thì inner
> integral, như đã biết, sẽ mang ý nghĩa là với một giá trị θ fixed,
> thì r sẽ có range như thế nào.
>
>
>
> Dễ thấy ở đây, θ bằng bao nhiêu thì r sẽ đều có range từ 0 đến 1
> là bán kính (paraboloid z = 1 - x² - y² cắt plane xy ở một đường
> tròn bán kính 1)
>
>
>
> Còn range của θ cũng dễ thấy là từ 0 đến π/2

<br>

<a id="node-f84bk49"></a>

###### Area element — why ΔA is not simply Δr Δθ
<sub>Vi phân diện tích — vì sao ΔA không đơn thuần là Δr Δθ</sub>

<p align="center"><kbd><img src="assets/fjdnprorou.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs cho rằng, **không như trong x, y coordinates**, thì
> **Δx × Δy** hay **Δy × Δx chính là ΔA** (để khi →
> 0 thì dxdy chính là dA)
>
>
>
> Còn ở đây, **Δr. Δθ KHÔNG PHẢI LÀ ΔA**

<br>

<a id="node-4zkt543"></a>

###### Area element — derivation 1: annular sector difference
<sub>Vi phân diện tích — chứng minh 1: hiệu diện tích hình vành khuyên</sub>

<p align="center"><kbd><img src="assets/1yuts837b2q.png" width="80%"></kbd></p>

> [!NOTE]
> Do đó ta **cần xác định cách tính vùng ΔA trong Polar coordinate:** 
> bao bởi bởi **r** và **r + Δr**, **θ** và **θ + Δθ**
>
>
>
> Thử trả lời:
>
>
>
> Đầu tiên ta sẽ tính chênh lệch diện tích của hình tròn bán kính r+Δr
> và hình tròn bán kính r. Sẽ là: 
>
>
>
> pi × (r+Δr)² - pi × r² = pi × (r² + Δr² +2 × r × Δr) - pi × r²
>
>
>
> = **pi × Δr² + pi × 2 × r × Δr**
>
>
>
> Và sau đó để tính diện tích ΔA là vùng trên hình vành khuyên vừa rồi
> nhưng giới hạn bởi góc Δθ, ta cần **nhân nó cho Δθ / 2π**
>
>
>
> ⇒ ΔA = (pi × Δr² + pi × 2 × r × Δr) *Δθ / 2π
>
>
>
> Với Δr² ≈ 0 (vì nó là **bậc 2 của đại lượng vô cùng nhỏ Δr** 
> nên ta có thể **bỏ đi**)
>
>
>
> Kết quả ΔA = pi × 2 × r × Δr * Δθ / 2π = **r × Δr × Δθ**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, bạn đã tự suy luận ra diện tích phần tử diện tích trong tọa độ cực bằng cách lấy hiệu diện tích hai hình tròn rồi nhân với tỉ lệ góc và triệt tiêu vô cùng bé bậc cao một cách chính xác.
>
> **✓ Strengths**
> - Tự thiết lập được phép tính diện tích hình vành khuyên và nhân tỉ lệ góc delta_θ / 2pi rất chặt chẽ.
> - Hiểu đúng bản chất giải tích khi bỏ qua số hạng vô cùng bé bậc cao (delta_r^2 * delta_θ) để thu được phần tử diện tích r*delta_r*delta_θ.
>
> **💡 Deeper notes**
> - Về mặt toán học chặt chẽ, ta viết dấu xấp xỉ delta_A ≈ r*delta_r*delta_θ, và nó trở thành dấu bằng chính xác khi chuyển sang vi phân dA = r dr dθ.
> - Ngoài cách tính hiệu diện tích hình quạt, một cách trực giác phổ biến khác là xấp xỉ mảnh delta_A thành một hình chữ nhật cong có hai kích thước là delta_r và r*delta_θ (độ dài cung tròn), cho ra ngay diện tích là r*delta_r*delta_θ.

<br>

<a id="node-vdtavqe"></a>

###### Area element — derivation 2: arc approximation dA = r dr dθ
<sub>Vi phân diện tích — chứng minh 2: xấp xỉ cung cong dA = r dr dθ</sub>

<p align="center"><kbd><img src="assets/qch8bdshbc.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: Đúng là vậy, ta có thể giải cách khác **coi ΔA như hình chữ
> nhật cạnh Δr, và cạnh kia là r × Δθ** (chiều dài cung = bán
> kính × góc)
>
>
>
> Nên **ΔA = Δr * Δθ * r**
>
>
>
> Và khi chúng nhỏ về 0 thì ta có
>
>
>
> **dA = r × dr × d_θ**
>
>
>
> Và đây **là cái cần nhớ khi tích phân trong Polar coordinates**.
>
>
>
> Ta sẽ **cần xác định lại bound** cũng như **thay dA là r × dr × d_θ**
> chứ không chỉ dr × d_θ

<br>

<a id="node-01h1cc2"></a>

###### Paraboloid example — converting integrand to polar form
<sub>Ví dụ paraboloid — chuyển hàm dưới dấu tích phân sang tọa độ cực</sub>

<p align="center"><kbd><img src="assets/r0dmw9l8fqc.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta cần **chuyển f(x,y) thành f(r, θ)**.
>
>
>
> Đương nhiên có thể dùng **x = r × cos(θ), y = r × sin(θ)** thế vào,
> nhưng cũng có thể **quan sát thấy x² + y² chính là r²** để ta có
> ngay **f = 1 - r²**

<br>

<a id="node-4h4qtnd"></a>

###### Paraboloid example — evaluating the inner integral
<sub>Ví dụ paraboloid — tính tích phân bên trong theo r</sub>

<p align="center"><kbd><img src="assets/jeydjodmg4n.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, tích phân trở thành như thế này. Hoàn toàn đơn giản, ta sẽ tính
> inner integral trước và dễ thấy nguyên hàm của (1-r²)r là (r²/2 - r^4/4)
> → inner integral = (r²/2 - r^4/4) | 0 : 1

<br>

<a id="node-xeo6e9f"></a>

###### Paraboloid example — evaluating the outer integral
<sub>Ví dụ paraboloid — tính tích phân bên ngoài theo θ</sub>

<p align="center"><kbd><img src="assets/kywy42ds6.png" width="80%"></kbd></p>

> [!NOTE]
> Kết quả là 1/4. từ đó tính outer
> integral: (θ/4) | 0:π/2 = **pi/8**

<br>

<a id="node-hh3vgax"></a>

###### Paraboloid example — general procedure for setting polar limits
<sub>Ví dụ paraboloid — quy trình tổng quát để xác định cận cực</sub>

<p align="center"><kbd><img src="assets/fexb17uulz.png" width="80%"></kbd></p>

> [!NOTE]
> gs nhắc lại là **99% trường hợp ta sẽ outer integrate với θ** và
> **inner integrate với r**.
>
>
>
> Nên đầu tiên ta sẽ cần xác định inner bound với ý nghĩa là: **với θ
> fixed**, thì **r có range gì**, sau đó outer integral bound là range của θ

<br>

<a id="node-i3atjgx"></a>

###### Applications — double integrals as total accumulation
<sub>Ứng dụng — tích phân kép như phép tính tổng tích lũy</sub>

<p align="center"><kbd><img src="assets/xo6mfuzz24n.png" width="80%"></kbd></p>

> [!NOTE]
> gs cho rằng **tuy ta nói ý nghĩa của integral** là **diện tích vùng dưới
> function** (hàm đơn biến) hay **thể tích** (hàm 2 biến)
>
>
>
> Nhưng **phần lớn các trường hợp** ta sẽ dùng nó để tính T**ỔNG CỦA
> FUNCTION VALUE TRÊN MỘT VÙNG / MIỀN NÀO ĐÓ**
>
>
>
> Ví dụ như khi ta **cần tính trung bình của function** chẳng hạn. Và đây là
> ứng dụng mà ta thấy trong Stat110 dùng nhiều khi ta cần tính
> **expected value**

<br>

<a id="node-o96m4hx"></a>

###### Applications — finding the area of a plane region
<sub>Ứng dụng — tính diện tích của một miền phẳng</sub>

<p align="center"><kbd><img src="assets/nmmx7wyghx9.png" width="80%"></kbd></p>

> [!NOTE]
> **Một ứng dụng** của double integral là, **tìm diện tích của vùng R**.
>
>
>
> Giả sử ta **có vùng R** thì **tuy ta có thể set up nó thành bài toán tích
> phân một biến để tính diện tích** (ý là bằng cách tính diện tích của vùng
> phía dưới "đường phía trên" trừ đi diện tích vùng phía dưới " đường
> phía dưới")
>
>
>
> Nhưng ta cũng có thể **làm cách dễ hơn** là **coi nó như  việc tính thể
> tích của vùng dưới hàm 2 biến f(x,y) với điểm đặc biệt là f(x,y)** **= 1**.
> Bởi khi đó thể tích của nó chính là bằng diện tích của cái đáy - là cái
> vùng R cần tìm diện tích. (Giống như ta tìm **thể tích của hình hộp có
> độ cao 1** thì chính là **diện tích của đáy hộp**)
>
>
>
> Vậy ta sẽ tính: **tích phân trong vùng R 1 × dA**
>
>
>
> Thì thể tích này  cũng chính là diện tích của R.

<br>

<a id="node-8uiv5d5"></a>

###### Applications — finding total mass with variable density
<sub>Ứng dụng — tính khối lượng toàn phần với mật độ thay đổi</sub>

<p align="center"><kbd><img src="assets/bhac6xbunzg.png" width="80%"></kbd></p>

> [!NOTE]
> Một **ứng dụng tương tự** là ta có thể **tính khối lượng của một object**
> **phẳng diện tích R**, mật độ **delta** (có thể là **constant**, hoặc là function 
> tùy thuộc vị trí)
>
>
>
> Khi đó bằng cách **tích phân kép trên vùng R delta.dA** sẽ cho ta khối
> lượng của object. (nếu θ = constant thì nó sẽ là θ*diện tích R
> còn không  thì nó vẫn giúp ta tính khối lượng của object )

**🔗 See also:** [Example — rewriting integral in terms of center of mass](./lec_22_greens_theorem.md#node-t8iykun)

<br>

<a id="node-qq4otrj"></a>

###### Applications — average value of a function
<sub>Ứng dụng — giá trị trung bình của hàm số</sub>

<p align="center"><kbd><img src="assets/uwzsx7uzzee.png" width="80%"></kbd></p>

> [!NOTE]
> Một **ứng dụng quan trọng** nữa đó là **giúp tính Average value** của
> function f trong vùng / miền R
>
>
>
> Định nghĩa đó là:
>
>
>
> Average of f = f_bar = [1/Area(R)] double integral over R f × dA

<br>

<a id="node-q8bsnyd"></a>

###### Applications — weighted average and probability connection
<sub>Ứng dụng — trung bình có trọng số và liên hệ xác suất</sub>

<p align="center"><kbd><img src="assets/ugaqizwant.png" width="80%"></kbd></p>

> [!NOTE]
> Và nếu đại khái là **các giá trị hàm f không equally likely** (tức có
> vai trò quan trọng hay khả năng xảy ra như nhau) thì khi đó ta có
> **WEIGHTED AVERAGE**
>
>
>
> [1/Mass(R)] tích phân kép trong vùng R f × delta × dA
>
>
>
> Với delta là density đóng vai trò như trọng số weight
>
>
>
> Và đây là ứng dụng quan trọng mà ta đã thấy giúp tính Expected
> value của continuous random variable. Ví dụ như khi random variable
> X có PDF f(x) thì average value, với định nghĩa chung là weighted 
> average của các / mọi possible value của X, với weight là xác suất
> mà r.v mang possible value đó, thì với continuous r.v nó sẽ là:
>
>
>
> tích phân từ -infinity:infinity xf(x)dx trong đó f(x) là PDF.

<br>

<a id="node-8twb2v4"></a>

###### Applications — coordinates of the center of mass
<sub>Ứng dụng — tọa độ của trọng tâm</sub>

<p align="center"><kbd><img src="assets/kxmi4tg8jr8.png" width="80%"></kbd></p>

> [!NOTE]
> một ứng dụng nữa là **giúp tính vị
> trí (tọa độ) của trọng tâm**.

**🔗 See also:** [Example — rewriting integral in terms of center of mass](./lec_22_greens_theorem.md#node-t8iykun)

<br>

<a id="node-g7gercg"></a>

###### Moment of inertia — physical motivation and rotational inertia
<sub>Mômen quán tính — động lực vật lý và quán tính quay</sub>

<p align="center"><kbd><img src="assets/bpnxmmiwkif.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, ta qua **ứng dụng thứ 3** nói về **MÔ MEN QUÁN TÍNH
> (Moment of inertia)**. Gs cho biết đại khái là **khối lượng** (mass) sẽ
> liên quan đến việc "**cần bao nhiêu nỗ lực để khiến vật thể chuyển
> động**" thì **mô men quán tính** sẽ liên quan đến việc là **cần bao nhiêu
> nỗ lực để xoay một vật quanh trục**

<br>

<a id="node-7bz4tlh"></a>

###### Moment of inertia — definition and kinetic energy formula
<sub>Mômen quán tính — định nghĩa và công thức động năng quay</sub>

<p align="center"><kbd><img src="assets/2e51nk8uimw.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại khái là nói về **định nghĩa moment quán tính trong vật lí**
>
>
>
> Ta có vật khối lượng **m** **quay quanh tâm O** với **vận tốc góc** **omega** với
> khoảng cách **r**. Thì **động năng là 1/2 m v²** với v = r × omega thì động
> năng bằng 1/2mr²omega² thì khi đó **mr² chính là moment quán
> tính**

<br>

<a id="node-5n88svt"></a>

###### Moment of inertia — conclusion and subsequent examples
<sub>Mômen quán tính — kết luận và các ví dụ tiếp theo</sub>

<p align="center"><kbd><img src="assets/1iarutu4ans.png" width="80%"></kbd></p>

> [!NOTE]
> Những phần tiếp theo chủ yếu về các ví dụ dụ tính
> moment quán tính nên tạm bỏ qua

<br>

