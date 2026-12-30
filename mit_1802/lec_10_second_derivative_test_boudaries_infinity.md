# Lec 10: Second Derivative Test, Boudaries, Infinity

📊 **Progress:** `23` Notes | `24` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**23 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| | **Extrema, boundaries, and infinity** · Cực trị, biên và vô cùng |
| 1 | [Extrema and boundaries — motivation: classifying critical points](#node-qjle8e7)<br><sub>Cực trị và biên — động lực: phân loại các điểm tới hạn</sub> |
| 2 | [Extrema and boundaries — warning: global extrema outside critical points](#node-j5n7r2j)<br><sub>Cực trị và biên — lưu ý: cực trị toàn cục không nhất thiết là điểm tới hạn</sub> |
| 3 | [Extrema and boundaries — method: checking boundaries and infinity](#node-m1napyv)<br><sub>Cực trị và biên — phương pháp: kiểm tra biên và vô cùng</sub> |
| | **Quadratic forms and classification of critical points** · Dạng toàn phương và phân loại điểm tới hạn |
| 4 | [Quadratic forms — motivation: analogy with single-variable calculus](#node-ftgndlu)<br><sub>Dạng toàn phương — động lực: tương tự giải tích một biến</sub> |
| 5 | [Quadratic forms — critical point of homogeneous quadratic polynomial](#node-p62phhz)<br><sub>Dạng toàn phương — điểm tới hạn của đa thức bậc hai thuần nhất</sub> |
| 6 | [Quadratic forms — example: completing the square for x² + 2xy + 3y²](#node-7vl2xkd)<br><sub>Dạng toàn phương — ví dụ: hằng đẳng thức cho x² + 2xy + 3y²</sub> |
| 7 | [Quadratic forms — completing the square in general case](#node-kuz4xhw)<br><sub>Dạng toàn phương — phân tích hằng đẳng thức trường hợp tổng quát</sub> |
| 8 | [Quadratic forms — factoring into sum or difference of squares](#node-ewn3k70)<br><sub>Dạng toàn phương — biến đổi thành tổng hoặc hiệu hai bình phương</sub> |
| 9 | [Quadratic forms — geometric meaning of sum vs difference of squares](#node-nmyh2db)<br><sub>Dạng toàn phương — ý nghĩa hình học của tổng và hiệu bình phương</sub> |
| 10 | [Quadratic forms — cases 4ac b² and degenerate case 4ac = b²](#node-xlt99uu)<br><sub>Dạng toàn phương — trường hợp 4ac b² và trường hợp suy biến 4ac = b²</sub> |
| 11 | [Quadratic forms — case 4ac b²: minimum and maximum](#node-60qvev6)<br><sub>Dạng toàn phương — trường hợp 4ac b²: cực tiểu và cực đại</sub> |
| 12 | [Quadratic forms — connection between coefficients and second derivatives](#node-gc0kzof)<br><sub>Dạng toàn phương — liên hệ giữa hệ số và đạo hàm cấp hai</sub> |
| 13 | [Quadratic forms — discriminant interpretation when b² - 4ac 0](#node-cgmft3r)<br><sub>Dạng toàn phương — giải thích qua biệt thức khi b² - 4ac 0</sub> |
| 14 | [Quadratic forms — discriminant interpretation when b² - 4ac 0](#node-82cpuh7)<br><sub>Dạng toàn phương — giải thích qua biệt thức khi b² - 4ac 0</sub> |
| | **Second derivative test** · Quy tắc đạo hàm cấp hai |
| 15 | [Second derivative test — notation: higher-order partial derivatives](#node-3cp78am)<br><sub>Quy tắc đạo hàm cấp hai — ký hiệu: các đạo hàm riêng cấp hai</sub> |
| 16 | [Second derivative test — definition: evaluating A, B, and C](#node-wuqksem)<br><sub>Quy tắc đạo hàm cấp hai — định nghĩa: tính giá trị A, B và C</sub> |
| 17 | [Second derivative test — statement: classification by AC - B² and A](#node-tfnkqof)<br><sub>Quy tắc đạo hàm cấp hai — phát biểu: phân loại theo AC - B² và A</sub> |
| 18 | [Second derivative test — verification on quadratic forms](#node-krw8vwa)<br><sub>Quy tắc đạo hàm cấp hai — kiểm chứng trên dạng toàn phương</sub> |
| 19 | [Second derivative test — justification: taylor series and quadratic approximation](#node-td68exb)<br><sub>Quy tắc đạo hàm cấp hai — giải thích: chuỗi Taylor và xấp xỉ bậc hai</sub> |
| 20 | [Second derivative test — inconclusive case: degenerate critical points](#node-nrnffsp)<br><sub>Quy tắc đạo hàm cấp hai — trường hợp bất định: điểm tới hạn suy biến</sub> |
| | **Example — local and global extrema** · Ví dụ — cực trị địa phương và toàn cục |
| 21 | [Example — step 1: finding critical points](#node-gswplrt)<br><sub>Ví dụ — bước 1: tìm các điểm tới hạn</sub> |
| 22 | [Example — step 2: classifying critical point as local minimum](#node-csl4vnv)<br><sub>Ví dụ — bước 2: phân loại điểm tới hạn là cực tiểu địa phương</sub> |
| 23 | [Example — step 3: checking boundaries and infinity for global maximum](#node-0euyww0)<br><sub>Ví dụ — bước 3: kiểm tra biên và vô cùng để tìm cực đại toàn cục</sub> |

---

<a id="node-keenq5j"></a>

<br>

<a id="node-qjle8e7"></a>

## Extrema and boundaries — motivation: classifying critical points
<sub>Cực trị và biên — động lực: phân loại các điểm tới hạn</sub>

<p align="center"><kbd><img src="assets/ebr9qstku19.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì bài này ta sẽ **quay lại trả lời câu hỏi** làm sao để **xác định
> maximum / minima  / saddle point** vì bài trước ta đã **biết critical
> point** nơi mà **mọi partial derivative đều bằng 0** đều có thể rơi vào
> 3 dạng này

<br>

<a id="node-j5n7r2j"></a>

### Extrema and boundaries — warning: global extrema outside critical points
<sub>Cực trị và biên — lưu ý: cực trị toàn cục không nhất thiết là điểm tới hạn</sub>

<p align="center"><kbd><img src="assets/djrgjqb2m08.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên gs lưu ý rằng: Đại khái là **GLOBAL MAXIMUM /
> MINIMUM** **KHÔNG NHẤT THIẾT** **PHẢI LÀ MỘT TRONG
> NHỮNG CRITICAL POINTS.**

<br>

<a id="node-m1napyv"></a>

#### Extrema and boundaries — method: checking boundaries and infinity
<sub>Cực trị và biên — phương pháp: kiểm tra biên và vô cùng</sub>

<p align="center"><kbd><img src="assets/tmrs573lec.png" width="80%"></kbd></p>

> [!NOTE]
> Mà nó **có thể ở critical point** nhưng **cũng có thể ở infinity,
> hoặc ở boundary.
>
>
>
> Thành ra ta sẽ còn cần phải kiểm tra boundary của function nữa
> mới giúp xác định local maxima/minima có phải là global
> maxima/minima không**

<br>

<a id="node-ftgndlu"></a>

##### Quadratic forms — motivation: analogy with single-variable calculus
<sub>Dạng toàn phương — động lực: tương tự giải tích một biến</sub>

<p align="center"><kbd><img src="assets/91o7bhdd9ts.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đầu tiên gs cho rằng, cũng **giống như với bài toán một biến**,
> khi ta đã **xác định được critical point** bằng cách solve equation
> **derivative = 0**.
>
>
>
> Thì ta sẽ **dùng second derivative** để xác định xem **function cong
> lên hay cong xuống**
>
>
>
> Thì ở đây với **bài toán đa biến cũng tương tự**

<br>

<a id="node-p62phhz"></a>

###### Quadratic forms — critical point of homogeneous quadratic polynomial
<sub>Dạng toàn phương — điểm tới hạn của đa thức bậc hai thuần nhất</sub>

<p align="center"><kbd><img src="assets/vj4j93ox9um.png" width="80%"></kbd></p>

> [!NOTE]
> Đầu tiên ta **xét ví dụ function w** này. Gs cho rằng ta **dễ thấy nó có
> critical point tại x=0, y=0**
>
>
>
> Vì khi **tính partial derivative của w đối với x, và y** và cho nó bằng 0
> và giải ra ta sẽ ra (0, 0)
>
>
>
> w_x = 2ax + by = 0 ⇔ 2ax = -by ⇔ x = -by/2a (1)
>
>
>
> w_y = 2cy + bx = 0 ⇔ 2cy = -bx ⇔ 2cy = -b(-by/2a)
>
>
>
> ⇔ 2cy = b²y/2a ⇔ y = 0 ⇒ x = 0

<br>

<a id="node-7vl2xkd"></a>

###### Quadratic forms — example: completing the square for x² + 2xy + 3y²
<sub>Dạng toàn phương — ví dụ: hằng đẳng thức cho x² + 2xy + 3y²</sub>

<p align="center"><kbd><img src="assets/zmimj0i0xi.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì nhớ như bữa trước, ta có thể làm cách khác bằng cách
> **completing the square**, như ở đây, trong ví dụ cụ thể w = x² + 2xy
> + 3y² này thì k**ết quả nó là (x+y)² + 2y²** nên nó sẽ **luôn >=0**.
> Và **chỉ bằng 0 khi x = y = 0**.
>
>
>
> Vậy critical point (x=0, y=0) đó chính là **minimum**

<br>

<a id="node-kuz4xhw"></a>

###### Quadratic forms — completing the square in general case
<sub>Dạng toàn phương — phân tích hằng đẳng thức trường hợp tổng quát</sub>

<p align="center"><kbd><img src="assets/z0zqra41e7.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo gs cho rằng có thể làm theo cách "**completing the
> square**" một cách **khái quát**. Assume a > 0
>
>
>
> Để có kết quả như thế này (cộng và trừ cho b²/4a)
>
>
>
> w = a*[x+(b/2a)y]² + [c-b²/4a]*y^
>
>
>
> Ta sẽ phân tích các trường hợp khác nhau với nhận xét rằng với
> a dương thì **a*[x+(b/2a)y]² luôn không âm**.
>
>
>
> Term còn lại (c - b²/4a) × y² sẽ **không âm** hoặc **không dương
> tùy theo c-b²/4a**

<br>

<a id="node-ewn3k70"></a>

###### Quadratic forms — factoring into sum or difference of squares
<sub>Dạng toàn phương — biến đổi thành tổng hoặc hiệu hai bình phương</sub>

<p align="center"><kbd><img src="assets/57ihyg0glek.png" width="80%"></kbd></p>

> [!NOTE]
> Gs triển khai tiếp bằng **cách bỏ (1/4a) ra ngoài**, để bên trong là:
>
>
>
> 4a²(x+by/2a)² + (4ac-b²)y² 
>
>
>
> Ý chính là, cái này sẽ có dạng là **tổng hoặc hiệu của hai cái 
> bình phương**, tùy vào 4ac lớn hơn hay bé hơn b²

<br>

<a id="node-nmyh2db"></a>

###### Quadratic forms — geometric meaning of sum vs difference of squares
<sub>Dạng toàn phương — ý nghĩa hình học của tổng và hiệu bình phương</sub>

<p align="center"><kbd><img src="assets/hhd9eaci4jo.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì **nếu cả hai** **đều không âm (>=0), cũng là ta có tổng hai 
> bình phương (sum of square)**, ta sẽ có **minima**.
>
>
>
> Còn nếu **một cái âm**, tức ta có hiệu hai bình phương (**difference 
> of square)** thì ta sẽ có **saddle point.** 
>
>
>
> Ví dụ **z = y² - x²**, thì khi **giữ y constant**, mà **chỉ thay đổi x** thì **x
> tăng sẽ khiến z giảm** tức là đi theo chiều x thì ta sẽ có **parabola úp
> xuống.**
>
>
>
> Ngược lại nếu **giữ x fixed**, và **tăng y thì ta có z tăng**, ta có **parabola
> ngửa lên**

<br>

<a id="node-xlt99uu"></a>

###### Quadratic forms — cases 4ac b² and degenerate case 4ac = b²
<sub>Dạng toàn phương — trường hợp 4ac b² và trường hợp suy biến 4ac = b²</sub>

<p align="center"><kbd><img src="assets/c5h4ubkxftv.png" width="80%"></kbd></p>

> [!NOTE]
> (1) Thế thì trường hợp 1 là **4ac < b²:**
>
>
>
> Khi đó c-b²/4a < 0 thì ta có trường hợp "**different of square**" và
> như  vừa nói, ta sẽ có **saddle points** (chú ý rằng với case này thì dù
> a dương hay âm thì sẽ đều là saddle point, vì ta vẫn có 1 term dương
> 1 term âm, tức là vẫn có hiệu hai bình phương)
>
>
>
> (2) Trường hợp 2 là **4ac - b² = 0:**
>
>
>
> thì ta có trạng thái  **z chỉ còn phụ thuộc một direction**, để rồi hình
> dạng đồ thị sẽ **giống như cái máng**. Trong đó, SẼ CÓ **VÔ SỐ
> CRITICAL POINT TẠI ĐÁY MÁNG** gọi là **DEGENERATE CRITICAL
> POINT**
>
>
>
> Gs cho rằng có thể hình dung dễ hơn rằng nó sẽ giống như khi ta có
> w = x², cái máng sẽ nằm dọc theo trục y như hình vẽ (chú ý, đây chỉ
> là ví dụ để dễ hình dung, còn trong case tổng quát khi 4ac = b² thì  w
> trở thành w = 4a²(x+by/2a)², thì nó vẫn là cái máng có điều sẽ quay
> hướng nào đó chứ ko thẳng góc. Nó vẫn depend on cả x và y nhưng
> nó chỉ depend trên combination cụ thể này của x,y thôi: x+(b/2a) × y

<br>

<a id="node-60qvev6"></a>

###### Quadratic forms — case 4ac b²: minimum and maximum
<sub>Dạng toàn phương — trường hợp 4ac b²: cực tiểu và cực đại</sub>

<p align="center"><kbd><img src="assets/v7lhbfhjtx.png" width="80%"></kbd></p>

> [!NOTE]
> Nếu **4ac - b² > 0** thì ta có trạng thái **tổng hai bình phương**
> (sum of square).
>
>
>
> Khi đó **nếu a dương thì z = (1/4a)*[tổng hai bình phương] sẽ
> luôn lớn hơn hoặc bằng cái gì đó** (ở đây là 0) và tức là **f có
> minimum**.
>
>
>
> Còn ngược lại n**ếu a < 0 thì ta sẽ có z luôn bé hơn hoặc bằng 0,
> nên có trạng thái có maximum**

<br>

<a id="node-gc0kzof"></a>

###### Quadratic forms — connection between coefficients and second derivatives
<sub>Dạng toàn phương — liên hệ giữa hệ số và đạo hàm cấp hai</sub>

<p align="center"><kbd><img src="assets/phmuuc4wmn.png" width="80%"></kbd></p>

> [!NOTE]
> có câu hỏi là những cái này liên quan gì đến "second derivative
> test", thì gs nói thật ra với z = ax² + bxy + y² thì quả thật a
> (đúng hơn là 2a), b (2b), c chính là 2nd partial derivative, nên 
> thật ra đây chính là second derivative test
>
>
>
> Và tí nữa ta khái quát lên

<br>

<a id="node-cgmft3r"></a>

###### Quadratic forms — discriminant interpretation when b² - 4ac 0
<sub>Dạng toàn phương — giải thích qua biệt thức khi b² - 4ac 0</sub>

<p align="center"><kbd><img src="assets/x7npnklujq.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/v82syk0irz7.png" width="80%"></kbd></p>

> [!NOTE]
> Tiếp theo, gs nói về việc **b² - 4ac trông giống quadratic formula** (khi
> giải phương trình bậc hai) thì quả thật **nó chính là vậy**. 
>
>
>
> Đầu tiên ta thể hiện w = ax² + bxy + cy² = y²[a(x/y)² + b(x/y) + c]
>
>
>
> Nhận xét y² >= 0, và ta xem xét a(x/y)² + b(x/y) + c
>
>
>
> Đại khái là khi giải phương trình bậc hai a(x/y)² + b(x/y) + c = 0, thì ta 
> sẽ tìm **biệt thức delta  = b² - 4ac**
>
>
>
> Khi đó, nếu **delta dương**, phương trình sẽ có **2 nghiệm thực phân
> biệt** là [+/- b +/- sqrt(delta)] / 2a. Và điều này đồng nghĩa đồ thị của 
> f(x/y) = a(x/y)² + b(x/y) + c là parabola sẽ cắt trục x tại 2 điểm. Và tùy
> vào a dương hay âm mà parabola này sẽ ngửa hay úp, nhưng nó cắt
> trục x tại 2 điểm nên chắc chắn nó có thể mang giá trị âm hoặc dương
>
>
>
> (gs minh họa bằng hình ảnh function at² + bt + c chính là thể hiện nếu
> phương trình at² + bt + c = 0 có hai nghiệm phân biệt (khi b²-4ac >0)
> thì có thể thấy hàm số luôn có phần nằm trên và nằm dưới trục x)
>
>
>
> Quay lại w, w = y² * [a(x/y)² + b(x/y) + c] mà vế a(x/y)² + b(x/y) + c
> có thể âm có thể dương, suy ra w có thể mang giá trị cả âm cả dương.
>
>
>
> Và gs cho rằng ta có thể kết luận tại critical point (x=0, y=0), ta có saddle 
> point, bởi lẽ, đây là case duy nhất khiến đáp ứng hai sự kiện: 1) critical 
> point tại (0,0) và 2) function w có thể mang giá trị cả âm cả dương (vì nếu
> là max hoặc min tại (0,0) thì nó chỉ có thể âm hoặc chỉ có thể dương)

<br>

<a id="node-82cpuh7"></a>

###### Quadratic forms — discriminant interpretation when b² - 4ac 0
<sub>Dạng toàn phương — giải thích qua biệt thức khi b² - 4ac 0</sub>

<p align="center"><kbd><img src="assets/qfpm1qvcme9.png" width="80%"></kbd></p>

> [!NOTE]
> Còn nếu **delta âm** thì phương trình vô nghiệm. 
>
>
>
> Thì đồng nghĩa, f(x/y) = a(x/y)² + b(x/y) + c không cắt
> trục x, nên nó chỉ có thể có giá trị dương >=0  hoặc âm <=0. 
>
>
>
> Dẫn đến w = y² × f(x/y) cũng vậy. Do đó đây là trường hợp có min 
> tại (0,0) nếu a dương, và max tại (0,0) nếu a âm

<br>

<a id="node-3cp78am"></a>

###### Second derivative test — notation: higher-order partial derivatives
<sub>Quy tắc đạo hàm cấp hai — ký hiệu: các đạo hàm riêng cấp hai</sub>

<p align="center"><kbd><img src="assets/leuyi17os3.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì khái quát lên (không phải với function w = ax² + bxy + c²)
> mà function bất kì). Ta sẽ xét **đạo hàm cấp hai.** gs nói qua kí hiệu:
>
>
>
> đạo hàm cấp 2 của f đối với x, là ta lấy đạo hàm của f đối với x sau đó
> lấy đạo hàm đối với x lần nữa. Đó là **f_xx** (hoặc **∂² f / ∂x²)**
>
>
>
> Tương tự với **f_yy** (hay **∂² f / ∂y²**)
>
>
>
> Còn **f_xy** là bằng **f_yx**: lấy đạo hàm **đối với x** sau đó lấy đạo hàm **đối
> với y** hoặc ngược lại: ∂² f / ∂x∂y hoặc ∂² f / ∂y∂x
>
>
>
> ====
>
>
>
> Ở đây ôn lại chút về vụ kí hiệu. Trong 1801 đã học, đạo hàm cấp 1 của
> f(x) đối với x là (d/dx) f, kí hiệu như vậy biểu thị ý nghĩa là (d/dx) là một
> linear operator apply lên function f, để cho ra một function khác (f').
>
>
>
> Thế thì nếu lại apply operator này lần nữa lên kết quả đó, thì ta sẽ có
> second derivative: (d/dx) (d/dx) f. Và từ đó người ta có thể ghi là:
>
>
>
> (d/dx)² f, hoặc d²/(dx)² f và trở thành **(d² / dx²) f, hay d² f/ dx²
>
>
>
> (theo link xanh để xem lại)**

<br>

<a id="node-wuqksem"></a>

###### Second derivative test — definition: evaluating A, B, and C
<sub>Quy tắc đạo hàm cấp hai — định nghĩa: tính giá trị A, B và C</sub>

<p align="center"><kbd><img src="assets/t7n96e75s6.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì tiếp theo đại khái là **second derivative test** (để xác định
> critical point là saddle point / minimum / maximum) sẽ như sau:
>
>
>
> Ta sẽ **tính second derivative f_xx, f_xy, f_yy tại critical point (x0,y0)**
> (đương nhiên sẽ là các **number**, vì ta **evaluate các function
> second derivative tại x0, y0**
>
>
>
> Gọi giá trị của các second derivative **f_xx**, **f_xy**, **f_yy** tại critical point
> lần lượt là **A, B, C.**

<br>

<a id="node-tfnkqof"></a>

###### Second derivative test — statement: classification by AC - B² and A
<sub>Quy tắc đạo hàm cấp hai — phát biểu: phân loại theo AC - B² và A</sub>

<p align="center"><kbd><img src="assets/e56wzixtlr.png" width="80%"></kbd></p>

> [!NOTE]
> Thì khi đó, ta sẽ **check AC-B²**. Để có các trường hợp: 
>
>
>
> 1) **AC-B² > 0**: thì nếu **A dương** ta có tại critical point là **local
> minimum**. Nếu **A âm** thì tại critical point là **local maximum**.
>
>
>
> 2)**AC-B² < 0**. Ta có **saddle point**
>
>
>
> 3) **AC-B² = 0** thì **không thể kết luận**
>
> SECOND DERIVATIVE TEST: 
>
>
>
> A = f_xx(x0,y0), B = f_xy(x0,y0), C = f_yy(x0,y0)
>
>
>
> A > 0 & AC-B² ⇒ MINIMUM
>
>
>
> A < 0 & AC-B² ⇒ MAXIMUM
>
>
>
> AC-B² < 0 ⇒ SADDLE POINT
>
>
>
> AC-B² = 0: KHÔNG BIẾT

<br>

<a id="node-krw8vwa"></a>

###### Second derivative test — verification on quadratic forms
<sub>Quy tắc đạo hàm cấp hai — kiểm chứng trên dạng toàn phương</sub>

<p align="center"><kbd><img src="assets/dejtdtvlc0q.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs đề nghị ta kiểm tra lại cái này / cách làm này (second
> derivative test) ở trường hợp đặc biệt mà ta có hàm **w = ax² + bxy
> + cy²** nơi mà lúc nãy, dùng phương thức "**complete the square**"
> ta đã kết luận rằng với các trường hơp sau:
>
>
>
> **4ac - b² < 0** thì ta có **saddle point tại** 
>
>
>
> **4ac - b² > 0** thì tùy **a âm** thì ta có **maximum** hay a **dương** thì ta có 
> **minimum**
>
>
>
> **4ac - b² = 0** thì ta có trường hợp **degenerate** **critical point**
>
>
>
> Vậy thì áp dụng **second derivative test**:
>
>
>
> Ta **tính A, B, C** lần lượt là f_xx, f_xy, f_yy **và xét AC - B²** ta thấy 
> nó **CHÍNH LÀ 4ac - b².**
>
>
>
> để rồi (theo second derivative test) nói rằng AC - B² dương thì 
> tùy A (=2a) âm hay dương mà ta có minimum / maximum thì nó chính là
> tương ứng với việc ta check 4ac - b² xem nếu nó dương thì tùy
> a âm hay dương thì ta có minimum / maximum.
>
>
>
> Tương tự việc AC - B² < 0 cũng chính là ứng với 4ac - b² < 0, ta có 
> saddle point tại critical point
>
>
>
> Nói chung là kiểm tra **lại second derivative test tổng quát** này **đối với
> hàm w = ax² + bxy + cy²** thì thấy nó **chính là việc kiểm tra bằng các
> trường hợp của b²-4ac hồi nãy**

<br>

<a id="node-td68exb"></a>

###### Second derivative test — justification: taylor series and quadratic approximation
<sub>Quy tắc đạo hàm cấp hai — giải thích: chuỗi Taylor và xấp xỉ bậc hai</sub>

<p align="center"><kbd><img src="assets/xf1t4w2elsq.png" width="80%"></kbd></p>

> [!NOTE]
> Ta sẽ tìm hiểu **tại sao lại như vậy**.
>
>
>
> đại khái là dựa trên công thức **Taylor** expansion của hàm một biến:
>
>
>
> **f(x) = f(a) + f'(a)(x-a) + (1/2!)f''(a)(x-a)² + (1/3!)f'''(a)(x-a)³ + ..**  thì khi
> ta **chỉ giữ đạo hàm cấp 1**, ta có **linear approximation**:
>
>
>
> **f(x) ≈ f(a) + f'(a)(x-a)**
>
>
>
> Với hàm nhị biến f(x,y): Linear approximation sẽ là:
>
>
>
> **f(x,y) ≈ f(x0,y0) + f_x(x0, y0)(x-x0) + f_y(x0, y0)(y-y0)** chuyển f(x0,y0)
> qua ta có:
>
>
>
> **Δf = f(x,y) - f(x0,y0) = f_x(x0, y0)(x-x0) + f_y(x0, y0)(y-y0)** Thế thì lí
> do mà **linear approximation không hữu dụng lắm** vì, tại **critical point**,
> **f_x(x0,y0) = 0** và **f_y(x0,y0) = 0**. Nên thành ra nếu chỉ linear
> approximation thì **Δf = 0** 
>
>
>
> Ta sẽ cần **quadratic approximation**, ta đã biết với hàm đơn biến sẽ là
> giống như linear approximation nhưng có thêm quadratic term, nhưng cũng
> có thể hiểu là dùng Taylor expansion nhưng lấy đến 2nd derivative:
>
>
>
> f(x) = f(a) + f'(a)(x-a) + (1/2!)f''(a)(x-a)²  ..
>
>
>
> Với hàm 2 biến sẽ là:
>
>
>
> f(x,y) ≈ f(x0,y0) + f_x(x0, y0)(x-x0) + f_y(x0, y0)(y-y0) +
>
>
>
> f_xx(x0,y0)(x-x0)² / 2 + f_yy(x0,y0)(y-y0)²/2 + f_xy(x0, y0)(x-x0)(y-y0)
>
>
>
> ====
>
>
>
> Thế thì đại khái là gs nói rằng **khi ta thay function f bằng approximation của
> f**. Thì **critical point là không đổi**. Do đó, **tại critical point** với việc dùng
> **quadratic approximation** ta **coi như hàm quadratic.** 
>
>
>
> Và ý là bài toán trở về quadratic case trong đó các f_xx, f_xy, f_yy đóng vai
> trò của a, b, c

<br>

<a id="node-nrnffsp"></a>

###### Second derivative test — inconclusive case: degenerate critical points
<sub>Quy tắc đạo hàm cấp hai — trường hợp bất định: điểm tới hạn suy biến</sub>

<p align="center"><kbd><img src="assets/utughoccace.png" width="80%"></kbd></p>

> [!NOTE]
> Trong trường hợp AC - B² = 0, tương ứng với case gọi là
> Degenerate critical point, nơi mà ta không xác định được maximum,
> minimum, saddle  point
>
>
>
> Thì khi đó ta c**ần dựa vào higher order derivative** để xác định nhưng
> gs nói thực tế thì ta **rất hiếm gặp một critical point mà AC - B² = 0**

<br>

<a id="node-gswplrt"></a>

###### Example — step 1: finding critical points
<sub>Ví dụ — bước 1: tìm các điểm tới hạn</sub>

<p align="center"><kbd><img src="assets/hqo5r6c27y.png" width="80%"></kbd></p>

> [!NOTE]
> Gs cho một ví dụ tìm maximum / minimum của function f(x,y) này. Thế
> thì đầu tiên ta sẽ **tìm critical poin**t bằng cách **solve equations first
> partial derivative** bằng 0: **f_x = 0, f_y = 0**. Dễ thấy solution là x = y = 1.
>
>
>
> Sau đó ta sẽ **dùng second derivative test để xác định xem nó là
> minimum / maximum / saddle point**

<br>

<a id="node-csl4vnv"></a>

###### Example — step 2: classifying critical point as local minimum
<sub>Ví dụ — bước 2: phân loại điểm tới hạn là cực tiểu địa phương</sub>

<p align="center"><kbd><img src="assets/dfkibn76v9h.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp ta sẽ tính second derivative A = f_xx,  B = f_xy, C = f_yy để tính 
> **AC - B²**. Kết quả cho thấy **= 3 > 0** và **A dương**. Suy ra critical
> point là **local** **minimum**

<br>

<a id="node-0euyww0"></a>

###### Example — step 3: checking boundaries and infinity for global maximum
<sub>Ví dụ — bước 3: kiểm tra biên và vô cùng để tìm cực đại toàn cục</sub>

<p align="center"><kbd><img src="assets/sexgxsessr.png" width="80%"></kbd></p>

> [!NOTE]
> còn để xem **maximum** của f. thì ở đây nó s**ẽ không nằm ở critical
> point** như ta đã thấy nó **chỉ có một critical point nhưng là local
> minimum**
>
>
>
> Thế thì như vậy **maximum** sẽ ở **boundary hoặc limit.**
>
>
>
> Ta sẽ cho thấy **f → infi** khi một trong **hai x, y → inf hoặc khi x và y
> → 0**
>
>
>
> Tóm lại ta **phải check cả critical point và boundary để biết what's
> happen**

<br>

