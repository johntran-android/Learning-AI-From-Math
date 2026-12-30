# Lec 2: Determinant, Cross Product

📊 **Progress:** `16` Notes | `21` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**20 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Review of dot product and scalar projection** · Ôn tập tích vô hướng và hình chiếu vô hướng |
| 1 | [Dot product — review and geometric applications](#node-8kkd4d9)<br><sub>Tích vô hướng — ôn tập và ứng dụng hình học</sub> |
| 2 | [Dot product — scalar projection onto a unit vector](#node-ty6aj2z)<br><sub>Tích vô hướng — hình chiếu vô hướng lên vectơ đơn vị</sub> |
| | **2D determinant and area** · Định thức 2D và diện tích |
| 3 | [2D determinant — motivation from triangle area](#node-04irbrz)<br><sub>Định thức 2D — động lực từ diện tích tam giác</sub> |
| 4 | [2D determinant — method via 90° rotation](#node-iklpmd0)<br><sub>Định thức 2D — phương pháp xoay 90°</sub> |
| 5 | [2D determinant — computing the rotated vector](#node-x3tt19o)<br><sub>Định thức 2D — tính toán vectơ sau khi xoay</sub> |
| 6 | [2D determinant — derivation of 2D rotation matrix](#node-tfkyz6q)<br><sub>Định thức 2D — xây dựng ma trận xoay 2D</sub> |
| 7 | [2D determinant — coordinates of perpendicular vector](#node-hqstsep)<br><sub>Định thức 2D — toạ độ của vectơ vuông góc</sub> |
| 8 | [2D determinant — definition and parallelogram area](#node-wc2svhz)<br><sub>Định thức 2D — định nghĩa và diện tích hình bình hành</sub> |
| 9 | [2D determinant — corollary: area of a triangle](#node-h42wet1)<br><sub>Định thức 2D — hệ quả: diện tích hình tam giác</sub> |
| | **3D determinant and parallelepiped volume** · Định thức 3D và thể tích hình hộp |
| 10 | [3D determinant — expansion by cofactors](#node-3ecldsj)<br><sub>Định thức 3D — khai triển phần bù đại số</sub> |
| 11 | [3D determinant — meaning: volume of parallelepiped](#node-yodlng2)<br><sub>Định thức 3D — ý nghĩa: thể tích hình hộp</sub> |
| | **Cross product in 3D** · Tích có hướng trong không gian |
| 12 | [Cross product — definition via symbolic determinant](#node-3p6bzh6)<br><sub>Tích có hướng — định nghĩa qua định thức hình thức</sub> |
| 13 | [Cross product — determinant formula by components](#node-g69m6zs)<br><sub>Tích có hướng — công thức định thức theo toạ độ</sub> |
| 14 | [Cross product — geometric properties and direction](#node-qv843wh)<br><sub>Tích có hướng — tính chất hình học và phương hướng</sub> |
| | **Cross product of unit coordinate vectors** · Tích có hướng của các vectơ đơn vị toạ độ |
| 15 | [Unit vectors cross product — example: computing i × j](#node-wdjdkyd)<br><sub>Tích vectơ đơn vị — ví dụ: tính tích i × j</sub> |
| 16 | [Unit vectors cross product — algebraic verification of i × j = k](#node-gqp6baa)<br><sub>Tích vectơ đơn vị — kiểm chứng đại số i × j = k</sub> |
| | **Triple scalar product and volume** · Tích hỗn tạp và thể tích hình hộp |
| 17 | [Triple product — geometric interpretation of volume](#node-7shmm0y)<br><sub>Tích hỗn tạp — góc nhìn hình học về thể tích</sub> |
| 18 | [Triple product — base area and projection height](#node-nljzcgy)<br><sub>Tích hỗn tạp — diện tích đáy và chiều cao hình chiếu</sub> |
| 19 | [Triple product — equating A · (B × C) to volume](#node-dhymles)<br><sub>Tích hỗn tạp — biểu thức A · (B × C) cho thể tích</sub> |
| 20 | [Triple product — equivalence with 3x3 determinant](#node-bwdmfkz)<br><sub>Tích hỗn tạp — tính tương đương với định thức 3x3</sub> |

---

<a id="node-msb7pyb"></a>

<br>

<a id="node-8kkd4d9"></a>

## Dot product — review and geometric applications
<sub>Tích vô hướng — ôn tập và ứng dụng hình học</sub>

<p align="center"><kbd><img src="assets/whpxuq26sz.png" width="80%"></kbd></p>

> [!NOTE]
> review bài trước ta đã biết về **dot product**, chứng minh nó.
> Và ứng dụng của nó giúp **tính góc (giữa hai vector) và độ dài
> vector**.
>
>
>
> Từ đó dùng nó để **xác định hai vector có vuông góc hay
> không**

<br>

<a id="node-ty6aj2z"></a>

### Dot product — scalar projection onto a unit vector
<sub>Tích vô hướng — hình chiếu vô hướng lên vectơ đơn vị</sub>

<p align="center"><kbd><img src="assets/pq4if0qtlbp.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là **tiếp nối** một phần nói về **ứng dụng của dot product**. Đó là cho thấy
> **thêm một ý nghĩa** của việc **dot product giữa vector a và UNIT vector u^**
>
>
>
> Khi tính dot product của vector a và vector u^, nó cho ta **độ lớn của phần hình
> chiếu của vector a lên vector u^**. Hay nói cách khác, đó chính là **ta chiếu
> vector lên u^ để có vector p** và **tính độ lớn vector p chính là aTu^ (a dot product**
> u^)
>
>
>
> Từ dưới sẽ **ghi u cho gọn**. Cứ hiểu nó là unit vector u^
>
>
>
> Theo 1802 thì lập luận như sau: theo hình học, phần hình chiếu của a trên u,
> gọi là p đi, sẽ là |a|*cos(θ).
>
>
>
> Và vì u là unit vector, tức |u| = 1, ta có p = |a|*cos(θ) = |a|*1 × cos(θ)
> = |a|*|u|*cos(θ). 
>
>
>
> Thì đây chính là dot product của a và u: **aTu** như đã chứng minh bữa trước (rằng
> aTb = |a|*|b|*cos(θ)
>
>
>
> ====
>
>
>
> Ta có thể liên hệ với 1806, khi đó mình học về việc project vector b lên vector
> a. Nói theo ngôn ngữ của 1806, vector projection của b lên a sẽ nằm trong
> subspace span bởi vector a, nên ta có thể biểu diễn p bởi (linear combination
> of) a với coefficient x: p = ax 
>
>
>
> Khi đó b = p + e = ax + e ⇒ e = b - ax. e là phần còn dư của v sau khi
> project lên a, ta có e sẽ vuông góc với a: aTe = 0
>
>
>
> Từ đó: aT(b-ax) = 0 ⇔ aTb - aTax = 0 ⇔ x = aTb/aTa
>
>
>
> ⇒ p = ax = aaTb/aTa
>
>
>
> Thế thì, nếu **a là unit vector**, tức |a|² = aTa = 1, thì p = aaTb
>
>
>
> Bình phương độ lớn của p:
>
>
>
> |p|² = pTp =  (aaTb)T(aaTb) = bT(aaT)T(aaTb) = bTaaTaaTb
>
>
>
> = bTaaTb = (aTb)² vì aTb là scalar, nên aTb = bTa ⇒ bTaaTb = (aTb)(aTb)
>
>
>
> **= (aTb)²**
>
>
>
> Vậy **độ lớn của p = aTb**
>
>
>
> hay với vector a và u, thì độ lớn của vector p khi project a lên u là **aTu
>
>
>
> Như vậy ta có 2 cách tiếp cận để cho thấy ý nghĩa phép product giữa v ector
> a và unit vector u
>
>
>
> Để rồi thấy rằng cách tiếp cận của 1806 là tổng quát hơn khi cho phép tìm
> projection của vector b lên vector a bất kì (không phải unit vector). Và nó
> cho phép tìm ra vector p thay vì chỉ là tính độ lớn của component của b trên a**

<br>

<a id="node-04irbrz"></a>

#### 2D determinant — motivation from triangle area
<sub>Định thức 2D — động lực từ diện tích tam giác</sub>

<p align="center"><kbd><img src="assets/9ac6zkhps6.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp gs đặt vấn đề **tính diện tích của hình đa giác**.
>
>
>
> Thì ta có thể tiếp cận theo lối **tính diện tích các tam giác**. Và với tam
> giác, nếu có hai vector A, B, ta có thể tính diện tích là **1/2 * đáy * cao**
> với **đáy = length của vector A**, **cao là length vector B * sin(θ)**.
>
>
>
> Vậy thì ta có thể dùng công thức bữa trước để tính cos(θ):
>
>
>
> **cos(θ) = [dot product của A, B] / [length A * length B]**
>
>
>
> Rồi **từ đó tính ra sin(θ)**
>
>
>
> Tuy nhiên cách này phức tạp, có thể làm đơn giản hơn với khái niệm
> **determinant**

<br>

<a id="node-iklpmd0"></a>

##### 2D determinant — method via 90° rotation
<sub>Định thức 2D — phương pháp xoay 90°</sub>

<p align="center"><kbd><img src="assets/vhg3ewmx9nn.png" width="80%"></kbd></p>

> [!NOTE]
> Cách đó là, ta sẽ **xoay vector A 90 độ để có A'**. Đương nhiên độ
> dài hai vector như nhau: |A| = |A'|.
>
>
>
> Và góc giữa A' và B, gọi là θ' sẽ bằng 90 - θ. Nên **sin(θ)
> = cos(θ')**.
>
>
>
> Từ đó công thức mà ta dùng để tính diện tích tam giác
> |A|*|B|*sin(θ) sẽ trở thành  **|A'|*|B|*cos(θ')**
>
>
>
> Và do đây **chính là A' dot product B** nên ta **chỉ cần tìm vector A'**
> là xong

<br>

<a id="node-x3tt19o"></a>

###### 2D determinant — computing the rotated vector
<sub>Định thức 2D — tính toán vectơ sau khi xoay</sub>

<p align="center"><kbd><img src="assets/hp08dh3y4nm.png" width="80%"></kbd></p>

> [!NOTE]
> gs hỏi rằng ta có thể tính được A' (là rotation của A một góc 90 độ)
> không?

<br>

<a id="node-tfkyz6q"></a>

###### 2D determinant — derivation of 2D rotation matrix
<sub>Định thức 2D — xây dựng ma trận xoay 2D</sub>

<p align="center"><kbd><img src="assets/4k20c9g0jbr.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì với 18.06, ta chỉ việc xây dựng **rotation matrix** như sau:
>
>
>
> Rotation là một **linear transformation**, để thể hiện Q - rotation matrix đứng
> sau linear transformation này ta sẽ làm theo quy trình:
>
>
>
> i) chuẩn bị **hai bộ basis**, ở đây ta đều dùng **Standard basis: {i, j}**
>
>
>
> ii) **thể hiện linear transformation của input basis** (tức T(i) và T(j) bởi (linear
> combination của) **output basis**. Khi đó các  **coefficients  chính là col của
> matrix**
>
>
>
> Thế thì basis vector i = <1,0> khi xoay một góc φ sẽ trở thành vector
> <cos(φ), sin(φ)>. Vậy T(i) = <cos(φ), sin(φ)>
>
>
>
> Ta sẽ thể hiện nó theo linear combination của output basis, cũng là {i, j}
>
>
>
> T(i) = <cos(φ), sin(φ)> = cos(φ)***i** + sin(φ)***j**
>
>
>
> → khi đó coefficients chính là component của col1 của Q = [cos(φ), sin(φ)]
>
>
>
> Tương tự, basis vector j = <0,1> khi xoay một góc phi sẽ trở thành  vector
> <-sin(φ), cos(φ)>. Hay T(j) = <-sin(φ), cos(φ)>
>
>
>
> Ta cũng thể hiện T(j) dưới dạng combination của các output basis vector (i,j)
>
>
>
> T(j) = <-sin(φ), cos(φ)> = -sin(φ)***i** + cos(φ)***j**
>
>
>
> → khi đó coefficients chính là components của col2 của Q = [-sin(φ), cos(φ)]
>
>
>
> Vậy Q - matrix giúp rotate space (mọi vector trong space) một góc φ là
> [cos(φ), sin(φ); -sin(φ), cos(φ)]
>
>
>
> Với φ = 90 độ Q sẽ là [0 -1; 1 0]
>
>
>
> Qa = **[-a2, a1]. Vậy vector A = <a1, a2> khi được transform (rotate) bởi
> Q sẽ được A' = <-a2, a1>**

<br>

<a id="node-hqstsep"></a>

###### 2D determinant — coordinates of perpendicular vector
<sub>Định thức 2D — toạ độ của vectơ vuông góc</sub>

<p align="center"><kbd><img src="assets/f3r7qiq4tjs.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cũng ra cùng kết quả rằng
> vector A' = <-a2, a1>

<br>

<a id="node-wc2svhz"></a>

###### 2D determinant — definition and parallelogram area
<sub>Định thức 2D — định nghĩa và diện tích hình bình hành</sub>

<p align="center"><kbd><img src="assets/1pe5w78ivbi.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó gs có công thức của **diện tích hình bình hành tạo bởi
> hai vector A, B**. Đây gọi là **determinant** của hai vector A và B.
> Qua 1806 ta cũng biết đó là det của matrix mà A và B là hai
> column
>
>
>
> Chú ý ràng nó có thể âm
>
> DIỆN TÍCH HÌNH BÌNH HÀNH TẠO BỞI HAI 2D VECTOR A,B
> LÀ (TRỊ TUYỆT ĐỐI) CỦA DETERMINANT CỦA CHÚNG

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác và hiểu sâu bản chất, đặc biệt là việc nhận diện định thức có thể âm nên diện tích hình bình hành cần lấy giá trị tuyệt đối.
>
> **✓ Strengths**
> - Nhận biết chính xác mối liên hệ giữa diện tích hình bình hành và giá trị tuyệt đối của định thức.
> - Liên hệ tốt với kiến thức đại số tuyến tính (18.06) về việc lập ma trận từ hai vector.
>
> **💡 Deeper notes**
> - Trên bảng giảng viên xếp hai vector thành hai hàng, nhưng do det(A) = det(A^T) nên dù xếp A và B thành hàng hay cột thì kết quả độ lớn vẫn như nhau.
> - Dấu của định thức phản ánh hướng (orientation / chiều quay từ A sang B theo ngược chiều kim đồng hồ).

**🔗 See also:** [General transformation — transformation of basis edge vectors](./lec_18_change_of_variables.md#node-0jb0hwz) · [Linear transformation — parallelogram area via 2x2 determinant](./lec_18_change_of_variables.md#node-x4fkrnp)

<br>

<a id="node-h42wet1"></a>

###### 2D determinant — corollary: area of a triangle
<sub>Định thức 2D — hệ quả: diện tích hình tam giác</sub>

<p align="center"><kbd><img src="assets/2fzkgveyx8i.png" width="80%"></kbd></p>

> [!NOTE]
> Và như vậy diện tích hình tam giác (= 1/2 hình
> bình hành) sẽ là 1/2 det(A, B)

<br>

<a id="node-3ecldsj"></a>

###### 3D determinant — expansion by cofactors
<sub>Định thức 3D — khai triển phần bù đại số</sub>

<p align="center"><kbd><img src="assets/v5wqj6t14f.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp gs nói về determinant trong space (ý là 3D space). Thì det của 3
> vector A, B, C có công thức như vầy. Từ **18.06** thì ta dễ thấy nó chính
> là t**ính det của matrix ABC** (3 columns là các vector A, B, C) theo
> **cofactor formula**: ta có thể chọn một cols hoặc một hàng để tính.
>
>
>
> Ở đây chọn hàng 1, thì các **entry** sẽ **nhân** với **cofactor** của nó là d**et
> của matrix nhỏ hơn** được tạo ra bằng cách **bỏ đi hàng và cột của
> entry**. Dấu của cofactor sẽ là + hoặc - nếu **tổng index row/cols là chẵn
> hay lẻ**

<br>

<a id="node-yodlng2"></a>

###### 3D determinant — meaning: volume of parallelepiped
<sub>Định thức 3D — ý nghĩa: thể tích hình hộp</sub>

<p align="center"><kbd><img src="assets/g3h96eb1b9c.png" width="80%"></kbd></p>

> [!NOTE]
> và (absolute value của) nó **chính là volume (thể tích)
> của hình hộp (parallelepiped) tạo bởi 3 vector này**

**🔗 See also:** [Plane equation — method 1: coplanarity via zero volume determinant](./lec_3_matrix_inverse_matrix.md#node-l4alsam)

<br>

<a id="node-3p6bzh6"></a>

###### Cross product — definition via symbolic determinant
<sub>Tích có hướng — định nghĩa qua định thức hình thức</sub>

<p align="center"><kbd><img src="assets/w6tbr19uwl9.png" width="80%"></kbd></p>

> [!NOTE]
> ta sẽ học qua khái niệm **CROSS PRODUCT**, giữa hai vector A, B. (trong
> 1802 này vector thường để viết hoa)
>
>
>
> Nó là "determinant" của một matrix mà **row 1 là i^, j^, k^**, biểu thị
> đây là các đại diện cho unit vector. **Hai row còn lại là hai vector A,
> B**.
>
>
>
> Chú ý đây chỉ là cách "ghi" để dễ nhớ công thức của cross product,
> chứ ta không thật sự tính determinant vì theo định nghĩa determinant
> thật sự phải là một con số. Cũng như component của matrix không
> thể là một vector được (ý nói đến row 1 của "matrix" là i^, j^, k^)
>
>
>
> Và **khác với dot product**, cross product sẽ **là một VECTOR.**
>
>
>
> Và theo công thức det, nó sẽ là **linear combination của 3 unit
> vector** với các coefficient là **+/- các determinant của các matrix
> 2x2**

<br>

<a id="node-g69m6zs"></a>

###### Cross product — determinant formula by components
<sub>Tích có hướng — công thức định thức theo toạ độ</sub>

<p align="center"><kbd><img src="assets/1fizljlabrji.png" width="80%"></kbd></p>

<br>

<a id="node-qv843wh"></a>

###### Cross product — geometric properties and direction
<sub>Tích có hướng — tính chất hình học và phương hướng</sub>

<p align="center"><kbd><img src="assets/ks96b85u8o.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/5pucmp21x97.png" width="80%"></kbd></p>

> [!NOTE]
> Và **ứng dụng của cross product của A, B (kí hiệu là AxB)** chính là:
>
>
>
> **length của vector** (A x B) chính là **diện tích của hình bình hành tạo
> bởi 2 vector này trong không gian (3D).**
>
>
>
> Và vector (A x B) sẽ **vuông góc với plane span bởi hai vector A, B**.
> Còn **hướng** của nó thì tuân theo **quy tắc bàn tai phải**

<br>

<a id="node-wdjdkyd"></a>

###### Unit vectors cross product — example: computing i × j
<sub>Tích vectơ đơn vị — ví dụ: tính tích i × j</sub>

<p align="center"><kbd><img src="assets/rv2cx5zsu.png" width="80%"></kbd></p>

> [!NOTE]
> Câu hỏi là cross product của i và j (hai unit vector): (i^ x j^)
>
>
>
> me: Dễ thấy nó **chính là k**. Theo định nghĩa nó sẽ vuông góc với
> plane span bởi i^, j^ → chính là trục k. Còn hướng thì theo quy tắc
> bàn tay phải ta sẽ thấy nó hướng lên → k^

<br>

<a id="node-gqp6baa"></a>

###### Unit vectors cross product — algebraic verification of i × j = k
<sub>Tích vectơ đơn vị — kiểm chứng đại số i × j = k</sub>

<p align="center"><kbd><img src="assets/585zwjsoioe.png" width="80%"></kbd></p>

> [!NOTE]
> gs: correct. và ta có thể tính ra
> để thấy nó chính là 1 × k^ = k^

<br>

<a id="node-7shmm0y"></a>

###### Triple product — geometric interpretation of volume
<sub>Tích hỗn tạp — góc nhìn hình học về thể tích</sub>

<p align="center"><kbd><img src="assets/9u0psyt5z9l.png" width="80%"></kbd></p>

> [!NOTE]
> Cuối cùng gs nói về **một góc nhìn khác** để **tính volumn của hình khối
> bình hành** tạo bởi 3 vector A, B, C mà hồi nãy ta đã nói nó là **det của ba
> vector A, B, C**
>
>
>
> Đầu tiên thể tích hình khối hình hành này sẽ là **mặt đaý** (base, tạo bởi
> hai vector B, C) **nhân** với **chiều cao**.
>
>
>
> Thế thì **base**, là một hình bình hành, ta đã biết có thể tính diện tích
> của nó bằng **length của vector cross product giữa B, C: |B x C|**
>
>
>
> Còn **chiều cao**. Thì dễ thấy, nó chính là **độ lớn** của **hình chiếu của vector
> A lên unit vector vuông góc với plane span bởi B, C** (gọi nó là vector u) 
>
>
>
> Và ta đã biết là khi chiếu vector A lên vector khác thì hình chiếu của nó sẽ
> có độ dài tính bằng dot product của A và vector đó. Do vậy chiều cao sẽ là 
> dot product của A với vector u: A.u  
>
>
>
> Vậy ta cần tìm vector u này
>
>
>
> Thế thì để tìm vector này thì ta cũng dùng **cross product của B, C: (B x C)**
> là **vector vuông góc với plane span bởi B, C**. Có điều **ta cần unit vector**,
> nên ta sẽ **chia cho length của nó**. Vậy **u = (B x C) / |B x C|**
>
>
>
> Thế là ta có thể tích sẽ bằng (diện tích base) × (chiều cao)
>
>
>
> = (|B x C|) * (A,u) = |B x C| * A.(B x C) / |B x C|
>
>
>
> = A.(B x C) 
>
>
>
> Chú ý rằng đây là **dot product của A** và vector **cross product B x C**. Và nó
> được gọi là **TRIPLE PRODUCT**
>
>
>
> Như vậy **det (A, B, C) = A.(B x C)**
>
>
>
> Cuối cùng gs dùng công thức det (A, B, C) có thể thấy đúng là nó bằng
> A.(B x C)

<br>

<a id="node-nljzcgy"></a>

###### Triple product — base area and projection height
<sub>Tích hỗn tạp — diện tích đáy và chiều cao hình chiếu</sub>

<p align="center"><kbd><img src="assets/hpwzb53lyeh.png" width="80%"></kbd></p>

<br>

<a id="node-dhymles"></a>

###### Triple product — equating A · (B × C) to volume
<sub>Tích hỗn tạp — biểu thức A · (B × C) cho thể tích</sub>

<p align="center"><kbd><img src="assets/c9332esftu.png" width="80%"></kbd></p>

<br>

<a id="node-bwdmfkz"></a>

###### Triple product — equivalence with 3x3 determinant
<sub>Tích hỗn tạp — tính tương đương với định thức 3x3</sub>

<p align="center"><kbd><img src="assets/chpno52y018.png" width="80%"></kbd></p>

<br>

