# Lec 18: Change Of Variables

📊 **Progress:** `34` Notes | `36` Screenshots | `7` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**35 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 35 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Motivation and example 1 — Area of an ellipse** · Động lực và ví dụ 1 — Diện tích hình elip |
| 1 | [Area of ellipse — problem setup and equation](#node-txxjkmw)<br><sub>Diện tích elip — đặt bài toán và phương trình</sub> |
| 2 | [Area of ellipse — substituting u = x/a and v = y/b](#node-mj0q8sz)<br><sub>Diện tích elip — đổi biến u = x/a và v = y/b</sub> |
| 3 | [Area of ellipse — computing area of unit circle](#node-e7nj63h)<br><sub>Diện tích elip — tính diện tích hình tròn đơn vị</sub> |
| | **Linear change of variables and area scaling** · Đổi biến tuyến tính và tỉ lệ co giãn diện tích |
| 4 | [Linear transformation — motivation and area scaling factor](#node-05ewj8j)<br><sub>Biến đổi tuyến tính — động lực và hệ số co giãn diện tích</sub> |
| 5 | [Linear transformation — geometry: rectangle maps to parallelogram](#node-c0n1gwy)<br><sub>Biến đổi tuyến tính — hình học: hình chữ nhật thành hình bình hành</sub> |
| 6 | [Linear transformation — position independence of area scaling](#node-5h338mi)<br><sub>Biến đổi tuyến tính — tỉ lệ diện tích không phụ thuộc vị trí</sub> |
| 7 | [Linear transformation — image of unit square](#node-9yl56i1)<br><sub>Biến đổi tuyến tính — ảnh của hình vuông đơn vị</sub> |
| 8 | [Linear transformation — parallelogram area via 2x2 determinant](#node-x4fkrnp)<br><sub>Biến đổi tuyến tính — diện tích hình bình hành qua định thức</sub> |
| 9 | [Linear transformation — uniform scaling factor of 5](#node-qujxq4h)<br><sub>Biến đổi tuyến tính — hệ số co giãn đồng nhất bằng 5</sub> |
| 10 | [Linear transformation — substituting dx dy with (1/5) du dv](#node-20ozabr)<br><sub>Biến đổi tuyến tính — thay dx dy bằng (1/5) du dv</sub> |
| | **General transformations — Linear approximation and area factor** · Biến đổi tổng quát — Xấp xỉ tuyến tính và tỉ lệ diện tích |
| 11 | [General transformation — linear approximation using partial derivatives](#node-rqd8oib)<br><sub>Biến đổi tổng quát — xấp xỉ tuyến tính dùng đạo hàm riêng</sub> |
| 12 | [General transformation — local dependence of scaling factor](#node-jixeuxa)<br><sub>Biến đổi tổng quát — sự phụ thuộc cục bộ của hệ số co giãn</sub> |
| 13 | [General transformation — determinant as area scaling factor](#node-gqfi34x)<br><sub>Biến đổi tổng quát — định thức là hệ số co giãn diện tích</sub> |
| 14 | [General transformation — transformation of basis edge vectors](#node-0jb0hwz)<br><sub>Biến đổi tổng quát — biến đổi các vector cạnh cơ sở</sub> |
| 15 | [General transformation — continuation of area derivation](#node-1ag0xsj)<br><sub>Biến đổi tổng quát — tiếp tục phép dẫn xuất diện tích</sub> |
| 16 | [General transformation — area ratio equals determinant of matrix](#node-nmh8hj9)<br><sub>Biến đổi tổng quát — tỉ lệ diện tích bằng định thức ma trận</sub> |
| 17 | [General transformation — summary of relation between dx dy and du dv](#node-bcpr8kd)<br><sub>Biến đổi tổng quát — tổng kết mối liên hệ giữa dx dy và du dv</sub> |
| | **The Jacobian determinant** · Định thức Jacobian |
| 18 | [Jacobian — definition and notation of Jacobian matrix](#node-b6qw1su)<br><sub>Jacobian — định nghĩa và ký hiệu ma trận Jacobian</sub> |
| 19 | [Jacobian — absolute value of Jacobian in area elements](#node-31vosv7)<br><sub>Jacobian — trị tuyệt đối của Jacobian trong phần tử diện tích</sub> |
| 20 | [Jacobian — clarifying notation: matrix vs determinant](#node-xj8shj6)<br><sub>Jacobian — phân biệt ký hiệu: ma trận và định thức</sub> |
| | **Jacobian in polar coordinates and inverse property** · Jacobian trong tọa độ cực và tính chất nghịch đảo |
| 21 | [Polar coordinates & inverse — recalling polar area element r dr dtheta](#node-0sfg1q7)<br><sub>Tọa độ cực và nghịch đảo — nhắc lại phần tử diện tích r dr dtheta</sub> |
| 22 | [Polar coordinates & inverse — deriving r via Jacobian determinant](#node-0tdkvht)<br><sub>Tọa độ cực và nghịch đảo — dẫn xuất r qua định thức Jacobian</sub> |
| 23 | [Polar coordinates & inverse — conclusion: dx dy = r dr dtheta](#node-l52ex83)<br><sub>Tọa độ cực và nghịch đảo — kết luận: dx dy = r dr dtheta</sub> |
| 24 | [Polar coordinates & inverse — inverse property of Jacobians](#node-aejy7q1)<br><sub>Tọa độ cực và nghịch đảo — tính chất nghịch đảo của Jacobian</sub> |
| 25 | [Polar coordinates & inverse — using reciprocal Jacobian and non-constant factor](#node-ye92fwr)<br><sub>Tọa độ cực và nghịch đảo — dùng nghịch đảo Jacobian và hệ số biến thiên</sub> |
| | **Example — Change of variables with u = x, v = xy** · Ví dụ — Đổi biến với u = x, v = xy |
| 26 | [Integral example (u=x, v=xy) — problem statement and motives](#node-9hkul8n)<br><sub>Ví dụ tích phân (u=x, v=xy) — đề bài và mục đích đổi biến</sub> |
| 27 | [Integral example (u=x, v=xy) — step 1: computing Jacobian](#node-ks1morg)<br><sub>Ví dụ tích phân (u=x, v=xy) — bước 1: tính Jacobian</sub> |
| 28 | [Integral example (u=x, v=xy) — step 2: rewriting the integrand](#node-s5d815o)<br><sub>Ví dụ tích phân (u=x, v=xy) — bước 2: biểu diễn hàm dưới tích phân</sub> |
| 29 | [Integral example (u=x, v=xy) — form of the new integral](#node-gktt8fd)<br><sub>Ví dụ tích phân (u=x, v=xy) — dạng của tích phân mới</sub> |
| 30 | [Integral example (u=x, v=xy) — method 1: fixing v as constant](#node-k94gaqp)<br><sub>Ví dụ tích phân (u=x, v=xy) — cách 1: cố định v là hằng số</sub> |
| 31 | [Integral example (u=x, v=xy) — level curves of v as hyperbolas](#node-257ujwa)<br><sub>Ví dụ tích phân (u=x, v=xy) — đường mức của v là các hypebol</sub> |
| 32 | [Integral example (u=x, v=xy) — determining inner lower bound u = v](#node-1d5wq90)<br><sub>Ví dụ tích phân (u=x, v=xy) — xác định cận dưới tích phân trong u = v</sub> |
| 33 | [Integral example (u=x, v=xy) — determining inner upper bound u = 1](#node-mcl3p4h)<br><sub>Ví dụ tích phân (u=x, v=xy) — xác định cận trên tích phân trong u = 1</sub> |
| 34 | [Integral example (u=x, v=xy) — determining outer bounds for v](#node-0d06mqr)<br><sub>Ví dụ tích phân (u=x, v=xy) — xác định cận tích phân ngoài cho v</sub> |
| 35 | [Integral example (u=x, v=xy) — method 2: mapping boundary curves](#node-c26717t)<br><sub>Ví dụ tích phân (u=x, v=xy) — cách 2: ánh xạ các đường biên</sub> |

</details>

---

<a id="node-plxeww9"></a>

<br>

<a id="node-txxjkmw"></a>

## Area of ellipse — problem setup and equation
<sub>Diện tích elip — đặt bài toán và phương trình</sub>

<p align="center"><kbd><img src="assets/351z3hrdn0a.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ta sẽ học về **Change variables** trong bài toán **tính double
> integral**. Đầu tiên là ví dụ 1, ta cần dùng double integral để t**ính diện
> tích của hình elip** có hai t**ham số a,b**. Phương trình của elip là **(x/a)²
> + (y/b)² = 1**
>
>
>
> Điều này cũng có nghĩa là **những điểm bên trong elip** sẽ có **(x/a)²
> + (y/b)² < 1**

<br>

<a id="node-mj0q8sz"></a>

### Area of ellipse — substituting u = x/a and v = y/b
<sub>Diện tích elip — đổi biến u = x/a và v = y/b</sub>

<p align="center"><kbd><img src="assets/qj2a5lbyic.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại khái là **để tính diện tích elip**, theo ứng dụng của tích phân
> kép bài trước ta đã biết là có thể dùng để tính diện tích) ta có:
>
>
>
> **Diện tích = Tích phân kép trong vùng R của 1 × dx × dy với R được định
> nghĩa bởi (x/a)² + (y/b)² < 1**
>
>
>
> Và ta có thể **tìm bound của inner integral** bằng cách **giải x theo y**
> và bound của outer integral là **number**
>
>
>
> Tuy nhiên ta có thể thấy, nó sẽ khá (dài dòng và khó) nasty. Thay vào đó
> ta có thể nghĩ đến việc dùng **Polar** coordinates. Thì ở đây **cũng
> không được**,  vì đây **không phải hình tròn** mà là hình elip.
>
>
>
> Do đó gs mới **làm động tác change variable** (mà ông nói thêm viêc
> **chuyển qua Polar coordinate** **cũng là change variable** nhưng **còn
> nhiều kiểu khác** nữa mà ta sẽ học ở bài này)
>
>
>
> Thế thì đặt **(x/a) = u** ta sẽ có **du = dx/a**, **(y/b) = v**, ta sẽ có **dv = dy / b**
>
>
>
> Và từ đó **vùng R được định nghĩa theo u**, **v** là **(u² + v²) < 1**
>
>
>
> Và **dudv = dxdy/ab** nên **dxdy = ab × dudv**
>
>
>
> Từ đó diện tích ta cần tính **tích phân kép trong vùng R = u²+v²<1
> của ab × dudv**

<br>

<a id="node-e7nj63h"></a>

#### Area of ellipse — computing area of unit circle
<sub>Diện tích elip — tính diện tích hình tròn đơn vị</sub>

<p align="center"><kbd><img src="assets/56aspe3pfyi.png" width="80%"></kbd></p>

> [!NOTE]
> Vì **ab là constant** nên **đưa ra ngoài** ta còn:
>
>
>
> tích phân kép trong vùng u²+v²<1 của dudv
>
>
>
> Và nó trở thành / **chính là bài toán tính diện tích của hình tròn bán
> kính 1**: tích phân kép trong vùng x²+y²<1 dxdy, mà ta đã tính ở
> bài trước ra kết quả là **pi** 
>
>
>
> (Mà để tính thì ta sẽ chuyển sang polar coordinate để thành tích
> phân 0 đến pi tích phân 0 1 của r dr d_θ)
>
>
>
> **Vậy đáp án là ab × pi**

<br>

<a id="node-05ewj8j"></a>

##### Linear transformation — motivation and area scaling factor
<sub>Biến đổi tuyến tính — động lực và hệ số co giãn diện tích</sub>

<p align="center"><kbd><img src="assets/ftxg4domdfb.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/8yhyprl91p6.png" width="80%"></kbd></p>

> [!NOTE]
> Khái quát lên, **khi đổi biến** (change variable) ta **cần tìm scaling factor giữa dxdy và dudv**. 
>
>
>
> Lấy ví dụ 2 với u = 3x - 2y, v = x + y.
>
>
>
> Gs nói thêm đại khái là **lí do ta muốn đổi biến** có thể là **vì đơn giản hóa vấn đề**
> hoặc là **đơn giản hóa ranh giới** của tích phân (integral bound)
>
>
>
> Vậy việc ta **cần tìm scaling factor giữa dxdy và dudv** hay giữa **dA và dA' (=dudv)**

<br>

<a id="node-c0n1gwy"></a>

###### Linear transformation — geometry: rectangle maps to parallelogram
<sub>Biến đổi tuyến tính — hình học: hình chữ nhật thành hình bình hành</sub>

<p align="center"><kbd><img src="assets/r3lj6r9447.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại khái là ta sẽ p**hân tích relation giữa ΔA và ΔA'**.
>
>
>
> Biểu diễn **bằng hình học** thì là khi change variable **từ x, y sang u,
> v** thì **ΔA từ hình chữ nhật** trở thành **hình bình hành ΔA'** 
>
>
>
> Ví dụ như từ **u = 3x - 2y**, **v = x + y** ta có thể thấy rằng:
>
>
>
> **Rate of change của u w.r.t y** là **bằng** **-2,** và nó **không phụ
> thuộc x**
>
>
>
> (Ý là partial u / partial y = -2, trong lecture 2 của 18.01 ta đã học một
> góc nhìn / định nghĩa / cách hiểu thứ 2 của derivative: là rate of change
> tức là tỉ lệ của [khoảng thay đổi của u] / [khoảng thay đổi của y])
>
>
>
> Điều này có nghĩa là **dù x bằng bao nhiêu** thì khi **y thay đổi
> Δy** thì **u luôn thay đổi (-2) × Δy.**
>
>
>
> Do đó gs nói vì vậy mà đại khái là, **hai cạnh Δy của hình chữ
> nhật** sẽ **trở thành hai cạnh bằng nhau và song song của hình bình
> hành** (nếu chưa hiểu thì chú ý rằng, đã nói rate of change của u đối với
> y không phụ thuộc x, nên dù cái cạnh mà song song với trục y có nằm
> ở đâu (theo x), hay cụ thể là hai cạnh bên (song song trục y) của hình 
> chữ nhật sẽ đều tạo ra hai cạnh vẫn song song và bằng nhau trong hình
> bình hành deltaA' (góc vuông có thể bị thay đổi để trở thành hình bình
> hành, nhưng hai cạnh đối vẫn bằng nhau, và từ đó trở thành hình bình
> hành)

<br>

<a id="node-5h338mi"></a>

###### Linear transformation — position independence of area scaling
<sub>Biến đổi tuyến tính — tỉ lệ diện tích không phụ thuộc vị trí</sub>

<p align="center"><kbd><img src="assets/q1kafvwdha.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi thế thì ta **cần tìm liên hệ giữa ΔA và ΔA**': Thì gs cho rằng
> ta biết p**hép biến đổi này nó không phụ thuộc vị trí của ΔA**. Ví dụ
> nếu **ΔA nằm chỗ khác** thì phép biến đổi tuyến tính cũng sẽ cho ra
> **ΔA' cùng diện tích** nhưng **nằm chỗ khác**.
>
>
>
> **Do đó** gs cho rằng ta **có thể dùng một ΔA đơn giản nhất**, để
> **xem thử ΔA' có diện tích bao nhiêu** từ đó ta **SUY RA CONSTANT
> FACTOR** liên kết detla_A và ΔA'

<br>

<a id="node-9yl56i1"></a>

###### Linear transformation — image of unit square
<sub>Biến đổi tuyến tính — ảnh của hình vuông đơn vị</sub>

<p align="center"><kbd><img src="assets/69owyb5b47a.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì **ΔA đơn giản nhất chính là unit square**. Đương nhiên là ta
> biết diện tích là 1
>
>
>
> Và **thông qua phép đổi biến** u = 3x - 2y, v = x + y ta thấy **unit square
> trong xy coordinate** trở thành **hình bình hành như vầy trong u,v
> coordinate.
>
>
>
> Và chỉ cần tính diện tích của hình bình hành thì nó chính là constant
> factor (giữa dA và dA')**

<br>

<a id="node-x4fkrnp"></a>

###### Linear transformation — parallelogram area via 2x2 determinant
<sub>Biến đổi tuyến tính — diện tích hình bình hành qua định thức</sub>

<p align="center"><kbd><img src="assets/06shs0uhlo5t.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ bài 2, ta đã biết determinant của hai vector sẽ là diện tích hình
> bình hành diện tích của hình bình hành này **có thể được tính bởi
> determinant của hai vector cạnh** của nó, ta lấy vector (-2, 1) và (3,
> 1). Tính ra kết quả là 5

**🔗 See also:** [2D determinant — definition and parallelogram area](./lec_2_determinant_cross_product.md#node-wc2svhz)

<br>

<a id="node-qujxq4h"></a>

###### Linear transformation — uniform scaling factor of 5
<sub>Biến đổi tuyến tính — hệ số co giãn đồng nhất bằng 5</sub>

<p align="center"><kbd><img src="assets/u7pv0d1owgt.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs cho rằng **dù lấy ΔA là hình rectangle nào** thì **ΔA'
> cũng có diện tích gấp 5 lần**

<br>

<a id="node-20ozabr"></a>

###### Linear transformation — substituting dx dy with (1/5) du dv
<sub>Biến đổi tuyến tính — thay dx dy bằng (1/5) du dv</sub>

<p align="center"><kbd><img src="assets/37xnbr044io.png" width="80%"></kbd></p>

> [!NOTE]
> Do đó **dudv = 5dxdv**, nên khi chuyển double integral từ
> x, y sang u, v thì ta sẽ **thay dxdy bằng (1/5)dudv**.
>
>
>
> Đương nhiên **function trong tích phân cũng theo u, v** và
> **bound của integral** cũng vậy.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú nắm rất chuẩn quy tắc đổi biến và diện tích vi phân trong tích phân kép, chỉ có một lỗi đánh máy nhỏ ở công thức liên hệ.
>
> **🟡 Minor issues**
>
> **1.** *"Do đó dudv = 5dxdv"*
>
> Lỗi gõ nhầm '5dxdv' thay vì '5dxdy'. Tuy nhiên vế sau bạn vẫn hiểu đúng bản chất là thay 'dxdy' bằng '(1/5)dudv'.
>
>
> **✓ Strengths**
> - Hiểu chính xác cách biến đổi vi phân diện tích dxdy sang (1/5)dudv khi chuyển đổi hệ tọa độ.
> - Nhớ rõ việc phải chuyển đổi đồng thời cả hàm dưới dấu tích phân và cận tích phân sang biến mới (u, v).
>
> **💡 Deeper notes**
> - Về mặt tổng quát, hệ số 5 ở đây chính là giá trị tuyệt đối của định thức Jacobian |J| = |∂(u,v)/∂(x,y)|, do đó dx dy = (1/|J|) du dv = (1/5) du dv.

<br>

<a id="node-rqd8oib"></a>

###### General transformation — linear approximation using partial derivatives
<sub>Biến đổi tổng quát — xấp xỉ tuyến tính dùng đạo hàm riêng</sub>

<p align="center"><kbd><img src="assets/hq6hljmvkv9.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/2rn717pdcrb.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta đã biết **nếu f là function theo x, y** thì **TOTAL DIFFERENTIAL**
> cho ta:
>
>
>
> **df = f_x × dx + f_y × dy**.
>
>
>
> Và khi **thay df, dx, dy** bằng **Δf, Δx, Δy** ta sẽ có
> **LINEAR APPROXIMATION**:
>
>
>
> **Δf ≈ f_x × Δx + f_y × Δy**
>
>
>
> Thì ở đây ta có **f = u(x,y)** và **v = v(x,y)** nên
>
>
>
> **Δu ≈ u_x × Δx + u_y × Δy**
>
>
>
> **Δv ≈ v_x × Δx + v_y × Δy**
>
>
>
> Viết thành **dạng** **matrix** thì:
>
>
>
> [Δu, Δv] ≈ matrix [u_x, u_y; v_x, v_y] . [Δx, Δy]

**🔗 See also:** [Total differential — definition: df = f_x dx + f_y dy + f_z dz](./lec_11_differentials_chain_rule.md#node-ibo13sv) · [General transformation — continuation of area derivation](#node-1ag0xsj)

<br>

<a id="node-jixeuxa"></a>

###### General transformation — local dependence of scaling factor
<sub>Biến đổi tổng quát — sự phụ thuộc cục bộ của hệ số co giãn</sub>

<p align="center"><kbd><img src="assets/7npcstx8wmw.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy thì gs nói điều vừa rồi (hai linear approximate equation xấp xỉ 
> Δu, Δv theo Δx và Δt) cho ta thấy là: **diện tích của
> hình bình hành uv** (kết quả transform từ hình chữ nhật Δx,
> Δy sẽ **phụ thuộc bởi partial derivative của u, v w.r.t x, y: tức
> u_x, u_y, v_x, v_y**
>
>
>
> Và tùy vào các điểm (x, y) khác nhau thì u_x, u_y, v_x, v_y có thể 
> khác nhau (nếu như chúng là các function theo x, y) khi đó **scaling
> factor giữa ΔA và ΔA' sẽ khác nhau phụ thuộc x, y**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chuẩn trực giác hình học: phép xấp xỉ tuyến tính biến hình chữ nhật thành hình bình hành và hệ số co giãn diện tích phụ thuộc cục bộ vào các đạo hàm riêng tại từng điểm (x, y). Có một lỗi gõ nhầm nhỏ (ghi nhầm Δt thay vì Δy).
>
> **🟡 Minor issues**
>
> **1.** *"theo Δx và Δt"*
>
> Lỗi gõ nhầm ký hiệu biến: trong bài toán biến đổi từ mặt phẳng (x, y) sang (u, v), hệ phương trình xấp xỉ là theo Δx và Δy, không phải Δt.
>
>
> **✓ Strengths**
> - Hiểu chính xác bản chất phép xấp xỉ tuyến tính cục bộ biến một hình chữ nhật nhỏ bên hệ tọa độ (x, y) thành một hình bình hành bên hệ (u, v).
> - Nắm vững ý niệm rằng ma trận đạo hàm riêng biến thiên theo từng điểm (x, y), do đó hệ số co giãn diện tích (scaling factor) cũng mang tính cục bộ.
>
> **💡 Deeper notes**
> - Hệ số co giãn diện tích cụ thể giữa hình bình hành và hình chữ nhật chính là trị tuyệt đối của định thức Jacobian: |det(J)| = |u_x v_y - u_y v_x|.

<br>

<a id="node-gqfi34x"></a>

###### General transformation — determinant as area scaling factor
<sub>Biến đổi tổng quát — định thức là hệ số co giãn diện tích</sub>

<p align="center"><kbd><img src="assets/7phyxo4qcy7.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là gs nhấn mạnh một kiến thức quan trọng. Đó đại khái nói
> là khi một phép linear transformation thì **DETERMINANT CỦA
> TRANSFORMATION MATRIX CHÍNH LÀ SCALING FACTOR CỦA
> AREA**
>
> Quay lại sau, kết nối với 1806 về kiến
> thức liên quan tới cái này

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú đã nắm đúng bản chất hình học quan trọng nhất của định thức: thể hiện mức độ co giãn diện tích qua phép biến đổi tuyến tính.
>
> **🟡 Minor issues**
>
> **1.** *"DETERMINANT CỦA TRANSFORMATION MATRIX CHÍNH LÀ SCALING FACTOR CỦA AREA"*
>
> Chính xác hơn, hệ số tỉ lệ diện tích là giá trị tuyệt đối của định thức (|det|). Dấu âm của định thức (nếu có) thể hiện phép biến đổi làm đảo ngược hướng (orientation) của không gian.
>
>
> **✓ Strengths**
> - Nắm bắt chuẩn xác trực giác hình học then chốt mà giảng viên nhấn mạnh trong bài học đổi biến số.
> - Chủ động liên hệ mở rộng kiến thức với môn Đại số tuyến tính (MIT 18.06).
>
> **💡 Deeper notes**
> - Trong công thức đổi biến tích phân nhiều biến, thừa số Jacobian luôn được đặt trong dấu giá trị tuyệt đối (|det(J)|) do diện tích hoặc thể tích phần tử vi phân luôn không âm.

<br>

<a id="node-0jb0hwz"></a>

###### General transformation — transformation of basis edge vectors
<sub>Biến đổi tổng quát — biến đổi các vector cạnh cơ sở</sub>

<p align="center"><kbd><img src="assets/z4tkq4xzsyq.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ta \\*có thể thấy TẠI SAO SCALING FACTOR LÀ DET CỦA MATRIX\\* \\*OF PARTIAL DERIVATIVE\\Từ điều ta có hồi nãy, vector &lt;Δx, Δy&gt; liên hệ với &lt;Δu, Δv&gt; thông matrix: &lt;Δu, Δv&gt; ≈ matrix \[u_x, u_y; v_x, v_y\] . &lt;Δx, Δy&gt;Thì cái này có nghĩa là: một vector &lt;Δx, Δy&gt; sẽ tương ứng với vector &lt;Δu, Δv&gt;= \[u_x, u_y; v_x, v_y\] . &lt;Δx, Δy&gt; khi đổi biến từ x,y sang u,[v.Do](http://v.Do) đó, vector &lt;Δx, 0&gt; (là cạnh vertical của hình vuông trong x,y coordinate) sẽứng với / trở thành vector Δx &lt;u_x, v_x&gt; + 0 &lt;u_y, v_y&gt; (nhân &lt;Δx, 0&gt; với matrix\[u_x, u_y; v_x, v_y\] theo góc nhìn linear combination các matrix column) và bằng&lt;Δx u_x, Δx v_x&gt; hay \\&lt;u_x*Δx, v_x*Δx&gt;\\Tương tự, vector &lt;0, Δy&gt; (là cạnh horizontal của hình vuông trong x,y coordinate)sẽ tương ứng vector 0 &lt;u_x, v_x&gt; + Δy &lt;u_y, v_y&gt; = &lt;Δy u_y, Δy v_y&gt;hay \\&lt;u_y*Δy, v_y*Δy&gt;\\Để rồi từ ΔA =\\ Δ*Δy\\*, transformed thành ΔA' = = \\determinant của hai vector &lt;u_xΔx, v_x*Δx&gt; và &lt;u_y*Δy, v_y*Δy&gt;\\\* Đây là kiến thức đã học (theo link) rằng diện tích của hình bình hành tạo bởihai vector a = &lt;a1, a2&gt; và b = &lt;b1, b2&gt; chính là determinant của hai vectorsa1b2 - a2b1Và ở đây nó bằng: u_x*Δx × v_y*Δy - u_y*Δy × v_x*Δx= \\*(u_x × v_y - u_y × v_x)ΔxΔyThế thì (u_x × v_y - u_y × v_x) CHÍNH LÀ DETERMINANT CỦA TRANSFORMMATRIX \[u_x, u_y; v_x, v_y\]\\*

**🔗 See also:** [2D determinant — definition and parallelogram area](./lec_2_determinant_cross_product.md#node-wc2svhz)

<br>

<a id="node-1ag0xsj"></a>

###### General transformation — continuation of area derivation
<sub>Biến đổi tổng quát — tiếp tục phép dẫn xuất diện tích</sub>

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú giải thích rất tốt và trực quan bản chất hình học của định thức Jacobian như một hệ số phóng đại diện tích vi phân. Có một vài điểm nhầm lẫn nhỏ về quy ước phương nằm ngang/thẳng đứng và cần lưu ý dấu giá trị tuyệt đối của định thức khi tính diện tích.
>
> **🟡 Minor issues**
>
> **1.** *"vector <Δx, 0> (là cạnh vertical của hình vuông trong x,y coordinate)... Tương tự, vector <0, Δy> (là cạnh horizontal của hình vuông trong x,y coordinate)"*
>
> Có sự nhầm lẫn giữa hai trục: vector <Δx, 0> biến thiên dọc theo trục x nên là cạnh nằm ngang (horizontal), còn vector <0, Δy> biến thiên dọc theo trục y nên là cạnh thẳng đứng (vertical).
>
> **2.** *"Thế thì (u_x × v_y - u_y × v_x) CHÍNH LÀ DETERMINANT CỦA TRANSFORM MATRIX"*
>
> Về mặt diện tích, hệ số tỷ lệ diện tích phải là giá trị tuyệt đối của định thức |det(J)|, do diện tích luôn không âm, trong khi định thức Jacobian có thể mang dấu âm nếu phép biến đổi làm đổi hướng (orientation-reversing).
>
>
> **✓ Strengths**
> - Hiểu rõ bản chất phép biến đổi tuyến tính cục bộ tác động lên hai cạnh vi phân thông qua phép nhân ma trận.
> - Kết nối chính xác công thức tính diện tích hình bình hành thông qua định thức của hai vector cột cấu thành.
>
> **💡 Deeper notes**
> - Trong giải tích đa biến khi đổi biến tích phân, người ta dùng |det(J)| thay vì det(J) thuần túy để đảm bảo diện tích luôn mang dấu dương.
> - Phép xấp xỉ ΔA' ≈ |det(J)| ΔA chỉ mang tính cục bộ (xấp xỉ vi phân bậc nhất) khi Δx, Δy tiến dần về 0.

**🔗 See also:** [General transformation — linear approximation using partial derivatives](#node-rqd8oib)

<br>

<a id="node-nmh8hj9"></a>

###### General transformation — area ratio equals determinant of matrix
<sub>Biến đổi tổng quát — tỉ lệ diện tích bằng định thức ma trận</sub>

<p align="center"><kbd><img src="assets/xre9a2tdwnk.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta thấy **determinant** của t**ransformation matrix** chính
> là **scaling factor của diện tích**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác bản chất hình học cốt lõi của định thức ma trận Jacobian như là tỷ lệ thay đổi diện tích trong phép đổi biến.
>
> **🟡 Minor issues**
>
> **1.** *"determinant của transformation matrix chính là scaling factor của diện tích"*
>
> Về mặt chuẩn xác, hệ số co giãn diện tích thực chất là giá trị tuyệt đối của định thức (|det|), vì diện tích luôn mang giá trị không âm. Dấu của định thức thể hiện việc phép biến đổi có bảo toàn hay đảo ngược hướng (orientation) của không gian.
>
>
> **✓ Strengths**
> - Hiểu đúng trực giác hình học quan trọng nhất của Jacobian/định thức ma trận chuyển đổi trong tích phân nhiều biến.
>
> **💡 Deeper notes**
> - Trong phép đổi biến vi tích phân nhiều biến, ma trận chuyển đổi cục bộ này chính là ma trận Jacobian của các đạo hàm riêng.
> - Khi det < 0, diện tích cục bộ vẫn giãn theo tỷ lệ |det|, nhưng thứ tự các trục/vectơ cơ sở bị đảo chiều (orientation-reversing).

<br>

<a id="node-bcpr8kd"></a>

###### General transformation — summary of relation between dx dy and du dv
<sub>Biến đổi tổng quát — tổng kết mối liên hệ giữa dx dy và du dv</sub>

<p align="center"><kbd><img src="assets/rn2t95y9b3.png" width="80%"></kbd></p>

> [!NOTE]
> Gs kết luận lại:
>
>
>
> Khi ta đổi biến (change of variables) thì quan hệ giữa dxdy và dudv
> sẽ quy định bởi **DETERMINANT CỦA MATRIX CÁC PARTIAL
> DERIVATIVES**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác kết luận cốt lõi từ bài giảng về vai trò của định thức ma trận đạo hàm riêng (Jacobian). Cần lưu ý bổ sung giá trị tuyệt đối khi tính toán diện tích thực tế.
>
> **🟡 Minor issues**
>
> **1.** *"DETERMINANT CỦA MATRIX CÁC PARTIAL DERIVATIVES"*
>
> Trong hình học và tích phân đổi biến, hệ số co giãn vi phân diện tích thực chất là giá trị tuyệt đối của định thức (|det(J)|) để đảm bảo diện tích luôn dương.
>
>
> **✓ Strengths**
> - Nắm bắt chính xác bản chất của phép đổi biến nhiều biến là tỉ lệ diện tích được xác định thông qua định thức của ma trận Jacobi.
>
> **💡 Deeper notes**
> - Cần chú ý chiều ánh xạ: nếu ánh xạ từ (x, y) sang (u, v) thì dudv = |det(J)| dxdy, còn khi đổi biến ngược lại từ (u, v) sang (x, y) ta sẽ dùng nghịch đảo hoặc ma trận đạo hàm riêng của x, y theo u, v.

<br>

<a id="node-b6qw1su"></a>

###### Jacobian — definition and notation of Jacobian matrix
<sub>Jacobian — định nghĩa và ký hiệu ma trận Jacobian</sub>

<p align="center"><kbd><img src="assets/p4xbginjmta.png" width="80%"></kbd></p>

> [!NOTE]
> Và đây là lúc ta **chính thức được học về Jacobian**, gs nói 
> đại khái là  ta có thể thấy nó được kí hiệu như vầy: 
>
>
>
> **J = partial (u,v) / partial(x,y), tức là, matrix các partial derivative
> được gọi là Jacobian matrix**
>
>
>
> Nhưng nên hiểu **notation này khá lạ**, nó không **có nghĩa là ta lấy
> partial derivative của cái gì cả**, mà ta nên hiểu **nó liên quan đến
> tỉ lệ giữa dxdy và dudv như vừa nói.**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú nắm rất tốt ý nghĩa hình học và trực giác của Jacobian như một hệ số co giãn tỉ lệ diện tích giữa $dxdy$ và $dudv$. Cần lưu ý chính xác hơn về việc ký hiệu $J$ trong tích phân bội thường biểu diễn định thức (Jacobian determinant) chứ không chỉ đơn thuần là ma trận.
>
> **🟡 Minor issues**
>
> **1.** *"nó không có nghĩa là ta lấy partial derivative của cái gì cả"*
>
> Cách diễn đạt này hơi thiếu chính xác; ký hiệu này thực chất vẫn được tính trực tiếp từ các đạo hàm riêng của $u$ và $v$ theo $x$ và $y$, chỉ là nó là định thức của ma trận đạo hàm riêng chứ không phải một phép lấy đạo hàm riêng thông thường đơn lẻ.
>
> **2.** *"J = partial (u,v) / partial(x,y), tức là, matrix các partial derivative được gọi là Jacobian matrix"*
>
> Trong ngữ cảnh đổi biến tích phân (change of variables), $J = \frac{\partial(u,v)}{\partial(x,y)}$ thường được dùng để chỉ định thức Jacobian (Jacobian determinant), một đại lượng vô hướng đóng vai trò tỉ lệ diện tích, chứ không chỉ là ma trận Jacobian (Jacobian matrix).
>
>
> **✓ Strengths**
> - Hiểu đúng bản chất trực giác của ký hiệu Jacobian trong đổi biến tích phân là hệ số tỉ lệ vi phân diện tích giữa hai hệ tọa độ.
>
> **💡 Deeper notes**
> - Trong công thức đổi biến tích phân, phần bù diện tích luôn sử dụng giá trị tuyệt đối của định thức Jacobian: $du\,dv = |J|\,dx\,dy$ (hoặc ngược lại $dx\,dy = |\frac{\partial(x,y)}{\partial(u,v)}|\,du\,dv$) để đảm bảo vi phân diện tích luôn dương.

<br>

<a id="node-31vosv7"></a>

###### Jacobian — absolute value of Jacobian in area elements
<sub>Jacobian — trị tuyệt đối của Jacobian trong phần tử diện tích</sub>

<p align="center"><kbd><img src="assets/u3x4r02mdod.png" width="80%"></kbd></p>

> [!NOTE]
> Để rồi như ta nói vừa nãy, dudv liên hệ với dxdy thông qua **GIÁ TRỊ
> TUYỆT ĐỐI CỦA JACOBIAN DERTERMINANT**
>
>
>
> **dudv = |J|dxdy**
>
>
>
> CHÚ Ý HAI DẤU **| |**: Một cái là nói về **determinant** của matrix, và
> cái kia là t**rị tuyệt đối.**
>
>
>
> Theo GPT thì nó nói **matrix of partial derivatives cũng gọi là
> Jacobian matrix**. Còn đương nhiên trong quan hệ dudv và dxdy vẫn
> là dùng determinant của matrix đó

<br>

<a id="node-xj8shj6"></a>

###### Jacobian — clarifying notation: matrix vs determinant
<sub>Jacobian — phân biệt ký hiệu: ma trận và định thức</sub>

<p align="center"><kbd><img src="assets/mwp5aqawow7.png" width="80%"></kbd></p>

> [!NOTE]
> Tóm lại là trong có khi J là chỉ matrix of partial derivative (và gọi là
> Jacobian matrix), thì khi đó ta sẽ thể hiện scaling factor là:
>
>
>
> dudv = |det(J)| dxdy
>
>
>
> Còn có khi, trong biến đổi biến tích phân người ta cho J là det của
> matrix partial derivative thì cách thể hiện trên sẽ là dudv = |J| dxdy

<br>

<a id="node-0sfg1q7"></a>

###### Polar coordinates & inverse — recalling polar area element r dr dtheta
<sub>Tọa độ cực và nghịch đảo — nhắc lại phần tử diện tích r dr dtheta</sub>

<p align="center"><kbd><img src="assets/8kfmi8qwhei.png" width="80%"></kbd></p>

> [!NOTE]
> Ta **quay lạ**i ví dụ về việc **chuyển sang polar coordinates** mà ta đã làm
> bữa trước, trong đó ta **đã thấy** khi đó ta **phải dùng r × dr × d_θ** (khi 
> chuyển tích phân từ theo x, y sang theo r, θ) chứ **không chỉ là 
> dr × d_θ**

<br>

<a id="node-0tdkvht"></a>

###### Polar coordinates & inverse — deriving r via Jacobian determinant
<sub>Tọa độ cực và nghịch đảo — dẫn xuất r qua định thức Jacobian</sub>

<p align="center"><kbd><img src="assets/o63b6i1a09.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, theo như vừa rồi ta mới học, **scaling factor giữa dA = dxdy và
> dA' = drd_θ** sẽ là **GIÁ TRỊ TUYỆT ĐỐI CỦA DETERMINANT CỦA
> JACOBIAN MATRIX : dA = |det(J)| dA'**
>
>
>
> DỄ thấy J là matrix như vầy, và det của nó là r
>
>
>
> Và r thì không âm nên |r| cũng là r.

<br>

<a id="node-l52ex83"></a>

###### Polar coordinates & inverse — conclusion: dx dy = r dr dtheta
<sub>Tọa độ cực và nghịch đảo — kết luận: dx dy = r dr dtheta</sub>

<p align="center"><kbd><img src="assets/ej28jumu24k.png" width="80%"></kbd></p>

> [!NOTE]
> Thành ra ta có lại kết quả bữa
> trước, đó là dxdy = rdrd_θ

<br>

<a id="node-aejy7q1"></a>

###### Polar coordinates & inverse — inverse property of Jacobians
<sub>Tọa độ cực và nghịch đảo — tính chất nghịch đảo của Jacobian</sub>

<p align="center"><kbd><img src="assets/qurtmoz2gy8.png" width="80%"></kbd></p>

> [!NOTE]
> một điểm chú ý là ta có thể tính hai Jacobian (matrix): 1) matrix of
> partial derivatives của u, v đối với x, y và 2) matrix of partial derivatives
> của x, y đối với u, v.
>
>
>
> Thì CHÚNG LÀ INVERSE CỦA NHAU. Do đó det(cái này) = 1/det(cái
> kia)
>
>
>
> (Tính chất này ta đã biết từ 1806: det(A) = 1/det(Ainv), chứng minh
> nhanh: AAinv = AinvA = I. det(AAinv) = det(A)det(Ainv) = det(I) = 1 ⇔
> det(A) = 1/det(Ainv)
>
>
>
> Nên gs cho rằng thực chất ta có thể tính cái này dễ thì tính

<br>

<a id="node-ye92fwr"></a>

###### Polar coordinates & inverse — using reciprocal Jacobian and non-constant factor
<sub>Tọa độ cực và nghịch đảo — dùng nghịch đảo Jacobian và hệ số biến thiên</sub>

<p align="center"><kbd><img src="assets/d9aetvxvotf.png" width="80%"></kbd></p>

> [!NOTE]
> Có nghĩa là ta có thể tìm det của matrix partial (x, y) / partial (u, v) rồi
> từ đó lấy nghịch đảo để có det của matrix partial (u,v) / partial (x,y)
>
>
>
> Và gs cho lưu ý ta rằng, trong ví dụ này ta cũng thấy scaling factor
> (giữa ΔA và detal_A' không còn là constant (ví dụ bằng 5 như hồi
> nãy) nữa mà là hàm theo r

<br>

<a id="node-9hkul8n"></a>

###### Integral example (u=x, v=xy) — problem statement and motives
<sub>Ví dụ tích phân (u=x, v=xy) — đề bài và mục đích đổi biến</sub>

<p align="center"><kbd><img src="assets/6vgvmdq8hil.png" width="80%"></kbd></p>

> [!NOTE]
> Cuối cùng ta thử làm ví dụ này. tính tích phân kép từ 0-1 (của cả x và y) 
> của x²y dxdy. bằng cách đổi biến u = x, v = xy.
>
>
>
> Gs cho rằng đương nhiên rất dễ để tính tích phân này theo x,y. Nhưng để
> luyện tập thì ta làm theo u, v.
>
>
>
> Gs nói, thông thường thì ta chỉ đổi biến nếu 
>
>
>
> 1) nó giúp đơn giản hóa functon trong tích phân
>
>
>
> 2) nó giúp đơn giản hoá bound tích phân

<br>

<a id="node-ks1morg"></a>

###### Integral example (u=x, v=xy) — step 1: computing Jacobian
<sub>Ví dụ tích phân (u=x, v=xy) — bước 1: tính Jacobian</sub>

<p align="center"><kbd><img src="assets/itmgvodxzf.png" width="80%"></kbd></p>

> [!NOTE]
> Thì đầu tiên như đã biết ta cần tìm liên hệ giữa dudv và dxdy bằng
> cách tính trị tuyệt đối của det của Jacobian matrix. Với u = x, v = xy
> dễ thấy J = [u_x = 1, u_y = 0, v_x = y, v_y = x] nên |J| = 1 × x - 0 × y = x
>
>
>
> Vì x đang xét trong phạm vi 0,1 nên |x| = x
>
>
>
> Vậy dudv = xdxdy

<br>

<a id="node-s5d815o"></a>

###### Integral example (u=x, v=xy) — step 2: rewriting the integrand
<sub>Ví dụ tích phân (u=x, v=xy) — bước 2: biểu diễn hàm dưới tích phân</sub>

<p align="center"><kbd><img src="assets/q1imwc40bse.png" width="80%"></kbd></p>

> [!NOTE]
> Bước tiếp theo là express integrand (ý là toàn bộ trong tích phân) theo
> u, v
>
>
>
> Thì x²ydxdy = x²y(1/x)dudv = xydudv = vdudv

<br>

<a id="node-gktt8fd"></a>

###### Integral example (u=x, v=xy) — form of the new integral
<sub>Ví dụ tích phân (u=x, v=xy) — dạng của tích phân mới</sub>

<p align="center"><kbd><img src="assets/hronkfhhvi.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy tích phân cần tính trở thành tích phân (chưa, còn cần xác
> định lại bound) của vdudv (hoặc vdvdu, tùy xem tính theo v
> trước hay u trước cái nào dễ hơn)

<br>

<a id="node-k94gaqp"></a>

###### Integral example (u=x, v=xy) — method 1: fixing v as constant
<sub>Ví dụ tích phân (u=x, v=xy) — cách 1: cố định v là hằng số</sub>

<p align="center"><kbd><img src="assets/a55zle0b5n.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì, ta đã biết ý nghĩa của tích phân ở trong theo u, tích phân ở
> ngoài theo v đó là, giữ v constant, và u thay đổi.
>
>
>
> Và từ ý nghĩa đó ta tự hỏi với v fixed, thì u thay đổi từ đâu đến đâu,
> sẽ cho ta bound của inner integral.
>
>
>
> Và câu hỏi v từ đâu đến đâu sẽ cho ta bound của outer integral
>
>
>
> Vậy v constant với v = xy tức là xy = constant

<br>

<a id="node-257ujwa"></a>

###### Integral example (u=x, v=xy) — level curves of v as hyperbolas
<sub>Ví dụ tích phân (u=x, v=xy) — đường mức của v là các hypebol</sub>

<p align="center"><kbd><img src="assets/0o6ry065rt3i.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì xy=constant, cho thấy các level curve của v = x × y sẽ là các
> hyperbola như giáo sư vẽ màu cam - có nghĩa là để v constant thì
> tức là điểm (x,y) di chuyển trên các ta có các đường hyperbol màu
> cam này.

<br>

<a id="node-1d5wq90"></a>

###### Integral example (u=x, v=xy) — determining inner lower bound u = v
<sub>Ví dụ tích phân (u=x, v=xy) — xác định cận dưới tích phân trong u = v</sub>

<p align="center"><kbd><img src="assets/di1axoj1vdk.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì với x, y trong range [0,1] và với việc ta di chuyển trên
> các hyperbol này thì câu hỏi là cụ thể u bắt đầu ở đâu và kết thúc
> ở đâu
>
>
>
> Rõ ràng, ta chỉ biết tại điểm bắt đầu thì y = 1, mà v = xy ⇒ y = v/x
> cũng bằng v/u (vì u = x). Do đó ta có u = v có nghĩa inner integral bound
> (theo u) bắt đầu với u = v

<br>

<a id="node-mcl3p4h"></a>

###### Integral example (u=x, v=xy) — determining inner upper bound u = 1
<sub>Ví dụ tích phân (u=x, v=xy) — xác định cận trên tích phân trong u = 1</sub>

<p align="center"><kbd><img src="assets/ro0sjrrdnse.png" width="80%"></kbd></p>

> [!NOTE]
> Và khi di chuyển trên các hyperbola này, thì ta kết thúc ở x = 1 tức là
> u = 1 (vì u = x). Vậy end của inner integral bound là 1
>
>
>
> Vậy inner integral bound là từ v tới 1

<br>

<a id="node-0d06mqr"></a>

###### Integral example (u=x, v=xy) — determining outer bounds for v
<sub>Ví dụ tích phân (u=x, v=xy) — xác định cận tích phân ngoài cho v</sub>

<p align="center"><kbd><img src="assets/ipvbtb5fkgm.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì với outer integral v thì trong phạm vi x,y thuộc [0,1] thì 
> ta có các hyperbola bắt đầu với v = 0 (là đường màu vàng) 
> và v = 1
>
>
>
> Vậy outer integral bound là từ 0 tới 1

<br>

<a id="node-c26717t"></a>

###### Integral example (u=x, v=xy) — method 2: mapping boundary curves
<sub>Ví dụ tích phân (u=x, v=xy) — cách 2: ánh xạ các đường biên</sub>

<p align="center"><kbd><img src="assets/0kmexnaxkzy.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là gs cho rằng ta có thể tìm bound theo cách thứ hai. Đại khái
> là ta vẽ cái area mà ta tính integral (x, y trong [0,1]) và ta vẽ tương ứng
> cái area trong u, v coordinates.
>
>
>
> Thì y = 1 tương ứng u = v là đường chéo 45 độ. y = 0 tương ứng v = 0
> x = 0 tương ứng điểm (0, 0). x = 1 tương ứng v = 1.
>
>
>
> Như vậy hình vuông trong xy coordinates ứng với hình tam giác trong
> uv coordinates.
>
>
>
> Và trong hình tam giác đó, ta có các đường song song từ v = 0 tới v = 1) 
> v = constant. Thì u từ v tăng lên 1. → inner bound là v:1 và outer bound
> là 0:1

<br>

