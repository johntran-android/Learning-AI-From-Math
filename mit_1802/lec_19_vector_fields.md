# Lec 19: Vector Fields

📊 **Progress:** `36` Notes | `44` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**36 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 36 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Introduction to vector fields** · Giới thiệu về trường vector |
| 1 | [Vector fields — definition and physical intuition](#node-vfyez6d)<br><sub>Trường vector — định nghĩa và trực giác vật lý</sub> |
| 2 | [Vector fields — mathematical study and physical motivation](#node-ihderwo)<br><sub>Trường vector — nghiên cứu toán học và động lực vật lý</sub> |
| 3 | [Vector fields — example 1: constant field](#node-u75k9ni)<br><sub>Trường vector — ví dụ 1: trường hằng</sub> |
| 4 | [Vector fields — example 2: field F = x i](#node-qe7h6kh)<br><sub>Trường vector — ví dụ 2: trường F = x i</sub> |
| 5 | [Vector fields — note on sketching fields](#node-6hhlw6k)<br><sub>Trường vector — lưu ý khi phác thảo trường vector</sub> |
| 6 | [Vector fields — example 3: radial field F = x i + y j](#node-dy8p776)<br><sub>Trường vector — ví dụ 3: trường hướng tâm F = x i + y j</sub> |
| 7 | [Vector fields — example 4: spin field F = -y i + x j](#node-6soyou7)<br><sub>Trường vector — ví dụ 4: trường xoay F = -y i + x j</sub> |
| | **Work and line integrals** · Công và tích phân đường |
| 8 | [Work and line integrals — definition of work](#node-4vxpcub)<br><sub>Công và tích phân đường — định nghĩa công</sub> |
| 9 | [Work and line integrals — definition of line integral](#node-4du9qgg)<br><sub>Công và tích phân đường — định nghĩa tích phân đường</sub> |
| 10 | [Work and line integrals — expressing dr via velocity](#node-x039k29)<br><sub>Công và tích phân đường — biểu diễn dr qua vận tốc</sub> |
| 11 | [Work and line integrals — parametric formulation in t](#node-qq05qfq)<br><sub>Công và tích phân đường — công thức tham số theo t</sub> |
| 12 | [Work and line integrals — meaning of Riemann sum limit](#node-wysqxqw)<br><sub>Công và tích phân đường — ý nghĩa giới hạn tổng Riemann</sub> |
| | **Evaluating line integrals with velocity vector** · Tính tích phân đường bằng vector vận tốc |
| 13 | [Parabola example (velocity) — problem statement](#node-ng6h29m)<br><sub>Ví dụ parabol (vận tốc) — đề bài</sub> |
| 14 | [Parabola example (velocity) — trajectory description](#node-eiakhnc)<br><sub>Ví dụ parabol (vận tốc) — mô tả quỹ đạo</sub> |
| 15 | [Parabola example (velocity) — given data clarification](#node-6n16azz)<br><sub>Ví dụ parabol (vận tốc) — làm rõ dữ kiện cho trước</sub> |
| 16 | [Parabola example (velocity) — setup of integral over t](#node-37eph9t)<br><sub>Ví dụ parabol (vận tốc) — thiết lập tích phân theo t</sub> |
| 17 | [Parabola example (velocity) — computing F and velocity dr/dt](#node-znek23i)<br><sub>Ví dụ parabol (vận tốc) — tính F và vector vận tốc dr/dt</sub> |
| 18 | [Parabola example (velocity) — evaluation of integral](#node-tl6j4lk)<br><sub>Ví dụ parabol (vận tốc) — tính toán tích phân</sub> |
| 19 | [Parabola example (velocity) — question on integrating over r](#node-qyza8x8)<br><sub>Ví dụ parabol (vận tốc) — câu hỏi về tích phân theo r</sub> |
| 20 | [Parabola example (velocity) — line integral versus differential equations](#node-bfq8yp7)<br><sub>Ví dụ parabol (vận tốc) — tích phân đường so với phương trình vi phân</sub> |
| | **Differential form of line integrals** · Dạng vi phân của tích phân đường |
| 21 | [Differential form — representation as M dx + N dy](#node-951vhyr)<br><sub>Dạng vi phân — biểu diễn dưới dạng M dx + N dy</sub> |
| 22 | [Differential form — setting up -y dx + x dy](#node-tk2z3ke)<br><sub>Dạng vi phân — thiết lập -y dx + x dy</sub> |
| 23 | [Differential form — substitution using differentials](#node-4wukbt0)<br><sub>Dạng vi phân — thay thế bằng vi phân</sub> |
| 24 | [Differential form — evaluation result](#node-t80w281)<br><sub>Dạng vi phân — kết quả tính toán</sub> |
| 25 | [Differential form — choice of parameter](#node-28puw8s)<br><sub>Dạng vi phân — lựa chọn tham số</sub> |
| 26 | [Differential form — general reduction to single variable](#node-xsvyv88)<br><sub>Dạng vi phân — quy tắc tổng quát đưa về một biến</sub> |
| | **Geometric formulation using unit tangent vector** · Dạng hình học sử dụng vector tiếp tuyến đơn vị |
| 27 | [Geometric form — unit tangent vector T and arc length ds](#node-c6miztr)<br><sub>Dạng hình học — vector tiếp tuyến đơn vị T và độ dài cung ds</sub> |
| 28 | [Geometric form — expressing dr as T ds](#node-xrok2hk)<br><sub>Dạng hình học — biểu diễn dr thành T ds</sub> |
| 29 | [Geometric form — connection to velocity vector](#node-iaqm1ru)<br><sub>Dạng hình học — liên hệ với vector vận tốc</sub> |
| 30 | [Geometric form — tangential component integral ∫ (F · T) ds](#node-7m0y0u0)<br><sub>Dạng hình học — tích phân thành phần tiếp tuyến ∫ (F · T) ds</sub> |
| | **Example: Radial field along a circle** · Ví dụ: Trường hướng tâm dọc theo đường tròn |
| 31 | [Radial field on circle — problem setup and physical intuition](#node-g4lwpoy)<br><sub>Trường hướng tâm trên đường tròn — thiết lập bài toán và trực giác vật lý</sub> |
| 32 | [Radial field on circle — orthogonality of F and T](#node-uusoi64)<br><sub>Trường hướng tâm trên đường tròn — tính trực giao của F và T</sub> |
| 33 | [Radial field on circle — evaluation via geometric insight](#node-ip1y3r9)<br><sub>Trường hướng tâm trên đường tròn — tính toán nhờ nhận xét hình học</sub> |
| | **Example: Rotational field along a circle** · Ví dụ: Trường xoay dọc theo đường tròn |
| 34 | [Rotational field on circle — parallel field and magnitude](#node-iste2ro)<br><sub>Trường xoay trên đường tròn — trường song song và độ lớn</sub> |
| 35 | [Rotational field on circle — geometric evaluation via circumference](#node-nub0qdr)<br><sub>Trường xoay trên đường tròn — tính toán hình học qua chu vi</sub> |
| 36 | [Rotational field on circle — alternative evaluation using angle θ](#node-da2rqh7)<br><sub>Trường xoay trên đường tròn — cách tính thay thế dùng góc θ</sub> |

</details>

---

<a id="node-8wep6ed"></a>

<br>

<a id="node-vfyez6d"></a>

## Vector fields — definition and physical intuition
<sub>Trường vector — định nghĩa và trực giác vật lý</sub>

<p align="center"><kbd><img src="assets/ks3edpy1w6k.png" width="80%"></kbd></p>

> [!NOTE]
> bài này ta sẽ tạm quên double integral để thảo luận về Vector field. Định
> nghĩa đại khái là, tại mỗi điểm x, y ta có vector F  = M × i + N × j với M, N
> phụ thuộc x, y. Có nghĩa là mọi điểm ta có vector F và vector F sẽ khác
> nhau phụ thuộc x, y. Đó là **VECTOR FIELD** - **TRƯỜNG VECTOR.**
>
>
>
> Ví dụ có thể nghĩ đến hình ảnh của **Force field - TRƯỜNG LỰC**. Tại
> các điểm trong không gian đều có lực tác dụng từ các hành tinh, thiên
> thể (TRƯỜNG TRỌNG LỰC, HAY TRỌNG TRƯỜNG) Và vector lực sẽ
> tùy thuộc vị trí của điểm đang xét

<br>

<a id="node-ihderwo"></a>

### Vector fields — mathematical study and physical motivation
<sub>Trường vector — nghiên cứu toán học và động lực vật lý</sub>

<p align="center"><kbd><img src="assets/qynaw4koj5m.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs nói tuy ta sẽ xem xét vector field một cách toán học
> nhưng ta sẽ dùng ví dụ này để xem tại sao ta lại quan tâm
> các tính chất của vector field

<br>

<a id="node-u75k9ni"></a>

#### Vector fields — example 1: constant field
<sub>Trường vector — ví dụ 1: trường hằng</sub>

<p align="center"><kbd><img src="assets/nuoejn7ip1p.png" width="80%"></kbd></p>

> [!NOTE]
> Một ví dụ đầu tiên về vector field mà gs cho rằng có thể khá silly là
> F = 2i + 1j. Tức là vector không phụ thuộc x,y. Mà luôn = 2i + j
>
>
>
> HÌnh ảnh của nó là đây, tại điểm nào cũng vậy, vector luôn là 2i + j

<br>

<a id="node-qe7h6kh"></a>

##### Vector fields — example 2: field F = x i
<sub>Trường vector — ví dụ 2: trường F = x i</sub>

<p align="center"><kbd><img src="assets/34r9yvib2fm.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ thứ hai là vector field quy định bởi F = x × i (tức là không có j
> component, nên các vector chỉ song song với trục x)
>
>
>
> Thế thì có thể thấy x nhỏ thì F ngắn hơn, khi x tăng lên thì F dài hơn
> và  khi x âm thì vector F quay ngược chiều lại.
>
>
>
> Để hình ảnh của vector field này như vầy

<br>

<a id="node-6hhlw6k"></a>

###### Vector fields — note on sketching fields
<sub>Trường vector — lưu ý khi phác thảo trường vector</sub>

<p align="center"><kbd><img src="assets/p13gamtis9.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói thường thì ta chỉ muốn phác thảo sơ về hình
> dung của vector field chứ không cần vẽ chính xác vì đã
> có máy tính

<br>

<a id="node-dy8p776"></a>

###### Vector fields — example 3: radial field F = x i + y j
<sub>Trường vector — ví dụ 3: trường hướng tâm F = x i + y j</sub>

<p align="center"><kbd><img src="assets/tkr3ndaqh1k.png" width="80%"></kbd></p>

> [!NOTE]
> Qua ví dụ một vector field khác F = x × i + y × j. Thì hình
> ảnh nó là như này, vector tại x,y thì chính là vector (x,y)
> nhưng dời gốc về điểm (x,y) thôi

<br>

<a id="node-6soyou7"></a>

###### Vector fields — example 4: spin field F = -y i + x j
<sub>Trường vector — ví dụ 4: trường xoay F = -y i + x j</sub>

<p align="center"><kbd><img src="assets/eb2dee2q61v.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/pkf3greu0ij.png" width="80%"></kbd></p>

> [!NOTE]
> Qua vector field này, F = -y × i + x × j thì có nghĩa là tại (x,y) ta sẽ tương ứng
> với vector (-y, x) là vector bằng độ dài và vuông góc với (x,y) và ta dời
> vector đó về điểm (x,y)
>
>
>
> Để rồi hình ảnh của nó là như vầy, mô tả dòng chảy quanh gốc 0, với vận
> tốc góc (angular velocity) unit (cũng không quan trọng lắm)

<br>

<a id="node-4vxpcub"></a>

###### Work and line integrals — definition of work
<sub>Công và tích phân đường — định nghĩa công</sub>

<p align="center"><kbd><img src="assets/935oox1cnco.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ji1uezhj94.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/1s9ljqpkfpr.png" width="80%"></kbd></p>

> [!NOTE]
> ta học qua khái niệm CÔNG (WORK) VÀ LINE INTEGRAL. Đại khái gs cho biết
> trong vật lí Công của lực F tạo ra / khiến một object di chuyển một quãng đường
> Delta_r sẽ được tính bởi dot product giữa vector F và vector Delta_r
>
>
>
> Và như đã học vật lý phổ thông, công là đại lượng cho biết năng lượng cần thiết
> để thực hiện việc này

<br>

<a id="node-4du9qgg"></a>

###### Work and line integrals — definition of line integral
<sub>Công và tích phân đường — định nghĩa tích phân đường</sub>

<p align="center"><kbd><img src="assets/zgx6fkyez1.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/6q8k1kmfn7i.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì nếu object di chuyển trên quỹ đạo mà lực F sẽ khác nhau
> giữa các điểm khác nhau trên quỹ đạo. Thì ta cách tính là ta sẽ chia
> nhỏ quỹ  đạo thành các đoạn Δr. Và ta sẽ tính
>
>
>
> 1) TỔNG CỦA DOT PRODUCT CỦA CÁC VECTOR DELTA_R VÀ F.
>
>
>
> 2) VÀ TA SẼ TÍNH LIM CỦA CÁI NÀY  VỚI DELTA_R NHỎ DẦN VỀ 0
>
>
>
> Để rồi **công của lực trên cả quỹ đạo C** trở thành **tích phân trên
> quỹ đạo C [F dot product dr]**

<br>

<a id="node-x039k29"></a>

###### Work and line integrals — expressing dr via velocity
<sub>Công và tích phân đường — biểu diễn dr qua vận tốc</sub>

<p align="center"><kbd><img src="assets/3oiy144alie.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì  ta có thể viết Δr = Δr / Δr * Δt Thì (Δr
> / Δr) chính là ~ VELOCITY VECTOR dr/dt

<br>

<a id="node-qq05qfq"></a>

###### Work and line integrals — parametric formulation in t
<sub>Công và tích phân đường — công thức tham số theo t</sub>

<p align="center"><kbd><img src="assets/ib1aq28owxc.png" width="80%"></kbd></p>

> [!NOTE]
> Để rồi tích phân trở thành tích phân từ t1 đến t2 dot product của
> [F, (dr/dt).dt]
>
>
>
> Trong đó F = vector force, như đã biết sẽ tùy vào vị trí của điểm
> và do đó nó khi ta đang chuyển thành tích phân theo thời gian t (vì
> vị trí bây giờ sẽ phụ thuộc t) thì nó sẽ tùy vào t

<br>

<a id="node-wysqxqw"></a>

###### Work and line integrals — meaning of Riemann sum limit
<sub>Công và tích phân đường — ý nghĩa giới hạn tổng Riemann</sub>

<p align="center"><kbd><img src="assets/0clm6e5sj9d4.png" width="80%"></kbd></p>

> [!NOTE]
> một student thắc mắc, thì gs khẳng định đúng là ta sẽ tính limit khi
> Δt → 0 của Tổng [F. (Δr/Δt) Δt]
>
>
>
> Mang ý nghĩa là ta cắt quỹ đạo (trajectory) thành các đoạn Δr
> ngày càng nhỏ và tính tổng của các phép dot product giữa vector F
> và Δr
>
>
>
> Thì Δr nhỏ dần thì cũng là (velocity . Δt) với Δt nhỏ dần

<br>

<a id="node-ng6h29m"></a>

###### Parabola example (velocity) — problem statement
<sub>Ví dụ parabol (vận tốc) — đề bài</sub>

<p align="center"><kbd><img src="assets/eheipi6m1d9.png" width="80%"></kbd></p>

> [!NOTE]
> Ta qua một ví dụ (lấy ví dụ hồi nãy) vector field  = -y × i + x × j
>
>
>
> với quỹ đạo C: x = t, y = t² với t trong range [0,1]

<br>

<a id="node-eiakhnc"></a>

###### Parabola example (velocity) — trajectory description
<sub>Ví dụ parabol (vận tốc) — mô tả quỹ đạo</sub>

<p align="center"><kbd><img src="assets/pfpmtlyusy.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì trajectory x = t, y = t² với t trong range [0,1] chính là
> điểm sẽ có quỹ đạo là một đoạn của Parabola y = x² từ gốc
> 0 đến (1,1)
>
>
>
> Và như vậy cơ bản ta muốn tính Công (work) tạo bởi lực F khi
> di chuyển object trên quỹ đạo này.

<br>

<a id="node-6n16azz"></a>

###### Parabola example (velocity) — given data clarification
<sub>Ví dụ parabol (vận tốc) — làm rõ dữ kiện cho trước</sub>

<p align="center"><kbd><img src="assets/vt9mnbmwwdk.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs nói đại khái là nếu ta hỏi rằng tại sao ta có C như vậy thì câu hỏi
> đó sai. Vì F và c là hai phần của dữ liệu mà ta có. Tức là ta có F như vầy,
> và quỹ đạo như vầy, và ta cần tính công của lực khi khiến điểm di chuyển
> trên quỹ đạo như vậy

<br>

<a id="node-37eph9t"></a>

###### Parabola example (velocity) — setup of integral over t
<sub>Ví dụ parabol (vận tốc) — thiết lập tích phân theo t</sub>

<p align="center"><kbd><img src="assets/wvospgo6gns.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi như vậy ta cần tính tích phân (theo t) từ t = 0 đến t = 1,
> của F dot product với (velocity vector dr/dt * dt)

<br>

<a id="node-znek23i"></a>

###### Parabola example (velocity) — computing F and velocity dr/dt
<sub>Ví dụ parabol (vận tốc) — tính F và vector vận tốc dr/dt</sub>

<p align="center"><kbd><img src="assets/mapogy2df7.png" width="80%"></kbd></p>

> [!NOTE]
> Và với việc vector field định nghĩa F = - y × i + x × j tức là tại (x,y) thì
> vector F = (-y, x) ta thay x = t, y = t² thì ta có F = <-t², t>
>
>
>
> Và x=t thì dx = dt ⇔ dx/dt = 1
>
>
>
> Cái này dựa trên Implicit differentiation nếu f là hàm theo x: f(x) thì
> df = f'(x)dx
>
>
>
> thì tương tự x là hàm theo t: x(t) = t ta có dx = x'(t)dt = 1 × dt
>
>
>
> và y = t² nên dy = 2tdt ⇔ dy /dt = 2t
>
>
>
> vậy dr/dt (chú ý, nhớ rằng nó là VELOCITY VECTOR - SẼ CÓ
> HAI COMPONENT LÀ DX/DT VÀ DY/DT)
>
>
>
> Sẽ là: <1, 2t>

<br>

<a id="node-tl6j4lk"></a>

###### Parabola example (velocity) — evaluation of integral
<sub>Ví dụ parabol (vận tốc) — tính toán tích phân</sub>

<p align="center"><kbd><img src="assets/pvnhhgalnkn.png" width="80%"></kbd></p>

> [!NOTE]
> Và dot product F và velocity ta có t². Tích phân từ 0 đến 1
> của t²dt = nguyên hàm của t² | 0:1 = (1/3)t³ | 0: 1= 1/3

<br>

<a id="node-qyza8x8"></a>

###### Parabola example (velocity) — question on integrating over r
<sub>Ví dụ parabol (vận tốc) — câu hỏi về tích phân theo r</sub>

<p align="center"><kbd><img src="assets/z1pclt7p15l.png" width="80%"></kbd></p>

> [!NOTE]
> Có câu hỏi là sao không tính dot product của F và dr (và
> integrate) theo r thì gs nói ta không biết cách làm theo kiểu đó, vì
> r là position vector

<br>

<a id="node-bfq8yp7"></a>

###### Parabola example (velocity) — line integral versus differential equations
<sub>Ví dụ parabol (vận tốc) — tích phân đường so với phương trình vi phân</sub>

<p align="center"><kbd><img src="assets/co9ozat2n7i.png" width="80%"></kbd></p>

> [!NOTE]
> gs trả lời một câu hỏi của student nội dung đại khái là trong tình
> huống ở đây, ta chỉ cố gắng tính Công của lực tác động lên một
> object di chuyển với quỹ đạo cho trước. Chứ ta không (mặc dù có
> thể) xét đến việc tìm ra quỹ đạo dựa trên lực tác động - đây là bài
> toán khác, liên quan đến giải phương trình vi phân mà ta có thể học
> trong 1803

<br>

<a id="node-951vhyr"></a>

###### Differential form — representation as M dx + N dy
<sub>Dạng vi phân — biểu diễn dưới dạng M dx + N dy</sub>

<p align="center"><kbd><img src="assets/j6jr7fi73ve.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp gs sẽ nói về một cách giải khác, liên quan đến việc dùng trực
> tiếp (vector) dr thay vì chuyển thành [vector velocity dr/dt nhân với
> dt]
>
>
>
> Cách làm này, ta có gọi dr là vector có hai component là dx, dy.
>
>
>
> Thì tích phân trên C của dot product(F, dr) sẽ trở thành tích phân trên C 
> của (Mdx + Ndy)
>
>
>
> Thế thì, gs nói rằng, đại khái là tích phân này trông qua thì có vẻ là tích
> phân của 2 biến x, y. Nhưng thực chất dựa trên một quỹ đạo C thì x,y liên
> quan nhau. Do đó thực ra tích phân này chỉ là của 1 variable và ta sẽ 
> chuyển tích phân này về 1 variable x., hoặc y hoặc t

**🔗 See also:** [Closed path example — expanding dot product into differential form](./lec_20_path_independence_conservative_field.md#node-k0h00k7)

<br>

<a id="node-tk2z3ke"></a>

###### Differential form — setting up -y dx + x dy
<sub>Dạng vi phân — thiết lập -y dx + x dy</sub>

<p align="center"><kbd><img src="assets/h9wh77pesiq.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/wad1fmv5rpn.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì phương pháp ta sẽ làm đó là, thể hiện x, y dưới dạng
> single variable t và thế vào. Ghi lại tích phân Fdr theo  cách
> trên F = <M,N> = <-y, x> (do cho F = -y × i + x × j) ta có tích phân
> của -ydx + xdy.

<br>

<a id="node-4wukbt0"></a>

###### Differential form — substitution using differentials
<sub>Dạng vi phân — thay thế bằng vi phân</sub>

<p align="center"><kbd><img src="assets/0b91wkvb8nn6.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi thì từ x = t, y = t², như hồi nãy ta dùng implicit
> differentiation cho ta dx = dt và dy = 2tdy thế vào tích phân ta
> có tích phân (over C) của -t²dt + t × dtdt

<br>

<a id="node-t80w281"></a>

###### Differential form — evaluation result
<sub>Dạng vi phân — kết quả tính toán</sub>

<p align="center"><kbd><img src="assets/q6wtr8kgdco.png" width="80%"></kbd></p>

> [!NOTE]
> Và giải tiếp y như
> hồi nãy ra 1/3

<br>

<a id="node-28puw8s"></a>

###### Differential form — choice of parameter
<sub>Dạng vi phân — lựa chọn tham số</sub>

<p align="center"><kbd><img src="assets/e7hpvmhpy7b.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/eny3ewk62es.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy phương pháp là cho quỹ đạo c thì ta cần thể hiện x, y theo
> cùng 1 parameter và ta sẽ chọn parameters nào (ở đây là t)
>
>
>
> Gs nói rằng ta có thể chọn x = sin(θ) y = sin(θ) ² nhưng trong
> trường hợp này sẽ rất khó làm (not practical) (đã nói là ta chọn, nên ta
> cần phải chọn parameter để express x, y sao cho hợp lý)
>
>
>
> Hoặc ta có thể express y theo x và tính integral này theo x.

<br>

<a id="node-xsvyv88"></a>

###### Differential form — general reduction to single variable
<sub>Dạng vi phân — quy tắc tổng quát đưa về một biến</sub>

<p align="center"><kbd><img src="assets/nxcoi5reb9.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nhắc lại vừa rồi là cách general để làm line integral: ta tìm cách
> express mọi parameters bởi một parameter nào đó và từ đó ta có
> một integral theo single parameter duy nhất để tính

<br>

<a id="node-c6miztr"></a>

###### Geometric form — unit tangent vector T and arc length ds
<sub>Dạng hình học — vector tiếp tuyến đơn vị T và độ dài cung ds</sub>

<p align="center"><kbd><img src="assets/ucs6m3er2gk.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói qua cách tiếp cận hình học của vấn đề này. Đầu tiên gs muốn
> ta ôn lại về ý nghĩa của dr.
>
>
>
> Đó là bắt đầu từ Δr là một vector thể hiện sự thay đổi rất nhỏ của
> object trên quỹ đạo, thì ta đã biết ở bài trước, rằng khi chia nhỏ quỹ
> đạo ra thành những phần rất nhỏ Δr → 0, thì vector Δr có
> thể coi như trùng với phương của tiếp tuyến của quỹ đạo tại điểm
> đang xét. gọi T là vector tiếp tuyến đơn vị (unit tangent vector) thì ta
> có Δr trùng phương với T^ (đương nhiên có độ lớn = 1)
>
>
>
> Còn độ lớn của Δr thì bằng Δs với s là chiều dài của quỹ
> đạo

<br>

<a id="node-xrok2hk"></a>

###### Geometric form — expressing dr as T ds
<sub>Dạng hình học — biểu diễn dr thành T ds</sub>

<p align="center"><kbd><img src="assets/j1arfjtezs.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó dr  = <dx, dy> = T^.ds (dấu mũ của T thể hiện là vector
> đơn vị, giống như i^, j^ vậy)
>
>
>
> là vector mà trùng phương với tangent và có độ lớn bằng ds

<br>

<a id="node-iaqm1ru"></a>

###### Geometric form — connection to velocity vector
<sub>Dạng hình học — liên hệ với vector vận tốc</sub>

<p align="center"><kbd><img src="assets/j28wy8r2n7f.png" width="80%"></kbd></p>

> [!NOTE]
> Hoặc là có thể hiểu theo cách khác chia dr cho dt ta có dr/dt là
> velocity vector, khi đó tương ứng sẽ là T^. ds/dt mang ý nghĩa:
> velocity vector sẽ cùng phương với vector tiếp tuyến tại điểm đang
> xét với độ lớn là ds/dt chính là "đạo hàm của "độ dài quãng đường"
> đối với thời gian" - thì chính là độ lớn vận tốc.

<br>

<a id="node-7m0y0u0"></a>

###### Geometric form — tangential component integral ∫ (F · T) ds
<sub>Dạng hình học — tích phân thành phần tiếp tuyến ∫ (F · T) ds</sub>

<p align="center"><kbd><img src="assets/s0unsglqid.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, tích phân (over C) F.dr có thể trở thành (hoặc được tính
> theo cách khác) tích phân (over C) {F dot product với T^} ds với ý
> nghĩa là ta sẽ project vector force F lên hướng / phương của tiếp
> tuyến tại đó và integrate nó dọc theo (along) the curve

<br>

<a id="node-g4lwpoy"></a>

###### Radial field on circle — problem setup and physical intuition
<sub>Trường hướng tâm trên đường tròn — thiết lập bài toán và trực giác vật lý</sub>

<p align="center"><kbd><img src="assets/ym9nzreo6oj.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là gs cho rằng làm theo cách này sẽ phát huy ưu điểm khi quỹ
> đạo và vector field có liên hệ hình học với nhau. Lấy ví dụ ta có quỹ
> đạo (trajectory) C là (đi theo) đường tròn bán kính a tâm tại gốc tọa
> độ và đi theo hướng ngược chiều kim đồng hồ. Còn vector field F =
> x × i^ + y × j^ là vector field mà ta đã nói ở đầu bài
>
>
>
> Gs nói khi dùng line integral để tính công của lực F đối với object di
> chuyển theo quỹ đạo này thì nếu ta nắm / nhớ vật lí thì ta sẽ expect
> / dự đoán nó bằng 0, Vì lực luôn vuông góc với hướng di chuyển

<br>

<a id="node-uusoi64"></a>

###### Radial field on circle — orthogonality of F and T
<sub>Trường hướng tâm trên đường tròn — tính trực giao của F và T</sub>

<p align="center"><kbd><img src="assets/3crkrbkktso.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì trong trường hợp này, tại một điểm bất kì trên
> quỹ đạo, ta có vector T - vector tiếp tuyến sẽ vuông
> góc với vector với vector lực F.

<br>

<a id="node-ip1y3r9"></a>

###### Radial field on circle — evaluation via geometric insight
<sub>Trường hướng tâm trên đường tròn — tính toán nhờ nhận xét hình học</sub>

<p align="center"><kbd><img src="assets/0nd8g6sadt5k.png" width="80%"></kbd></p>

> [!NOTE]
> do đó dot product của vector F và T là bằng 0 nên integral over c của F.
> T. ds dĩ nhiên là bằng 0
>
>
>
> Đây là ví dụ cho thấy trong bài toán cụ thể này khi ta có liên hệ hình học
> giữa vector field F và trajectory (F vuông góc với quỹ đạo) thì việc tính
> line integral theo cách này dễ hơn rất nhiều (mặc dù nếu ta tính theo
> cách 2, đó là express x, y theo parameter nào đó chẳng hạn như
> sin(θ) và cos(θ) thì ta cũng sẽ cho ra kết quả như vậy như cách
> kia rõ ràng là nhanh nhất

<br>

<a id="node-iste2ro"></a>

###### Rotational field on circle — parallel field and magnitude
<sub>Trường xoay trên đường tròn — trường song song và độ lớn</sub>

<p align="center"><kbd><img src="assets/xhae997123j.png" width="80%"></kbd></p>

> [!NOTE]
> Cuối cùng làm một ví dụ: Cùng quỹ đạo C, nhưng vector field F khác
> F = -y × i^ + x × j^
>
>
>
> Lúc này vector F song song với vector T, nên ta đã biết F.T = |F|.|T|.
> cos(góc giữ chúng) = |F|*1 × 1 = |F|
>
>
>
> Và |F| = a (vì component của F là -y, x nên |F| = sqrt[(-y)² + x²]
> = sqrt r² = r = a

<br>

<a id="node-nub0qdr"></a>

###### Rotational field on circle — geometric evaluation via circumference
<sub>Trường xoay trên đường tròn — tính toán hình học qua chu vi</sub>

<p align="center"><kbd><img src="assets/um4vb89ljz.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/i98dwhucjjq.png" width="80%"></kbd></p>

> [!NOTE]
> Do đó tích phân over C của F. T ds trở thành tích phân over c a ds
>
>
>
> Với a là constant đưa ra ngoài ta còn **tích phân over c ds
>
>
>
> và tích phân trên quỹ đạo c của ds thí CHÍNH LÀ CHIỀU DÀI 
> QUỸ ĐẠO c → 2π × a
>
>
>
> Vậy kết quả là 2π × a²**

<br>

<a id="node-da2rqh7"></a>

###### Rotational field on circle — alternative evaluation using angle θ
<sub>Trường xoay trên đường tròn — cách tính thay thế dùng góc θ</sub>

<p align="center"><kbd><img src="assets/g3jrr5xwbpe.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/903a9n7kp79.png" width="80%"></kbd></p>

> [!NOTE]
> Hoặc nếu tính bằng cách '2' đó là thể hiện x, y theo θ  ta sẽ có tích
> phân over c -ydx + xdy = tích phân từ 0 đến 2π của a²(sin² θ
> +cos² θ) dθ = a² tích phân 0:2π dθ = a² 2π

<br>

