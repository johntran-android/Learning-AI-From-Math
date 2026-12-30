# Lec 14: Non-independent Random Variables

📊 **Progress:** `32` Notes | `35` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**33 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 33 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Implicit differentiation with constraints** · Đạo hàm riêng ẩn với ràng buộc |
| 1 | [Implicit differentiation — motivation: non-independent variables](#node-m0ki7e9)<br><sub>Đạo hàm riêng ẩn — động lực: các biến không độc lập</sub> |
| 2 | [Implicit differentiation — definition: partial derivatives of dependent variables](#node-21claqa)<br><sub>Đạo hàm riêng ẩn — định nghĩa: đạo hàm riêng của biến phụ thuộc</sub> |
| 3 | [Implicit differentiation — problem: difficulty of explicit solving](#node-64biovq)<br><sub>Đạo hàm riêng ẩn — bài toán: khó khăn khi giải hàm tường minh</sub> |
| | **Example: finding partial derivatives via total differential** · Ví dụ: tìm đạo hàm riêng qua vi phân toàn phần |
| 4 | [Example: x² + yz + z³ = 8 — step 1: total differential of constraint](#node-i4e81w1)<br><sub>Ví dụ: x² + yz + z³ = 8 — bước 1: vi phân toàn phần của ràng buộc</sub> |
| 5 | [Example: x² + yz + z³ = 8 — step 2: setting dg = 0 for constant constraint](#node-4b41r2p)<br><sub>Ví dụ: x² + yz + z³ = 8 — bước 2: đặt dg = 0 do ràng buộc hằng số</sub> |
| 6 | [Example: x² + yz + z³ = 8 — step 3: evaluating dg at point (2,3,1)](#node-864hmiy)<br><sub>Ví dụ: x² + yz + z³ = 8 — bước 3: tính dg tại điểm (2,3,1)</sub> |
| 7 | [Example: x² + yz + z³ = 8 — step 4: expressing dz to find z_x and z_y](#node-0vb7cqg)<br><sub>Ví dụ: x² + yz + z³ = 8 — bước 4: biểu diễn dz để tìm z_x và z_y</sub> |
| 8 | [Example: x² + yz + z³ = 8 — alternative: setting dy = 0 with fixed y](#node-8r52v3n)<br><sub>Ví dụ: x² + yz + z³ = 8 — cách khác: cho dy = 0 khi giữ cố định y</sub> |
| 9 | [Example: x² + yz + z³ = 8 — explanation: coefficients of differential equation](#node-rzb4rka)<br><sub>Ví dụ: x² + yz + z³ = 8 — giải thích: hệ số của phương trình vi phân</sub> |
| | **General formula for implicit partial differentiation** · Công thức tổng quát cho đạo hàm riêng ẩn |
| 10 | [General implicit differentiation — statement: setting dg = 0](#node-dqyq4vy)<br><sub>Đạo hàm riêng ẩn tổng quát — phát biểu: đặt dg = 0</sub> |
| 11 | [General implicit differentiation — method 1: solving dz in terms of dx and dy](#node-232bqjh)<br><sub>Đạo hàm riêng ẩn tổng quát — cách 1: giải dz theo dx và dy</sub> |
| 12 | [General implicit differentiation — method 2: holding y constant (dy = 0)](#node-ebgpofc)<br><sub>Đạo hàm riêng ẩn tổng quát — cách 2: giữ y cố định (dy = 0)</sub> |
| | **Subscript notation for held-constant variables** · Ký hiệu chỉ số dưới cho biến được giữ cố định |
| 13 | [Subscript notation — paradox: f_x versus f_u under coordinate change](#node-itpgnts)<br><sub>Ký hiệu chỉ số dưới — nghịch lý: f_x so với f_u khi đổi biến</sub> |
| 14 | [Subscript notation — explanation: role of which variable is held fixed](#node-1mkjwsy)<br><sub>Ký hiệu chỉ số dưới — giải thích: vai trò của biến được giữ cố định</sub> |
| 15 | [Subscript notation — geometric meaning: coordinate directions](#node-7lwnreu)<br><sub>Ký hiệu chỉ số dưới — ý nghĩa hình học: các hướng toạ độ</sub> |
| 16 | [Subscript notation — definition: (∂f/∂x)_y and (∂f/∂u)_v](#node-qvlx32h)<br><sub>Ký hiệu chỉ số dưới — định nghĩa: (∂f/∂x)_y và (∂f/∂u)_v</sub> |
| 17 | [Subscript notation — resolution: equality when holding the same variable constant](#node-lztgcis)<br><sub>Ký hiệu chỉ số dưới — giải quyết: đạo hàm bằng nhau khi cùng giữ cố định</sub> |
| | **Right triangle example: interpretations of rate of change** · Ví dụ tam giác vuông: các cách hiểu về tốc độ thay đổi |
| 18 | [Right triangle setup — definition: area formula A = (1/2)ab sin(θ)](#node-dj1kl98)<br><sub>Thiết lập tam giác vuông — định nghĩa: công thức diện tích A = (1/2)ab sin(θ)</sub> |
| 19 | [Right triangle setup — constraint: right triangle condition a = b cos(θ)](#node-e63xmwh)<br><sub>Thiết lập tam giác vuông — ràng buộc: điều kiện tam giác vuông a = b cos(θ)</sub> |
| 20 | [Right triangle setup — case 1: independent variables holding a and b fixed](#node-5u343wg)<br><sub>Thiết lập tam giác vuông — trường hợp 1: biến độc lập giữ a và b cố định</sub> |
| 21 | [Right triangle setup — case 1 calculation: (∂A/∂θ)_{a,b}](#node-zqwttbo)<br><sub>Thiết lập tam giác vuông — tính toán trường hợp 1: (∂A/∂θ)_{a,b}</sub> |
| 22 | [Right triangle setup — cases 2 and 3: holding only a or only b fixed](#node-qksxx3e)<br><sub>Thiết lập tam giác vuông — trường hợp 2 và 3: chỉ giữ a hoặc b cố định</sub> |
| 23 | [Right triangle setup — case 2: rate of change (∂A/∂θ)_a](#node-8qt0rw3)<br><sub>Thiết lập tam giác vuông — trường hợp 2: tốc độ thay đổi (∂A/∂θ)_a</sub> |
| 24 | [Right triangle setup — case 3: rate of change (∂A/∂θ)_b](#node-cxtmyjt)<br><sub>Thiết lập tam giác vuông — trường hợp 3: tốc độ thay đổi (∂A/∂θ)_b</sub> |
| | **Right triangle example: method of direct substitution** · Ví dụ tam giác vuông: phương pháp thế trực tiếp |
| 25 | [Substitution method — idea: solving for b and substituting into area](#node-x8ga51k)<br><sub>Phương pháp thế — ý tưởng: giải b và thế vào công thức diện tích</sub> |
| 26 | [Substitution method — step 1: expressing area as single-variable function A(θ)](#node-brnbi0f)<br><sub>Phương pháp thế — bước 1: biểu diễn diện tích thành hàm một biến A(θ)</sub> |
| 27 | [Substitution method — step 2: differentiating A(θ) to find (∂A/∂θ)_a](#node-6cezv6l)<br><sub>Phương pháp thế — bước 2: đạo hàm A(θ) để tìm (∂A/∂θ)_a</sub> |
| | **Right triangle example: method of differentials** · Ví dụ tam giác vuông: phương pháp vi phân |
| 28 | [Differentials method — step 1: setting da = 0 and differentiating constraint](#node-251rn94)<br><sub>Phương pháp vi phân — bước 1: đặt da = 0 và vi phân ràng buộc</sub> |
| 29 | [Differentials method — step 2: solving for db in terms of dθ](#node-twgx1jh)<br><sub>Phương pháp vi phân — bước 2: giải db theo dθ</sub> |
| 30 | [Differentials method — step 3: taking total differential dA](#node-wnozh52)<br><sub>Phương pháp vi phân — bước 3: lấy vi phân toàn phần dA</sub> |
| 31 | [Differentials method — step 4: identifying coefficient of dθ for (∂A/∂θ)_a](#node-mre5ua5)<br><sub>Phương pháp vi phân — bước 4: xác định hệ số của dθ cho (∂A/∂θ)_a</sub> |
| 32 | [Differentials method — summary: systematic procedure using differentials](#node-az3uv8c)<br><sub>Phương pháp vi phân — tóm tắt: quy trình có hệ thống dùng vi phân</sub> |
| | **Right triangle example: method of chain rule** · Ví dụ tam giác vuông: phương pháp quy tắc chuỗi |
| 33 | [Chain rule method — computation: finding (∂A/∂θ)_a via multivariable chain rule](#node-8t4x78s)<br><sub>Phương pháp quy tắc chuỗi — tính toán: tìm (∂A/∂θ)_a qua quy tắc chuỗi</sub> |

</details>

---

<a id="node-dvkq9jw"></a>

<br>

<a id="node-m0ki7e9"></a>

## Implicit differentiation — motivation: non-independent variables
<sub>Đạo hàm riêng ẩn — động lực: các biến không độc lập</sub>

<p align="center"><kbd><img src="assets/dsyphacc9dp.png" width="80%"></kbd></p>

> [!NOTE]
> Bài này ta sẽ tiếp nối bài trước nói function mà trong đó các variable
> không độc lập
>
>
>
> Trong đó bài trước ta đã dùng Lagrange multiplier để tìm max / min
> của function f khi các variable bị ràng buộc trong quan hệ bởi hàm g
>
>
>
> Thì này ta sẽ tiếp tục, lấy ví dụ hàm f của 3 variable P,V,T trong đó P,V,T
> ràng buộc bởi PV = nRT. Ta sẽ phân tích rate of change của chúng với
> nhau và của f với chúng
>
>
>
> Nói chung, ta sẽ có hàm f(x,y,z) và constraint g(x,y,z) = c như bài trước,
> nhưng ta sẽ phân tích partial derivative thay vì min.max

<br>

<a id="node-21claqa"></a>

### Implicit differentiation — definition: partial derivatives of dependent variables
<sub>Đạo hàm riêng ẩn — định nghĩa: đạo hàm riêng của biến phụ thuộc</sub>

<p align="center"><kbd><img src="assets/19apj9aeksk.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên, với constraint g(x,y,z) = c, tuy không phải lúc nào cũng dễ để
> solve được z thành function theo x,y. Nhưng ta biết rằng tồn tại function
> thể hiện relation này.
>
>
>
> Khi đó nếu solve được z = z(x,y) ta sẽ có thể tính partial derivative của
> z w.r.t x, y:  z_x và z_y. Mang ý nghĩa là rate of change của z so với x
> khi giữa y fixed và rate of change của z so với y khi giữ x fixed

<br>

<a id="node-64biovq"></a>

#### Implicit differentiation — problem: difficulty of explicit solving
<sub>Đạo hàm riêng ẩn — bài toán: khó khăn khi giải hàm tường minh</sub>

<p align="center"><kbd><img src="assets/vy4r1sgs8kd.png" width="80%"></kbd></p>

> [!NOTE]
> Câu hỏi là làm sao để tìm được partial derivative nếu như khó
> solve ra được z = z(x,y)

<br>

<a id="node-i4e81w1"></a>

##### Example: x² + yz + z³ = 8 — step 1: total differential of constraint
<sub>Ví dụ: x² + yz + z³ = 8 — bước 1: vi phân toàn phần của ràng buộc</sub>

<p align="center"><kbd><img src="assets/17cgcdlxt6p.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, ví dụ này g(x,y,z) = x² + yz + z³. Thì constraint này, ta có thể
> tìm cách express z theo x,y từ đó take partial derivative. Tuy nhiên rõ ràng
> làm vậy rất phức tạp.
>
>
>
> ta có thể tiếp cận theo cách khác.
>
>
>
> Đầu tiên là sử dụng **total differential** để tính dg:
>
>
>
> dg = g_x × dx + g_y × dy + g_z × dz
>
>
>
> = 2x × dx + z × dy + (y+3z²) × dz

**🔗 See also:** [Total differential — definition: df = f_x dx + f_y dy + f_z dz](./lec_11_differentials_chain_rule.md#node-ibo13sv)

<br>

<a id="node-4b41r2p"></a>

###### Example: x² + yz + z³ = 8 — step 2: setting dg = 0 for constant constraint
<sub>Ví dụ: x² + yz + z³ = 8 — bước 2: đặt dg = 0 do ràng buộc hằng số</sub>

<p align="center"><kbd><img src="assets/fyp6z0lu1ef.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì dg đại diện cho sự thay đổi / biến động của g, vì g = 8, nên g
> là constant, do đó ta có thể cho dg = 0

<br>

<a id="node-864hmiy"></a>

###### Example: x² + yz + z³ = 8 — step 3: evaluating dg at point (2,3,1)
<sub>Ví dụ: x² + yz + z³ = 8 — bước 3: tính dg tại điểm (2,3,1)</sub>

<p align="center"><kbd><img src="assets/y6m6tvoqs7h.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì cho dg = 0 ta có 2xdx + zdy + (y+3z²)dz = 0
>
>
>
> Thế giá trị x,y,z tại điểm (2,3,1) vào cái này, thì ta sẽ có một equation
> mang ý nghĩa là THỂ HIỆN QUAN HỆ GIỮA NHỮNG SỰ THAY ĐỔI
> CỦA X,Y,Z TÁC ĐỘNG LẪN NHAU TẠI ĐIỂM (2,3,1) NÀY.
>
>
>
> Để rồi nếu chuyển dz thể hiện nó theo dy, dx thì ta có equation thể
> hiện quan hệ giữa sự thay đổi của z với sự thay đổi của x,y
>
>
>
> Tương tự nếu chuyển dy sang và thể hiển nó theo dz, dx thì ta có 
> quan hệ giữa sự thay đổi của y với sự thay đổi của x,z

<br>

<a id="node-0vb7cqg"></a>

###### Example: x² + yz + z³ = 8 — step 4: expressing dz to find z_x and z_y
<sub>Ví dụ: x² + yz + z³ = 8 — bước 4: biểu diễn dz để tìm z_x và z_y</sub>

<p align="center"><kbd><img src="assets/9r3f7go689o.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ ta muốn tìm z_x, z_y (partial derivative) thì từ equation trên ta có
> dz = (-1/6)(4dx + dy)
>
>
>
> ⇔ dz = -4/6 dx + -1/6 dy
>
>
>
> Thì equation này chính là "có dạng" total differential: 
> dz = z_x × dx + z_y × dy, tức là ta **có thể kết luận z_x = -4/6 và z_y = -1/6**

<br>

<a id="node-8r52v3n"></a>

###### Example: x² + yz + z³ = 8 — alternative: setting dy = 0 with fixed y
<sub>Ví dụ: x² + yz + z³ = 8 — cách khác: cho dy = 0 khi giữ cố định y</sub>

<p align="center"><kbd><img src="assets/34ha9s46qs7.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho rằng có thể hiểu như vầy cũng được: Đó là ta muốn tìm z_x tức
> partial derivative của z w,r.t x, có nghĩa là "rate of change của z so với x
> khi giữa y fixed"
>
>
>
> Thì khi giữ y fixed, tức y constant, ta sẽ có dy = 0 nên equation trở
> thành dz = -1/6 * 4 dx thì dựa theo implicit differential (theo link) rằng
> nếu ta có z = z(x) thì dz = z_x × dx ta suy ra z_x chính là -1/6 * 4
>
>
>
> Tương tự với x

**🔗 See also:** [Differentials — motivation: implicit differentiation via differentials](./lec_11_differentials_chain_rule.md#node-kyannpv)

<br>

<a id="node-rzb4rka"></a>

###### Example: x² + yz + z³ = 8 — explanation: coefficients of differential equation
<sub>Ví dụ: x² + yz + z³ = 8 — giải thích: hệ số của phương trình vi phân</sub>

<p align="center"><kbd><img src="assets/kd2dens4dwf.png" width="80%"></kbd></p>

> [!NOTE]
> Gs trả lời thắc mắc của student, ông giải thích lại. rằng equation dz =
> ..dx...dy chính là total differential của z. Nên coefficients gắn với dx,
> dy chính là partial derivative z_x, z_y

<br>

<a id="node-dqyq4vy"></a>

###### General implicit differentiation — statement: setting dg = 0
<sub>Đạo hàm riêng ẩn tổng quát — phát biểu: đặt dg = 0</sub>

<p align="center"><kbd><img src="assets/vol4lz6ad0g.png" width="80%"></kbd></p>

> [!NOTE]
> Khái quát lên ta có nếu g(x, y, z) = constant c thì dg =
> g_x × dx + g_y × dy + g_z × dz = 0

<br>

<a id="node-232bqjh"></a>

###### General implicit differentiation — method 1: solving dz in terms of dx and dy
<sub>Đạo hàm riêng ẩn tổng quát — cách 1: giải dz theo dx và dy</sub>

<p align="center"><kbd><img src="assets/0k6wp3t4wr2.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, ta có thể solve for dz theo dx, dy (hoặc dx theo dz, dy)
>
>
>
> Và khi đó, theo total differential thì coefficients gắn với dx chính là
> partial derivative z_x và coefficients gắn với dy chính là partial
> derivative z_y

<br>

<a id="node-ebgpofc"></a>

###### General implicit differentiation — method 2: holding y constant (dy = 0)
<sub>Đạo hàm riêng ẩn tổng quát — cách 2: giữ y cố định (dy = 0)</sub>

<p align="center"><kbd><img src="assets/b1wq18nyy3f.png" width="80%"></kbd></p>

> [!NOTE]
> Hoặc như đã nói, có thể lập luận cách khác, là để có partial z_x thì 
> cho y constant, khi đó dy = 0. từ đó dz = -g_x/g_z * dx để partial
> derivative z_x = -g_x / g_z

<br>

<a id="node-itpgnts"></a>

###### Subscript notation — paradox: f_x versus f_u under coordinate change
<sub>Ký hiệu chỉ số dưới — nghịch lý: f_x so với f_u khi đổi biến</sub>

<p align="center"><kbd><img src="assets/4ih23rd452g.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/sso97pj4tpf.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo là một chú ý: Lấy ví dụ f(x,y) = x + y. Thì ta sẽ có partial
> derivative f_x = 1
>
>
>
> Xong, ta mới đặt x = u. y = u + v. Khi đó f = x+y = 2u + v. Lúc này
> tính partial derivative f wrt u: f_u = 2
>
>
>
> Từ đó ta sẽ thấy rằng dù x = u nhưng partial derivative của f wrt u
> không bằng với partial derivative của f wrt x

<br>

<a id="node-1mkjwsy"></a>

###### Subscript notation — explanation: role of which variable is held fixed
<sub>Ký hiệu chỉ số dưới — giải thích: vai trò của biến được giữ cố định</sub>

<p align="center"><kbd><img src="assets/gy3gytnfvd.png" width="80%"></kbd></p>

> [!NOTE]
> Giải thích cho hiện tượng này như sau: Đó là ta phải nhớ bản chất ý
> nghĩa của partial derivative đối với biến nào đó là rate of change của
> function với biến đó KHI GIỮ CÁC BIẾN KHÁC FIXED.
>
>
>
> Nên f_x là tỉ lệ ''thay đổi của f" / "thay đổi của x" KHI GIỮ Y FIXED.
> Và f_u là tỉ lệ "thay đổi của f" / "thay đổi của u" KHI GIỮ V FIXED.
>
>
>
> Thế thì do đó tuy "khi x thay đổi" cũng bằng / chính là "u thay đổi"
> nhưng vì một cái là giữa y fixed (khi nói về f_x) và một cái là giữ 
> v fixed. thì hai cái đó không giống nhau.
>
>
>
> Vì giữ y fixed, tức là u+**v không đổi**. Còn giữ v fixed thì với u thay đổi
> thì u+v sẽ **thay đổi.**

<br>

<a id="node-7lwnreu"></a>

###### Subscript notation — geometric meaning: coordinate directions
<sub>Ký hiệu chỉ số dưới — ý nghĩa hình học: các hướng toạ độ</sub>

<p align="center"><kbd><img src="assets/fmvxwfnspvg.png" width="80%"></kbd></p>

<br>

<a id="node-qvlx32h"></a>

###### Subscript notation — definition: (∂f/∂x)_y and (∂f/∂u)_v
<sub>Ký hiệu chỉ số dưới — định nghĩa: (∂f/∂x)_y và (∂f/∂u)_v</sub>

<p align="center"><kbd><img src="assets/9gjm0au9knq.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, phát sinh nhu cầu phải kí hiệu rõ hơn: đó là (∂f/∂x)_y :
> ta giữ y constant và (∂f/∂u)_v : ta giữ v constant

<br>

<a id="node-lztgcis"></a>

###### Subscript notation — resolution: equality when holding the same variable constant
<sub>Ký hiệu chỉ số dưới — giải quyết: đạo hàm bằng nhau khi cùng giữ cố định</sub>

<p align="center"><kbd><img src="assets/qb7vxyi2l3a.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, với kí hiệu mới có thể hiện rõ "giữ cái gì constant" giúp bây giờ
> mọi thứ trở nên rõ ràng hơn
>
>
>
> Cụ thể là ta có thể một cách an toàn mà nói rằng partial derivative của 
> f wrt x khi giữ v constant sẽ chính là / bằng với partial derivative của
> f wrt u khi giữ  v constant. (mà nếu ta không dùng kí hiệu có ghi rõ
> giữ cái gì constant thì như ví dụ trên đã thấy f_x (=1) khác f_u (=2)

<br>

<a id="node-dj1kl98"></a>

###### Right triangle setup — definition: area formula A = (1/2)ab sin(θ)
<sub>Thiết lập tam giác vuông — định nghĩa: công thức diện tích A = (1/2)ab sin(θ)</sub>

<p align="center"><kbd><img src="assets/y4vhp0ys12.png" width="80%"></kbd></p>

> [!NOTE]
> Ta qua một ví dụ, cho f là diện tích của hình tam giác cạnh a, b,
> góc θ. Theo công thức ta có f (hay A) = 0.5 × a × b × sin(θ)
>
>
>
> Và cái ta sẽ quan tâm là rate of change của A w.r.t θ, tức là θ
> thay đổi sẽ ảnh hưởng như thế nào tới diện tích A

<br>

<a id="node-e63xmwh"></a>

###### Right triangle setup — constraint: right triangle condition a = b cos(θ)
<sub>Thiết lập tam giác vuông — ràng buộc: điều kiện tam giác vuông a = b cos(θ)</sub>

<p align="center"><kbd><img src="assets/kkqf1n8nkd.png" width="80%"></kbd></p>

> [!NOTE]
> Và ý thứ hai là assume đây là tam giác vuông. Tức là a = b × cos(θ)
>
>
>
> Thì đây sẽ đóng vai trò constraints - thể hiện quan hệ giữa a, b, cos(θ)
> có thể coi như hàm g(a,b,θ) = a - b × cos(θ) = constant = 0

<br>

<a id="node-5u343wg"></a>

###### Right triangle setup — case 1: independent variables holding a and b fixed
<sub>Thiết lập tam giác vuông — trường hợp 1: biến độc lập giữ a và b cố định</sub>

<p align="center"><kbd><img src="assets/f5uk2jfiazc.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, đại khái là theo gs có 3 "trường hợp" khi nói về rate of change
> of A wrt θ:
>
>
>
> 1) Coi a, b, θ là independent: Khi đó, kí hiệu partial A / partial θ
> (partial derivative if A wrt θ) sẽ đồng nghĩa với kí hiệu (partial A/
> partial θ) _ a,b  với ý nghĩa là ta sẽ giữa a, b fixed. Điều này đồng
> nghĩa là ta BỎ ĐI KHÔNG DÙNG QUAN HỆ CỦA a, b, θ: a = b
> cos(θ) và cũng đồng nghĩa là ta bỏ đi constraint: tam giác vuông

<br>

<a id="node-zqwttbo"></a>

###### Right triangle setup — case 1 calculation: (∂A/∂θ)_{a,b}
<sub>Thiết lập tam giác vuông — tính toán trường hợp 1: (∂A/∂θ)_{a,b}</sub>

<p align="center"><kbd><img src="assets/rfkdwwbiicj.png" width="80%"></kbd></p>

> [!NOTE]
> Khi đó, partial A / partial θ = (1/2) × a × b × cos(θ)

<br>

<a id="node-qksxx3e"></a>

###### Right triangle setup — cases 2 and 3: holding only a or only b fixed
<sub>Thiết lập tam giác vuông — trường hợp 2 và 3: chỉ giữ a hoặc b cố định</sub>

<p align="center"><kbd><img src="assets/ylx2ralu6us.png" width="80%"></kbd></p>

> [!NOTE]
> Tuy nhiên case thứ 2, và 3 mới là cái ta quan tâm, Đó là thay đổi
> θ, giữ a fixed. Khi đó b sẽ thay đổi. Và giữ b fixed, thay đổi
> θ, thì a sẽ thay đổi

<br>

<a id="node-8qt0rw3"></a>

###### Right triangle setup — case 2: rate of change (∂A/∂θ)_a
<sub>Thiết lập tam giác vuông — trường hợp 2: tốc độ thay đổi (∂A/∂θ)_a</sub>

<p align="center"><kbd><img src="assets/kdr2o2z1akq.png" width="80%"></kbd></p>

> [!NOTE]
> Ở case thứ 2, ta giữ a fixed. khi đó, thay đổi θ, b sẽ thay đổi theo 
> thông qua b = b(a, θ) = a / cos(θ)
>
>
>
> Lúc này partial derivative của A wrt θ sẽ kí hiệu là (partial A / partial θ)_a
> mang ý nghĩa là ta chỉ giữa a fixed, còn b và θ sẽ relate nhau qua 
> b = a / cos(θ)
>
>
>
> Và đương nhiên là quan hệ giữa b và θ sẽ quy định bởi việc giữ điều
> kiện là tam giác vuông

<br>

<a id="node-cxtmyjt"></a>

###### Right triangle setup — case 3: rate of change (∂A/∂θ)_b
<sub>Thiết lập tam giác vuông — trường hợp 3: tốc độ thay đổi (∂A/∂θ)_b</sub>

<p align="center"><kbd><img src="assets/6cuc5upjat5.png" width="80%"></kbd></p>

> [!NOTE]
> Và case thứ 3, là giữa b constant. a sẽ làm function a (b, θ) sẽ thay
> đổi theo θ. Tương tự ta sẽ kí hiệu là (partial A / partial θ)_b mang
> ý nghĩa là giữ b fixed, thì đây là rate of change của A wrt θ

<br>

<a id="node-x8ga51k"></a>

###### Substitution method — idea: solving for b and substituting into area
<sub>Phương pháp thế — ý tưởng: giải b và thế vào công thức diện tích</sub>

<p align="center"><kbd><img src="assets/kes5frd4tm.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta sẽ thử tính (partial A / partial θ)_a.
>
>
>
> Và phương pháp đầu tiên là cách mà không phải lúc nào cũng làm được
> nhưng ở đây thì được, đó là ta solve b theo a và θ và gắn vào A để 
> thành function theo θ (vì a đã là constant, nên A chỉ còn là hàm theo
> một biến θ)

<br>

<a id="node-brnbi0f"></a>

###### Substitution method — step 1: expressing area as single-variable function A(θ)
<sub>Phương pháp thế — bước 1: biểu diễn diện tích thành hàm một biến A(θ)</sub>

<p align="center"><kbd><img src="assets/u5u9ispogis.png" width="80%"></kbd></p>

> [!NOTE]
> Để có A = A(θ) = (1/2)absin(θ) =
> (1/2)a × a × sin(θ)/cos(θ) = (1/2)a² tan(θ)

<br>

<a id="node-6cezv6l"></a>

###### Substitution method — step 2: differentiating A(θ) to find (∂A/∂θ)_a
<sub>Phương pháp thế — bước 2: đạo hàm A(θ) để tìm (∂A/∂θ)_a</sub>

<p align="center"><kbd><img src="assets/9uuzr6duwwc.png" width="80%"></kbd></p>

> [!NOTE]
> Và từ đó, ta tính (partial A / partial θ)_a đơn giản sẽ chỉ là lấy
> derivative của A theo θ.
>
>
>
> kết quả là (1/2) × a² × d(tan(θ))/d(θ)
>
>
>
> Ở đây ta có kiến thức là đạo hàm của tan(x) = sec²(x) (sec(x) = 1/cos(x))
>
>
>
> Nên kết quả là (1/2) × a²*[sec(θ)]²

<br>

<a id="node-251rn94"></a>

###### Differentials method — step 1: setting da = 0 and differentiating constraint
<sub>Phương pháp vi phân — bước 1: đặt da = 0 và vi phân ràng buộc</sub>

<p align="center"><kbd><img src="assets/ijxxquoa3rg.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì tiếp theo là hai phương pháp có hệ thống mà ta nên dùng, vì như
> đã nói, phương pháp solve for b để gắn vào A để chuyển nó thành
> function đơn biến theo θ không phải lúc nào cũng làm được vì có khi
> không thể solve / khó solve ra b từ constraint được.
>
>
>
> Thì phương pháp đầu tiên, là dùng differerentials:
>
>
>
> Cách làm đó là, dựa vào việc do ta đang tính (partial A / partial θ)_a
> tức là giữa a fixed. Khi đó da = 0 như ta đã biết.
>
>
>
> Thứ hai, là từ constraint a = b × cos(θ), tức là a = a(b, θ). Áp dùng
> total differentials (khi có f(x,y) thì df = f_x × dx + f_y × dy) ta có:
>
>
>
> da = a_b × db + a_θ*d_θ (a_b và a_θ là partial derivative của a
> wrt b và wrt θ, dễ thấy là sẽ lần lượt bằng cos(θ) và - b × sin(θ) )
>
>
>
> ⇔ **da = cos(θ) × db -b × sin(θ)d_θ**
>
>
>
> (Và đây cũng là product rule: (uv)' = u'dv + v'du (mà ta đã biết nó cũng
> xuất phát từ total differential)

<br>

<a id="node-twgx1jh"></a>

###### Differentials method — step 2: solving for db in terms of dθ
<sub>Phương pháp vi phân — bước 2: giải db theo dθ</sub>

<p align="center"><kbd><img src="assets/lzd5fmdelcq.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, ta có 0 = da = os(θ) × db -b × sin(θ)d_θ
>
>
>
> Và từ đó ta solve qua db = b × tan(θ) × d_θ
>
>
>
> và đây là rate of change của b wrt θ

<br>

<a id="node-wnozh52"></a>

###### Differentials method — step 3: taking total differential dA
<sub>Phương pháp vi phân — bước 3: lấy vi phân toàn phần dA</sub>

<p align="center"><kbd><img src="assets/iks9rs66a0s.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp, áp dụng total differential ta có:
>
>
>
> dA = A_a × da + A_b × db + A_θ*d_θ
>
>
>
> = (1/2)b × sin(θ) × da + (1/2) × a × sin(θ)db + (1/2)abcos(θ)d_θ
>
>
>
> Thế thì khi đó, ta có da = 0. và db ta đã solve = b × tan(θ) × d_θ 
> ở trên. Ta sẽ có dA chỉ còn theo d_θ

<br>

<a id="node-mre5ua5"></a>

###### Differentials method — step 4: identifying coefficient of dθ for (∂A/∂θ)_a
<sub>Phương pháp vi phân — bước 4: xác định hệ số của dθ cho (∂A/∂θ)_a</sub>

<p align="center"><kbd><img src="assets/dqhfuel22le.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/qejmtcckdtl.png" width="80%"></kbd></p>

> [!NOTE]
> Từ đó, gom lại thì ta có dA = (...) × d_θ **thì coefficient (...) chính là
> (partial A / partial θ)_a** = **(1/2)a × b × sec(θ)**

<br>

<a id="node-az3uv8c"></a>

###### Differentials method — summary: systematic procedure using differentials
<sub>Phương pháp vi phân — tóm tắt: quy trình có hệ thống dùng vi phân</sub>

<p align="center"><kbd><img src="assets/x4r0lh2z2ol.png" width="80%"></kbd></p>

> [!NOTE]
> Tóm tắt method 1: là ta dùng total differential để có dA theo da, db,
> d θ.
>
>
>
> Sau đó ta dựa vào việc giữa a constant để có da = 0
>
>
>
> TIếp ta dựa vào constraint để solve a theo b, θ và áp dụng total
> differential để có da theo db dθ, và da = 0 nên ta solve db theo
> d_θ.
>
>
>
> Gắn vào dA ta sẽ có dA theo d_θ, và coefficients chính là
> partial derivative của A wrt θ với a constants

<br>

<a id="node-8t4x78s"></a>

###### Chain rule method — computation: finding (∂A/∂θ)_a via multivariable chain rule
<sub>Phương pháp quy tắc chuỗi — tính toán: tìm (∂A/∂θ)_a qua quy tắc chuỗi</sub>

<p align="center"><kbd><img src="assets/5lohumgrofw.png" width="80%"></kbd></p>

> [!NOTE]
> Cách tiếp cận thứ hai đó là dùng CHAIN RULE:
>
>
>
> Nhớ lại Chain Rule, khi ta có f là function theo x, y: f(x, y) với x
> y, z là function theo u, v: x(u,v), y(u,v)
>
>
>
> Thì khi đó:
>
>
>
> partial f / partial u = f_x × x_u + f_y × y_u
>
>
>
> nên áp dụng ở đây ta sẽ có A là function theo θ, a, b nên:
>
>
>
>  (partial A / partial θ )_a
>
>
>
> = A_θ * (partial θ / partial θ)_a 
> + A_a * (partial a / partial θ)_a 
> + A_b * (partial b / partial θ)_a
>
>
>
> THế thì (partial θ / partial θ) = 1.
>
>
>
> (partial a / partial θ)_a = 0 do a = constant nên θ thay đổi
> thì a vẫn giữ nguyên, nên rate of change of a wrt θ (chính
> là (partial a / partial θ)_a = 0
>
>
>
> Cuối cùng ta có 
>
>
>
> (partial A / partial θ )_a = 
>
>
>
> = A_θ * 1 + A_b * (partial b / partial θ)_a
>
>
>
> Thay A_θ, A_b, partial b / partial θ)_a vào thì ta cũng sẽ 
> có kết quả như method 2

**🔗 See also:** [Chain rule (multivar) — derivation: combining total differentials](./lec_11_differentials_chain_rule.md#node-zezolbx)

<br>

