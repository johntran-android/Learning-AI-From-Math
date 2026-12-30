# Lec 3: Matrix, Inverse Matrix

📊 **Progress:** `26` Notes | `31` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**27 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 27 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Review of cross product and its properties** · Ôn tập tích có hướng và các tính chất |
| 1 | [Cross product — definition and vector nature](#node-3zqt2ur)<br><sub>Tích có hướng — định nghĩa và bản chất vectơ</sub> |
| 2 | [Cross product — geometric meaning: magnitude and direction](#node-2bhdgpm)<br><sub>Tích có hướng — Ý nghĩa hình học: độ lớn và hướng</sub> |
| 3 | [Cross product — property: anticommutativity](#node-0s4i8ph)<br><sub>Tích có hướng — tính chất: tính phản giao hoán</sub> |
| 4 | [Cross product — property: cross product with itself](#node-qzgnv3c)<br><sub>Tích có hướng — tính chất: tích có hướng với chính nó</sub> |
| | **Equation of a plane through three points** · Phương trình mặt phẳng đi qua ba điểm |
| 5 | [Plane equation — problem setup and condition for coplanar point](#node-kqvl0h9)<br><sub>Phương trình mặt phẳng — đặt bài toán và điều kiện điểm thuộc mặt phẳng</sub> |
| 6 | [Plane equation — method 1: coplanarity via zero volume determinant](#node-l4alsam)<br><sub>Phương trình mặt phẳng — cách 1: đồng phẳng qua định thức thể tích bằng không</sub> |
| 7 | [Plane equation — method 2: normal vector concept](#node-lnqj8to)<br><sub>Phương trình mặt phẳng — cách 2: khái niệm vectơ pháp tuyến</sub> |
| 8 | [Plane equation — method 2: equation via normal vector and dot product](#node-vtu2tbe)<br><sub>Phương trình mặt phẳng — cách 2: phương trình qua vectơ pháp tuyến và tích vô hướng</sub> |
| 9 | [Plane equation — equivalence: scalar triple product and determinant](#node-mjy3slh)<br><sub>Phương trình mặt phẳng — sự tương đương: tích hỗn tạp và định thức</sub> |
| | **Matrices and linear transformations** · Ma trận và phép biến đổi tuyến tính |
| 10 | [Matrix transformations — motivation: representing linear systems](#node-66q7823)<br><sub>Phép biến đổi ma trận — động lực: biểu diễn hệ phương trình tuyến tính</sub> |
| 11 | [Matrix transformations — matrix-vector product via row-column dot products](#node-b0q6bu4)<br><sub>Phép biến đổi ma trận — tích ma trận với vectơ qua tích vô hướng hàng-cột</sub> |
| 12 | [Matrix transformations — matrix multiplication definition](#node-uqh3rme)<br><sub>Phép biến đổi ma trận — định nghĩa phép nhân ma trận</sub> |
| 13 | [Matrix transformations — geometric meaning: mapping vectors](#node-hxi8uu5)<br><sub>Phép biến đổi ma trận — Ý nghĩa hình học: ánh xạ vectơ</sub> |
| 14 | [Matrix transformations — composition: order of sequential transformations](#node-mud10dz)<br><sub>Phép biến đổi ma trận — hợp thành: thứ tự của các phép biến đổi liên tiếp</sub> |
| 15 | [Matrix transformations — identity matrix definition and role](#node-n1jwdpt)<br><sub>Phép biến đổi ma trận — định nghĩa và vai trò của ma trận đơn vị</sub> |
| | **Example — 90-degree rotation matrix** · Ví dụ — Ma trận quay 90 độ |
| 16 | [Rotation matrix — definition of counterclockwise 90-degree rotation](#node-kxovl2f)<br><sub>Ma trận quay — định nghĩa ma trận quay 90 độ ngược chiều kim đồng hồ</sub> |
| 17 | [Rotation matrix — action on standard basis vectors](#node-xur2ti6)<br><sub>Ma trận quay — tác động lên các vectơ cơ sở chính tắc</sub> |
| 18 | [Rotation matrix — columns as images of basis vectors](#node-vzdt7xo)<br><sub>Ma trận quay — các cột là ảnh của các vectơ cơ sở</sub> |
| 19 | [Rotation matrix — properties of powers: R² and R⁴](#node-iublj86)<br><sub>Ma trận quay — tính chất lũy thừa: R² và R⁴</sub> |
| | **Matrix inverse and linear systems** · Ma trận nghịch đảo và hệ phương trình tuyến tính |
| 20 | [Inverse matrix — motivation: reversing a linear transformation](#node-kgb2q84)<br><sub>Ma trận nghịch đảo — động lực: đảo ngược phép biến đổi tuyến tính</sub> |
| 21 | [Inverse matrix — definition: two-sided inverse identity](#node-42g0qo7)<br><sub>Ma trận nghịch đảo — định nghĩa: tính chất nghịch đảo hai phía</sub> |
| 22 | [Inverse matrix — existence condition and solving Ax = b](#node-ltudun9)<br><sub>Ma trận nghịch đảo — điều kiện tồn tại và giải hệ Ax = b</sub> |
| | **Adjugate formula for matrix inverse** · Công thức ma trận phụ hợp tìm nghịch đảo |
| 23 | [Adjugate formula — statement: A⁻¹ = (1/det A) adj(A)](#node-cpngp51)<br><sub>Công thức ma trận phụ hợp — phát biểu: A⁻¹ = (1/det A) adj(A)</sub> |
| 24 | [Adjugate formula — step (1/4): computing matrix of minors](#node-n9kk9cw)<br><sub>Công thức ma trận phụ hợp — bước (1/4): tính ma trận các định thức con</sub> |
| 25 | [Adjugate formula — step (2/4): applying checkerboard signs for cofactors](#node-h21uoaf)<br><sub>Công thức ma trận phụ hợp — bước (2/4): đổi dấu bàn cờ tạo ma trận cofactor</sub> |
| 26 | [Adjugate formula — step (3/4): calculation example on board](#node-yo7lwpv)<br><sub>Công thức ma trận phụ hợp — bước (3/4): ví dụ tính toán trên bảng</sub> |
| 27 | [Adjugate formula — step (4/4): transposing to adj(A) and dividing by det A](#node-zwluvsd)<br><sub>Công thức ma trận phụ hợp — bước (4/4): chuyển vị ra adj(A) và chia det A</sub> |

</details>

---

<a id="node-7cb26d6"></a>

<br>

<a id="node-3zqt2ur"></a>

## Cross product — definition and vector nature
<sub>Tích có hướng — định nghĩa và bản chất vectơ</sub>

<p align="center"><kbd><img src="assets/nxdb3m9dpf9.png" width="80%"></kbd></p>

> [!NOTE]
> Gs ôn lại **cross product** bữa trước. Nhắc lại rằng, nó **không chính xác
> là determinant** của matrix 3x3, vì **i, j, k ở đây là 3 vector** chứ không
> phải scalar. Nhưng ghi vậy cho dễ nhớ công thức.
>
>
>
> Triển khai ra ta sẽ có **linear combination của 3 unit vector i, j, k**. Với 
> coefficients là các det của các 2x2 matrix. Tức A x B **là VECTOR**,
> **không phải scalar như dot product**

<br>

<a id="node-2bhdgpm"></a>

### Cross product — geometric meaning: magnitude and direction
<sub>Tích có hướng — Ý nghĩa hình học: độ lớn và hướng</sub>

<p align="center"><kbd><img src="assets/97m20502fpv.png" width="80%"></kbd></p>

> [!NOTE]
> Ta cũng đã biết **length của |A x B|** chính là **diện tích của hình
> bình hành** bởi **hai vector A, B.**
>
>
>
> Cũng như bản thân vector (A x B) sẽ **vuông góc với plane span
> bởi vector A, B**

**🔗 See also:** [Plane equation — normal vector via cross product](./lec_4_square_system_equation_of_plane.md#node-miy1y9u)

<br>

<a id="node-0s4i8ph"></a>

#### Cross product — property: anticommutativity
<sub>Tích có hướng — tính chất: tính phản giao hoán</sub>

<p align="center"><kbd><img src="assets/428594f4nea.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói thêm tính chất
> của A x B = - B x A

<br>

<a id="node-qzgnv3c"></a>

##### Cross product — property: cross product with itself
<sub>Tích có hướng — tính chất: tích có hướng với chính nó</sub>

<p align="center"><kbd><img src="assets/bbev7ob6fv.png" width="80%"></kbd></p>

> [!NOTE]
> Và A x A = 0.

<br>

<a id="node-kqvl0h9"></a>

###### Plane equation — problem setup and condition for coplanar point
<sub>Phương trình mặt phẳng — đặt bài toán và điều kiện điểm thuộc mặt phẳng</sub>

<p align="center"><kbd><img src="assets/afwbujah33v.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói tiếp các **ứng dụng của cross product**. Ví dụ như bài toán này,
> cho **plane đi qua 3 điểm P1, P2 , P3**  và **1 điểm P (x, y, z)**. Yêu cầu là
> xác định **điều kiện x, y, z sao cho P nằm trong plane**

<br>

<a id="node-l4alsam"></a>

###### Plane equation — method 1: coplanarity via zero volume determinant
<sub>Phương trình mặt phẳng — cách 1: đồng phẳng qua định thức thể tích bằng không</sub>

<p align="center"><kbd><img src="assets/2jso4s6op3a.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zkp8b7ayzqr.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì một cách tiếp cận là ta **xét volume của hình khối bình
> hành** tạo bởi ba vector P1P3, P1P2, P1P và **nếu volumne của
> nó bằng 0**, chứng tỏ **P nằm trong plane**
>
>
>
> Và **volume** của hình khối bình hành là **det của 3 vector** như đã biết.
> Ta có thể **xây dựng equation det = 0**, và tính toán ra x, y, z để kết
> quả sẽ cho ra **phương trình mặt phẳng của plane**

**🔗 See also:** [3D determinant — meaning: volume of parallelepiped](./lec_2_determinant_cross_product.md#node-yodlng2)

<br>

<a id="node-lnqj8to"></a>

###### Plane equation — method 2: normal vector concept
<sub>Phương trình mặt phẳng — cách 2: khái niệm vectơ pháp tuyến</sub>

<p align="center"><kbd><img src="assets/kf34yi33yom.png" width="80%"></kbd></p>

> [!NOTE]
> Ta có thể có **cách khác**, bằng quan sát rằng nếu ta có **N là vector
> vuông góc với plane (gọi là normal vector)** thì muốn **P nằm trong
> plane đương nhiên P1P phải vuông góc với N**

<br>

<a id="node-vtu2tbe"></a>

###### Plane equation — method 2: equation via normal vector and dot product
<sub>Phương trình mặt phẳng — cách 2: phương trình qua vectơ pháp tuyến và tích vô hướng</sub>

<p align="center"><kbd><img src="assets/qki2w6z9qep.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/0b4a0gcoolc.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, nếu có N ta có thể xác lập equation: **dot product của N và
> P1P = 0**
>
>
>
> Và **N thì có thể dùng vector cross product của P1P2 và P1P3:
> P1P2 x P1P3**.
>
>
>
> Như đã biết là cross product của hai vector sẽ là vector vuông góc
> với plane tạo  bởi 2 vector này

<br>

<a id="node-mjy3slh"></a>

###### Plane equation — equivalence: scalar triple product and determinant
<sub>Phương trình mặt phẳng — sự tương đương: tích hỗn tạp và định thức</sub>

<p align="center"><kbd><img src="assets/i6s1f0ftty8.png" width="80%"></kbd></p>

> [!NOTE]
> và sở dĩ hai cách này thật ra giống nhau là vì ta đã biết **det của 3
> vector** chính là **triple product**: P1P.(P1P2 x P1P3) tức là dot product 
> của vector P1P với vector cross product của P1P2 và P1P3

<br>

<a id="node-66q7823"></a>

###### Matrix transformations — motivation: representing linear systems
<sub>Phép biến đổi ma trận — động lực: biểu diễn hệ phương trình tuyến tính</sub>

<p align="center"><kbd><img src="assets/rxhy1oxswrj.png" width="80%"></kbd></p>

> [!NOTE]
> Nói chung là gs nói sơ về matrix, dùng để thể hiện system equation
> đương nhiên sau khi hoàn thành 1806 thì ta đã rõ hơn nhiều

<br>

<a id="node-b0q6bu4"></a>

###### Matrix transformations — matrix-vector product via row-column dot products
<sub>Phép biến đổi ma trận — tích ma trận với vectơ qua tích vô hướng hàng-cột</sub>

<p align="center"><kbd><img src="assets/o949h0pmmx.png" width="80%"></kbd></p>

> [!NOTE]
> và ở 1802 này nói về cách tính Ax theo cách mà gs Strang
> gọi là low level: **dot product** của các **row of A** và **vector x**
> (column of x, có thể coi như matrix có 1 column) để ra các
> **component của u**

<br>

<a id="node-uqh3rme"></a>

###### Matrix transformations — matrix multiplication definition
<sub>Phép biến đổi ma trận — định nghĩa phép nhân ma trận</sub>

<p align="center"><kbd><img src="assets/aqdaboyfuof.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/iavo60aivwg.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói về cách nhân matrix AB. cũng theo low level view:
> r**ow of A** dot product với  **col of B**. Đương nhiên shape
> phải tương thích

<br>

<a id="node-hxi8uu5"></a>

###### Matrix transformations — geometric meaning: mapping vectors
<sub>Phép biến đổi ma trận — Ý nghĩa hình học: ánh xạ vectơ</sub>

<p align="center"><kbd><img src="assets/cqkba8jlyee.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì gs cho biết, ý nghĩa, hay tác dụng của việc nhân vector x
> với matrix A là **TRANSFORM VECTOR X THÀNH VECTOR U**

<br>

<a id="node-mud10dz"></a>

###### Matrix transformations — composition: order of sequential transformations
<sub>Phép biến đổi ma trận — hợp thành: thứ tự của các phép biến đổi liên tiếp</sub>

<p align="center"><kbd><img src="assets/sxuuirrcj6e.png" width="80%"></kbd></p>

> [!NOTE]
> Và nhân với matrix AB sẽ là **apply transformation B (lên x) sau
> đó apply transformation A**
>
>
>
> Bởi tính chất khi nhân matrix vector là ta có thể tùy ý di chuyển
> dấu ngoặc

<br>

<a id="node-n1jwdpt"></a>

###### Matrix transformations — identity matrix definition and role
<sub>Phép biến đổi ma trận — định nghĩa và vai trò của ma trận đơn vị</sub>

<p align="center"><kbd><img src="assets/7l7s78fsokc.png" width="80%"></kbd></p>

> [!NOTE]
> Và ở đây 1802 cũng giới thiệu Identity matrix, là **matrix do nothing
> khi transform x**
>
>
>
> Và dễ hiểu rằng size của nó sẽ tương thích với vector x. Nên I_3
> hay I_3x3 ý là Identity matrix 3x3

<br>

<a id="node-kxovl2f"></a>

###### Rotation matrix — definition of counterclockwise 90-degree rotation
<sub>Ma trận quay — định nghĩa ma trận quay 90 độ ngược chiều kim đồng hồ</sub>

<p align="center"><kbd><img src="assets/91x6fiaq615.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, gs nói về phép xoay góc 90 độ ngược chiều kim đồng hồ
> và ông cho rằng đây là matrix làm chuyện đó

<br>

<a id="node-xur2ti6"></a>

###### Rotation matrix — action on standard basis vectors
<sub>Ma trận quay — tác động lên các vectơ cơ sở chính tắc</sub>

<p align="center"><kbd><img src="assets/nt76b6srpor.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì R i^ = j^, mang ý nghĩa matrix R xoay basis vector i^ một góc
> 90 độ để trở thành j^.
>
>
>
> Và R j^ = -i^, R xoay basis vector j^ một góc 90 độ ngược chiều kim
> đồng hồ để thành -i^
>
>
>
> Và ông cho rằng với vector <x, y> bất kì thì R cũng xoay nó 90 độ
> ngược chiều kim đồng hồ để thành <-y, x>
>
>
>
> Liên hệ với 1806, ta biết khi muốn tìm một matrix đứng sau một phép
> linear transformation, ta sẽ cần chuẩn bị hai bộ basis. Sau đó apply
> transformation lên bộ input basis và thể hiện nó bằng output basis.
> Khi đó các coeffs chính là các columns của transformation matrix.
>
>
>
> Ở đây, ta muốn xoay mọi vector trong không gian một góc 90 độ. Giả
> sử ta không biết matrix R là sao. Thì, như trên, bước đầu tiên ta chọn
> hai set of basis vector. Và trong trường hợp này ta chọn cả hai set đều
> là standard basis vector i^, j^.
>
>
>
> Thế thì ta sẽ xoay (transform) i^ và thể hiện nó bởi output basis (cũng
> là i^, j^). Vậy thì khi xoay i^ thì kết quả là nó thành vector j^, và để thể
> hiện dưới standard basis thì đương nhiên nó cũng chính là coordinate
> của j^ = (0, 1), mà cũng chính là 0 × i^ + 1 × j^ ⇒ Cột 1 của R là 0, 1
>
>
>
> Tiếp, xoay j^ và thể hiện nó bởi output basis: Khi xoay j^ thì ta được
> vector trùng với -i^. Thể hiện nó bởi output basis, again chính là i^,j^
> thì đương nhiên nó chính là coordinate của -i^ = <-1, 0>. Vậy cột 2
> của R là -1, 0
>
>
>
> Vậy R là [0 -1; 1 0]. Và trong 1806 ta cũng đã học, khi matrix transform
> các basis vector thì nó cũng transform mọi vector span bởi basis đó.
> Do đó R cũng sẽ xoay mọi vector <x,y> góc 90 độ counter clock-wise

<br>

<a id="node-vzdt7xo"></a>

###### Rotation matrix — columns as images of basis vectors
<sub>Ma trận quay — các cột là ảnh của các vectơ cơ sở</sub>

<p align="center"><kbd><img src="assets/wngp1yukyop.png" width="80%"></kbd></p>

> [!NOTE]
> Gs: có thể thấy **các column của Rotation matrix** chính là **kết
> qủa ra khi apply rotation lên basis vector i, j.**
>
>
>
> Thế thì **R.i** sẽ là R.[1 0]T chính là 1 × col1 + 0 × col2 = **col1**
>
>
>
> và **R.j** sẽ là R.[0 1]T chính là 0 × col1 + 1 × col2 = **col2**
>
>
>
> Vậy thì đương nhiên là **col 1 của R chính là R × i**
>
>
>
> và **col 2 của R chính là R × j
>
>
>
> Và nhờ 18.06 ta hiểu sâu hơn tại sao lại như vậy dựa theo 
> lập luận trước**

<br>

<a id="node-iublj86"></a>

###### Rotation matrix — properties of powers: R² and R⁴
<sub>Ma trận quay — tính chất lũy thừa: R² và R⁴</sub>

<p align="center"><kbd><img src="assets/rusj2s0ogla.png" width="80%"></kbd></p>

> [!NOTE]
> Và R² sẽ chính là -I với ý nghĩa khi ta áp dụng rotation 2 lần
> thì sẽ chính là quay 180 độ, ta sẽ đổi dấu x,y.
>
>
>
> Và apply 4 lần thì sẽ về chỗ cũ R^4 = I

<br>

<a id="node-kgb2q84"></a>

###### Inverse matrix — motivation: reversing a linear transformation
<sub>Ma trận nghịch đảo — động lực: đảo ngược phép biến đổi tuyến tính</sub>

<p align="center"><kbd><img src="assets/7udmhwksorw.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/e0r7e41pn7s.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, đại khái gs nói rằng khi ta có thể express U bởi X, thông qua
> matrix A, thì ngược lại ta cũng có thể tìm matrix A_inv để giúp express X
> bởi U

<br>

<a id="node-42g0qo7"></a>

###### Inverse matrix — definition: two-sided inverse identity
<sub>Ma trận nghịch đảo — định nghĩa: tính chất nghịch đảo hai phía</sub>

<p align="center"><kbd><img src="assets/8smfvmzrh75.png" width="80%"></kbd></p>

> [!NOTE]
> Gs định nghĩa Inverse matrix. Đó là nếu M là inverse của A thì AM =
> MA = I với ý nghĩa là nếu A biến M thành I (bằng cách nhân với M:
> AM) Thì M chính là cái matrix đảo ngược chuyện này để đưa I trở lại
> M: M(AM) = MI = M
>
>
>
> Liên hệ với 18.06: Khi MA = I thì trong 18.06 gs Strang gọi là E -
> elimination matrix, là matrix đại diện quá trình elimination, biến A
> thành dạng Reduced Row Echelon Form (I)
>
>
>
> Và E chính là Ainv. (Vì EA = I nên E chính là Ainv)

<br>

<a id="node-ltudun9"></a>

###### Inverse matrix — existence condition and solving Ax = b
<sub>Ma trận nghịch đảo — điều kiện tồn tại và giải hệ Ax = b</sub>

<p align="center"><kbd><img src="assets/a9lz8orwonc.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho biết điều kiện là A phải square, nhưng từ 18.06 ta biết A còn
> phải Full-rank mới đủ để M , hay Ainv tồn tại.
>
>
>
> Và ứng dụng của nó giúp giải Ax = B, bằng cách nhân hai vế cho
> Ainv:
>
>
>
> X = AinvB

<br>

<a id="node-cpngp51"></a>

###### Adjugate formula — statement: A⁻¹ = (1/det A) adj(A)
<sub>Công thức ma trận phụ hợp — phát biểu: A⁻¹ = (1/det A) adj(A)</sub>

<p align="center"><kbd><img src="assets/erppwpdubhq.png" width="80%"></kbd></p>

> [!NOTE]
> Đại khái là ta sẽ biết về công thức giúp tìm inverse của matrix. Tuy
> nhiên gs cho rằng công thức này, chỉ phù hợp với các matrix nhỏ như
> 3x3, 4x4. Còn với matrix lớn thì cần dùng algorithm khác.
>
>
>
> Công thức là Ainv = (1/detA) adj(A) với adj(A) là adjoint matrix.
>
>
>
> (liên hệ với 18.06 thì đây chính adj(A) chính là CT, với C là matrix các
> cofactor của A, ví dụ c11 chính là cofactor của a11, c12 chính là cofactor
> của a12.
>
>
>
> Công thức này xuất phát từ việc tính detA theo cofactor formula, nên
> nếu có C là matrix các cofactor của A thì (CT)A sẽ là matrix mà mọi
> component đều là det(A), và có thể thể hiện nó bằng det(A) * I, tức là ta
> có:
>
>
>
> (CT)A = detA × I
>
>
>
> Và cái này tương đương (CT)AAinv / detA = Ainv hay **Ainv = CT/detA**

<br>

<a id="node-n9kk9cw"></a>

###### Adjugate formula — step (1/4): computing matrix of minors
<sub>Công thức ma trận phụ hợp — bước (1/4): tính ma trận các định thức con</sub>

<p align="center"><kbd><img src="assets/v6vpecccrro.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì bước 1, là tìm MINORS, và quá trình gs làm, cho thấy nó có vẻ
> gần giống là cái mà 1806 gọi là cofactor matrix C. Đó là vị trí c11 chính
> là determinant của matrix nhỏ hơn sau khi bỏ đi cột 1, hàng 1 của A,
> và cái này như đã biết, nếu thêm yếu tố dấu cộng hay trừ theo luật là
> nếu i+j lẻ thì là dấu trừ, ngược lại là dấu cộng, thì nó sẽ là cofactor của
> a12
>
>
>
> Tương tự c12 là của a12, bằng det của matrix nhỏ hơn khi bỏ hàng 1,
> cột 2 của matrix A.
>
>
>
> Nói chính xác hơn thì đây chưa phải là cofactor matrix. Vì như đã nói,
> cần phải bỏ dấu +/- phù hợp. Nữa và đây chính là bước 2

<br>

<a id="node-h21uoaf"></a>

###### Adjugate formula — step (2/4): applying checkerboard signs for cofactors
<sub>Công thức ma trận phụ hợp — bước (2/4): đổi dấu bàn cờ tạo ma trận cofactor</sub>

<p align="center"><kbd><img src="assets/zvy6fb0vwtt.png" width="80%"></kbd></p>

> [!NOTE]
> Và quả thật, khi ta gắn vào Minors các dấu +/- theo quy luật bàn
> cờ (checkerboard) như này thì ta sẽ có cofactor matrix. Và quy luật
> bàn cờ này chính là dựa trên i+j chẵn (+) hay lẻ (-)

<br>

<a id="node-yo7lwpv"></a>

###### Adjugate formula — step (3/4): calculation example on board
<sub>Công thức ma trận phụ hợp — bước (3/4): ví dụ tính toán trên bảng</sub>

<p align="center"><kbd><img src="assets/7dh1i7floh.png" width="80%"></kbd></p>

<br>

<a id="node-zwluvsd"></a>

###### Adjugate formula — step (4/4): transposing to adj(A) and dividing by det A
<sub>Công thức ma trận phụ hợp — bước (4/4): chuyển vị ra adj(A) và chia det A</sub>

<p align="center"><kbd><img src="assets/jdv5z8jc9q.png" width="80%"></kbd></p>

> [!NOTE]
> Và đúng như dự đoán transpose matrix C để có CT thì
> nó chính là adj(A). Và chia cho det(A) sẽ cho ta Ainv
>
>
>
> (gs đọc luôn detA, chứ nếu tính ta phải dùng cofactor formula)

<br>

