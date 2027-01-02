# 4. Generative learning algorithm

📊 **Progress:** `5` Notes | `16` Screenshots | `5` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**6 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Generative Learning Algorithms](#node-clcovgf) |
| 2 | [Gaussian Discriminant Analysis](#node-12o0ti1) |
| 3 | [Gaussian Distribution Density Examples](#node-m9ad84a) |
| 4 | [Gaussian Discriminant Analysis Model](#node-564eoya) |
| 5 | [Gaussian Discriminant Analysis MLE](#node-ut6304c) |
| 6 | [Gaussian Discriminant Analysis Decision Boundary](#node-u8v2dsd) |

---

<a id="node-tlp8f2g"></a>

<br>

<a id="node-clcovgf"></a>

## Generative Learning Algorithms

<p align="center"><kbd><img src="assets/6xnziyp5ck5.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/j8nxw8kgqwf.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/vozfsa8ssc.png" width="80%"></kbd></p>

> [!NOTE]
> Đại ý: mô hình linear regression, logistic regression là nơi mình mô hình hóa phân phối điều kiện p(y|𝐱; 𝛉). Để rồi dựa trên phân phối này (sau khi giải bài toán inference), ta thực hiện bước dự đoán (prediction):
>
>
>
> Ví dụ linear regression. Ta dùng h(x) = E\[Y|𝐱\] với Y \~ p(y|𝐱; 𝛉) = 𝒩(y|𝛉\_MLᵀ𝐱, σ²) để làm giá trị dự đoán cho y khi có input 𝐱.
>
>
>
> Với logistic regression, ta so p(y|𝐱)|y=1 với p(y|𝐱)|y=0 để xem cái nào lớn và từ đó kết luận y (cũng chính là vẽ decision boundary {𝐱: p(y=1|𝐱) = 0.5} và xem 𝐱 rơi vào bên nào để kết luận.
>
>
>
> Với bài toán phân loại voi hay chó, đây chính là ta dựa trên posterior class probability để đưa ra dự đoán.
>
>
>
> ---
>
>
>
> Qua phần này, ta xét một mô hình loại khác: đại ý là, với bài toán phân loại voi hoặc chó, ta sẽ xây dựng mô hình của voi, mô hình của chó, và từ đó xem thử với một feature vector 𝐱, nó sẽ giống chó hơn hay voi hơn, từ đó đưa ra kết luận.
>
>
>
> ---
>
>
>
> (đối với bài toán phân loại) thuật toán mà học cách mô hình p(y|𝐱) hoặc học hàm map từ 𝐱 tới y một cách trực tiếp thì gọi là discriminative.
>
>
>
> còn học cách mô hình p(𝐱|y) và p(y) thì gọi là generative algorithm.
>
>
>
> Và ý cuối muốn nói, theo Bayes rule ta có p(y|𝐱) = p(𝐱|y)p(y)/p(𝐱) thì
>
>
>
> p(y|𝐱) ∝ p(𝐱|y)p(y) do p(𝐱) là giá trị dương ko phụ thuộc y
>
>
>
> và do đó chọn y sao cho maximize p(y|𝐱) thì cũng tương đương chọn y sao cho maximize p(𝐱|y)p(y)
>
>
>
> ý nói, ta có thể mô hình hóa phân phối p(y|𝐱) hoặc làm theo lối generative, mô hình p(𝐱|y)p(y)
>
>
>
> Liên hệ Bishop: Trong sách Bishop, ông nói về generative model trước. Để sau đó, bằng cách giả định class conditional density p(𝐱|𝒞k) là exponential family có chung scale (ví dụ 𝐱|𝒞k \~ 𝒩(μk, 𝚺), thì khi đó, posterior class distribution sẽ có dạng p(𝒞1|𝐱) = σ(𝐰ᵀ𝐱 + w0).

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác, nắm bắt trọn vẹn bản chất phân biệt giữa Discriminative và Generative models cùng trực giác đằng sau quy tắc Bayes. Việc liên hệ thêm với sách của Bishop về dạng hàm sigmoid khi các phân phối thuộc exponential family có chung tham số là điểm cộng rất tốt.
>
> **✓ Strengths**
> - Nắm rất vững sự khác biệt cốt lõi: Discriminative học trực tiếp p(y|x) hoặc ranh giới phân lớp, trong khi Generative mô hình hóa phân phối của từng lớp p(x|y) cùng tiên nghiệm p(y).
> - Giải thích chính xác vì sao mẫu số p(x) không cần phải tính khi thực hiện dự đoán argmax theo y.
> - Liên kết kiến thức mở rộng xuất sắc sang giáo trình của Bishop về mối liên hệ giữa mô hình Generative (Gaussian chung ma trận hiệp phương sai) và dạng hàm logistic sigmoid.
>
> **💡 Deeper notes**
> - Dù khi tìm nhãn (argmax_y) ta có thể bỏ qua mẫu số p(x), nhưng nếu cần xác suất hậu nghiệm thực sự p(y|x) (ví dụ để đánh giá độ tin cậy/confidence của dự đoán), việc chuẩn hóa bằng p(x) = sum_y p(x|y)p(y) vẫn là bắt buộc.

<br>

<a id="node-12o0ti1"></a>

### Gaussian Discriminant Analysis

<p align="center"><kbd><img src="assets/nu00tg43jwt.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/9qeygryi65r.png" width="80%"></kbd></p>

> [!NOTE]
> Phần chứng minh Cov(𝐗) = 𝚺, E\[𝐗\] = 𝛍 xem trong note Bishop

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú hợp lý khi liên kết việc chứng minh kỳ vọng và hiệp phương sai của phân phối chuẩn nhiều chiều sang tài liệu của Bishop.
>
> **✓ Strengths**
> - Nhận biết được các kết quả kỳ vọng và hiệp phương sai cần có bước chứng minh chi tiết và chủ động tham khảo từ giáo trình nền tảng (Bishop).
>
> **💡 Deeper notes**
> - Trong Bishop (PRML chương 2), việc chứng minh $\mathbb{E}[X] = \mu$ được thực hiện dễ dàng qua phép đổi biến $y = x - \mu$ dựa trên tính chất hàm lẻ đối xứng, còn $\text{Cov}(X) = \Sigma$ thường được giải bằng cách chéo hóa ma trận hiệp phương sai thông qua phép phân tích kỳ dị/trực giao của $\Sigma$.

**🔗 See also:** [Gaussian moments — first moment: expectation E[x] = μ *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/230_gaussian_distribution.md#node-tx5105q)

<br>

<a id="node-m9ad84a"></a>

#### Gaussian Distribution Density Examples

<p align="center"><kbd><img src="assets/2copx11x8lg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/05fu6m6cntrv.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/rsyeri7nl1e.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/afvh353yua4.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/whrc1oh4x5b.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/7jsd0al4syu.png" width="80%"></kbd></p>

> [!NOTE]
> Thử giải tìm eigenvector-eigenvalues của các 𝚺:
>
>
>
> 𝚺 = \[1 0.5; 0,5 1\]
>
>
>
> Từ định nghĩa ta có nếu 𝐮, λ là eigenvector, eigenvalue của 𝚺 thì 𝚺 𝐮 = λ 𝐮 ⇔ 𝚺 𝐮 - λ 𝐮 = 0 ⇔ (𝚺 - λ 𝐈) 𝐮 = 0.
>
>
>
> Điều này đồng nghĩa 𝐮 là vector khác 𝟎 ∈ nullspace (𝚺 - λ 𝐈), nên matrix này singular ⇒ det (𝚺 - λ 𝐈) = 0. Như vậy việc λ là trị riêng của 𝚺 ⇔ det (𝚺 - λ 𝐈) = 0
>
>
>
> Do đó det (𝚺 - λ 𝐈) = 0 là điều kiện để tìm λ, gọi là polinomial characteristic equation (phương trình đa thức đặc trưng)
>
>
>
> Với
>
>
>
> 𝚺 = \[a, b; c, d\] ta có (𝚺 - λ 𝐈) = \[a - λ, b; c, d - λ\] ⇒ det (𝚺 - λ 𝐈) = (a - λ)(d - λ) - bc
>
>
>
> từ đó ta có phương trình: (a - λ)(d - λ) - bc = 0
>
>
>
> ⇔ ad - λd - aλ + λ² - bc = 0
>
>
>
> ⇔ λ² - λ(a + d) + ad - bc = 0
>
>
>
> ⇔ λ² - λ trace(𝚺) + det(𝚺) = 0
>
>
>
> Với 𝚺 = \[1 0.5; 0,5 1\], ta có phương trình λ² - (1 + 1)λ + (1 × 1 - 0.5 × 0,5) = 0
>
>
>
> ⇔ λ² - 2λ + 0.75 = 0
>
>
>
> Tính f'(λ) (f(λ) là λ² - 2λ + 0.75: f'(λ) = 2λ - 2. f'(λ) = 0 ⇔ λ = 1 và f(1) = 1² - 2 × 1 + 0.75 = -0.25 &lt; 0 nên phương trình f(λ) = 0 có hai nghiệm.
>
>
>
> Complete the square:
>
>
>
> λ² - 2λ + 0.75 = λ² - 2λ + 1² - 1² + 0.75 = (λ - 1)² - 0.25
>
>
>
> ⇒ λ² - 2λ + 0.75 = 0 ⇔ (λ - 1)² - 0.25 = 0 ⇔ (λ - 1)² = 0.25 ⇔ λ - 1 = +/- 0.5
>
>
>
> ⇔ λ = 1.5 hoặc λ = 0.5. Đây là hai trị riêng của 𝚺
>
>
>
> Với λ = 1.5 ⇒ thế vào 𝚺 𝐮 = λ 𝐮 để tìm 𝐮 ta có hệ hai phương trình:
>
>
>
> u1 + 0.5u2 = 1.5u1 & 0.5u1 + u2 = 1.5u2
>
>
>
> ⇔ -0.5u1 + 0.5u2 = 0 & 0.5u1 - 0.5u2 = 0
>
>
>
> hai phương trình này chỉ là một
>
>
>
> (Matrix hệ số của hệ này là \[-0.5, 0.5; 0.5, -0.5\], rank 1, và điều này không có gì ngạc nhiên, vì λ ta tìm được chính là λ khiến matrix này singular, và 𝐮 cũng chính là tìm nullspace vector của 𝚺 - λ𝐈)
>
>
>
> Chọn u1 = 1 ⇒ u2 = 1
>
>
>
> Vậy 𝐮1 (eigenvector ứng với λ1 = 1.5) là vector (1,1)
>
>
>
> Với λ = 0.5 thế vào ta có u1 + 0.5u2 = 0.5u1 & 0.5u1 + u2 = 0.5u2
>
>
>
> ⇔ 0.5u1 + 0.5u2 = 0 & 0.5u1 + 0.5u2 = 0
>
>
>
> chọn u1 = 1 ⇒ u2 = -1
>
>
>
> Vậy 𝐮2 (eigenvector ứng với λ2 = 0.5) là vector (1,-1)
>
>
>
> Chuẩn hóa 𝐮1, 𝐮2 (để có norm = 1) ta có:
>
>
>
> 𝐮1 = (1/√2, 1/√2)
>
>
>
> 𝐮2 = (1/√2,-1/√2)
>
>
>
> Đây cũng là hai hướng của trục các ellipse ở giữa. Và λ1 = 1.5 &gt; λ2 = 0.5 cho thấy ellipse bị kéo giãn theo phương (1, 1) hơn (1,-1)
>
>
>
> ---
>
>
>
> ---
>
>
>
> Làm thử với 𝚺 = \[3, 0.8; 0.8, 1\] ⇒ trace = 4, det = 3 - 0.8² = 3 - 0.64 = 2.36
>
>
>
> Phương trình đa thức đặc trưng: λ² - 4λ + 2.36 = 0 ⇔ λ² - 4λ + 4 - 4 + 2.36 = 0 ⇔ (λ - 2)² = 1.64 ⇔ λ = 2 +/- √1.64
>
>
>
> Thế λ1 = 2 + √1.64 vào giải tìm 𝐮1 ta có hệ:
>
>
>
> 3u1 + 0.8u2 = (2 + √1.64)u1 & 0.8u1 + u2 = (2 + √1.64)u2
>
>
>
> ⇔ (3 - 2 - √1.64) u1 + 0.8u2 = 0 & 0.8u1 + (1 - 2 - √1.64)u2 = 0
>
>
>
> ⇔ (1 - √1.64) u1 + 0.8u2 = 0 & 0.8u1 + (- 1 - √1.64)u2 = 0
>
>
>
> (dĩ nhiên chắc chắn det của matrix hệ số phải bằng 0: (1 - √1.64)(- 1 - √1.64) - 0.8 × 0.8 = 0)
>
>
>
> chọn u1 = 1 ⇒ u2 = -(1 - √1.64)/0.8 ≈ 0.35
>
>
>
> ⇒ 𝐮1 = (1, ≈0.35) là eigenvector thứ nhất, ứng với λ1 = 2 + √1.64 ≈ 3.28
>
>
>
> ---
>
>
>
> Thế λ2 = 2 - √1.64 vào giải tìm 𝐮2 ta có hệ:
>
>
>
> 3u1 + 0.8u2 = (2 - √1.64)u1 & 0.8u1 + u2 = (2 - √1.64)u2
>
>
>
> ⇔ (1+√1.64)u1 + 0.8u2 = 0 & 0.8u1 + (-1 + √1.64)u2 = 0
>
>
>
> Chọn u1 = 1 ⇒ u2 = -(1+√1.64)/0.8 ≈ -2.85
>
>
>
> ⇒ 𝐮2 = (1, -2.85) là eigenvector thứ hai, ứng với λ2 = 2 - √1.64 ≈ 0.72
>
>
>
> Vậy: 𝚺 = \[3, 0.8; 0.8, 1\]
>
>
>
> 𝐮1 = (1, ≈0.35) là eigenvector thứ nhất, ứng với λ1 = 2 + √1.64 ≈ 3.28
>
>
>
> 𝐮2 = (1, ≈-2.85) là eigenvector thứ hai, ứng với λ2 = 2 - √1.64 ≈ 0.72
>
>
>
> Chú ý Trong hình trục e1 là trục tung, e2 là trục hoành. nên
>
>
>
> Chuẩn hóa 𝐮1, 𝐮2 để có norm = 1:
>
>
>
> 𝐮1 ≈ (0,944, 0,330)
>
> 𝐮2 ≈ (0,331, −0,944)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn tự tính toán chi tiết và chính xác toàn bộ trị riêng, vector riêng cho cả 2 ma trận hiệp phương sai, đồng thời phát hiện rất tinh tế việc hoán đổi trục hoành - tung trong tài liệu gốc của CS229.
>
> **✓ Strengths**
> - Thiết lập và giải phương trình đặc trưng qua trace và determinant rất chuẩn xác và mạch lạc.
> - Tìm và chuẩn hóa đúng các vector riêng (eigenvectors), kết nối trực quan chuẩn xác với hình dạng và hướng trục của các đường đồng mức ellipse.
> - Rất nhạy bén khi phát hiện trong hình minh họa của bài giảng, trục tọa độ thứ nhất (x1) là trục tung và trục thứ hai (x2) là trục hoành, giải thích hoàn toàn khớp hướng của vector u1.
>
> **💡 Deeper notes**
> - Cách dùng đạo hàm bậc nhất f'(λ) = 0 và f(λ_cực_tiểu) < 0 để chỉ ra hàm bậc hai có 2 nghiệm thực rất thú vị, dù trong đại số tuyến tính người ta thường dùng biệt thức Δ > 0 hoặc định lý phổ (ma trận đối xứng thực luôn có các trị riêng thực).
> - Từ 'polinomial characteristic equation' có lỗi chính tả nhẹ (polynomial).

<br>

<a id="node-564eoya"></a>

##### Gaussian Discriminant Analysis Model

<p align="center"><kbd><img src="assets/yjatfeda4i.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/n3k911jnts.png" width="80%"></kbd></p>

> [!NOTE]
> Dataset
>
>
>
> (𝐱1, y1), (𝐱2, y2), ....(𝐱n, yn)
>
>
>
> Giả định của Gaussian Discriminant Analysis model:
>
>
>
> (𝐱1, y1), (𝐱2, y2),...là observed values của 𝐗1,Y1, 𝐗2,Y2,....với phân phối:
>
>
>
> 𝐗|Y=0 \~ 𝒩(𝛍0, 𝚺)
>
>
>
> 𝐗|Y=1 \~ 𝒩(𝛍1, 𝚺)
>
>
>
> và Y \~ Bernoulli(φ)
>
>
>
> thì đây 𝐗 chính là \~ GaussianMixture có dạng:
>
>
>
> p(𝐱) = π1 𝒩(𝐱|𝛍1, 𝚺) + π0 𝒩(𝐱|𝛍0, 𝚺) với π1 = P(Y=1) = φ, π0 = 1-φ
>
>
>
> p(𝐱) = P(Y=1)𝒩(𝐱|𝛍1, 𝚺) + P(Y=0) \[𝒩(𝐱|𝛍0, 𝚺)\]
>
>
>
> = φ 𝒩(𝐱|𝛍1, 𝚺) + (1-φ) \[𝒩(𝐱|𝛍0, 𝚺)\]
>
>
>
> ---
>
>
>
> Hoặc là dẫn xuất kiểu khác:
>
>
>
> Y \~ Bernoulli(φ)
>
>
>
> 𝐗|Y=1 \~ 𝒩(𝛍1, 𝚺) ⇒ p(𝐱, Y=1) = p(𝐱|Y=1)P(Y=1) = 𝒩(𝐱|𝛍1,𝚺)φ
>
>
>
> 𝐗|Y=0 \~ 𝒩(𝛍0, 𝚺) ⇒ p(𝐱, Y=0) = p(𝐱|Y=0)P(Y=0) = 𝒩(𝐱|𝛍0,𝚺)(1-φ)
>
>
>
> Tổng quát: p(𝐱, Y=y) = p(𝐱|Y=y)P(Y=y)
>
>
>
> = p(𝐱|Y=y) φ^y\[(1-φ)^(1-y)\]
>
>
>
> = \[𝒩(𝐱|𝛍1, 𝚺)^y\]\[𝒩(𝐱|𝛍0, 𝚺)^(1-y)\] φ^y\[(1-φ)^(1-y)\]
>
>
>
> = \[φ𝒩(𝐱|𝛍1, 𝚺)\]^y × \[(1-φ)𝒩(𝐱|𝛍0, 𝚺)\]^(1-y)
>
>
>
>  Do đó giả định của GDA:
>
>
>
> (𝐱1, y1), (𝐱2, y2),...là observed values của 𝐗1, 𝐗2,...Y1, Y2,....độc lập với phân phối:
>
>
>
> 𝐗i, Yi \~ p(𝐱i, yi) = \[φ 𝒩(𝐱i|𝛍1, 𝚺)\]^yi × \[(1-φ) 𝒩(𝐱i|𝛍0, 𝚺)\]^(1-yi)
>
>
>
> Joint distribution:
>
>
>
> Πi p(𝐱i,yi) = Πi {\[φ 𝒩(𝐱i|𝛍1, 𝚺)\]^yi × \[(1-φ) 𝒩(𝐱i|𝛍0, 𝚺)\]^(1-yi)}
>
>
>
> Likelihood L(φ, 𝛍1, 𝛍0, 𝚺|𝒟) = Πi p(𝐱i, yi)|(𝐱1,..𝐱n, y1,...,yn) = 𝒟
>
>
>
> log L(φ, 𝛍1, 𝛍0, 𝚺|𝒟) = log Πi p(𝐱i, yi)
>
>
>
> = log Πi p(𝐱i|yi; 𝛍0, 𝛍1, 𝚺) p(yi; φ) như trong tài liệu
>
>
>
> = Σi log {\[φ 𝒩(𝐱i|𝛍1, 𝚺)\]^yi × \[(1-φ) 𝒩(𝐱i|𝛍0, 𝚺)\]^(1-yi)}

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện sự hiểu sâu sắc khi nhận diện được phân phối biên duyên của X là một Gaussian Mixture Model (GMM) và biểu diễn phân phối đồng thời qua dạng lũy thừa nhị phân tiện cho việc lấy log-likelihood.
>
> **✓ Strengths**
> - Liên hệ chính xác bản chất xác suất biên duyên của X trong GDA là một mô hình trộn Gauss (Gaussian Mixture Model) 2 thành phần.
> - Sử dụng khéo léo kỹ thuật lũy thừa nhị phân y và 1-y để biểu diễn hàm xác suất đồng thời p(x, y), tạo tiền đề thuận lợi cho bước lấy log đạo hàm tìm MLE.
>
> **💡 Deeper notes**
> - Ký hiệu 'Likelihood L(...|𝒟) = Πi p(𝐱i, yi)|(𝐱1,..𝐱n, y1,...,yn) = 𝒟' hơi lạm dụng dấu gạch đứng '|' (vốn dùng cho điều kiện xác suất), thực chất likelihood chỉ là hàm số của các tham số khi cố định dữ liệu quan sát được D.
> - Giả định các mẫu dữ liệu là i.i.d (độc lập và có cùng phân phối - independent and identically distributed), ghi chú mới chỉ viết ngắn gọn là 'độc lập'.

**🔗 See also:** [Gaussian mixture — definition as a convex combination of Gaussians *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/239_mixtures_of_gaussians.md#node-gm8wqi8)

<br>

<a id="node-ut6304c"></a>

###### Gaussian Discriminant Analysis MLE

<p align="center"><kbd><img src="assets/ddf1g91yx9e.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/8w25xdq5j19.png" width="80%"></kbd></p>

> [!NOTE]
> Đi tìm MLE của 𝛉: Cũng là câu d của PS1:
>
>
>
> log L(𝛉|𝒟) = Σi log {\[φ 𝒩(𝐱i|𝛍1, 𝚺)\]^yi × \[(1-φ) 𝒩(𝐱i|𝛍0, 𝚺)\]^(1-yi)}
>
>
>
> = Σi { log \[φ 𝒩(𝐱i|𝛍1, 𝚺)\]^yi + log \[(1-φ) 𝒩(𝐱i|𝛍0, 𝚺)\]^(1-yi)}
>
>
>
> = Σi {yi log \[φ 𝒩(𝐱i|𝛍1, 𝚺)\] + (1-yi) log \[(1-φ) 𝒩(𝐱i|𝛍0, 𝚺)\]}
>
>
>
> = Σi {yi log φ + yi log 𝒩(𝐱i|𝛍1, 𝚺) + (1-yi) log (1-φ) + (1-yi) log 𝒩(𝐱i|𝛍0, 𝚺)}
>
>
>
> ---
>
>
>
> Tìm MLE của φ, ta chỉ quan tâm term dính tới φ (vì đạo hàm của cái ko dính φ cũng sẽ = 0)
>
>
>
> l(φ) = Σi {yi log φ + (1-yi) log (1-φ)} + constant
>
>
>
> ∂/∂φ l(φ) = ∂/∂φ \[Σi {yi log φ + (1-yi) log (1-φ)} + constant\]
>
>
>
> = ∂/∂φ \[Σi {yi log φ + (1-yi) log (1-φ)}\]
>
>
>
> = Σi ∂/∂φ \[yi log φ + (1-yi) log (1-φ)\]
>
>
>
> = Σi ∂/∂φ \[yi log φ\] + Σi ∂/∂φ \[(1-yi) log (1-φ)\]
>
>
>
> = Σi yi ∂/∂φ \[log φ\] + Σi (1-yi) ∂/∂φ \[log (1-φ)\]
>
>
>
> = Σi (yi/φ) + Σi (1-yi) \[-1/(1-φ)\]
>
>
>
> = (Σi yi)/φ - (Σi-Σi yi)/(1-φ)
>
>
>
> = (Σi yi)/φ - (n-Σi yi)/(1-φ)
>
>
>
> = \[(Σi yi) (1-φ) - φ(n-Σi yi)\] / \[φ(1-φ)\]
>
>
>
> = \[Σi yi - φ Σi yi - nφ + φ Σi yi) / \[φ(1-φ)\]
>
>
>
> = (Σi yi - nφ) / \[φ(1-φ)\]
>
>
>
> Cho đạo hàm bằng 0: Σi yi - nφ = 0 ⇔ φ = Σi yi / n.
>
>
>
> ⇒ φ\_ml = Σi yi / n cũng chính là Σi 𝟏{yi=1} / n
>
>
>
> (vì 𝟏{yi=1} cũng bằng yi thôi vì yi chỉ mang hai giá trị 0 vs 1)
>
>
>
> ---
>
>
>
> MLE của 𝛍1, 𝛍0:
>
>
>
> l(𝛍1) = Σi { yi log 𝒩(𝐱i|𝛍1, 𝚺) } + constant
>
>
>
> = Σi { yi log c exp\[(-1/2)(𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1)\] } + constant
>
>
>
> = Σi { yi log c } + Σi {yi log exp\[(-1/2)(𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1)\] } + constant
>
>
>
> = Σi {yi log exp\[(-1/2)(𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1)\] } + constant (nhập cái ko dính 𝛍1 vào constant)
>
>
>
> = (-1/2) Σi {yi(𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1)\] } + constant
>
>
>
> ∂/∂𝛍1 l(𝛍1) = ∂/∂𝛍1 \[(-1/2) Σi {yi(𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1)\] } + constant\]
>
>
>
> = - Σi ∂/∂𝛍1 \[yi(1/2)(𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1)\]
>
>
>
> = - Σi yi ∂/∂𝛍1 \[(1/2)(𝐱iᵀ𝚺⁻¹𝐱i-𝛍1ᵀ𝚺⁻¹𝐱i-𝐱iᵀ𝚺⁻¹𝛍1+𝛍1ᵀ𝚺⁻¹𝛍1\]
>
>
>
> = - Σi yi ∂/∂𝛍1 \[(1/2)(𝛍1ᵀ𝚺⁻¹𝛍1-2𝐱iᵀ𝚺⁻¹𝛍1+𝐱iᵀ𝚺⁻¹𝐱i\]
>
>
>
> = - Σi yi ∂/∂𝛍1 \[(1/2)𝛍1ᵀ𝚺⁻¹𝛍1-𝐱iᵀ𝚺⁻¹𝛍1+(1/2)𝐱iᵀ𝚺⁻¹𝐱i\]
>
>
>
> = - Σi yi ∂/∂𝛍1 \[(1/2)𝛍1ᵀ𝚺⁻¹𝛍1-(𝚺⁻¹𝐱i)ᵀ𝛍1+(1/2)𝐱iᵀ𝚺⁻¹𝐱i\]
>
>
>
> = - Σi yi (𝚺⁻¹𝛍1-𝚺⁻¹𝐱i)
>
>
>
> = - (Σi yi) 𝚺⁻¹𝛍1 + Σi yi 𝚺⁻¹𝐱i
>
>
>
> Cho ∇\_ 𝛍1 l(𝛍1) = 0:
>
>
>
> \- (Σi yi) 𝚺⁻¹𝛍1 + Σi yi 𝚺⁻¹𝐱i = 0
>
>
>
> ⇔ (Σi yi) 𝚺⁻¹𝛍1 = Σi yi 𝚺⁻¹𝐱i
>
>
>
> ⇔ (Σi yi) 𝚺⁻¹𝛍1 = 𝚺⁻¹ Σi yi𝐱i
>
>
>
> ⇔ 𝚺⁻¹𝛍1 = (𝚺⁻¹ Σi yi𝐱i)/(Σi yi)
>
>
>
> ⇔ 𝚺⁻¹𝛍1 = 𝚺⁻¹(Σi yi𝐱i)/(Σi yi)
>
>
>
> ⇔ 𝛍1 = (Σi yi𝐱i)/(Σi yi)
>
>
>
> ⇔ 𝛍1_ml = (Σi 𝟏{yi=1} 𝐱i) / (Σi 𝟏{yi=1})
>
>
>
> Hoàn toàn tương tự có thể suy ra
>
>
>
> 𝛍0_ml = (Σi 𝟏{yi=0} 𝐱i) / (Σi 𝟏{yi=0})
>
>
>
> ---
>
>
>
> MLE của 𝚺:
>
>
>
> l(𝚺) = Σi {yi log 𝒩(𝐱i|𝛍1, 𝚺) + (1-yi) log 𝒩(𝐱i|𝛍0, 𝚺)} + constant
>
>
>
> = Σi {yi log \[c |𝚺|^(-1/2) exp\[(-1/2)(𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1)\] + (1-yi) log \[c |𝚺|^(-1/2) exp\[(-1/2)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)\]} + constant
>
>
>
> Tương tự, tách những phần ko dính tới 𝚺 gom vào constant:
>
>
>
> = Σi {yi log \[|𝚺|^(-1/2) exp\[(-1/2)(𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1)\] + (1-yi) log \[|𝚺|^(-1/2) exp\[(-1/2)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)\]} + constant
>
>
>
> = Σi {yi log \[|𝚺|^(-1/2)\] + yi log exp\[(-1/2)(𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1)\] + (1-yi) log \[|𝚺|^(-1/2) + (1-yi) log exp\[(-1/2)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)\]} + constant
>
>
>
> = Σi {(-yi/2) log |𝚺| + yi (-1/2)(𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1) - \[(1-yi)/2\] log |𝚺| + (1-yi) (-1/2)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)} + constant
>
>
>
> = Σi(-yi/2) log |𝚺| + Σi yi (-1/2)(𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1) - Σi \[(1-yi)/2\] log |𝚺| + Σi (1-yi) (-1/2)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)} + constant
>
>
>
> = (-1/2) Σi yi log |𝚺| - (1/2) Σi yi (𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1) - (1/2) Σi (1-yi) log |𝚺| - (1/2) Σi (1-yi)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)} + constant
>
>
>
> = (-1/2) Σi yi log |𝚺| - (1/2) Σi (1-yi) log |𝚺| - (1/2) Σi yi (𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1) - (1/2) Σi (1-yi)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)} + constant
>
>
>
> = (-1/2) Σi \[yi log |𝚺| + (1-yi) log |𝚺|\] - (1/2) Σi \[yi (𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1) + (1-yi)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)\] + constant
>
>
>
> = (-1/2) Σi \[yi log |𝚺| + log |𝚺| -yi log |𝚺|\] - (1/2) Σi \[yi (𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1) + (1-yi)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)\] + constant
>
>
>
> = (-1/2) Σi (log |𝚺|) - (1/2) Σi \[yi (𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1) + (1-yi)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)\] + constant
>
>
>
> = (-1/2) n log |𝚺| - (1/2) Σi \[yi (𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1) + (1-yi)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)\] + constant
>
>
>
> ---
>
>
>
> Ôn lại công thức det 𝐀 theo cofactor formula:
>
>
>
> Tính theo một hàng 𝐀i bất kì: det 𝐀 = ai1 Ci1 + ai2 Ci2 + ...
>
>
>
> và 𝐂 là cofactor matrix có Cij là (-1)^(i+j) × det của matrix tạo bởi việc bỏ đi hàng i cột j của 𝐀
>
>
>
> (Minor matrix 𝐌 là matrix mà hàng i cột j là det của matrix tạo bởi việc bỏ đi hàng i cột j của 𝐀)
>
>
>
> Vậy det 𝐀 = tích vô hướng của hàng i của 𝐀 và cột i của 𝐂ᵀ
>
>
>
> và với mọi i thì đều vậy.
>
>
>
> Vậy nếu xét matrix 𝐀𝐂ᵀ thì đường chéo của nó đều là det 𝐀
>
>
>
> Còn các phần tử khác đường chéo: ví dụ \[𝐀𝐂ᵀ\]\_12,
>
>
>
> = \[hàng 1 của 𝐀\] . \[cột 2 của 𝐂ᵀ\] = a11 𝐂21 + a12 𝐂22 + ...
>
>
>
> và cái này sẽ là gì? sẽ là det của một matrix 𝐀' có hai hàng bằng nhau, là matrix singular ⇒ = 0.
>
>
>
> Vậy 𝐀𝐂ᵀ là matrix chéo có đường chéo đều là det 𝐀
>
> 𝐀𝐂ᵀ = (det 𝐀) 𝐈. Nhân hai vế cho 𝐀⁻¹: 𝐂ᵀ = 𝐀⁻¹ (det 𝐀) = (det 𝐀) 𝐀⁻¹
>
>
>
> ⇔ 𝐂 = (det 𝐀) (𝐀⁻¹)ᵀ
>
>
>
> ---
>
>
>
> Cuối cùng, theo công thức det 𝐀 như vậy, thì đạo hàm của f(𝐀) = det 𝐀 đối với 𝐀 chính là cofactor matrix 𝐂:
>
>
>
> vì det 𝐀 = Σj Aij 𝐂ij ⇒ ∂(det 𝐀)/∂Aij = 𝐂ij
>
>
>
> Vậy ∇(det 𝐀) = 𝐂 = (det 𝐀) (𝐀⁻¹)ᵀ
>
>
>
> ---
>
>
>
> Áp dụng. ∇(det 𝚺) = (det 𝚺) (𝚺⁻¹)ᵀ = (det 𝚺) (𝚺⁻¹) (do 𝚺 đối xứng)
>
>
>
> Xét hàm f = log det 𝚺. Đặt u = det 𝚺. f(u) = log u ⇒ df = f'(u) du = du/u
>
>
>
> u = det 𝚺 ⇒ du = ∇(det 𝚺) d𝚺
>
>
>
> ⇒ df = ∇(det 𝚺) . d𝚺/u = (det 𝚺) (𝚺⁻¹) . d𝚺 / (det 𝚺) = 𝚺⁻¹ . d𝚺
>
>
>
> vậy đạo hàm của log det 𝚺 đối với 𝚺 là 𝚺⁻¹
>
>
>
> ---
>
>
>
> Xét hàm g = 𝐚ᵀ𝚺⁻¹𝐚, đặt 𝐁 = 𝚺⁻¹ ⇒ g = 𝐚ᵀ𝐁𝐚
>
>
>
> dg = 𝐚ᵀ(𝐁+d𝐁)𝐚 - 𝐚ᵀ𝐁𝐚 = 𝐚ᵀd𝐁𝐚
>
>
>
> = tr(𝐚ᵀd𝐁𝐚) (vì trace của số vô hướng bằng chính nó)
>
>
>
> = tr(𝐚𝐚ᵀd𝐁)
>
>
>
> ---
>
>
>
> Với 𝐁 = 𝚺⁻¹
>
>
>
> Ta có 𝐀𝐀⁻¹ = 𝐈
>
>
>
> ⇒ d(𝐀 𝐀⁻¹) = d(𝐈) ⇔ d(𝐀 𝐀⁻¹) = 0 ⇔ (d𝐀) 𝐀⁻¹ + 𝐀 d𝐀⁻¹ = 0
>
>
>
> ⇔ 𝐀 d𝐀⁻¹ = -d𝐀 𝐀⁻¹
>
>
>
> ⇔ d𝐀⁻¹ = -𝐀⁻¹ d𝐀 𝐀⁻¹
>
>
>
> Vậy, áp dụng cho 𝐁 = 𝚺⁻¹ ta có d𝐁 = d𝚺⁻¹ = -𝚺⁻¹ d𝚺 𝚺⁻¹.
>
>
>
> ---
>
>
>
> Thay vào: tr(𝐚𝐚ᵀd𝐁)
>
>
>
> tr\[𝐚𝐚ᵀ(-𝚺⁻¹ d𝚺 𝚺⁻¹)\] = - tr\[𝐚𝐚ᵀ𝚺⁻¹d𝚺 𝚺⁻¹\]
>
>
>
> = - tr\[𝚺⁻¹𝐚𝐚ᵀ𝚺⁻¹d𝚺\] (tính chất xoay vòng của trace)
>
>
>
> = \[-𝚺⁻¹𝐚𝐚ᵀ𝚺⁻¹\]ᵀ. d𝚺
>
>
>
> ⇒ đạo hàm của g = 𝐚ᵀ𝚺⁻¹𝐚 đối với 𝚺 là - (𝚺⁻¹𝐚𝐚ᵀ𝚺⁻¹)ᵀ
>
>
>
> = - \[(𝚺⁻¹𝐚𝐚ᵀ)𝚺⁻¹\]ᵀ = - (𝚺⁻¹)ᵀ(𝚺⁻¹𝐚𝐚ᵀ)ᵀ = - (𝚺⁻¹)ᵀ(𝐚𝐚ᵀ)ᵀ(𝚺⁻¹)ᵀ = - (𝚺⁻¹)(𝐚𝐚ᵀ)ᵀ(𝚺⁻¹)
>
>
>
> ---
>
>
>
> Vậy tới đây, xét đạo hàm theo 𝚺 của (-1/2) n log |𝚺| - (1/2) Σi \[yi (𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1) + (1-yi)(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)\] + constant
>
>
>
> = (-1/2) n ∂/∂𝚺 log |𝚺| - (1/2) Σi \[yi ∂/∂𝚺 (𝐱i-𝛍1)ᵀ𝚺⁻¹(𝐱i-𝛍1) + (1-yi) ∂/∂𝚺(𝐱i-𝛍0)ᵀ𝚺⁻¹(𝐱i-𝛍0)\]
>
>
>
> = (-1/2) n 𝚺⁻¹ - (1/2) Σi \[yi (-𝚺⁻¹(𝐱i-𝛍1)(𝐱i-𝛍1)ᵀ𝚺⁻¹)ᵀ + (1-yi) (-𝚺⁻¹(𝐱i-𝛍0)(𝐱i-𝛍0)ᵀ𝚺⁻¹)ᵀ\]
>
>
>
> = (-1/2) {n 𝚺⁻¹ + Σi \[yi (-𝚺⁻¹(𝐱i-𝛍1)(𝐱i-𝛍1)ᵀ𝚺⁻¹)ᵀ + (1-yi) (-𝚺⁻¹(𝐱i-𝛍0)(𝐱i-𝛍0)ᵀ𝚺⁻¹)ᵀ\]}
>
>
>
> = (-1/2) {n 𝚺⁻¹ - Σi \[yi 𝚺⁻¹(𝐱i-𝛍1)(𝐱i-𝛍1)ᵀ𝚺⁻¹ + (1-yi) 𝚺⁻¹(𝐱i-𝛍0)(𝐱i-𝛍0)ᵀ𝚺⁻¹}
>
>
>
> ---
>
>
>
> Cho đạo hàm bằng 0:
>
>
>
> (-1/2) {n 𝚺⁻¹ - Σi \[yi 𝚺⁻¹(𝐱i-𝛍1)(𝐱i-𝛍1)ᵀ𝚺⁻¹ + (1-yi) 𝚺⁻¹(𝐱i-𝛍0)(𝐱i-𝛍0)ᵀ𝚺⁻¹\] = 0
>
>
>
> ⇔ n 𝚺⁻¹ - Σi \[yi 𝚺⁻¹(𝐱i-𝛍1)(𝐱i-𝛍1)ᵀ𝚺⁻¹ + (1-yi) 𝚺⁻¹(𝐱i-𝛍0)(𝐱i-𝛍0)ᵀ𝚺⁻¹\] = 0
>
>
>
> ⇔ Σi \[yi 𝚺⁻¹(𝐱i-𝛍1)(𝐱i-𝛍1)ᵀ𝚺⁻¹ + (1-yi) 𝚺⁻¹(𝐱i-𝛍0)(𝐱i-𝛍0)ᵀ𝚺⁻¹\] = n 𝚺⁻¹
>
>
>
> ⇔ Σi \[yi 𝚺⁻¹(𝐱i-𝛍1)(𝐱i-𝛍1)ᵀ𝚺⁻¹ + (1-yi) 𝚺⁻¹(𝐱i-𝛍0)(𝐱i-𝛍0)ᵀ𝚺⁻¹\] = n 𝚺⁻¹
>
>
>
> Nhân phải hai vế cho 𝚺
>
>
>
> ⇔ Σi \[yi 𝚺⁻¹(𝐱i-𝛍1)(𝐱i-𝛍1)ᵀ + (1-yi) 𝚺⁻¹(𝐱i-𝛍0)(𝐱i-𝛍0)ᵀ\] = n 𝐈
>
>
>
> Nhân trái hai vế cho 𝚺
>
>
>
> ⇔ Σi \[yi (𝐱i-𝛍1)(𝐱i-𝛍1)ᵀ + (1-yi) (𝐱i-𝛍0)(𝐱i-𝛍0)ᵀ\] = n 𝚺
>
>
>
> ⇔ 𝚺 = (1/n) Σi \[yi (𝐱i-𝛍1)(𝐱i-𝛍1)ᵀ + (1-yi) (𝐱i-𝛍0)(𝐱i-𝛍0)ᵀ\]
>
>
>
> ⇔ 𝚺 = (1/n) Σi \[(𝐱i-𝛍\_yi)(𝐱i-𝛍\_yi)ᵀ\] ⇒ đây là 𝚺\_ml

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc, giải chi tiết từ đầu đến cuối toàn bộ bài toán tìm MLE cho cả 4 tham số với các bước đạo hàm ma trận rất chặt chẽ.
>
> **✓ Strengths**
> - Thiết lập hàm log-likelihood chuẩn xác và tách biệt các số hạng độc lập cho từng tham số cần tối ưu.
> - Đạo hàm cho phi và mu_1, mu_0 được giải quyết tường minh, chính xác từ biến đổi đại số đến kết quả cuối cùng.
> - Chứng minh công thức vi phân ma trận cho det(Sigma) qua cofactor và d(Sigma^-1) rất bài bản, chặt chẽ trước khi áp dụng tìm MLE của Sigma.
>
> **💡 Deeper notes**
> - Khi đạo hàm theo ma trận đối xứng Sigma, nếu dùng vi phân ma trận d(l) = tr(G^T dSigma) thì điều kiện cực trị G = 0 dẫn đến cùng kết quả mà không cần xử lý riêng phần tử ngoài đường chéo (do cả hai vế đều đối xứng).
> - Một mẹo phổ biến để đơn giản hóa việc tìm MLE của Sigma là tham số hóa theo ma trận độ chính xác (precision matrix) Lambda = Sigma^-1, khi đó hàm mục tiêu trở thành hàm lồi/lõm dạng tuyến tính theo Lambda và log|Lambda|, giúp tính đạo hàm nhanh hơn nhiều.

**🔗 See also:** [Derivative of det — formulas and adjugate definitions *(MIT 18S096 Matrix Calculus for ML)*](../mit_18s096_matrix_calculus_for_ml/lec_5_p1_derivative_of_matrix_determinant_and_invers.md#node-s7yw4k5) · [Gaussian Discriminant Analysis MLE](./ps1.md#node-k81z7g3) · [GDA Maximum Likelihood Estimation](./ps1.md#node-tklumm5)

<br>

<a id="node-u8v2dsd"></a>

###### Gaussian Discriminant Analysis Decision Boundary

<p align="center"><kbd><img src="assets/vcmajw325hk.png" width="80%"></kbd></p>

<br>

