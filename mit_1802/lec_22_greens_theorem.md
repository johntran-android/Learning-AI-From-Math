# Lec 22: Green's Theorem

📊 **Progress:** `26` Notes | `29` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**27 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 27 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Green's theorem** · Định lý Green |
| 1 | [Green's theorem — motivation: curl and conservative fields](#node-os394gk)<br><sub>Định lý Green — động lực: curl và trường bảo toàn</sub> |
| 2 | [Green's theorem — motivation: alternative to direct line integrals](#node-xec5fno)<br><sub>Định lý Green — động lực: giải pháp thay thế tích phân đường</sub> |
| 3 | [Green's theorem — statement](#node-uwq7vq5)<br><sub>Định lý Green — phát biểu</sub> |
| | **Example — Line integral on a shifted circle** · Ví dụ — Tích phân đường trên đường tròn lệch tâm |
| 4 | [Example — setup: unit circle centered at (2,0)](#node-rxcmnkg)<br><sub>Ví dụ — thiết lập: đường tròn đơn vị tâm tại (2,0)</sub> |
| 5 | [Example — vector field and difficulty of direct parametrization](#node-16prbwh)<br><sub>Ví dụ — trường vector và sự phức tạp khi tính trực tiếp</sub> |
| 6 | [Example — setting up double integral via Green's theorem](#node-o6opbfx)<br><sub>Ví dụ — thiết lập tích phân kép theo định lý Green</sub> |
| 7 | [Example — computing the curl of the vector field](#node-6eyvcu8)<br><sub>Ví dụ — tính curl của trường vector</sub> |
| 8 | [Example — rewriting integral in terms of center of mass](#node-t8iykun)<br><sub>Ví dụ — viết lại tích phân theo tọa độ trọng tâm</sub> |
| 9 | [Example — geometric values of center of mass and area](#node-aht7k8c)<br><sub>Ví dụ — giá trị hình học của trọng tâm và diện tích</sub> |
| 10 | [Example — final result of the line integral](#node-u250jr0)<br><sub>Ví dụ — kết quả cuối cùng của tích phân đường</sub> |
| | **Curl and conservative fields** · Curl và trường bảo toàn |
| 11 | [Conservative fields — implication of zero curl from Green's theorem](#node-xys8png)<br><sub>Trường bảo toàn — hệ quả curl triệt tiêu từ định lý Green</sub> |
| 12 | [Conservative fields — counterexample with undefined origin point](#node-97c2dnv)<br><sub>Trường bảo toàn — phản ví dụ với điểm gốc tọa độ không xác định</sub> |
| | **Proof of Green's theorem** · Chứng minh định lý Green |
| 13 | [Proof of Green's theorem — strategy (1/14): splitting into M and N components](#node-z9qdvrt)<br><sub>Chứng minh định lý Green — chiến lược (1/14): tách thành phần M và N</sub> |
| 14 | [Proof of Green's theorem — strategy (2/14): region decomposition](#node-froex8r)<br><sub>Chứng minh định lý Green — chiến lược (2/14): phân rã miền tích phân</sub> |
| 15 | [Proof of Green's theorem — strategy (3/14): boundary cancellation of subregions](#node-th3886j)<br><sub>Chứng minh định lý Green — chiến lược (3/14): triệt tiêu biên của các miền con</sub> |
| 16 | [Proof of Green's theorem — strategy (4/14): decomposing into simple regions](#node-c6uibov)<br><sub>Chứng minh định lý Green — chiến lược (4/14): phân rã thành các miền đơn giản</sub> |
| 17 | [Proof of Green's theorem — definition (5/14): vertically simple regions](#node-jf2z07a)<br><sub>Chứng minh định lý Green — định nghĩa (5/14): miền đơn giản theo phương đứng</sub> |
| 18 | [Proof of Green's theorem — setup (6/14): boundary curves of vertically simple region](#node-yf7wy7o)<br><sub>Chứng minh định lý Green — thiết lập (6/14): các đường biên của miền đơn giản</sub> |
| 19 | [Proof of Green's theorem — step (7/14): line integral on bottom boundary](#node-uoi20fe)<br><sub>Chứng minh định lý Green — bước (7/14): tích phân đường trên biên dưới</sub> |
| 20 | [Proof of Green's theorem — step (8/14): line integral on vertical boundaries](#node-ilxeazv)<br><sub>Chứng minh định lý Green — bước (8/14): tích phân đường trên các biên đứng</sub> |
| 21 | [Proof of Green's theorem — step (9/14): total line integral of M dx](#node-0c2s8gb)<br><sub>Chứng minh định lý Green — bước (9/14): tổng tích phân đường của M dx</sub> |
| 22 | [Proof of Green's theorem — step (10/14): setting up iterated double integral](#node-85x7k1b)<br><sub>Chứng minh định lý Green — bước (10/14): thiết lập tích phân kép lặp</sub> |
| 23 | [Proof of Green's theorem — step (11/14): integrating inner derivative via FTC](#node-voqwv6l)<br><sub>Chứng minh định lý Green — bước (11/14): tích phân đạo hàm trong nhờ FTC</sub> |
| 24 | [Proof of Green's theorem — step (12/14): evaluating inner integral](#node-ahgdgpw)<br><sub>Chứng minh định lý Green — bước (12/14): tính tích phân bên trong</sub> |
| 25 | [Proof of Green's theorem — step (13/14): matching double and line integrals](#node-fie91hk)<br><sub>Chứng minh định lý Green — bước (13/14): đối chiếu tích phân kép và tích phân đường</sub> |
| 26 | [Proof of Green's theorem — conclusion (14/14): extension to general regions](#node-r7rjnrd)<br><sub>Chứng minh định lý Green — kết luận (14/14): mở rộng cho miền tổng quát</sub> |
| | **Application — Planimeter** · Ứng dụng — Planimeter |
| 27 | [Planimeter — measuring area using line integrals](#node-qa69513)<br><sub>Planimeter — đo diện tích bằng tích phân đường</sub> |

</details>

---

<a id="node-looaf07"></a>

<br>

<a id="node-os394gk"></a>

## Green's theorem — motivation: curl and conservative fields
<sub>Định lý Green — động lực: curl và trường bảo toàn</sub>

<p align="center"><kbd><img src="assets/9851pbdzyy7.png" width="80%"></kbd></p>

> [!NOTE]
> Mở đầu gs nhắc lại bài trước ta đã biết khái niệm Curl of vector field:
> Curl(F) = N_x - M_y 
>
>
>
> Là cái cho ta biết how far một vector field có tính chất conservative
> (curl = 0 thì vector field sẽ conservative, thì curl càng lớn tức càng
> xa tính chất conservative)
>
>
>
> Thế thì conservative là tính chất mà ta đã biết là nếu ta tính line integral
> trên một đường closed curve thì sẽ bằng 0.

<br>

<a id="node-xec5fno"></a>

### Green's theorem — motivation: alternative to direct line integrals
<sub>Định lý Green — động lực: giải pháp thay thế tích phân đường</sub>

<p align="center"><kbd><img src="assets/metuz7qvo7k.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì nếu conservative thì ta suy ra ngay nó bằng 0 rồi, nhưng nếu
> không thì ta có khi muốn tính thì ngoài việc tính trực tiếp line integral thì
> gs cho rằng có thể có cách khác để tính line integral đối với closed curve
> mà bài này ta sẽ học đó là dùng Green's theorem

<br>

<a id="node-uwq7vq5"></a>

#### Green's theorem — statement
<sub>Định lý Green — phát biểu</sub>

<p align="center"><kbd><img src="assets/q5wqdj5ynq.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì định lý Green's nói rằng nếu ta có đường khép kín c bao quanh
> một vùng R và ta di chuyển trên đường khép kín c theo chiều ngược
> chiều kim đồng hồ. Và trên vùng này có trường vector F có tính defined
> và differentiable
>
>
>
> Khi đó tích phân đường trên curve c của F dot dr là bằng tích phân kép
> trên vùng R của curl(F) dA
>
>
>
> Và như vậy ta có:
>
>
>
> Tích phân trên curve c của Mdx + Ndy (là một cách thể hiện của  F dot
> dr) sẽ bằng tích phân kép trên vùng R của (N_x - M_y) dA
>
>
>
> Thế thì gs lưu ý ta rằng, hai vế trái phải của định lý này có bản chất
> khác nhau, một cái là tích phân trên đường cong c trong khi vế phải là
> tích phân kép trên vùng (area) bên trong đường c.
>
>
>
> Gs nói thêm việc tính theo chiều ngược kim đồng hồ là để match với
> convention là curl(F) = N_x - M_y

<br>

<a id="node-rxcmnkg"></a>

##### Example — setup: unit circle centered at (2,0)
<sub>Ví dụ — thiết lập: đường tròn đơn vị tâm tại (2,0)</sub>

<p align="center"><kbd><img src="assets/vow5vjp15kk.png" width="80%"></kbd></p>

> [!NOTE]
> gs lưu ý ta rằng định lý Green chỉ đúng với Closed curves.
>
>
>
> Ta làm một ví dụ c là đường tròn bán kính đơn vị nhưng tâm tại (2,0)

<br>

<a id="node-16prbwh"></a>

###### Example — vector field and difficulty of direct parametrization
<sub>Ví dụ — trường vector và sự phức tạp khi tính trực tiếp</sub>

<p align="center"><kbd><img src="assets/7807my6aeq3.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta muốn tính line integral của F dot dr với F là vector field:
> <ye^-x, (0.5x² - e^-x)>
>
>
>
> Thế thì nếu phải tính một cách trực tiếp, thì như đã  biết (một cách làm)
> là ta sẽ express x, y dưới dạng một parameter ví dụ θ:
>
>
>
> x = 2 + cos(θ), y = sin(θ) từ đó dx = -sin(θ)dθ, 
> dy = cos(θ)dθ và thế vào ta sẽ tính tích phân theo variable θ
>
>
>
> Tuy nhiên có thể thấy nếu làm vậy ta sẽ thấy nó rất phức tạp khi có dính
> đến e^-x...
>
>
>
> Do đó ta sẽ dùng Green theorem

<br>

<a id="node-o6opbfx"></a>

###### Example — setting up double integral via Green's theorem
<sub>Ví dụ — thiết lập tích phân kép theo định lý Green</sub>

<p align="center"><kbd><img src="assets/xtjmfd5pski.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì theo Green theorem ta cần tính tích phân trên R (N_x -
> M_y)dA với R là vùng giới hạn bởi đường tròn.
>
>
>
> Thì để tính double integral, ta cần phải chia R ra thành các vùng dA
> và như đã biết ta cần xác định bound của x, y nhưng trong bài toán
> này ta nhớ rằng sẽ dễ hơn nếu dùng polar coordinate
>
>
>
> Thế thì hướng giải quyết là ta sẽ change variable để ship nó về thành
> đường tròn tâm tại origin và sau đó dùng polar coordinate

<br>

<a id="node-6eyvcu8"></a>

###### Example — computing the curl of the vector field
<sub>Ví dụ — tính curl của trường vector</sub>

<p align="center"><kbd><img src="assets/6kin6z9eogy.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy thì N_x - M_y dễ tính, ra chỉ còn là x
>
>
>
> Gs lấy ví dụ này để minh họa cho việc ta dùng Green theorem sẽ
> giúp đơn giản hóa hơn nhiều so với tính line integral

<br>

<a id="node-t8iykun"></a>

###### Example — rewriting integral in terms of center of mass
<sub>Ví dụ — viết lại tích phân theo tọa độ trọng tâm</sub>

<p align="center"><kbd><img src="assets/g43qex2eo8m.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta đã biết ở bài trước đây rằng double integral có thể giúp ta tính
> center of mass (trọng tâm) (theo link xanh) của một flatten object có hình
> dạng của vùng R bằng:
>
>
>
> x_bar = **tích phân kép trên vùng R của x . θ . dA** / **Khối lượng của vật
> phẳng (Mass of planar object)**
>
>
>
> với θ là density có thể là hàm phụ thuộc x, nhưng ở đây gs cho rằng
> ta có  density đồng nhất: θ = 1
>
>
>
> Và khối lượng của object tính bằng **tích phân kép trên vùng R của θ
> dA**  thì với **θ = 1**, nó sẽ là **tích phân kép trên vùng R của θ
> dA** thì chính là  **diện tích vùng R**  (theo link tím)
>
>
>
> Từ đó, tích phân kép trên vùng R của x . θ . dA =
>
>
>
> **Tích phân kép trên vùng R của x . dA = x_bar * Diện tích vùng R**

**🔗 See also:** [Applications — coordinates of the center of mass](./lec_17_double_integrals_in_polar_coordinates.md#node-8twb2v4) · [Applications — finding total mass with variable density](./lec_17_double_integrals_in_polar_coordinates.md#node-8uiv5d5)

<br>

<a id="node-aht7k8c"></a>

###### Example — geometric values of center of mass and area
<sub>Ví dụ — giá trị hình học của trọng tâm và diện tích</sub>

<p align="center"><kbd><img src="assets/5bvy1n9to23.png" width="80%"></kbd></p>

<br>

<a id="node-u250jr0"></a>

###### Example — final result of the line integral
<sub>Ví dụ — kết quả cuối cùng của tích phân đường</sub>

<p align="center"><kbd><img src="assets/21i8qf1nq75.png" width="80%"></kbd></p>

> [!NOTE]
> Và theo hình học, ta biết ngay x_bar = 2 vì tâm của hình tròn là tại x =
> 2. Và diện tích của hình tròn (vùng R) là pi (vì bán kính = 1, pi × r² =
> pi)
>
>
>
> Từ đó ta có ngay kết quả là 2π
>
>
>
> Nếu không có quan sát hình học thì ta có thể tính tích phân kép này
> đơn giản hơn là tính line integral

<br>

<a id="node-xys8png"></a>

###### Conservative fields — implication of zero curl from Green's theorem
<sub>Trường bảo toàn — hệ quả curl triệt tiêu từ định lý Green</sub>

<p align="center"><kbd><img src="assets/tnismaf0799.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/z3audq98vlf.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì nếu ta có curl (F) = 0 thì theo Green theorem, tích phân trên
> closed curve c sẽ bằng 0, và đây chính là tính chất Conservative.
> Thành ra đây cũng chính là chứng minh cho việc nếu vector field F có
> curl(F) = 0 thì nó có tính conservative

<br>

<a id="node-97c2dnv"></a>

###### Conservative fields — counterexample with undefined origin point
<sub>Trường bảo toàn — phản ví dụ với điểm gốc tọa độ không xác định</sub>

<p align="center"><kbd><img src="assets/93tksj7yyyl.png" width="80%"></kbd></p>

> [!NOTE]
> Xong gs nói qua về một trường hợp trong pset 8 khi ta có curl F = 0
> tại mọi điểm trong hình tròn  nhưng F không conservative.
>
>
>
> Là bởi trong PSet đó, vector field F tuy có curl = 0 nhưng nó không
> defined tại origin, từ đó không differentiable (không có partial
> derivative) N_x, M_y thì đồng nghĩa cũng không có curl F tại đó.
>
>
>
> Do đó, tuy curl F = 0 tại mọi điểm trừ origin trong hình tròn nhưng nó
> không conservative biểu hiện là khi tính line integral trên C của F dot
> dr thì ra kết quả 2π khác 0

<br>

<a id="node-z9qdvrt"></a>

###### Proof of Green's theorem — strategy (1/14): splitting into M and N components
<sub>Chứng minh định lý Green — chiến lược (1/14): tách thành phần M và N</sub>

<p align="center"><kbd><img src="assets/8y4r2tg7n1w.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo ta sẽ chứng minh Green theorem: Thì vế trái của Green 
> theorem là line integral, là tích phân trên c của F dot dr = tích phân
> trên c của Mdx + Ndy
>
>
>
> Và vế phải là tích phân kép trên vùng R của curl(F)dA = tích phân
> kép trên vùng R của (N_x - M_y) dA
>
>
>
> Thế thì gs cho rằng đầu tiên ta sẽ chứng minh 
>
>
>
> tích phân trên c của Mdx  bằng tích phân kép trên vùng R của (- M_y) dA
>
>
>
> tức là ứng với trường hợp M = 0
>
>
>
> Và sau đó ta chứng minh 
>
>
>
> tích phân trên c của Ndy  bằng tích phân kép trên vùng R của (- N_x) dA
>
>
>
> tức là ứng với trường hợp N = 0
>
>
>
> Thì khi đó tổng hai case lại ta sẽ có case tổng quát

<br>

<a id="node-froex8r"></a>

###### Proof of Green's theorem — strategy (2/14): region decomposition
<sub>Chứng minh định lý Green — chiến lược (2/14): phân rã miền tích phân</sub>

<p align="center"><kbd><img src="assets/do8u0nswxct.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì tiếp theo, gs nói vấn đề là curve của ta có thể
> phức tạp. Do đó, quan sát thứ hai, đó là ta có thể tách
> vùng R thành các vùng đơn giản hơn.

<br>

<a id="node-th3886j"></a>

###### Proof of Green's theorem — strategy (3/14): boundary cancellation of subregions
<sub>Chứng minh định lý Green — chiến lược (3/14): triệt tiêu biên của các miền con</sub>

<p align="center"><kbd><img src="assets/o8kk96f1iik.png" width="80%"></kbd></p>

> [!NOTE]
> Điều này có nghĩa là, nếu ta chứng minh được tích phân của Mdx
> trên c1 = tích phân kép trên R1 của -M_ydA và tích phân của Mdx
> trên c2 = tích phân kép trên R2 của -M_ydA
>
>
>
> Thì khi cộng vế theo vế, vế trái sẽ chính là tích phân đường của Mdx
> trên c (lí do là vì c1 và c2 có hai đoạn không thuộc c nhưng đi theo
> hai hướng ngược nhau nên sẽ cancel out nhau để lại chính là c
>
>
>
> Và vế phải là tích phân kép của -M_y dA trên vùng R1 và R2 thì vì
> R1 + R2 = R nên nó đương nhiên là tích phân kép của -M_y dA trên R
>
>
>
> Có nghĩa ý chính là, nếu ta có thể chứng minh Green theorem trên
> một region nhỏ hơn ví dụ trên R1 với curve C1 và trên R2 với curve C2
> thì nó cũng sẽ đúng trên vùng lớn hơn R1+R2

<br>

<a id="node-c6uibov"></a>

###### Proof of Green's theorem — strategy (4/14): decomposing into simple regions
<sub>Chứng minh định lý Green — chiến lược (4/14): phân rã thành các miền đơn giản</sub>

<p align="center"><kbd><img src="assets/67rn3mioxrw.png" width="80%"></kbd></p>

> [!NOTE]
> Và đại khái là từ đó ta có thể cắt vùng R thành các vùng nhỏ hơn
> sao cho có thể dễ tính bound của integral

<br>

<a id="node-jf2z07a"></a>

###### Proof of Green's theorem — definition (5/14): vertically simple regions
<sub>Chứng minh định lý Green — định nghĩa (5/14): miền đơn giản theo phương đứng</sub>

<p align="center"><kbd><img src="assets/5dohu11f9ox.png" width="80%"></kbd></p>

> [!NOTE]
> Và  cụ thể là ta cắt R thành các vùng gọi là "vertically simple" có đặc điểm
> là đc định nghĩa bởi x trong range (a,b) và y trong range f1(x), f2(x)

<br>

<a id="node-yf7wy7o"></a>

###### Proof of Green's theorem — setup (6/14): boundary curves of vertically simple region
<sub>Chứng minh định lý Green — thiết lập (6/14): các đường biên của miền đơn giản</sub>

<p align="center"><kbd><img src="assets/veuhp6fhhi.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, vậy ta sẽ cần chứng minh Green theorem trên một vùng
> vertically simple như vầy, x từ a đến b còn y từ f1(x) đến f2(x)
>
>
>
> thì C tạo bởi 4 đoạn

<br>

<a id="node-uoi20fe"></a>

###### Proof of Green's theorem — step (7/14): line integral on bottom boundary
<sub>Chứng minh định lý Green — bước (7/14): tích phân đường trên biên dưới</sub>

<p align="center"><kbd><img src="assets/xn3du1083sd.png" width="80%"></kbd></p>

> [!NOTE]
> Rồi, thế thì trên c1, tích phân M dx (với M đương nhiên có thể là
> function theo x, y ( F là vector field định nghĩa bởi F = <M, N> và
> vector field theo định nghĩa là tại mỗi điểm <x,y> trong plane thì
> gắn với một vector F = <M, N> và vector này phụ thuộc <x,y>
> (thay đổi theo x, y) nên dĩ nhiên M, N là function theo x, y: M(x,y),
> N(x,y)
>
>
>
> Vậy trên c1 ta có x từ a đến b còn y = f1(x) do đó tích phân trên c1
> của Mdx mà viết cụ thể hơn là tích phân của M(x,y)dx sẽ trở thành
> tích phân từ a đến b của M(x, f1(x)) dx

<br>

<a id="node-ilxeazv"></a>

###### Proof of Green's theorem — step (8/14): line integral on vertical boundaries
<sub>Chứng minh định lý Green — bước (8/14): tích phân đường trên các biên đứng</sub>

<p align="center"><kbd><img src="assets/l4r9asay5en.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo là tích phân trên c2, thì trên c2 chính là ứng với x = b, là
> constant value, do đó dx = 0
>
>
>
> Vậy thì tích phân trên c2 của M(x, y) dx = 0.
>
>
>
> Gs nói thêm ta để ý rằng, chính nhờ observation 1 trong đó ta xét
> special case là N = 0 để rồi ta muốn chứng minh / chỉ xét tích phân 
> của M dx (bằng tích phân kép của - M_y dA) theo dx thôi.
>
>
>
> Do đó, hay nhờ đó mà trong đoạn c2 này, như ta nói ở trên là dx = 0
> cộng với việc không có dy (tích phân không dính / bởi dy) nên kết quả
> là trên c2 thì tích phân của M(x,y) dx = 0
>
>
>
> Và tương tự, tích phân trên c4 cũng bằng 0

<br>

<a id="node-0c2s8gb"></a>

###### Proof of Green's theorem — step (9/14): total line integral of M dx
<sub>Chứng minh định lý Green — bước (9/14): tổng tích phân đường của M dx</sub>

<p align="center"><kbd><img src="assets/ygo3ujwui8a.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/oe98mqxpd4.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, trên c3, ta sẽ tính tương tự c1: trên đó, x sẽ từ b đến a và y = f2(x)
>
>
>
> Nên tích phân M(x,y) dx trên c3 bằng tích phân x từ b đến a M(x, f2(x))dx
> và cũng bằng - tích phân từ a đến b của M(x, f2(x)) dx
>
>
>
> Tổng hợp lại tích phân trên c của M dx bằng:
>
>
>
> tích phân từ a đến b của M(x, f1(x)) dx - tích phân từ a đến b của M(x, f2(x)) dx

**🔗 See also:** [Proof of Green's theorem — step (13/14): matching double and line integrals](#node-fie91hk)

<br>

<a id="node-85x7k1b"></a>

###### Proof of Green's theorem — step (10/14): setting up iterated double integral
<sub>Chứng minh định lý Green — bước (10/14): thiết lập tích phân kép lặp</sub>

<p align="center"><kbd><img src="assets/7hzvo3c3eyt.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, đó là vế trái - tích phân trên c của M dx. Còn bây giờ ta xét
> vế phải - **tích phân trên R của - M_y dA** cũng là **tích phân trên R
> của - M_y dy dx**
>
>
>
> Gs cho rằng cách set up vùng R giúp ta dễ dàng có bound của  x và y
> đó là inner integral theo y sẽ từ f1(x) đến f2(x) mang ý nghĩa  là với
> fixed value x thì y sẽ có range f1(x) đến f2(x). Và outer bound integral
> sẽ là từ a đến b

<br>

<a id="node-voqwv6l"></a>

###### Proof of Green's theorem — step (11/14): integrating inner derivative via FTC
<sub>Chứng minh định lý Green — bước (11/14): tích phân đạo hàm trong nhờ FTC</sub>

<p align="center"><kbd><img src="assets/0mflsrdt5pc.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì inner integral: tich phân của partial derivative của M wrt y dy
> sẽ chính là M. Cái này là do tích phân của derivative of function sẽ
> cho ra lại function
>
>
>
> M là hàm theo x, y: M(x,y) nhưng khi xét partial derivative của M wrt
> y thì coi x như constant.
>
>
>
> Do đó tương tự như khi tích phân x từ a đến b derivative của f(x) tức
> f'(x): tích phân f'(x)dx , thì kết quả chính là f(x) (đương nhiên là f(x)
> evaluated tại b - f(x) evaluated tại a (Đây là Fundamental Theorem
> of Calculus Part 2.
>
>
>
> Thì ở đây tích phân theo y của partial M(x,y) / partial y dy sẽ chính là
> M(x, y) (tương tự, sẽ là M(x,y) evaluated tại f2(x) - M(x,y) evaluated
> tại f1(x)

<br>

<a id="node-ahgdgpw"></a>

###### Proof of Green's theorem — step (12/14): evaluating inner integral
<sub>Chứng minh định lý Green — bước (12/14): tính tích phân bên trong</sub>

<p align="center"><kbd><img src="assets/q3o8zkvwroe.png" width="80%"></kbd></p>

> [!NOTE]
> Kết quả ta có inner integral là M(x, f2(x)) - M(x, f1(x))

<br>

<a id="node-fie91hk"></a>

###### Proof of Green's theorem — step (13/14): matching double and line integrals
<sub>Chứng minh định lý Green — bước (13/14): đối chiếu tích phân kép và tích phân đường</sub>

<p align="center"><kbd><img src="assets/rq3l03gunbf.png" width="80%"></kbd></p>

> [!NOTE]
> Và như vậy ta có tích phân kép sẽ bằng - tích phân x từ a đến b của
> [M(x, f2(x)) - M(x, f1(x))]dx
>
>
>
> Và đây chính là y như vế trái, vậy là ta đã chứng minh xong

**🔗 See also:** [Proof of Green's theorem — step (9/14): total line integral of M dx](#node-0c2s8gb)

<br>

<a id="node-r7rjnrd"></a>

###### Proof of Green's theorem — conclusion (14/14): extension to general regions
<sub>Chứng minh định lý Green — kết luận (14/14): mở rộng cho miền tổng quát</sub>

<p align="center"><kbd><img src="assets/zu7t0z62unn.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy, chứng minh vừa rồi cộng với / kết hợp với việc ta đã chứng
> minh rằng
>
>
>
> line integral trên c2
>
>
>
> =  line integral trên c1 + line integral trên c2
>
>
>
> = tích phân kép trên R1 + tích phân kép trên R2
>
>
>
> = tích phân kép trên R
>
>
>
> Thì điều này có nghĩa là bằng cách kết hợp các vùng R_i có tính chất
> vertically simple  mà trên đó theorem đã được chứng minh là đúng thì
> ta sẽ có toàn vùng R, đồng nghĩa là ta đã chứng minh Green theorem
> trên vùng bất kì

<br>

<a id="node-qa69513"></a>

###### Planimeter — measuring area using line integrals
<sub>Planimeter — đo diện tích bằng tích phân đường</sub>

<p align="center"><kbd><img src="assets/7y45ucojnse.png" width="80%"></kbd></p>

> [!NOTE]
> phần cuối gs nói về một công cụ dùng để đo diện tích làm việc
> bằng cách tính line integral

<br>

