# Lec 13: Lagrange Multiplier

📊 **Progress:** `33` Notes | `36` Screenshots

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**34 note** — mục này chưa có video. Bấm tên note để nhảy tới.

<details><summary>Bảng 34 note (bấm để mở)</summary>

| # | Ghi chú |
|:-:|:--|
| | **Introduction to constrained optimization** · Mở đầu về tối ưu hóa có ràng buộc |
| 1 | [Introduction — motivation and non-independent variables](#node-x188mgg)<br><sub>Mở đầu — động lực và các biến không độc lập</sub> |
| 2 | [Introduction — limitation of variable substitution](#node-7i23w03)<br><sub>Mở đầu — hạn chế của phương pháp thế biến</sub> |
| 3 | [Introduction — failure of standard critical points under constraints](#node-rf4p6n1)<br><sub>Mở đầu — điểm dừng thông thường không thỏa ràng buộc</sub> |
| | **Geometric condition of Lagrange multipliers** · Điều kiện hình học của nhân tử Lagrange |
| 4 | [Geometric condition — motivation with closest point on hyperbola](#node-d0sckz1)<br><sub>Điều kiện hình học — động lực từ điểm gần nhất trên hypebol</sub> |
| 5 | [Geometric condition — simplifying distance function to squared distance](#node-kfg1du8)<br><sub>Điều kiện hình học — đơn giản hóa hàm khoảng cách thành bình phương</sub> |
| 6 | [Geometric condition — tangency between level curves of f and g](#node-ct7ky2l)<br><sub>Điều kiện hình học — sự tiếp xúc giữa đường đồng mức của f và g</sub> |
| 7 | [Geometric condition — extremum criterion as tangency of level curves](#node-qvo1h0d)<br><sub>Điều kiện hình học — tiêu chuẩn cực trị là tiếp xúc đường đồng mức</sub> |
| 8 | [Geometric condition — tangent curves imply parallel normal gradients](#node-h0mt9ko)<br><sub>Điều kiện hình học — tiếp tuyến dẫn đến các gradient pháp tuyến song song</sub> |
| 9 | [Geometric condition — visualizing parallel gradients on level curves](#node-qx1rfh0)<br><sub>Điều kiện hình học — minh họa trực quan gradient song song trên đường mức</sub> |
| 10 | [Geometric condition — geometric alignment of gradients at the minimum](#node-ytsildx)<br><sub>Điều kiện hình học — gradient cùng phương tại điểm cực tiểu</sub> |
| 11 | [Geometric condition — formulation of ∇f = λ∇g with multiplier λ](#node-k8hb1jr)<br><sub>Điều kiện hình học — công thức ∇f = λ∇g với nhân tử λ</sub> |
| | **Example: Distance to hyperbola** · Ví dụ: Khoảng cách tới hypebol |
| 12 | [Distance to hyperbola — converting ∇f = λ∇g into scalar equations](#node-0ktj9wl)<br><sub>Khoảng cách tới hypebol — chuyển ∇f = λ∇g thành hệ phương trình vô hướng</sub> |
| 13 | [Distance to hyperbola — counting equations including the constraint](#node-evuuore)<br><sub>Khoảng cách tới hypebol — đếm số phương trình bao gồm cả ràng buộc</sub> |
| 14 | [Distance to hyperbola — explicit system of equations for the hyperbola](#node-dppablo)<br><sub>Khoảng cách tới hypebol — hệ phương trình cụ thể cho bài toán hypebol</sub> |
| 15 | [Distance to hyperbola — questions on gradient orientation and multiplier sign](#node-wz1m4n0)<br><sub>Khoảng cách tới hypebol — giải đáp về hướng gradient và dấu của nhân tử</sub> |
| 16 | [Distance to hyperbola — general difficulty of solving nonlinear systems](#node-q433w3t)<br><sub>Khoảng cách tới hypebol — khó khăn chung khi giải hệ phi tuyến</sub> |
| 17 | [Distance to hyperbola — matrix formulation of the linear part](#node-0d4gvz6)<br><sub>Khoảng cách tới hypebol — dạng ma trận cho phần phương trình tuyến tính</sub> |
| 18 | [Distance to hyperbola — singularity condition det(M) = 0 for solutions](#node-m09xu4i)<br><sub>Khoảng cách tới hypebol — điều kiện ma trận suy biến det(M) = 0 để có nghiệm</sub> |
| 19 | [Distance to hyperbola — computing determinant to find λ = ±2](#node-44py3ro)<br><sub>Khoảng cách tới hypebol — tính định thức để tìm λ = ±2</sub> |
| 20 | [Distance to hyperbola — solving for candidate points (±√3, ±√3)](#node-pm2nglp)<br><sub>Khoảng cách tới hypebol — tìm các điểm khả dĩ (±√3, ±√3)</sub> |
| 21 | [Distance to hyperbola — geometric confirmation of candidate points](#node-gcyxb7a)<br><sub>Khoảng cách tới hypebol — kiểm tra hình học các điểm tìm được</sub> |
| 22 | [Distance to hyperbola — role of λ as the scaling multiplier](#node-h50gftn)<br><sub>Khoảng cách tới hypebol — vai trò của λ như hệ số tỷ lệ</sub> |
| | **Justification via directional derivatives** · Biện minh bằng đạo hàm theo hướng |
| 23 | [Justification — vanishing derivative of f along the constraint curve](#node-06y5vzs)<br><sub>Biện minh — đạo hàm của f triệt tiêu dọc theo đường ràng buộc</sub> |
| 24 | [Justification — dot product ∇f · û = 0 implies ∇f ⊥ tangent plane](#node-utsfctn)<br><sub>Biện minh — tích vô hướng ∇f · û = 0 nghĩa là ∇f vuông góc tiếp diện</sub> |
| 25 | [Justification — concluding ∇f is parallel to ∇g](#node-i73th7j)<br><sub>Biện minh — kết luận ∇f song song với ∇g</sub> |
| | **Classifying extrema and limitations** · Phân loại cực trị và hạn chế |
| 26 | [Classifying extrema — inability of multipliers to distinguish min from max](#node-xnajpsm)<br><sub>Phân loại cực trị — nhân tử không tự phân biệt được cực đại hay cực tiểu</sub> |
| 27 | [Classifying extrema — comparing function values and checking asymptotic behavior](#node-z45c9jr)<br><sub>Phân loại cực trị — so sánh giá trị hàm và xét hành vi ở vô cực</sub> |
| 28 | [Classifying extrema — strategy when the existence of an extremum is guaranteed](#node-82op4qe)<br><sub>Phân loại cực trị — chiến lược khi biết chắc chắn cực trị tồn tại</sub> |
| | **Example: Minimizing pyramid surface area** · Ví dụ: Cực tiểu hóa diện tích kim tự tháp |
| 29 | [Pyramid surface area — problem statement with fixed base and volume](#node-480la56)<br><sub>Diện tích kim tự tháp — phát biểu bài toán với đáy và thể tích cố định</sub> |
| 30 | [Pyramid surface area — fixed height and drawbacks of cross product formulation](#node-zn1fzyw)<br><sub>Diện tích kim tự tháp — chiều cao cố định và bất lợi khi dùng tích có hướng</sub> |
| 31 | [Pyramid surface area — expressing face areas using base-plane distances](#node-hxbl3i0)<br><sub>Diện tích kim tự tháp — biểu diễn diện tích mặt bên qua khoảng cách mặt đáy</sub> |
| 32 | [Pyramid surface area — formulating objective function and area constraint](#node-s9pc6c3)<br><sub>Diện tích kim tự tháp — thiết lập hàm mục tiêu và ràng buộc diện tích</sub> |
| 33 | [Pyramid surface area — setting up Lagrange multiplier equations](#node-loexta6)<br><sub>Diện tích kim tự tháp — thiết lập hệ phương trình nhân tử Lagrange</sub> |
| 34 | [Pyramid surface area — solution identifying apex projection as incenter](#node-nmf5yko)<br><sub>Diện tích kim tự tháp — nghiệm chỉ ra hình chiếu đỉnh là tâm nội tiếp</sub> |

</details>

---

<a id="node-1tuchzg"></a>

<br>

<a id="node-x188mgg"></a>

## Introduction — motivation and non-independent variables
<sub>Mở đầu — động lực và các biến không độc lập</sub>

<p align="center"><kbd><img src="assets/n1g8sffat38.png" width="80%"></kbd></p>

> [!NOTE]
> Bài trước ta đã biết về gradient và directional derivative. Nay ta sẽ
> quay lại min max của function đa biến nhưng trong bối cảnh các
> biến KHÔNG ĐỘC LẬP
>
>
>
> Và sự không độc lập này thể hiện bằng việc có một function g(x,y,z)
> nào đó bằng constant
>
>
>
> Và bài toán trở thành ta sẽ có một function f(x,y,z) với các variable
> x,y,z có một quan hệ ràng buộc với nhau nào đó (thể hiện bởi g)
> và ta cần tìm maximum / minimum của f với x,y,z bị ràng buộc bởi
> quan hệ này. 
>
>
>
> THẾ THÌ ĐÂY CHÍNH LÀ CÂU CHUYỆN CỦA MACHINE LEARNING
> KHI TA CẦN TỐI ƯU LOSS FUNCTION VỚI RÀNG BUỘC NÀO ĐÓ
> CỦA CÁC PARAMETERS (NHƯ REGULARIZATION). Đây là lí do
> kiến thức này là rất quan trọng

<br>

<a id="node-7i23w03"></a>

### Introduction — limitation of variable substitution
<sub>Mở đầu — hạn chế của phương pháp thế biến</sub>

<p align="center"><kbd><img src="assets/g7ml63gvrss.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs cho biết một cách làm ta có thể làm đó là ta giải
> equation g(x,y,z) = c để ra một variable nào đó ví dụ x, và từ đó
> thể vào lại f để ta tìm min/max như thông thường
>
>
>
> Tuy nhiên vấn đề không phải lúc nào relation / condition g(x,y,z) 
> cũng đơn giản. Nên không thể làm vậy được. Ta phải có các khác
>
>
>
> Gs lấy ví dụ như trong vật lý nhiệt động lực học, ta có quan hệ
> giữa nhiệt độ, áp suất, theo một phương trình g nào đó. Và ta muốn
> tối ưu một hàm f của các nhiệt độ, áp suất với điều kiện ràng
> buộc giữa các variable theo phương trình g

<br>

<a id="node-rf4p6n1"></a>

#### Introduction — failure of standard critical points under constraints
<sub>Mở đầu — điểm dừng thông thường không thỏa ràng buộc</sub>

<p align="center"><kbd><img src="assets/3tjmo72uxg9.png" width="80%"></kbd></p>

> [!NOTE]
> tiếp gs cho rằng với bài toán này ta sẽ không tìm critical point (là
> điểm mà các 1st partial derivative = 0) bởi vì THÔNG THƯỜNG
> CÁC CRITICAL POINT KHÔNG THỎA CONSTRAIN G

<br>

<a id="node-d0sckz1"></a>

##### Geometric condition — motivation with closest point on hyperbola
<sub>Điều kiện hình học — động lực từ điểm gần nhất trên hypebol</sub>

<p align="center"><kbd><img src="assets/5sbyyo021dt.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ, ta muốn tìm điểm nằm trên hyperbola xy=3 mà gần với origin O nhất.
> Thì cũng có nghĩa là ta muốn tìm x,y sao cho function f(x,y) = sqrt(x² +y²)
> nhỏ nhất với constraint: xy = 3

<br>

<a id="node-kfg1du8"></a>

###### Geometric condition — simplifying distance function to squared distance
<sub>Điều kiện hình học — đơn giản hóa hàm khoảng cách thành bình phương</sub>

<p align="center"><kbd><img src="assets/dojzx7mrxxw.png" width="80%"></kbd></p>

> [!NOTE]
> tuy nhiên ta có thể tìm x,y sao cho bình phương khoảng cách của
> điểm đến O nhỏ nhất cũng được. Nên ta thay f(x,y) = x² + y² và
> constrain là xy = 3 như đã nói, thì tức là g(x,y) = x.y

<br>

<a id="node-ct7ky2l"></a>

###### Geometric condition — tangency between level curves of f and g
<sub>Điều kiện hình học — sự tiếp xúc giữa đường đồng mức của f và g</sub>

<p align="center"><kbd><img src="assets/wm1iem8j4z.png" width="80%"></kbd></p>

> [!NOTE]
> Hình ảnh đại khái là contour plot (các đường tròn) là của hàm f - như
> đã biết, contour plot thể hiện các đường cùng giá trị của hàm f tức các
> khoảng cách khác nhau từ điểm đến O.
>
>
>
> Và hyperbola xy=3 là đường màu vàng, cũng có thể coi là level curve
> tại g = 3 của hàm g(x,y) = xy
>
>
>
> Vậy thì để có điểm trên hyperbola mà f nhỏ nhất thì chính là "tiếp điểm"
> của đường tròn màu vàng - tức là một level curve của f và hyperbola.
> Ta sẽ cần tìm đường tròn này
>
>
>
> Chú ý rằng, nói rằng ta cần tìm điểm mà **level curve của f tiếp xúc với
> hyperbola (cũng coi như là level curve của g)** thì chưa chắc / không
> có nghĩa là điểm đó nằm trên cả hyperbola và graph hàm f, hay nói
> cách khác, đây là NƠI TIẾP XÚC **GIỮA ĐƯỜNG ĐỒNG MỨC LEVEL
> CURVE CỦA HAI HÀM**, CHỨ KHÔNG CÓ NGHĨA LÀ HAI HÀM TIẾP
> XÚC. Vì trên contour plot, thì việc level curve tiếp tuyến với hyperbola
> không có nghĩa là hyperbola tiếp xúc với hàm w.
>
>
>
> (tí nữa ta sẽ nói thêm)

<br>

<a id="node-qvo1h0d"></a>

###### Geometric condition — extremum criterion as tangency of level curves
<sub>Điều kiện hình học — tiêu chuẩn cực trị là tiếp xúc đường đồng mức</sub>

<p align="center"><kbd><img src="assets/ia02c04g7b.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy, ta quan sát rằng, như vừa nói, tại điểm minimum (tức là nơi
> mà f(x,y) nhỏ nhất với x,y thỏa g(x,y) = 3)) thì **level curve của f sẽ tiếp
> tuyến với hyperbola g = 3**
>
>
>
> Và với việc điểm nằm trên hyperbola g(x,y) = 3 thì cũng có thể hiểu /
> nhìn nhận là nó nằm trên level curve của g(x,y) với g(x,y) = constant
> = 3
>
>
>
> Nên bài toán cũng có thể được nhìn nhận là ta cần tìm điểm (x,y)
> sao cho L**EVEL CURVE CỦA F TIẾP TUYẾN VỚI LEVEL CURVE
> CỦA G**

<br>

<a id="node-h0mt9ko"></a>

###### Geometric condition — tangent curves imply parallel normal gradients
<sub>Điều kiện hình học — tiếp tuyến dẫn đến các gradient pháp tuyến song song</sub>

<p align="center"><kbd><img src="assets/f4y22tjs3f.png" width="80%"></kbd></p>

> [!NOTE]
> Vậy, như mới nói, ta sẽ cần tìm x,y sao cho level curve của f và của g
> tiếp xúc nhau
>
>
>
> Thế thì ta có thể dễ hiểu rằng, điều này đồng nghĩa với việc, normal
> vector của chúng (tức là của hai level curve) song song nhau (có thể
> hiểu là trùng phương nhau, ko nhất thiết trùng hướng, nhưng sẽ trùng
> phương)
>
>
>
> Như đã biết theorem ở bài trước (theo link) rằng gradient vector sẽ
> vuông góc với level curve, tức là gradient vector cũng có phương của
> normal vector. Nên ta lập luận rằng ta cần tìm (x,y) sao cho gradient
> vector của f và g song song (trùng phương nhau)
>
>
>
> và ta cũng phải hiểu là hai vector **không trùng gốc** nhé - vì ĐIỂM
> TRÊN HYPERBOLA GẦN NHẤT VỚI O (CÓ F(X,Y) NHỎ NHẤT VỚI
> CONSTRAINT XY = 3 **KHÔNG PHẢI LÀ ĐIỂM TIẾP XÚC GIỮA G VÀ
> F**, TỨC LÀ KHÔNG PHẢI TẠI ĐÓ F(X,Y) = G(X,Y) MÀ CHỐC NỮA TA
> SẼ THẤY NÓ THỎA:
>
>
>
> **∇F = CONSTANT*∇G**

**🔗 See also:** [Gradient ⊥ level surface — statement](./lec_12_gradient_directional_derivative_tangent_plane.md#node-ttjrg7j) · [Lagrange multipliers — geometric intuition and condition ∇f = λ∇g](./lec_15_partial_differentials_equations.md#node-7wnt4tc)

<br>

<a id="node-qx1rfh0"></a>

###### Geometric condition — visualizing parallel gradients on level curves
<sub>Điều kiện hình học — minh họa trực quan gradient song song trên đường mức</sub>

<p align="center"><kbd><img src="assets/61n3n2q26fh.png" width="80%"></kbd></p>

<br>

<a id="node-ytsildx"></a>

###### Geometric condition — geometric alignment of gradients at the minimum
<sub>Điều kiện hình học — gradient cùng phương tại điểm cực tiểu</sub>

<p align="center"><kbd><img src="assets/w154odvefor.png" width="80%"></kbd></p>

> [!NOTE]
> Có thể thấy hình ảnh đúng là như vậy, khi ở điểm trên hyperbola mà 
> gần nhất với O thì hai vector (gradient vector) của g và f cùng phương

<br>

<a id="node-k8hb1jr"></a>

###### Geometric condition — formulation of ∇f = λ∇g with multiplier λ
<sub>Điều kiện hình học — công thức ∇f = λ∇g với nhân tử λ</sub>

<p align="center"><kbd><img src="assets/9rxjaveoose.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì điều kiện này (hai gradient vector song song . cùng phương) được thể hiện bằng việc **∇f = λ \* ∇g**. Tức là vector này = proportion của vector kia
>
>
>
> đây chính là phương pháp **LAGRANGE MULTIPLIERS**

<br>

<a id="node-0ktj9wl"></a>

###### Distance to hyperbola — converting ∇f = λ∇g into scalar equations
<sub>Khoảng cách tới hypebol — chuyển ∇f = λ∇g thành hệ phương trình vô hướng</sub>

<p align="center"><kbd><img src="assets/zt7d1uvpo3m.png" width="80%"></kbd></p>

> [!NOTE]
> Như vậy bài toán từ việc tìm min/max của hàm f(x,y) với constraint g(x,y)
> = c trở thành bài toán là tìm x,y, λ sao cho:
>
>
>
> **∇f = λ ∇g** tương đương
>
>
>
> system equation (vì ∇f là vector các partial derivative [f_x, g_x]
> tương tự ∇g là vector các partial derivative [g_x, g_y]
>
>
>
> f_x = λg_x
>
>
>
> f_y = λg_y

<br>

<a id="node-evuuore"></a>

###### Distance to hyperbola — counting equations including the constraint
<sub>Khoảng cách tới hypebol — đếm số phương trình bao gồm cả ràng buộc</sub>

<p align="center"><kbd><img src="assets/hpyyri7vgqr.png" width="80%"></kbd></p>

> [!NOTE]
> ta có 3 unknowns thì có vẻ như ta chỉ có 2 equations nhưng
> thật ra ta có equation thứ 3 là g = C (=3)

<br>

<a id="node-dppablo"></a>

###### Distance to hyperbola — explicit system of equations for the hyperbola
<sub>Khoảng cách tới hypebol — hệ phương trình cụ thể cho bài toán hypebol</sub>

<p align="center"><kbd><img src="assets/dhp81i06k9u.png" width="80%"></kbd></p>

> [!NOTE]
> và 3 equations đó là như vầy: 
>
>
>
> f_x = λg_x chính là 2x = λy
>
>
>
> f_y = λg_y chính là  2y = λx
>
>
>
> và xy = 3

<br>

<a id="node-wz1m4n0"></a>

###### Distance to hyperbola — questions on gradient orientation and multiplier sign
<sub>Khoảng cách tới hypebol — giải đáp về hướng gradient và dấu của nhân tử</sub>

<p align="center"><kbd><img src="assets/2ei5pmxm5wc.png" width="80%"></kbd></p>

> [!NOTE]
> Một số câu hỏi:
>
>
>
> 1. Sao ta biết hướng nào (ý là hỏi gradient vector)? Gs cho rằng ta đã biết trong bài trước, gradient vector VUÔNG GÓC VỚI LEVEL CURVE CÒN HƯỚNG THÌ SẼ HƯỚNG VỀ NƠI FUNCTION CÓ GÍA TRỊ CAO
>
>
>
> Nên ở đây ta sẽ tùy vào λ âm hay dương (tức là ta cho phép λ âm hoặc dương
>
>
>
> 2. Gs nói thêm là (như lúc nãy ta đã note) rằng điểm minimize f(x, y) với constraint không phải là điểm mà f(x,y) = g(x,y). Mà chỉ là điểm mà gradient ∇f = λ\*∇g
>
>
>
> 3. Và bài toán này là để minh họa cho bài toán general hơn là, với hàm f(x,y) (trong machine learning, là loss function là function của các parameters) và ta sẽ muốn tìm parameters để minimize function f với constraint nào đó liên quan đến function g. Và để làm vậy ta đã chuyển bài toán từ tìm điểm gần nhất trên Hyperbola với gốc O thành bài toán tìm x,y sao cho gradient vector của f và g paralell nhau
>
>
>
> 4. Đúng là trong bài toán này, từ constraint xy = 3, ta có thể solve cho ra y theo x, và từ đó lắp y vào f và chuyển thành bài toán tìm min của hàm f thông thường. Nhưng trong bối cảnh chung hơn là không phải lúc nào ta cũng solve được

<br>

<a id="node-q433w3t"></a>

###### Distance to hyperbola — general difficulty of solving nonlinear systems
<sub>Khoảng cách tới hypebol — khó khăn chung khi giải hệ phi tuyến</sub>

<p align="center"><kbd><img src="assets/8y8yiulc2xd.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì theo gs, đối diện với bài toán này, ta không có cách tổng quát
> để giải. Có khi vấn đề rất dễ mà có khi cũng rất khó

**🔗 See also:** [Lagrange multipliers — geometric intuition and condition ∇f = λ∇g](./lec_15_partial_differentials_equations.md#node-7wnt4tc)

<br>

<a id="node-0d4gvz6"></a>

###### Distance to hyperbola — matrix formulation of the linear part
<sub>Khoảng cách tới hypebol — dạng ma trận cho phần phương trình tuyến tính</sub>

<p align="center"><kbd><img src="assets/9q1km4d0dw.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, ta viết lại hệ phương trình như vầy, và hai phương trình
> đầu, có thể thể hiện dưới dạng matrix Ax = 0 với matrix A là [2
> -λ; λ - 2]
>
>
>
> Gs cho rằng [0, 0] (trivial solution) không phải là solution vì nó
> không thỏa xy = 3
>
>
>
> Gs: Khi nào hệ có nghiệm?
>
>
>
> Thử dùng kiến thức 1806 để trả lời: Theo 1806, đương nhiên ta cần
> A singular, tức non-invertible, để khi đó, sẽ có ít nhất một vector 
> khác 0 trong R2 bị suy biến thành 0 trong nullspace. Khi đó Ax = 0
> sẽ có solution, và để A singular thì rank A phải < 2.
>
>
>
> Tuy nhiên solution này phải thỏa xy = 3 nữa. Thử xem tiếp xem sao

<br>

<a id="node-m09xu4i"></a>

###### Distance to hyperbola — singularity condition det(M) = 0 for solutions
<sub>Khoảng cách tới hypebol — điều kiện ma trận suy biến det(M) = 0 để có nghiệm</sub>

<p align="center"><kbd><img src="assets/tk6gjry1ame.png" width="80%"></kbd></p>

> [!NOTE]
> Đúng như vậy, để Mx = 0 có solution (gs gọi matrix là M) thì nó phải
> có det = 0 (ở 1806, det = 0 chính là ám chỉ matrix singular)

<br>

<a id="node-44py3ro"></a>

###### Distance to hyperbola — computing determinant to find λ = ±2
<sub>Khoảng cách tới hypebol — tính định thức để tìm λ = ±2</sub>

<p align="center"><kbd><img src="assets/v2rxuli6k3d.png" width="80%"></kbd></p>

> [!NOTE]
> thế thì det của 2x2 matrix là ac - bd dễ tính bằng -4 +
> λ² , để det = 0 thì λ phải bằng 2 hoặc -2

<br>

<a id="node-pm2nglp"></a>

###### Distance to hyperbola — solving for candidate points (±√3, ±√3)
<sub>Khoảng cách tới hypebol — tìm các điểm khả dĩ (±√3, ±√3)</sub>

<p align="center"><kbd><img src="assets/nsy8070rczd.png" width="80%"></kbd></p>

> [!NOTE]
> với λ = 2, ta có 2 solution là (sqrt3, sqrt3) và (-sqrt3, -sqrt3)
> còn λ = -2 thì không có solution nào.

<br>

<a id="node-gcyxb7a"></a>

###### Distance to hyperbola — geometric confirmation of candidate points
<sub>Khoảng cách tới hypebol — kiểm tra hình học các điểm tìm được</sub>

<p align="center"><kbd><img src="assets/oxwiw1p75jd.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/g3jh9358wor.png" width="80%"></kbd></p>

> [!NOTE]
> hình ảnh cho thấy điều đó, 1 solution là (sqrt3, sqrt3) 
>
>
>
> và solution thứ 2 là (-sqrt3, -sqrt3) và đều ứng với
> λ = 2: ∇f = 2*∇g

<br>

<a id="node-h50gftn"></a>

###### Distance to hyperbola — role of λ as the scaling multiplier
<sub>Khoảng cách tới hypebol — vai trò của λ như hệ số tỷ lệ</sub>

<p align="center"><kbd><img src="assets/2eahldvfe6a.png" width="80%"></kbd></p>

> [!NOTE]
> Và gs cho biết λ ở đây chính là Lagrange multiplier, vì
> nó giúp " multiply" ∇g để ra ∇f

<br>

<a id="node-06y5vzs"></a>

###### Justification — vanishing derivative of f along the constraint curve
<sub>Biện minh — đạo hàm của f triệt tiêu dọc theo đường ràng buộc</sub>

<p align="center"><kbd><img src="assets/pqmj91fmf7.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/4og8q4dm5o4.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý là, tại constrained min/max (là hai điểm (sqrt3, sqrt3) và (-sqrt3, -sqrt3)) thì **khi ta di chuyển theo hướng của level curve g = c tức là đi theo hướng của hyperbola thì đạo hàm của f phải không thay đổi**.
>
>
>
> Thế thì, rõ ràng là tại hai điểm này, thì khi đi theo phương của level curve g = c, thì nó **chính là** **phương tiếp tuyến với level curve của f**. Bởi lẽ ta đã lập luận rằng, **điểm constraints min/max chính là điểm mà trên contour plot level curve của f và level curve của g tiếp tuyến** / tangent nhau.
>
>
>
> Thì khi đó, đi theo phương của level curve của g thì chính là đi theo phương tiếp tuyến của level curve của f (và cũng là đi theo phương mà men theo level curve của f, nên độ dốc theo phương đó của f là bằng 0
>
>
>
> Nhưng **nếu đi hướng khác, thì hàm f sẽ tăng hay giảm**, **chỉ có đi theo hướng tangent, tức men theo level curve thì f mới không thay đổi thôi**
>
>
>
> Nên nó khác với unconstrained max/min. ở đó partial derivative bằng 0. Thì đi hướng nào hàm cũng không tăng (vì độ dốc tại đó theo hướng nào cũng bằng 0, và dĩ nhiên khi nói "đi" ở đây là đi một đoạn vô cùng nhỏ, và độ dốc của hàm đương nhiên là 1st derivative, còn đương nhiên second derivative sẽ khác 0, thể hiện độ dốc của độ dốc, tức mức tăng của độ dốc đang thay đổi, hay nói cách khác, tuy hàm f không thay đổi nhưng độ dốc của nó đang thay đổi (đang tăng lên để ngày càng dốc hơn đối với min hoặc độ dốc đang giảm để ngày càng dốc xuống đối với max)

<br>

<a id="node-utsfctn"></a>

###### Justification — dot product ∇f · û = 0 implies ∇f ⊥ tangent plane
<sub>Biện minh — tích vô hướng ∇f · û = 0 nghĩa là ∇f vuông góc tiếp diện</sub>

<p align="center"><kbd><img src="assets/k6y2wmipmug.png" width="80%"></kbd></p>

> [!NOTE]
> Thể hiện / nói theo cách khác - nói theo directional derivative thì điều
> vừa rồi tương đương nói như sau:
>
>
>
> Đó là tại constraint min/max thì, với vector u^ theo hướng tiếp tuyến
> với g thì ta sẽ sẽ có:
>
>
>
> df/ds|u^ = 0 (dịch ra là directional derivative theo hướng vector u^
> bằng 0)
>
>
>
> Và bài trước ta đã biết df/ds|u^ = ∇f . u^
>
>
>
> Như vậy, với u^ là bất kì hướng nào tangent với level curve g thì grad
> f đều có ∇f . u^ = 0, tức ∇f vuông góc với mọi vector u^
> tangent với level curve g = c Do đó nó vuông góc với tangent plane
> (chứa mọi vector u^ như trên) của level curve/set g = c 
>
>
>
> (trong ví dụ 3D thì gọi là level set)
>
>
>
> Vậy suy ra **∇f vuông góc với level curve g = c**

<br>

<a id="node-i73th7j"></a>

###### Justification — concluding ∇f is parallel to ∇g
<sub>Biện minh — kết luận ∇f song song với ∇g</sub>

<p align="center"><kbd><img src="assets/7mtqrxipihi.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì bài trước ta biết theorem rằng ∇g cũng vuông góc
> với level set g = c. Vậy từ đây suy ra ∇f song song ∇g
> và điều này biện minh cho việc ta dùng sự thật rằng / điều kiện
> ∇f và ∇g proportional nhau: ∇f = λ∇g để
> tìm constrained min/max
>
>
>
> Do đó phương pháp này valid

<br>

<a id="node-xnajpsm"></a>

###### Classifying extrema — inability of multipliers to distinguish min from max
<sub>Phân loại cực trị — nhân tử không tự phân biệt được cực đại hay cực tiểu</sub>

<p align="center"><kbd><img src="assets/jut01jo181f.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì gs cảnh báo rằng, và ta cũng hiểu được điều này, đó là
> phương pháp vừa rồi (chính là Lagrange multiplier) không cho biết
> điểm ta tìm được là maximum hay minimum.
>
>
>
> Và ta cũng không thể dùng second derivative để test xem nó là
> maximum hay minium luôn.

<br>

<a id="node-z45c9jr"></a>

###### Classifying extrema — comparing function values and checking asymptotic behavior
<sub>Phân loại cực trị — so sánh giá trị hàm và xét hành vi ở vô cực</sub>

<p align="center"><kbd><img src="assets/jv9vg2z7wgm.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì đại khái là thường ta sẽ phải tìm các điểm và tính giá trị của
> f và xem cái nào lớn nhất và nhỏ nhất để xác định minimum và
> maximum.
>
>
>
> Ví dụ ở đây, maximum sẽ là infi, vì điểm ở trên hyperbola mà có
> khoảng cách xa nhất tới gốc 0 sẽ ở vô cùng vì hyperbola kéo dài
> đến vô cùng
>
>
>
> Nhưng minimum ở đây là hai điểm mà ta tìm được bởi Lagrange
> equaquation

<br>

<a id="node-82op4qe"></a>

###### Classifying extrema — strategy when the existence of an extremum is guaranteed
<sub>Phân loại cực trị — chiến lược khi biết chắc chắn cực trị tồn tại</sub>

<p align="center"><kbd><img src="assets/4a01r7k6src.png" width="80%"></kbd></p>

> [!NOTE]
> gs nói là, ta thường bối cảnh là ta tin rằng có tồn tại minimum thì
> khi đó minimum thường sẽ là là solution của Lagrange multiplier
> equation, ta sẽ giải ra và xem cái nào có giá trị f nhỏ nhất

<br>

<a id="node-480la56"></a>

###### Pyramid surface area — problem statement with fixed base and volume
<sub>Diện tích kim tự tháp — phát biểu bài toán với đáy và thể tích cố định</sub>

<p align="center"><kbd><img src="assets/pyajutpazy.png" width="80%"></kbd></p>

> [!NOTE]
> Qua một ví dụ là, ta muốn build một kim tự tháp với đáy tam giác
> cho trước và thể tích cho trước sao cho tối thiểu diện tích bề mặt

<br>

<a id="node-zn1fzyw"></a>

###### Pyramid surface area — fixed height and drawbacks of cross product formulation
<sub>Diện tích kim tự tháp — chiều cao cố định và bất lợi khi dùng tích có hướng</sub>

<p align="center"><kbd><img src="assets/zu22kx35yx.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì, ta biết thể tích hình kim tự tháp tam giác, là 1/3 diện tích đáy
> * chiều cao.
>
>
>
> Thế thì với đáy cho trước, và thể tích cho trước thì h cũng fixed.
>
>
>
> Vậy ta vẽ hình khối tam giác vói đáy trong plane xy, thì ta có các điểm
> đáy là P1,P2,P3 như vầy và đỉnh P (x,y,z=h)
>
>
>
> bài toán là tìm x,y sao cho minimize tổng diện tích các mặt
>
>
>
> Thế thì gs nói ta có thể tính tổng diện tích các mặt là các tam giác
> dùng cross product tuy nhiên sẽ dẫn đến bài toán phức tạp và không
> dễ để giải

<br>

<a id="node-hxbl3i0"></a>

###### Pyramid surface area — expressing face areas using base-plane distances
<sub>Diện tích kim tự tháp — biểu diễn diện tích mặt bên qua khoảng cách mặt đáy</sub>

<p align="center"><kbd><img src="assets/6sqq26zkb8d.png" width="80%"></kbd></p>

> [!NOTE]
> Thế thì ta sẽ tính diện tích các mặt bên như sau: Đó là dùng công thức
> 1/2 đáy * cao (với đáy ka2 các cạnh P1P2, P2P3,...ta đặt là a1, a2, a3)
>
>
>
> Còn chiều cao của mỗi mặt, được tính bằng pytagore ví dụ của mặt
> PP1P2 là sqrt(u1² + h²) với u1 là khoảng cách từ Q (là điểm hình
> chiếu của P lên mặt đáy, hay PQ là đường cao của hình kim tự tháp,
> Q có tọa độ là (x,y,0) )

<br>

<a id="node-s9pc6c3"></a>

###### Pyramid surface area — formulating objective function and area constraint
<sub>Diện tích kim tự tháp — thiết lập hàm mục tiêu và ràng buộc diện tích</sub>

<p align="center"><kbd><img src="assets/4qssx0e370h.png" width="80%"></kbd></p>

> [!NOTE]
> Khi đó diện tích mặt bên sẽ là
> (1/2)a1sqrt(u1²+h²) +
> (1/2)a2 × sqrt(u2²+h²) +
> (1/2)a3 × sqrt(u3²+h²)
>
>
>
> Đây là hàm f(u1,u2,u3) mà ta cần minimize
>
>
>
> Và sự thật diện tích đáy = 1/2a1u1 + 1/2a2u2 + 1/2a3u3
> chính là constraint g(u1,u2,u3)  = diện tích đáy đã được fixed

<br>

<a id="node-loexta6"></a>

###### Pyramid surface area — setting up Lagrange multiplier equations
<sub>Diện tích kim tự tháp — thiết lập hệ phương trình nhân tử Lagrange</sub>

<p align="center"><kbd><img src="assets/a3u6g5951ml.png" width="80%"></kbd></p>

> [!NOTE]
> Và ta dựa vào Lagrange multiplier để có equation: ∇f =
> λ∇g
>
>
>
> Từ đó ta có **hệ các equation partial derivative của f = λpartial
> derivative của g**

<br>

<a id="node-nmf5yko"></a>

###### Pyramid surface area — solution identifying apex projection as incenter
<sub>Diện tích kim tự tháp — nghiệm chỉ ra hình chiếu đỉnh là tâm nội tiếp</sub>

<p align="center"><kbd><img src="assets/u90kry1libn.png" width="80%"></kbd></p>

> [!NOTE]
> Và điều này giúp giải ra u1=u2=u3 ⇒ Q chính là incenter
> (tâm trong) của tam giác đáy

<br>

