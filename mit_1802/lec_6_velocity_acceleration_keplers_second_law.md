# Lec 6: Velocity, Acceleration, Kepler's Second Law

📊 **Progress:** `27` Notes | `28` Screenshots | `6` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**27 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 27 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Velocity and acceleration vectors** · Vectơ vận tốc và vectơ gia tốc |
| 1 | [Velocity and acceleration — review: parametric equations of motion](#node-n7dleyg)<br><sub>Vận tốc và gia tốc — ôn tập: phương trình tham số chuyển động</sub> |
| 2 | [Velocity and acceleration — example: position vector of a cycloid](#node-k44c7aj)<br><sub>Vận tốc và gia tốc — ví dụ: vectơ vị trí đường cycloid</sub> |
| 3 | [Velocity and acceleration — definition: velocity vector](#node-ba19hnw)<br><sub>Vận tốc và gia tốc — định nghĩa: vectơ vận tốc</sub> |
| 4 | [Velocity and acceleration — example: velocity and speed of a cycloid](#node-7ditub8)<br><sub>Vận tốc và gia tốc — ví dụ: vận tốc và tốc độ đường cycloid</sub> |
| 5 | [Velocity and acceleration — definition: acceleration vector and cycloid example](#node-ptjmxrk)<br><sub>Vận tốc và gia tốc — định nghĩa: vectơ gia tốc và ví dụ cycloid</sub> |
| 6 | [Velocity and acceleration — distinction: \|dr/dt\| versus d\|r\|/dt](#node-z71bpl3)<br><sub>Vận tốc và gia tốc — phân biệt: \|dr/dt\| và d\|r\|/dt</sub> |
| | **Arc length** · Độ dài cung |
| 7 | [Arc length — definition: distance along a trajectory](#node-arp4gzs)<br><sub>Độ dài cung — định nghĩa: quãng đường dọc theo quỹ đạo</sub> |
| 8 | [Arc length — formula: arc length as integral of speed](#node-ju712yc)<br><sub>Độ dài cung — công thức: độ dài cung qua tích phân tốc độ</sub> |
| 9 | [Arc length — example: length of one arch of a cycloid](#node-kj066qa)<br><sub>Độ dài cung — ví dụ: chiều dài một vòm cycloid</sub> |
| | **Unit tangent vector** · Vectơ tiếp tuyến đơn vị |
| 10 | [Unit tangent vector — definition: T = v / \|v\|](#node-j5tfh2m)<br><sub>Vectơ tiếp tuyến đơn vị — định nghĩa: T = v / \|v\|</sub> |
| 11 | [Unit tangent vector — derivation: T = dr/ds via chain rule](#node-9x37r4c)<br><sub>Vectơ tiếp tuyến đơn vị — dẫn xuất: T = dr/ds bằng quy tắc chuỗi</sub> |
| 12 | [Unit tangent vector — velocity decomposition: v = (ds/dt) T](#node-iln4hbr)<br><sub>Vectơ tiếp tuyến đơn vị — phân tích vận tốc: v = (ds/dt) T</sub> |
| 13 | [Unit tangent vector — geometric meaning (1/3): δr ≈ T Δs](#node-a21qgk8)<br><sub>Vectơ tiếp tuyến đơn vị — ý nghĩa hình học (1/3): δr ≈ T Δs</sub> |
| 14 | [Unit tangent vector — geometric meaning (2/3): limit dr/dt = T ds/dt](#node-15l0mnj)<br><sub>Vectơ tiếp tuyến đơn vị — ý nghĩa hình học (2/3): giới hạn dr/dt = T ds/dt</sub> |
| 15 | [Unit tangent vector — geometric meaning (3/3): direction of Δr approaches T](#node-li283qw)<br><sub>Vectơ tiếp tuyến đơn vị — ý nghĩa hình học (3/3): hướng của Δr tiệm cận T</sub> |
| | **Kepler's second law — swept area rate** · Định luật II Kepler — tốc độ quét diện tích |
| 16 | [Kepler's second law — statement](#node-sb2i39q)<br><sub>Định luật II Kepler — phát biểu</sub> |
| 17 | [Kepler's second law — physical meaning and speed along orbit](#node-0bym4wx)<br><sub>Định luật II Kepler — ý nghĩa vật lý và tốc độ trên quỹ đạo</sub> |
| 18 | [Kepler's second law — proof (1/4): orbital position and displacement Δr](#node-rniddz0)<br><sub>Định luật II Kepler — chứng minh (1/4): vị trí quỹ đạo và độ dời Δr</sub> |
| 19 | [Kepler's second law — proof (2/4): swept area via cross product](#node-iyu3te5)<br><sub>Định luật II Kepler — chứng minh (2/4): diện tích quét qua tích có hướng</sub> |
| 20 | [Kepler's second law — proof (3/4): linear approximation Δr ≈ v Δt](#node-uchr2ns)<br><sub>Định luật II Kepler — chứng minh (3/4): xấp xỉ tuyến tính Δr ≈ v Δt</sub> |
| 21 | [Kepler's second law — proof (4/4): swept area rate \|r × v\| is constant](#node-ryzkk5n)<br><sub>Định luật II Kepler — chứng minh (4/4): tốc độ quét diện tích \|r × v\| là hằng số</sub> |
| | **Kepler's second law and central force** · Định luật II Kepler và lực hướng tâm |
| 22 | [Central force derivation — step 1: vector r × v is constant](#node-n5bnq0w)<br><sub>Dẫn xuất lực hướng tâm — bước 1: vectơ r × v là hằng số</sub> |
| 23 | [Central force derivation — step 2: time derivative d(r × v)/dt = 0](#node-x2l9yca)<br><sub>Dẫn xuất lực hướng tâm — bước 2: đạo hàm theo thời gian d(r × v)/dt = 0</sub> |
| 24 | [Central force derivation — step 3: product rule for cross product](#node-ema8a65)<br><sub>Dẫn xuất lực hướng tâm — bước 3: quy tắc nhân cho tích có hướng</sub> |
| 25 | [Central force derivation — step 4: substitution with v and a](#node-raatkqf)<br><sub>Dẫn xuất lực hướng tâm — bước 4: thay thế với v và a</sub> |
| 26 | [Central force derivation — step 5: r × a = 0 implies a is parallel to r](#node-cgjrvw3)<br><sub>Dẫn xuất lực hướng tâm — bước 5: r × a = 0 suy ra a cùng phương r</sub> |
| 27 | [Central force derivation — conclusion: acceleration along gravitational central force](#node-1ulvgt8)<br><sub>Dẫn xuất lực hướng tâm — kết luận: gia tốc hướng theo lực hấp dẫn trung tâm</sub> |

</details>

---

<a id="node-4ofczey"></a>

<br>

<a id="node-n7dleyg"></a>

## Velocity and acceleration — review: parametric equations of motion
<sub>Vận tốc và gia tốc — ôn tập: phương trình tham số chuyển động</sub>

<p align="center"><kbd><img src="assets/w9adyx3hrnk.png" width="80%"></kbd></p>

> [!NOTE]
> Bài trước ta đã biết về **parametric equation**, giúp **mô tả chuyển
> động của một điểm** theo **biến số thời gian** hoặc biến số nào đó
>
>
>
> Cụ thể là bài trước ta xem xét chuyển động của một điểm trên vành
> bánh xe

<br>

<a id="node-k44c7aj"></a>

### Velocity and acceleration — example: position vector of a cycloid
<sub>Vận tốc và gia tốc — ví dụ: vectơ vị trí đường cycloid</sub>

<p align="center"><kbd><img src="assets/2h3hwk4orka.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là trong bài toán đó ta thể hiện tọa độ của điểm làm các function theo t: \[x(t), y(t), z(t)\], từ đó ta có position vector OP = r(t)(cũng là tọa độ của điểm) theo t
>
>
>
> Và bữa trước ta đã tìm ra r(t) = &lt; t - sin(θ), 1 - cos(θ)&gt;
>
>
>
> Nếu bánh xe quay với unit speed, thì θ = t (θ vốn là hàm theo t, và nếu tốc độ quay là unit tức là bằng 1 thì θ = 1 × t)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú nắm rất tốt bản chất của vector vị trí và cách tham số hóa cycloid theo thời gian t khi bánh xe lăn với tốc độ đơn vị.
>
> **🟡 Minor issues**
>
> **1.** *"r(t) = < t - sin(θ), 1 - cos(θ)>"*
>
> Có sự lẫn lộn ký hiệu giữa t và θ trong cùng một biểu thức. Công thức gốc theo góc quay θ của cycloid bán kính 1 là <θ - sin(θ), 1 - cos(θ)>, sau đó khi thay θ = t (với unit speed) mới thành <t - sin(t), 1 - cos(t)>.
>
>
> **✓ Strengths**
> - Hiểu đúng khái niệm vector vị trí r(t) xuất phát từ các phương trình tham số của tọa độ điểm.
> - Nắm rõ mối liên hệ giữa thời gian t và góc quay θ khi giả định tốc độ đơn vị (unit speed).
>
> **💡 Deeper notes**
> - Đối với bánh xe lăn không trượt bán kính R = 1, tốc độ tịnh tiến của tâm bánh xe v và tốc độ góc ω bằng nhau (v = ωR = 1), nên cả quãng đường lăn s và góc quay θ đều bằng t.

**🔗 See also:** [Gradient ⊥ level surface — proof (1/5): trajectory on level surface](./lec_12_gradient_directional_derivative_tangent_plane.md#node-2y7tc9e) · [Cycloid equations — formula: parametric equations of cycloid](./lec_5_parametric_equations_for_lines_and_curves.md#node-iz08e7n)

<br>

<a id="node-ba19hnw"></a>

#### Velocity and acceleration — definition: velocity vector
<sub>Vận tốc và gia tốc — định nghĩa: vectơ vận tốc</sub>

<p align="center"><kbd><img src="assets/fazvw5huvtl.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ta có thể có **vector vận tốc (velocity)** vừa chỉ **độ lớn** vừa
> chỉ **hướng của chuyển động.** Và ta sẽ có vector này bằng cách **lấy
> đạo hàm của r đối với t**
>
>
>
> Và component của vector v sẽ có được bằng cách lấy derivative của 
> từng component của r(t) đối với t: dx/dt, dy/dt, dz/dt

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác và đầy đủ bản chất vật lý cũng như cách tính toán từng thành phần của vector vận tốc từ vector vị trí.
>
> **✓ Strengths**
> - Nắm vững ý nghĩa vật lý của vector vận tốc (thể hiện cả hướng chuyển động và độ lớn).
> - Hiểu chính xác công thức toán học: đạo hàm của vector vị trí theo thời gian bằng cách lấy đạo hàm từng thành phần tọa độ (dx/dt, dy/dt, dz/dt).
>
> **💡 Deeper notes**
> - Độ lớn của vector vận tốc |v| = sqrt((dx/dt)^2 + (dy/dt)^2 + (dz/dt)^2) chính là tốc độ (speed), và vector vận tốc luôn có phương tiếp tuyến với quỹ đạo chuyển động tại mọi thời điểm.

**🔗 See also:** [Kepler's second law — proof (3/4): linear approximation Δr ≈ v Δt](#node-uchr2ns)

<br>

<a id="node-7ditub8"></a>

##### Velocity and acceleration — example: velocity and speed of a cycloid
<sub>Vận tốc và gia tốc — ví dụ: vận tốc và tốc độ đường cycloid</sub>

<p align="center"><kbd><img src="assets/s0pnqjgvl5j.png" width="80%"></kbd></p>

> [!NOTE]
> Lấy ví dụ của cycloid thì ta có vector velocity như vầy (dễ dàng tìm được đạo hàm của x(t), y(t) đối với t:
>
>
>
> d \[t - sin(t)\] / dt = 1 - cos(t) và d \[1 - cos(t)\] / dt = -(-sin(t)) = sin(t)
>
>
>
> Để rồi với t = 0 (thời điểm xuất phát) thì v = zero vector (&lt;1 - cos(0), sin(0)&gt; = &lt;1-1, 0&gt; = &lt;0, 0&gt;
>
>
>
> Còn độ lớn của vận tốc, thì ta sẽ lấy l2 norm của vector v, với ví dụ cycloid thì nó là sqrt(2-2cost(t)) (để rồi với t = 0 thì 2-2 × cost(t) = 2-2 = 0
>
>
>
> Khi t = pi, thì vector v sẽ song song với hướng di chuyển, với độ lớn thế t vào sqrt(2-2 × cost(t)) = sqrt(2-2 × cost(pi)) = sqrt(2-(-2)) = sqrt(4) = 2. Cho thấy nó di chuyển nhanh gấp 2 lần tốc độ di chuyển của bánh xe (unit speed)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác và đầy đủ, tính toán đạo hàm, độ lớn vận tốc (tốc độ) và bổ sung liên hệ vật lý rất chuẩn xác tại t = 0 và t = pi.
>
> **🟡 Minor issues**
>
> **1.** *"sqrt(2-2cost(t))"*
>
> Lỗi gõ phím nhỏ (viết nhầm 'cost' thay vì 'cos'), không ảnh hưởng đến bản chất toán học hay tư duy vật lý của bài.
>
>
> **✓ Strengths**
> - Tính toán đạo hàm từng thành phần của vector vị trí rất rõ ràng và chuẩn xác.
> - Hiểu rõ việc tính tốc độ thông qua chuẩn Euclidean (L2 norm) của vector vận tốc.
> - Bổ sung suy luận vật lý rất hay và chính xác tại điểm cao nhất t = pi khi điểm trên vành bánh xe di chuyển với tốc độ gấp đôi tâm bánh xe.
>
> **💡 Deeper notes**
> - Biểu thức căn bậc hai của tốc độ có thể rút gọn thêm bằng công thức lượng giác: sqrt(2 - 2cos(t)) = sqrt(4 sin^2(t/2)) = 2|sin(t/2)|.

<br>

<a id="node-ptjmxrk"></a>

###### Velocity and acceleration — definition: acceleration vector and cycloid example
<sub>Vận tốc và gia tốc — định nghĩa: vectơ gia tốc và ví dụ cycloid</sub>

<p align="center"><kbd><img src="assets/qgeo0p9dyu.png" width="80%"></kbd></p>

> [!NOTE]
> Gia tốc cũng là vector, và là **derivative của vector v** (đương nhiên là đối với t vì v chỉ là hàm theo t).
>
>
>
> Với cycloid example thì vector a là &lt;sin(t), cos(t)&gt; Và **tại t = 0, ta có vector a = &lt;0,1&gt;**
>
>
>
> Điều này cho thấy khi đó dù chưa di chuyển, vận tốc của điểm P bằng 0 nhưng nó có **gia tốc hướng lên với độ lớn sqrt(1²+0) = 1**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất chính xác và nắm bắt trọn vẹn bản chất vật lý lẫn hình học của ví dụ đường cycloid tại điểm uốn (cusp).
>
> **🟡 Minor issues**
>
> **1.** *"cost(t)"*
>
> Lỗi chính tả nhỏ khi viết hàm cosin, nên viết là cos(t).
>
>
> **✓ Strengths**
> - Hiểu chính xác định nghĩa gia tốc là đạo hàm theo thời gian của vector vận tốc.
> - Rút ra được ý nghĩa vật lý trực quan rất tốt: tại đáy chu kỳ (cusp), dù vận tốc tức thời bằng 0 nhưng điểm tiếp xúc vẫn chịu gia tốc hướng thẳng đứng lên trên.
>
> **💡 Deeper notes**
> - Độ lớn gia tốc ở đây luôn là sqrt(sin^2(t) + cos^2(t)) = 1 không đổi ở mọi thời điểm t, tức đây là chuyển động có độ lớn gia tốc bảo toàn, chỉ đổi hướng liên tục.

<br>

<a id="node-z71bpl3"></a>

###### Velocity and acceleration — distinction: |dr/dt| versus d|r|/dt
<sub>Vận tốc và gia tốc — phân biệt: |dr/dt| và d|r|/dt</sub>

<p align="center"><kbd><img src="assets/meusqx7poco.png" width="80%"></kbd></p>

> [!NOTE]
> Gs lưu ý là **length của dr/dt mới là length của vector vận tốc**, và
> là độ lớn của vận tốc.
>
>
>
> Còn nó **hoàn toàn khác với d|r|/dt** và **đạo hàm của độ lớn** của r
> đối với t **không phải là khái niệm gì cả**

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú nắm rất tốt ý chính của bài giảng rằng độ lớn của vận tốc là $|d\vec{r}/dt|$ chứ không phải $d|\vec{r}|/dt$. Tuy nhiên, cách diễn đạt $d|\vec{r}|/dt$ 'không phải là khái niệm gì cả' là hơi cực đoan vì đây thực chất là tốc độ thay đổi khoảng cách đến gốc tọa độ.
>
> **🟡 Minor issues**
>
> **1.** *"đạo hàm của độ lớn của r đối với t không phải là khái niệm gì cả"*
>
> Về mặt toán học và vật lý, $d|\vec{r}|/dt$ vẫn là một đại lượng có nghĩa: nó biểu diễn tốc độ thay đổi khoảng cách từ chất điểm tới gốc tọa độ (vận tốc xuyên tâm / radial velocity), chỉ là nó không đồng nhất với tốc độ (speed) của chuyển động.
>
>
> **✓ Strengths**
> - Phân biệt chính xác giữa độ lớn của vectơ vận tốc $|d\vec{r}/dt|$ (tốc độ tức thời) và đạo hàm của độ dài vectơ vị trí $d|\vec{r}|/dt$.
>
> **💡 Deeper notes**
> - Một ví dụ trực quan: trong chuyển động tròn đều quanh gốc tọa độ, khoảng cách $|\vec{r}|$ là hằng số nên $d|\vec{r}|/dt = 0$, nhưng tốc độ $|d\vec{r}/dt| > 0$.

<br>

<a id="node-arp4gzs"></a>

###### Arc length — definition: distance along a trajectory
<sub>Độ dài cung — định nghĩa: quãng đường dọc theo quỹ đạo</sub>

<p align="center"><kbd><img src="assets/vjf76dsn1ed.png" width="80%"></kbd></p>

> [!NOTE]
> Học qua khái niệm **arc length**, là khoảng cách, **độ lớn của
> quãng đường di chuyển dọc theo quỹ đạo.**

<br>

<a id="node-ju712yc"></a>

###### Arc length — formula: arc length as integral of speed
<sub>Độ dài cung — công thức: độ dài cung qua tích phân tốc độ</sub>

<p align="center"><kbd><img src="assets/se4coaqmidp.png" width="80%"></kbd></p>

> [!NOTE]
> đại khái là **theo định nghĩa**, derivative của s đối với t, **ds/dt
> = speed = |v|**
>
>
>
> Do đó **để tính s**, ta sẽ tính **tích phân vận tốc theo thời gian**

<br>

<a id="node-kj066qa"></a>

###### Arc length — example: length of one arch of a cycloid
<sub>Độ dài cung — ví dụ: chiều dài một vòm cycloid</sub>

<p align="center"><kbd><img src="assets/3e2l0qb2yf2.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ, **chiều dài của một arch** trong ví
> dụ cycloid sẽ là **tích phân từ 0:2π của speed**

<br>

<a id="node-j5tfh2m"></a>

###### Unit tangent vector — definition: T = v / |v|
<sub>Vectơ tiếp tuyến đơn vị — định nghĩa: T = v / |v|</sub>

<p align="center"><kbd><img src="assets/n00oxfyw91.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/6m6hlneeixc.png" width="80%"></kbd></p>

> [!NOTE]
> Ta cũng làm quen một kí hiệu mới t^, chỉ **tangent unit vector** -
> vector tiếp tuyến đơn vị.
>
>
>
> Thế thì, ta có **vector v sẽ tiếp tuyến với quỹ đạo**, nên **để có
> vector tiếp tuyến đơn vị** ta chỉ cần **scale vector v về unit length**
> bằng cách **chia vector v cho độ lớn của nó. Nên t^ = v / |v|**

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất chính xác và súc tích, giải thích rõ ràng bản chất hình học và cách chuẩn hóa vector vận tốc thành vector tiếp tuyến đơn vị.
>
> **✓ Strengths**
> - Nắm vững định nghĩa và ý nghĩa hình học của vector tiếp tuyến đơn vị T^.
> - Hiểu đúng bản chất của việc chuẩn hóa (chia vector vận tốc cho độ dài của chính nó để đưa về độ dài bằng 1).
>
> **💡 Deeper notes**
> - Công thức $\hat{T} = \vec{v} / |\vec{v}|$ chỉ xác định khi $|\vec{v}| \neq 0$ (tức là chất điểm chuyển động với vận tốc khác 0, không có điểm dừng/kỳ dị).

<br>

<a id="node-9x37r4c"></a>

###### Unit tangent vector — derivation: T = dr/ds via chain rule
<sub>Vectơ tiếp tuyến đơn vị — dẫn xuất: T = dr/ds bằng quy tắc chuỗi</sub>

<p align="center"><kbd><img src="assets/fn26tz3sdl.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy thì từ việc ta biết khi đạo hàm vector r theo t ta có vector v.
> Áp dụng chain rule (bài 4 1801) ta có dr/ds ds/dt.
>
>
>
> Với ds/dt là độ lớn của vận tốc như đã biế thì dẫn đến:
>
>
>
> v = dr/ds |v|. Chia hai vế cho |v|, ta có dr/ds = v/|v| và như vậy nó
> (tức dr/ds) chính là tangent unit vector t^

<br>

<a id="node-iln4hbr"></a>

###### Unit tangent vector — velocity decomposition: v = (ds/dt) T
<sub>Vectơ tiếp tuyến đơn vị — phân tích vận tốc: v = (ds/dt) T</sub>

<p align="center"><kbd><img src="assets/ry8u08elb6.png" width="80%"></kbd></p>

> [!NOTE]
> Và cái này thể hiện rằng, vector v có hướng là vector tiếp tuyến đơn
> vị t^, cũng là tiếp tuyến với quỹ đạo. Và độ lớn của nó, chính là tốc
> độ, và là đạo hàm của s đối với t ds/dt

<br>

<a id="node-a21qgk8"></a>

###### Unit tangent vector — geometric meaning (1/3): δr ≈ T Δs
<sub>Vectơ tiếp tuyến đơn vị — ý nghĩa hình học (1/3): δr ≈ T Δs</sub>

<p align="center"><kbd><img src="assets/zwfgyxwcm7l.png" width="80%"></kbd></p>

> [!NOTE]
> Gs giải thích **vì sao dr/ds chính là T^**
>
>
>
> Thế thì. Khi điểm di chuyển trong khoảng thời gian Δt, nó sẽ từ
> vị trí thể hiện bởi position vector r(t) để trở thành r(t+Δt)
>
>
>
> Và hiệu của hai vector: r(t+Δt) - r(t) = vector Δr.
>
>
>
> Thế thì quãng đường nó di chuyển trong Δt thời gian, là Δs
> nên Δs / Δr sẽ cho ta xấp xỉ (độ lớn) vận tốc. 
>
>
>
> Và vector Δr có thể coi như xấp xỉ Δs * vector T^: 
> Δr ≈ T^ Δs. Để rồi chia hai vế cho Δt, ta có:
>
>
>
> Δr / Δt ≈ T^ Δs / Δt

<br>

<a id="node-15l0mnj"></a>

###### Unit tangent vector — geometric meaning (2/3): limit dr/dt = T ds/dt
<sub>Vectơ tiếp tuyến đơn vị — ý nghĩa hình học (2/3): giới hạn dr/dt = T ds/dt</sub>

<p align="center"><kbd><img src="assets/cmll51ag7aj.png" width="80%"></kbd></p>

> [!NOTE]
> Và tính limit khi Δt → 0, sẽ
> cho ta dr/dt = T^ ds/dt

<br>

<a id="node-li283qw"></a>

###### Unit tangent vector — geometric meaning (3/3): direction of Δr approaches T
<sub>Vectơ tiếp tuyến đơn vị — ý nghĩa hình học (3/3): hướng của Δr tiệm cận T</sub>

<p align="center"><kbd><img src="assets/rtfdqtx3ibs.png" width="80%"></kbd></p>

> [!NOTE]
> vector Δr ko có hướng tiếp tuyến (vector T^), như hình ảnh này gs
> cho thấy điều đó. Tuy nhiên khi Δt → 0 thì vector Δr và T^ sẽ
> ngày càng trở nên trùng hướng nhau vì khi đó cung (đường cong) sẽ
> ngàg càng trở nên thẳng

<br>

<a id="node-sb2i39q"></a>

###### Kepler's second law — statement
<sub>Định luật II Kepler — phát biểu</sub>

<p align="center"><kbd><img src="assets/r42in6139in.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ học qua định luật thứ 2 của Kepler nói rằng: Chuyển động của
> hành tinh quanh mặt trời là trên một mặt phẳng, và diện tích bị quét
> bởi đường nối giữa hàng tinh và mặt trời sẽ theo một tỉ lệ hằng số

<br>

<a id="node-0bym4wx"></a>

###### Kepler's second law — physical meaning and speed along orbit
<sub>Định luật II Kepler — ý nghĩa vật lý và tốc độ trên quỹ đạo</sub>

<p align="center"><kbd><img src="assets/j04ae74soc9.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái gs cho biết cái này có nghĩa hành tinh khi gần mặt trời hơn
> khi nó quanh quanh mật trời theo quỹ đạo elip thì nó sẽ đi nhanh
> hơn và chậm lại khi ra xa. 
>
>
>
> Và sau này Newton giải thích lại dùng công thức của luật hấp dẫn.

<br>

<a id="node-rniddz0"></a>

###### Kepler's second law — proof (1/4): orbital position and displacement Δr
<sub>Định luật II Kepler — chứng minh (1/4): vị trí quỹ đạo và độ dời Δr</sub>

<p align="center"><kbd><img src="assets/1e11urom36l.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì hình ảnh là vầy, hành tinh chuỷen động trên quỹ đạo elip.
> Ta có position vector r(t), và trong Δt, nó di duyển đến
> r(t+Δt) từ đó ta có vector Δr

<br>

<a id="node-iyu3te5"></a>

###### Kepler's second law — proof (2/4): swept area via cross product
<sub>Định luật II Kepler — chứng minh (2/4): diện tích quét qua tích có hướng</sub>

<p align="center"><kbd><img src="assets/cre1qh6vdc.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs cho rằng khi Δt vô cùng nhỏ, thì như đã biết, cung
> (đường cong) có thể coi như thẳng để diện tích của vùng giữa hai
> vector r(t) và r(t_Δt) có có thể coi như diện tích tam giác tạo bởi 3
> vector. Và diện tích này có thể được tính bằng 1/2 diện tích hình bình
> hàng tạo bởi hai vector Δr và r.
>
>
>
> Và bài 2 ta đã biết, với 3D vector, ta có thể tính diện tích hình bình hành
> này bằng cách tính độ lớn của vector cross product giữa hai vector.

<br>

<a id="node-uchr2ns"></a>

###### Kepler's second law — proof (3/4): linear approximation Δr ≈ v Δt
<sub>Định luật II Kepler — chứng minh (3/4): xấp xỉ tuyến tính Δr ≈ v Δt</sub>

<p align="center"><kbd><img src="assets/ohtrlws6by.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo ta sẽ dùng định nghĩa của velocity vector hồi nãy rằng 
> đạo hàm của vector r đối với t là velocity vector.
>
>
>
> Thế thì dr/dt = v và ta cũng biết, khi **thay các d bằng delta sẽ cho
> ta linear approximation**
>
>
>
> Δr / Δt ≈ v ⇔ **Δr ≈ v * Δt**

**🔗 See also:** [Velocity and acceleration — definition: velocity vector](#node-ba19hnw)

<br>

<a id="node-ryzkk5n"></a>

###### Kepler's second law — proof (4/4): swept area rate |r × v| is constant
<sub>Định luật II Kepler — chứng minh (4/4): tốc độ quét diện tích |r × v| là hằng số</sub>

<p align="center"><kbd><img src="assets/qa9nzodo4a.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, thế vector Δr bằng ~ v * Δt ta có Area ≈ (1/2) | r x
> v| Δt (vì Δt là constant nên có thể đưa ra ngoài)
>
>
>
> Lúc này ý nghĩa của định luật Kepler khi nói diện tích được swept
> theo tỉ lệ hằng số chính là ý nói diện tích sẽ tỉ lệ thuận với thời gian
> Δt (Area / Δt = constant)
>
>
>
> Điều này đồng nghĩa nói rằng độ lớn của cross product vector tạo
> bởi vector và vector v là hằng số

<br>

<a id="node-n5bnq0w"></a>

###### Central force derivation — step 1: vector r × v is constant
<sub>Dẫn xuất lực hướng tâm — bước 1: vectơ r × v là hằng số</sub>

<p align="center"><kbd><img src="assets/anzgbk6e2rb.png" width="80%"></kbd></p>

> [!NOTE]
> Nhận định tiếp theo là, mặt phẳng chuyển động sẽ chứa cả r, và v.
>
>
>
> Thế thì, vì cross product vector tạo bởi r và v ta đã biết sẽ vuông góc
>  với mặt phẳng tạo bởi r, v. mà, vậy r x v vuông góc với mặt phẳng
> chuyển động
>
>
>
> Và ý (1) đã nói r x v có constant length, và ý (2) này nói hướng của nó
> vuông góc với mặt phẳng chuyển động vốn là cố định. Do đó cả hai
> ý hàm nghĩa (r x v) là constant vector

<br>

<a id="node-x2l9yca"></a>

###### Central force derivation — step 2: time derivative d(r × v)/dt = 0
<sub>Dẫn xuất lực hướng tâm — bước 2: đạo hàm theo thời gian d(r × v)/dt = 0</sub>

<p align="center"><kbd><img src="assets/7jxdumzdc6f.png" width="80%"></kbd></p>

> [!NOTE]
> Và điều đó có nghĩa là đạo hàm của vector cross
> product r x v đối với t sẽ là 0

<br>

<a id="node-ema8a65"></a>

###### Central force derivation — step 3: product rule for cross product
<sub>Dẫn xuất lực hướng tâm — bước 3: quy tắc nhân cho tích có hướng</sub>

<p align="center"><kbd><img src="assets/fi2evef3r89.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho biết ta có thể áp dụng product rule đối với dot product
> và cross product chỉ cần chú ý giữ thứ tự của hai vector trong
> cross product  chứ đừng đảo lộn
>
>
>
> Có nghĩa là d(r x v) / dt = (dr / dt) x v + r x (dv / dt)
>
>
>
> (dr / dt) x v có nghĩa là cross product vector tạo bởi vector dr/dt
> với vector v

<br>

<a id="node-raatkqf"></a>

###### Central force derivation — step 4: substitution with v and a
<sub>Dẫn xuất lực hướng tâm — bước 4: thay thế với v và a</sub>

<p align="center"><kbd><img src="assets/gsc4p6iqam7.png" width="80%"></kbd></p>

> [!NOTE]
> Và dr/dt chính là vector v, và dv/dt
> chính là vector a (vector gia tốc)

<br>

<a id="node-cgjrvw3"></a>

###### Central force derivation — step 5: r × a = 0 implies a is parallel to r
<sub>Dẫn xuất lực hướng tâm — bước 5: r × a = 0 suy ra a cùng phương r</sub>

<p align="center"><kbd><img src="assets/eq1u774lndq.png" width="80%"></kbd></p>

> [!NOTE]
> v x v = 0 (ý nghĩa của cross product a x b là vector vuông góc với
> plane  tạo bởi a, b và có độ lớn bằng hình bình hành tạo bởi hai
> vector a, b. mà v, với v tạo hình bình hành có diện tích bằng 0, nên v
> x v = 0)
>
>
>
> Nên điều trên tương đương r x a = 0. và again điều này tương
> đương a và r song song (cùng phương)

<br>

<a id="node-1ulvgt8"></a>

###### Central force derivation — conclusion: acceleration along gravitational central force
<sub>Dẫn xuất lực hướng tâm — kết luận: gia tốc hướng theo lực hấp dẫn trung tâm</sub>

<p align="center"><kbd><img src="assets/m47ckfl9cib.png" width="80%"></kbd></p>

> [!NOTE]
> Và dựa theo kiến thức vật lý ta biết gia tốc sẽ có phương
> của lực trọng trường.

<br>

