# Lec 20: Path Independence & Conservative Field

📊 **Progress:** `38` Notes | `43` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**38 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 38 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Example — Line integral along a closed curve** · Ví dụ — Tích phân đường trên đường cong khép kín |
| 1 | [Closed path example — review of line integrals and work](#node-opgvuk4)<br><sub>Ví dụ đường cong kín — ôn tập tích phân đường và công</sub> |
| 2 | [Closed path example — problem setup with vector field F](#node-p4ntfxs)<br><sub>Ví dụ đường cong kín — thiết lập bài toán với trường vector F</sub> |
| 3 | [Closed path example — geometric description of boundary C](#node-yn21c3i)<br><sub>Ví dụ đường cong kín — mô tả hình học của biên C</sub> |
| 4 | [Closed path example — expanding dot product into differential form](#node-k0h00k7)<br><sub>Ví dụ đường cong kín — khai triển tích vô hướng sang dạng vi phân</sub> |
| 5 | [Closed path example — evaluating integral along segment C1](#node-7zr3y7w)<br><sub>Ví dụ đường cong kín — tính tích phân dọc theo đoạn C1</sub> |
| 6 | [Closed path example — polar parameterization of circular arc C2](#node-85pbdnh)<br><sub>Ví dụ đường cong kín — tham số hóa cực cung tròn C2</sub> |
| 7 | [Closed path example — evaluating integral along circular arc C2](#node-segptq5)<br><sub>Ví dụ đường cong kín — tính tích phân dọc theo cung tròn C2</sub> |
| 8 | [Closed path example — setting up parameterization for segment C3](#node-4mj36ad)<br><sub>Ví dụ đường cong kín — thiết lập tham số hóa cho đoạn C3</sub> |
| 9 | [Closed path example — linear parameterization option for C3](#node-svwcpwc)<br><sub>Ví dụ đường cong kín — lựa chọn tham số tuyến tính cho C3</sub> |
| 10 | [Closed path example — evaluating integral along segment C3](#node-t8qpem7)<br><sub>Ví dụ đường cong kín — tính tích phân dọc theo đoạn C3</sub> |
| 11 | [Closed path example — total work along the closed loop](#node-nrklfbq)<br><sub>Ví dụ đường cong kín — tổng công dọc theo đường cong kín</sub> |
| | **Fundamental Theorem for line integrals — Statement** · Định lý cơ bản cho tích phân đường — Phát biểu |
| 12 | [FTC for line integrals — definition of gradient fields and potential](#node-sq7p67j)<br><sub>Định lý cơ bản tích phân đường — định nghĩa trường gradient và thế</sub> |
| 13 | [FTC for line integrals — sign convention compared with physics](#node-7cniuup)<br><sub>Định lý cơ bản tích phân đường — quy ước dấu so với vật lý</sub> |
| 14 | [FTC for line integrals — motivation for simplifying work calculations](#node-iuy9k7b)<br><sub>Định lý cơ bản tích phân đường — động lực đơn giản hóa việc tính công</sub> |
| 15 | [FTC for line integrals — analogy with single-variable FTC](#node-9wqjzi6)<br><sub>Định lý cơ bản tích phân đường — tương tự với định lý cơ bản 1 biến</sub> |
| 16 | [FTC for line integrals — statement of the theorem](#node-cyrkkmj)<br><sub>Định lý cơ bản tích phân đường — phát biểu định lý</sub> |
| | **Fundamental Theorem for line integrals — Proof** · Định lý cơ bản cho tích phân đường — Chứng minh |
| 17 | [FTC proof — restriction to gradient vector fields](#node-pal7ksy)<br><sub>Chứng minh định lý cơ bản — điều kiện áp dụng cho trường gradient</sub> |
| 18 | [FTC proof — differential interpretation via total differential df](#node-r1pj9ta)<br><sub>Chứng minh định lý cơ bản — diễn giải qua vi phân toàn phần df</sub> |
| 19 | [FTC proof — heuristic derivation using antiderivatives](#node-tx38h3v)<br><sub>Chứng minh định lý cơ bản — diễn giải trực quan dùng nguyên hàm</sub> |
| 20 | [FTC proof (1/4): parameterizing path C by t](#node-hbgee44)<br><sub>Chứng minh định lý cơ bản (1/4): tham số hóa đường C theo t</sub> |
| 21 | [FTC proof (2/4): rewriting integrand using the chain rule](#node-7hei77e)<br><sub>Chứng minh định lý cơ bản (2/4): đổi biểu thức dưới dấu tích phân</sub> |
| 22 | [FTC proof (3/4): applying single-variable FTC to df/dt](#node-vxwk4nw)<br><sub>Chứng minh định lý cơ bản (3/4): áp dụng định lý cơ bản cho df/dt</sub> |
| 23 | [FTC proof (4/4): evaluating potential at endpoints](#node-nbx9ftf)<br><sub>Chứng minh định lý cơ bản (4/4): tính giá trị thế năng tại mút</sub> |
| | **Revisiting the example — Gradient fields and level curves** · Xem lại ví dụ — Trường gradient và đường mức |
| 24 | [Potential function example — finding potential f for F = y, x](#node-1kkqrnj)<br><sub>Ví dụ hàm thế — tìm hàm thế f cho trường F = y, x</sub> |
| 25 | [Potential function example — evaluating line integrals via level curves](#node-vxdb61u)<br><sub>Ví dụ hàm thế — tính tích phân đường qua các đường mức</sub> |
| 26 | [Potential function example — closed curve integral from identical endpoints](#node-fnnb2bk)<br><sub>Ví dụ hàm thế — tích phân trên đường khép kín từ hai đầu mút trùng nhau</sub> |
| 27 | [Potential function example — physical examples of gradient fields](#node-1jqzlsp)<br><sub>Ví dụ hàm thế — các ví dụ vật lý về trường gradient</sub> |
| 28 | [Potential function example — reminder on applicability conditions](#node-se8346f)<br><sub>Ví dụ hàm thế — lưu ý về điều kiện áp dụng</sub> |
| | **Path independence and conservative fields** · Tính độc lập đường đi và trường bảo toàn |
| 29 | [Path independence — definition and endpoint dependence](#node-6s9is6p)<br><sub>Độc lập đường đi — định nghĩa và sự phụ thuộc điểm mút</sub> |
| 30 | [Path independence — conservative fields and closed loops](#node-w0jecn7)<br><sub>Độc lập đường đi — trường bảo toàn và chu trình kín</sub> |
| 31 | [Path independence — proof of vanishing closed loop integral](#node-4bjvrph)<br><sub>Độc lập đường đi — chứng minh tích phân vòng tròn triệt tiêu</sub> |
| 32 | [Path independence — counterexample: non-conservative rotational field](#node-h2k7du7)<br><sub>Độc lập đường đi — phản ví dụ: trường quay không bảo toàn</sub> |
| 33 | [Path independence — inseparable nature of conservative properties](#node-bhpmpqp)<br><sub>Độc lập đường đi — tính không thể tách rời của các tính chất</sub> |
| | **Equivalent properties of conservative fields** · Các tính chất tương đương của trường bảo toàn |
| 34 | [Conservative field criteria — physical force and potential energy](#node-5nlyqfr)<br><sub>Tiêu chuẩn trường bảo toàn — lực trong vật lý và thế năng</sub> |
| 35 | [Conservative field criteria — physical law of conservation of energy](#node-qxt19w1)<br><sub>Tiêu chuẩn trường bảo toàn — định luật bảo toàn năng lượng trong vật lý</sub> |
| 36 | [Conservative field criteria — equivalence of loop and path independence](#node-ix217jj)<br><sub>Tiêu chuẩn trường bảo toàn — tính tương đương giữa vòng kín và đường đi</sub> |
| 37 | [Conservative field criteria — three equivalent characterizations](#node-bazzddt)<br><sub>Tiêu chuẩn trường bảo toàn — ba điều kiện tương đương</sub> |
| 38 | [Conservative field criteria — exact differentials and component form](#node-c8k8nm4)<br><sub>Tiêu chuẩn trường bảo toàn — vi phân toàn phần và dạng thành phần</sub> |

</details>

---

<a id="node-cy4gq06"></a>

<br>

<a id="node-opgvuk4"></a>

## Closed path example — review of line integrals and work
<sub>Ví dụ đường cong kín — ôn tập tích phân đường và công</sub>

<p align="center"><kbd><img src="assets/s01s6jntwn.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/p1e72w3f61p.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại bài trước ta đã học về Line integral dùng để tính Công (Work)
> của lực (vector field) tác dụng lên điểm di chuyển trên quỹ đạo C
>
>
>
> Tích phân trên C: F dot product dr
>
>
>
> cũng là: Tích phân trên C: F dot product T^ ds (T^ là unit vector tiếp tuyến)
>
>
>
> Với F = <M,N> và dr = <dx, dy) thì 
>
>
>
> cũng là: Tích phân trên C: Mdx + Ndy

<br>

<a id="node-p4ntfxs"></a>

### Closed path example — problem setup with vector field F
<sub>Ví dụ đường cong kín — thiết lập bài toán với trường vector F</sub>

<p align="center"><kbd><img src="assets/xgxtwzlfejl.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ đi thêm một ví dụ về cái này trước khi qua kiến thức
> khác. Đó là cho vector field  F = y × i^ + x × j^ và quỹ đạo C gồm
> 3 phần khép kin như hình

<br>

<a id="node-yn21c3i"></a>

#### Closed path example — geometric description of boundary C
<sub>Ví dụ đường cong kín — mô tả hình học của biên C</sub>

<p align="center"><kbd><img src="assets/r580ngpotb9.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/uizdene72mr.png" width="80%"></kbd></p>

> [!NOTE]
> Và c tạo nên một phần của dĩa có bán kính đơn vị với góc θ
> từ 0 đến pi/4

<br>

<a id="node-k0h00k7"></a>

##### Closed path example — expanding dot product into differential form
<sub>Ví dụ đường cong kín — khai triển tích vô hướng sang dạng vi phân</sub>

<p align="center"><kbd><img src="assets/5qp9czmgrdb.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta sẽ tính line integral của F (dot product) dr và như bữa trước 
> ta đã biết ta có thể tính bằng cách thể hiện dr = <dx, dy> và F = <y, x>
> nên dot product giữa chúng là y × dx + x × dy
>
>
>
> Vậy nên ta sẽ cần tính tích phân của ydx +xdy trên các c_i khác nhau

**🔗 See also:** [Differential form — representation as M dx + N dy](./lec_19_vector_fields.md#node-951vhyr)

<br>

<a id="node-7zr3y7w"></a>

###### Closed path example — evaluating integral along segment C1
<sub>Ví dụ đường cong kín — tính tích phân dọc theo đoạn C1</sub>

<p align="center"><kbd><img src="assets/jip4dl6617g.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đoạn đầu tiên của c, c1 là đoạn trùng với trục x . Khi đó
> nếu tính tích phân trên c1 ydx + xdy ta lập luận như sau:
>
>
>
> vì trên đoạn này y = 0, và cũng vì y = constant nên dy = 0
>
>
>
> Từ đó ta có tích phân trên c1 0 × dx + x × 0 = 0
>
>
>
> Hoặc lập luận theo Geometric: trên đoạn này vector F luôn vuông
> góc với quỹ đạo nên F vuông góc T (vector tiếp tuyến đơn vị) do đó
> làm theo cách "3": tích phân trên c1 của F dot product T ds thì cũng 
> ngay lập tức ra 0 do F.T = 0

<br>

<a id="node-85pbdnh"></a>

###### Closed path example — polar parameterization of circular arc C2
<sub>Ví dụ đường cong kín — tham số hóa cực cung tròn C2</sub>

<p align="center"><kbd><img src="assets/ocveym4f7d.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/iohihz78m5s.png" width="80%"></kbd></p>

> [!NOTE]
> Phần thứ 2 có thể thấy là một phần của đường tròn đơn vị. Thế thì ta
> sẽ theo phương pháp "2" đã học, đó là thể hiện x, y ở dạng một parameter
> nào đó. Vậy ở đây sẽ hợp lý nếu thể hiện bởi θ (chính xác là r, θ nhưng vì
> là đường tròn đơn vị nên r = 1)
>
>
>
> Từ đó ta có dx, dy theo θ.

<br>

<a id="node-segptq5"></a>

###### Closed path example — evaluating integral along circular arc C2
<sub>Ví dụ đường cong kín — tính tích phân dọc theo cung tròn C2</sub>

<p align="center"><kbd><img src="assets/8wnmco6wtvy.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ta có: tích phân từ 0 đến pi/4 (c2 là 1/8 đường tròn đơn vị
> ứng với góc θ từ 0 đến 2π/8) của (cos² θ - sin² θ) d_θ
>
>
>
> (cos² θ - sin² θ) = cos(2θ), nguyên hàm của nó là 1/2 sin(2θ)
>
>
>
> Kết quả là: [1/2 sin(2θ)] | 0:pi/4 = 1/2

<br>

<a id="node-4mj36ad"></a>

###### Closed path example — setting up parameterization for segment C3
<sub>Ví dụ đường cong kín — thiết lập tham số hóa cho đoạn C3</sub>

<p align="center"><kbd><img src="assets/k56w6r5ec79.png" width="80%"></kbd></p>

> [!NOTE]
> đoạn thứ 3 là đoạn thẳng từ [1/sqrt(2), 1/sqrt(2)] về 0. 
>
>
>
> Thì, tương tự ta sẽ phải express x, y dưới dạng một parameter nào đó,

<br>

<a id="node-svwcpwc"></a>

###### Closed path example — linear parameterization option for C3
<sub>Ví dụ đường cong kín — lựa chọn tham số tuyến tính cho C3</sub>

<p align="center"><kbd><img src="assets/8v5tph48uz6.png" width="80%"></kbd></p>

> [!NOTE]
> Một cách làm có thể đó là như vầy: cho x, y là hàm tuyến tính theo t
> (ví dụ x = at + b với t từ 0 đến 1 ứng với x từ 1/sqrt(2) đến 0 ta tìm 
> ra a, b. Tương tự với y)
>
>
>
> Cách này hoàn toàn đúng nhưng gs cho rằng nó khiến phức tạp không
> cần thiết

<br>

<a id="node-t8qpem7"></a>

###### Closed path example — evaluating integral along segment C3
<sub>Ví dụ đường cong kín — tính tích phân dọc theo đoạn C3</sub>

<p align="center"><kbd><img src="assets/l0oxs87vpk9.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/nzmqty1teg.png" width="80%"></kbd></p>

> [!NOTE]
> Cách tốt hơn đó là cho x = t, y = t với t từ 0 đến 1/sqrt(2) nhưng khi đó,
> đường đi sẽ ngược với quỹ đạo mà ta đang làm, nên ta sẽ tính line
> integral theo cái này rồi lấy dấu âm (ý nghĩa là khi đi ngược lại thì công
> sẽ ngược dấu với qũy đạo bình thường)
>
>
>
> Hoặc cũng có dùng x = t, y = t nhưng range của t sẽ là từ 1/sqrt(2) đến 0.
> Kết quả sẽ là:
>
>
>
> tích phân từ 1/sqrt(2): 0 tdt+tdt =
>
>
>
> tích phân từ 1/sqrt(2): 0 2tdt =
>
>
>
> t² | 1/sqrt(2): 0 = 0 - 1/2 = -1/2

<br>

<a id="node-nrklfbq"></a>

###### Closed path example — total work along the closed loop
<sub>Ví dụ đường cong kín — tổng công dọc theo đường cong kín</sub>

<p align="center"><kbd><img src="assets/f5bajmw38v.png" width="80%"></kbd></p>

> [!NOTE]
> Kết quả tổng ba cái
> lại ra bằng 0

<br>

<a id="node-sq7p67j"></a>

###### FTC for line integrals — definition of gradient fields and potential
<sub>Định lý cơ bản tích phân đường — định nghĩa trường gradient và thế</sub>

<p align="center"><kbd><img src="assets/l67cxesc38.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói qua một trường hợp đặc biệt, đó là về một vector field đặc
> biệt mà ta đã học nhưng lúc đó ta chưa nói nó là vector field.
>
>
>
> Đó chính là gradient vector: 
>
>
>
> Cụ thể là, ta đã biết khi có function f(x,y) thì
> VECTOR MÀ COMPONENT CỦA NÓ LÀ PARTIAL DERIVATIVES
> <f_x, f_y> ĐƯỢC GỌI LÀ GRADIENT VECTOR. 
>
>
>
> Thế thì nó LÀ MỘT VECTOR, và nó PHỤ THUỘC VÀO X, Y - tức là
> với x, y khác nhau thì nó sẽ khác nhau. Do đó, gradient vector HOÀN
> TOÀN HỢP LỆ THEO ĐỊNH NGHĨA VECTOR FIELD 
>
>
>
> Và ta gọi nó là **GRADIENT FIELD**
>
>
>
> Nên ta có vector field: F = ∇f, với f là hàm theo x, y: f(x,y)
>
>
>
> Thế thì khi đó, f(x, y) gọi là POTENTIAL

<br>

<a id="node-7cniuup"></a>

###### FTC for line integrals — sign convention compared with physics
<sub>Định lý cơ bản tích phân đường — quy ước dấu so với vật lý</sub>

<p align="center"><kbd><img src="assets/y29xxtwwms9.png" width="80%"></kbd></p>

> [!NOTE]
> Gs nói thêm, Potential là khái niệm đã học trong vật lí chính là THẾ
> NĂNG. Thì gs nói đại khái là nếu đúng theo vật lí thì F phải ngược
> chiều với gradient. Nhưng ở đây chuyện này không quan trọng lắm
> nên ta không cần bám sát vật lí nên ta cứ cho F = ∇f

<br>

<a id="node-iuy9k7b"></a>

###### FTC for line integrals — motivation for simplifying work calculations
<sub>Định lý cơ bản tích phân đường — động lực đơn giản hóa việc tính công</sub>

<p align="center"><kbd><img src="assets/w2aiqp7neip.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó ông cho rằng nó có thể giúp ta đơn giản hóa việc tính toán
> CÔNG CỦA LỰC (dùng line integral mà bài trước đến nay ta đang
> làm)

<br>

<a id="node-9wqjzi6"></a>

###### FTC for line integrals — analogy with single-variable FTC
<sub>Định lý cơ bản tích phân đường — tương tự với định lý cơ bản 1 biến</sub>

<p align="center"><kbd><img src="assets/cvc8el4d1j8.png" width="80%"></kbd></p>

> [!NOTE]
> Cụ thể là trong vật lý ta đã biết rằng, CÔNG CỦA LỰC (lực điện từ,
> lực trọng trường) có thể được tính bởi SỰ THAY ĐỔI THẾ NĂNG
> (thế năng điện từ, thế năng trọng trường)
>
>
>
> Gs nói tiếp, ta đã biết rằng Fundamental Theorem of Calculus (FTC) part 2
> cho biết rằng **khi ta tích phân đạo hàm của hàm f thì ta sẽ có lại hàm f**
>
>
>
> Cụ thể là tích phân từ -inf tới x của f(t)dt = F(x)
>
>
>
> thì F'(x) = f(x) tức f là derivative của F
>
>
>
> Còn FTC part 1 thì cho ta biết tích phân từ a đến của f(t)dt
>
>
>
> sẽ bằng F(b) - F(a) (với F'(x) = f(x) như part 1 đã nói)
>
>
>
> Thì ở đây ta sẽ biết thêm FTC cho line integral hoàn toàn tương tự: là **khi
> ta tích phân gradient của function thì ta sẽ có lại function**

<br>

<a id="node-cyrkkmj"></a>

###### FTC for line integrals — statement of the theorem
<sub>Định lý cơ bản tích phân đường — phát biểu định lý</sub>

<p align="center"><kbd><img src="assets/3i7ao65r9cu.png" width="80%"></kbd></p>

> [!NOTE]
> Khi ta tích phân một vector field và cụ thể ở đây là gradient vector
> của một function f dọc theo đường cong (along the curve) - thể hiện
> bởi: **tích phân trên c ∇f (dot product) dr
>
>
>
> Ví dụ như theo đường cong từ P0 đến P1 thì cái ta có sẽ là 
> function f tại P1 - function f tại P0**

<br>

<a id="node-pal7ksy"></a>

###### FTC proof — restriction to gradient vector fields
<sub>Chứng minh định lý cơ bản — điều kiện áp dụng cho trường gradient</sub>

<p align="center"><kbd><img src="assets/gpy78xwcm2c.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói tiếp, cái này chỉ đúng nếu vector field ở đây là Gradient của
> function ∇f (chứ ko phải vector field bất kì)
>
>
>
> Và gs cho biết qua bài sau ta sẽ có cách để kiểm tra xem vector 
> field có phải là gradient hay không và khi đó thì potential f của nó
> là gì

<br>

<a id="node-r1pj9ta"></a>

###### FTC proof — differential interpretation via total differential df
<sub>Chứng minh định lý cơ bản — diễn giải qua vi phân toàn phần df</sub>

<p align="center"><kbd><img src="assets/on1rx1v50y.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, ∇f là vector có hai các component như đã biết là
> partial derivatives: f_x, f_y
>
>
>
> Nên ∇f (dot product) dr chính là **f_x × dx + f_y × dy
>
>
>
> Và f_x × dx + f_y × dy CHÍNH LÀ df (theo total differential)**
>
>
>
> Vậy tích phân trên C của ∇F (dot product) dr chính
> là **tích phân trên C của df**

<br>

<a id="node-tx38h3v"></a>

###### FTC proof — heuristic derivation using antiderivatives
<sub>Chứng minh định lý cơ bản — diễn giải trực quan dùng nguyên hàm</sub>

<p align="center"><kbd><img src="assets/i78nraypis.png" width="80%"></kbd></p>

> [!NOTE]
> Và để tính tích phân trên C của df thì theo FTC Part 2, nó sẽ bằng
> [nguyên hàm] | P0:P1 chính là f (*) | P0:P1 và = f(P1) - f(P0)
>
>
>
> (*) Vì derivative của f theo f bằng 1
>
>
>
> Đây cũng là giải thích vì sao tích phân ∇f . dr lại là f(P1) - f(P0)
> nhưng nó chưa phải là chứng minh. Tiếp sau đây ta sẽ chứng minh

<br>

<a id="node-hbgee44"></a>

###### FTC proof (1/4): parameterizing path C by t
<sub>Chứng minh định lý cơ bản (1/4): tham số hóa đường C theo t</sub>

<p align="center"><kbd><img src="assets/z54xz3hgo2o.png" width="80%"></kbd></p>

> [!NOTE]
> Để chứng minh, đầu tiên ta sẽ tham số hóa quỹ đạo c theo t: tức
> là parameterize x theo t: x(t) và y theo t: y(t)

<br>

<a id="node-7hei77e"></a>

###### FTC proof (2/4): rewriting integrand using the chain rule
<sub>Chứng minh định lý cơ bản (2/4): đổi biểu thức dưới dấu tích phân</sub>

<p align="center"><kbd><img src="assets/eitwaze47d9.png" width="80%"></kbd></p>

> [!NOTE]
> Khi đó, theo implicit differential: dx = x'(t)dt và dy = y'(t)dt (theo link)
> và dy = y'(t)dt
>
>
>
> Cũng là dx/dt = x'(t) và dy/dt = y'(t)
>
>
>
> Khi đó: tích phân trên c của ∇f (dot product) dr sẽ bằng:
>
>
>
> Từ đó f_x × dx + f_y × dy = (f_x × dx/dt + f_y × dy/dt) × dt
>
>
>
> Thế thì ta sẽ có tích phân over c [f_x × (dx/dt) + f_y × (dy/dt)]dt
>
>
>
> Thế thì đây ta nhận ra chính là CHAIN-RULE, để f_x × dx/dt +
> f_y × dy/dt chính RATE OF CHANGE CỦA F ĐỐI VỚI T: df/dt

**🔗 See also:** [Differentials — motivation: implicit differentiation via differentials](./lec_11_differentials_chain_rule.md#node-kyannpv)

<br>

<a id="node-vxwk4nw"></a>

###### FTC proof (3/4): applying single-variable FTC to df/dt
<sub>Chứng minh định lý cơ bản (3/4): áp dụng định lý cơ bản cho df/dt</sub>

<p align="center"><kbd><img src="assets/7v9aooblz7t.png" width="80%"></kbd></p>

> [!NOTE]
> Do đó nó trở thành tích phân trên C, lúc này đã parameter theo t,
> nên là tích phân từ t0 đến t1 của df/dt dt
>
>
>
> Và đây chính là TÍCH PHÂN CỦA DERIVATIVE (THEO T) CỦA HÀM
> F THÌ THEO FTC PART 2, NÓ TRỞ THÀNH HÀM F | EVALUATE
> TẠI T1 - HÀM F EVALUATE TẠI T0 TỨC f(t1)
> \- f(t0)

<br>

<a id="node-nbx9ftf"></a>

###### FTC proof (4/4): evaluating potential at endpoints
<sub>Chứng minh định lý cơ bản (4/4): tính giá trị thế năng tại mút</sub>

<p align="center"><kbd><img src="assets/hzsuadlto7k.png" width="80%"></kbd></p>

> [!NOTE]
> Và hàm f phải nói rõ nó là hàm theo x, y. Nhưng khi ta parameter
> x, y theo t để có x(t). y(t). Ta gắn vào f thì f trở thành hàm theo t:
> f(x(t), y(t))
>
>
>
> Và f(x(t1), y(t1)) chính là f(P1) và f(x(t0), y(t0)) là f(P0)
>
>
>
> Và đó là chứng minh xong

<br>

<a id="node-1kkqrnj"></a>

###### Potential function example — finding potential f for F = y, x
<sub>Ví dụ hàm thế — tìm hàm thế f cho trường F = y, x</sub>

<p align="center"><kbd><img src="assets/27lf053h3y3.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ứng dụng theorem vừa rồi để giải lại bài toán hồi nãy. Thì
> đầu tiên với vector field F = y × i^ + x × j^, hay F = <y, x> Ta sẽ đặt
> câu hỏi potential là gì. Hay nếu GRADIENT VECTOR CỦA
> FUNCTION LÀ <Y, X> THÌ HÀM FUNCTION LÀ GÌ.
>
>
>
> Dễ thấy nếu ∇vector ∇f là <y, x> thì tức là:
>
>
>
> f_x = y và f_x = y và f dễ thấy chính là f = xy

<br>

<a id="node-vxdb61u"></a>

###### Potential function example — evaluating line integrals via level curves
<sub>Ví dụ hàm thế — tính tích phân đường qua các đường mức</sub>

<p align="center"><kbd><img src="assets/oizzl37dm19.png" width="80%"></kbd></p>

> [!NOTE]
> Khi đó, ta quay lại hình ảnh của vector field, với vẽ thêm CONTOUR PLOT CỦA HÀM F = XY.
>
>
>
> Ta áp dụng định lý vừa rồi để:
>
>
>
> công của lực F trên c1, là line integral trên c1 của ∇F (dot product) dr sẽ là \[hàm f evaluate tại điểm cuối - f evaluate tại điểm đầu\].
>
>
>
> Mà c1 CHÍNH LÀ TRÙNG VỚI LEVEL CURVE ỨNG VỚI GIÁ TRỊ BẰNG 0 CỦA F=XY, NÊN DĨ NHIÊN TRÊN ĐOẠN NÀY F KHÔNG THAY ĐỔI, DO ĐÓ \[hàm f evaluate tại điểm cuối - f evaluate tại điểm đầu\] = 0 - 0 = 0
>
>
>
> Tương tự xét công của lực F trên c2 theo định lí vừa rời nó sẽ là hàm f (f(x,y) = xy) evaluate tại điểm cuối - chính là ứng với điểm nằm trên level curve f = 1/2 trừ hàm f evaluate tại điểm đầu là f = 0. Ta có kết quả là 1/2 - 0 = 1/2
>
>
>
> Hoàn toàn tương tự, trên curve c3, thì ta sẽ có kết quả là 0 - 1/2 = -1/2
>
>
>
> Tổng lại là bằng 0

<br>

<a id="node-fnnb2bk"></a>

###### Potential function example — closed curve integral from identical endpoints
<sub>Ví dụ hàm thế — tích phân trên đường khép kín từ hai đầu mút trùng nhau</sub>

<p align="center"><kbd><img src="assets/lwpd2fmlcn.png" width="80%"></kbd></p>

> [!NOTE]
> Và xét cả tổng quỹ đạo. thì vì điểm đầu điểm cuối trùng nhau, nên
> kết quả đơn giản là phải bằng 0 vì nó là hiệu của hàm f evaluate tại
> cùng 1 điểm

<br>

<a id="node-1jqzlsp"></a>

###### Potential function example — physical examples of gradient fields
<sub>Ví dụ hàm thế — các ví dụ vật lý về trường gradient</sub>

<p align="center"><kbd><img src="assets/x0eqid7ex5e.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs nói đây là định lí quan trọng để áp dụng vì nhiều vector field
> trong thực tế THẬT SỰ LÀ GRADIENT CỦA POTENTIAL
> FUNCTION NÀO ĐÓ.
>
>
>
> Ví dụ như vector field của lực trọng trường (Gravity field)  sẽ là
> gradient của function thế năng trọng trường (như đã nói bám sát
> theo vật lý thì nó sẽ là ÂM của thế năng trọng trường). Điện trường
> (electrical field) cũng là gradient field
>
>
>
> Tuy nhiên ví dụ như vector field của từ trường (magnetic field) thì
> không phải gradient field

<br>

<a id="node-se8346f"></a>

###### Potential function example — reminder on applicability conditions
<sub>Ví dụ hàm thế — lưu ý về điều kiện áp dụng</sub>

<p align="center"><kbd><img src="assets/vbnre41d2s.png" width="80%"></kbd></p>

> [!NOTE]
> gs cảnh báo lần nữa, những gì học trong bài này như định lí vừa
> rồi chỉ áp dụng nếu Vector field là Gradient (tức là vector là
> gradient của một function nào đó)
>
>
>
> Và ta đã nói nhiều lần không phải vecto field nào cũng vậy

<br>

<a id="node-6s9is6p"></a>

###### Path independence — definition and endpoint dependence
<sub>Độc lập đường đi — định nghĩa và sự phụ thuộc điểm mút</sub>

<p align="center"><kbd><img src="assets/2koh70ceyye.png" width="80%"></kbd></p>

> [!NOTE]
> Ta nói qua các định lý hệ quả của Fundamental theorem hồi nãy
> mà quan trọng nhất là PATH 0- INDEPENDENCE:
>
>
>
> Nói rằng, nếu ta có vector field LÀ MỘT GRADIENT FIELD
> THÌ KHI ĐÓ, LINE INTEGRAL SẼ CHỈ PHỤ THUỘC ĐIỂM
> ĐẦU ĐIỂM CUỐI. Tức là miễn là các quỹ đạo c có chung điểm
> đầu điểm cuối thì kết quả line integral - tích phân trên c_i của 
> [F dot product dr] = [∇f dot product dr] sẽ đều bằng nhau
>
>
>
> Từ đó, miễn là ta biết vector field là gradient field thì dù không biết
> cụ thể function f thì ta vẫn được quyền dùng Path Independence

<br>

<a id="node-w0jecn7"></a>

###### Path independence — conservative fields and closed loops
<sub>Độc lập đường đi — trường bảo toàn và chu trình kín</sub>

<p align="center"><kbd><img src="assets/shsrhlbbjka.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì hệ quả thứ hai là nếu vector field LÀ GRADIENT FIELD, THÌ NÓ
> CÓ TÍNH CONSERVATIVE (BẢO TOÀN)
>
>
>
> Cụ thể là, nếu đường quỹ đạo khép kin (CLOSED) THÌ LINE INTEGRAL
> TRÊN ĐÓ CỦA F . dr SẼ LUÔN BẰNG 0
>
>
>
> Và điều này giải thích cho việc, trong trường vector mà là GRADIENT
> FIELD, THÌ KHÔNG THỂ CÓ CHUYỆN OBJECT DI CHUYỂN HOÀI
> TRÊN QUỸ ĐẠO KHÉP KÍN NẾU KHÔNG CUNG CẤP THÊM NĂNG
> LƯỢNG Ở NGOÀI VÀO HỆ VÌ TỔNG CÔNG BẰNG 0.
>
>
>
> Và điều này có nghĩa là ko thể extract miễn phí năng lượng từ force
> field, (nên không có chuyện tạo ra động cơ vĩnh cữu dựa vào trọng lực)
>
>
>
> Nhưng với từ trường, thì vì không phải là gradient field nên có thể có
> chuyện đó nên ta mới thấy có nhiều món đồ chơi kiêu như động cơ vĩnh
> cữu miễn là có từ trường (có pin để duy trì từ trường)

<br>

<a id="node-4bjvrph"></a>

###### Path independence — proof of vanishing closed loop integral
<sub>Độc lập đường đi — chứng minh tích phân vòng tròn triệt tiêu</sub>

<p align="center"><kbd><img src="assets/au63ilrfaq6.png" width="80%"></kbd></p>

> [!NOTE]
> Đương nhiên chứng minh nó thì hiển nhiên vì f(end) - f(start)
> mà end == start nên bằng 0

<br>

<a id="node-h2k7du7"></a>

###### Path independence — counterexample: non-conservative rotational field
<sub>Độc lập đường đi — phản ví dụ: trường quay không bảo toàn</sub>

<p align="center"><kbd><img src="assets/1gt7q6m422z.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì quay lại ví dụ bữa trước, với vector field F = <-y, x> ta đã tính
> line integral trên quỹ đạo kín là đường tròn đơn vị thì ta đã lập luận
> như sau:
>
>
>
> làm theo cách thể hiện tích phân F dot product dr theo dạng tích phân
> của F dot product T^ ds với T^ là vector tiếp tuyến đơn vị thì khi đó F
> song song T^, nên F dot product T^ = |F|*|T^|*cos(0) = |F|*1 × 1 = |F| và
> |F| = r = 1 (tại sao thì vì |F| = sqrt(y² + x²) = sqrt(r²) = 1)
>
>
>
> Và từ đó tích phân có kết quả là tích phân 1 ds = 2π
>
>
>
> Vậy thì ý chính là KẾT QUẢ TÍCH PHÂN TRÊN QUỸ ĐẠO KHÉP KÍN
> KHÁC 0 NÊN TA SUY RA VECTOR FIELD NÀY **KHÔNG PHẢI LÀ
> GRADIENT FIELD.**

<br>

<a id="node-bhpmpqp"></a>

###### Path independence — inseparable nature of conservative properties
<sub>Độc lập đường đi — tính không thể tách rời của các tính chất</sub>

<p align="center"><kbd><img src="assets/wrlsv0kohf.png" width="80%"></kbd></p>

> [!NOTE]
> Và đương nhiên nó cũng sẽ không có tính chất PATH
> INDEPENDENCE, CONSERVATIVE
>
>
>
> Q: Có thể nào có tính chất Path independence nhưng không
> conservative không?
>
>
>
> → Không, vì thật ra hai cái này là một. ta sẽ thấy nó sau đây

<br>

<a id="node-5nlyqfr"></a>

###### Conservative field criteria — physical force and potential energy
<sub>Tiêu chuẩn trường bảo toàn — lực trong vật lý và thế năng</sub>

<p align="center"><kbd><img src="assets/ewlotvfbkl.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/szdfdckebtn.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, gs nhắc lại thì nếu nói đúng theo vật lí thì trường lực
> (force field, là vector field) nếu là gradient field thì LỰC F SẼ LÀ ÂM
> CỦA GRADIENT: F = - ∇f. (f gọi là Potential)
>
>
>
> Nhưng trong class này gs cho đơn giản hóa bằng cách coi như  F =
> ∇f (đã nói ý này ở phần trước)
>
>
>
> Thế thì, ta đã chứng minh chán chê, rằng CÔNG CỦA LỰC F
> (WORK OF F) CHÍNH LÀ THAY ĐỔI (HIỆU) CỦA POTENTIAL (THẾ
> NĂNG) (mà fundamental theorem đã học hồi nãy: line integral  = f
> evaluate tại điểm cuối - f evaluate tại điểm đầu)
>
>
>
> Mà nhắc lại một số cái trong thực tế thỏa mãn là Gradient field:
> trọng trường, điện trường -tương ứng với thế năng hấp dẫn, và thế
> năng điện trường (điện thế)

<br>

<a id="node-qxt19w1"></a>

###### Conservative field criteria — physical law of conservation of energy
<sub>Tiêu chuẩn trường bảo toàn — định luật bảo toàn năng lượng trong vật lý</sub>

<p align="center"><kbd><img src="assets/51fy9nfx5m7.png" width="80%"></kbd></p>

> [!NOTE]
> Đây cũng chính là ĐỊNH LUẬT BẢO TOÀN NĂNG LƯỢNG
> TRONG VẬT LÝ: không thể extract năng lượng từ trường lực, tổng
> năng lượng của hệ được bảo toàn (conserved)

<br>

<a id="node-ix217jj"></a>

###### Conservative field criteria — equivalence of loop and path independence
<sub>Tiêu chuẩn trường bảo toàn — tính tương đương giữa vòng kín và đường đi</sub>

<p align="center"><kbd><img src="assets/6dc5gaebyt7.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta có các tính chất tương đương (cũng là các tính chất / hệ quả
> hồi nãy khi vector field là gradient field, chẳng qua là ở đây đang
> xét force field mà thỏa tính chất là gradient field)
>
>
>
> Tính chất 1) cũng như đã biết hồi nãy là tính chất Conservative:
> tích phân của F dr trên quỹ  đạo kín là bằng 0
>
>
>
> và 2) là Path Independence: miễn là điểm đầu cuối giống nhau thì
> tích phân trên các c_i F. dr đều bằng nhau
>
>
>
> Và nói hai cái này equivalent là bởi chúng có thể suy ra nhau.
>
>
>
> Ví dụ nếu có Path independent thì ta có thể coi c1 là quỹ đạo  đi
> một vòng về lại chỗ cũ và c2 là quỹ đạo không đi đâu hết mà đứng
> yên, thì path independence cho biết line integral trên c1, c2 bằng
> nhau. Mà line integral trên c2 dĩ nhiên là bằng 0, suy ra trên c1
> cũng bằng 0 - mà c1 có thể là đường khép kín bất kì nên đây
> chính là "conservative"
>
>
>
> Ngược lại, nếu có Conservative, thì tức là line integral trên bất kì
> closed curve nào cũng bằng 0, thì ta luôn có thể chia nó làm hai
> đoạn một đoạn đi một đoạn về, có tổng công (line integral) bằng 0,
> thì  chuyển vế đổi dấu để ta có hai đường đi đến cùng 1 điểm sẽ
> có công bằng nhau

<br>

<a id="node-bazzddt"></a>

###### Conservative field criteria — three equivalent characterizations
<sub>Tiêu chuẩn trường bảo toàn — ba điều kiện tương đương</sub>

<p align="center"><kbd><img src="assets/3had4karzbp.png" width="80%"></kbd></p>

> [!NOTE]
> Và tính chất tương đương thứ 3 là: nếu có path independence hoặc
> conservative thì ta có thể suy ra force field (vector field) LÀ MỘT
> GRADIENT FIELD.
>
>
>
> Tức là vector field có là gradient field khi và chỉ khi nó có tính chất
> path independence và conservative

<br>

<a id="node-c8k8nm4"></a>

###### Conservative field criteria — exact differentials and component form
<sub>Tiêu chuẩn trường bảo toàn — vi phân toàn phần và dạng thành phần</sub>

<p align="center"><kbd><img src="assets/e75tlxvy8ut.png" width="80%"></kbd></p>

> [!NOTE]
> Và cuối cùng đại khái là, nếu vector field define bởi F = M × i^ + N × j^ mà
> là gradient field thì khi đó Mdx + Ndy chính là differential df (dễ hiểu vì
> khi đó M, N chính là f_x, f_y, thì f_x × dx + f_y × dy chính là df (total
> differential)

<br>

