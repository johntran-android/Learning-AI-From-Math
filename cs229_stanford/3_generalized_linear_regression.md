# 3. Generalized Linear Regression

📊 **Progress:** `4` Notes | `17` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**4 note · 4 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [Chapter 3 Generalized Linear Models](#node-tr0tn5d) | [▶ Video 1](https://youtu.be/Ix1nGyr6gm4)<br><sub>Tự học CS229 (3, P1): Làm sao đưa phân phối chuẩn và Bernoulli về họ hàm mũ?</sub> |
| 2 | [3.2 Constructing GLMs](#node-sx55yiu) | [▶ Video 2](https://www.youtube.com/watch?v=Y9o39MwRPgE)<br><sub>Tự học CS229 (3, P2): Làm sao suy ra hồi quy tuyến tính và logistic từ GLM?</sub> |
| 3 | [Section 3.2.1 Ordinary Least Squares](#node-vvny8h9) | [▶ Video 3](https://www.youtube.com/watch?v=9O2CBbR0PUU) · [▶ Video 4](https://www.youtube.com/watch?v=q8S0m34G3FU)<br><sub>Tự học CS229 (3, P3): Làm sao suy ra hồi quy softmax từ GLM?</sub><br><sub>Làm sao xây dựng hàm log-likelihood cho hồi quy softmax?</sub> |
| 4 | [Deriving the Softmax Response Function](#node-mk2gavg) |  |

---

<a id="node-5w8gi2i"></a>

<br>

<a id="node-tr0tn5d"></a>

## Chapter 3 Generalized Linear Models

> ▶ **Video 1/4** bắt đầu ở note này (note 1/4) · [Video 2 ↓](#node-sx55yiu) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/9mf0xwe9mx.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/4cbb15743vo.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/ppz3q9czrcs.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/54igncqktv.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/cq2854carew.png" width="80%"></kbd></p>

> [!NOTE]
> Mở đầu đại khái nói rằng bữa giờ trong hai chapter đầu của lecture note này ta đã gặp hai mô hình:
>
>
>
> Mô hình (model) = Bộ (set) các giả định (assumptions) về phân phối xác suất sinh ra dữ liệu.
>
>
>
> Dữ liệu:
>
>
>
> Regression:
>
>
>
> (𝐱1, y1), (𝐱2, y2),...(𝐱n, yn) với 𝐱i là features vector, yi mang giá trị liên tục lớn bé tùy ý.
>
>
>
> (Binary) Classification:
>
>
>
> (𝐱1, y1), (𝐱2, y2),...(𝐱n, yn) với 𝐱i là features vector, yi mang giá trị 1 hoặc 0
>
>
>
> ---
>
>
>
> Regression Model:
>
>
>
> 𝐱1, 𝐱2,...𝐱n là các vector mang giá trị đã biết
>
>
>
> y1, y2,...yn là observed values của các random variables Y1|𝐱1, Y2|𝐱2,...Yn|𝐱n độc lập
>
>
>
> Yi|𝐱i \~ 𝒩(μ(𝐱i, 𝛉), σ²)
>
>
>
> μ(𝐱i, 𝛉) = 𝛉ᵀφ(𝐱i) ⇒ Linear regression model
>
>
>
> Chỉ khi μ(xi, 𝛉) = θ0 + θ1x: Simple linear regression model
>
>
>
> μ(𝐱i, 𝛉) = biểu diễn bởi một neural network ⇒ Neural net regression model
>
>
>
> ---
>
>
>
> Logistic Regression Model:
>
>
>
> 𝐱1, 𝐱2,...𝐱n là các vector mang giá trị đã biết
>
>
>
> y1, y2,...,yn là observed values của các random variables Y1|𝐱1, Y2|𝐱2,...Yn|𝐱n độc lập
>
>
>
> Yi|𝐱i \~ Bern(φ(𝐱i))
>
>
>
> φ(𝐱i) = σ(𝛉ᵀ𝐱i): Logistic Regression model
>
>
>
> φ(𝐱i) = σ(neural network(𝛉, 𝐱i)): Neural network Logistic Regression model
>
>
>
>
>
> giả định y|x;θ \~ 𝒩(μ, σ²) và giả định y|x;θ \~ Bernoulli(φ)
>
>
>
> với μ và φ là hàm số nào đó của x và θ.
>
>
>
> Vậy thì nay ta sẽ thấy nó đều thuộc một họ mô hình rộng hơn gọi là generalized linear model.
>
>
>
> ---
>
>
>
> Định nghĩa của exponential family:
>
>
>
> p(y; η) = b(y) exp(ηᵀT(y) - a(η))
>
>
>
> với η gọi là natural parameter
>
>
>
> T(y) là một sufficient statistic
>
>
>
> a(η) là log partition function.
>
>
>
> exp(ηᵀT(y) - a(η)) = exp(ηᵀT(y))/exp(a(η)) và exp(a(η)) cơ bản chỉ đóng vai normalizing constant.
>
>
>
> Và ý quan trọng là, với 1 bộ lựa chọn cố định của T, a, b. Ta sẽ có một họ các phân phối khác nhau bởi η.
>
>
>
> ---
>
>
>
> Nhớ lại đã học bên Casella cũng như gặp lại trong chương 4 Bishop, thì các phân phối quan trọng như Poisson, Normal, Exponential, Bernuoulli đều thuộc phân phối này. Ví dụ normal:
>
>
>
> p(y;μ,σ²) = 1/√(2πσ²) exp(-(y-μ)²/2σ²)
>
>
>
> = 1/√(2πσ²) exp\[-(y²-2yμ+μ²)/2σ²\]
>
>
>
> = 1/√(2πσ²) exp(-y²/2σ² + yμ/σ² - μ²/2σ²)
>
>
>
> = (2πσ²)^(-1/2) exp(-y²/2σ² + yμ/σ² - μ²/2σ²)
>
>
>
> = exp log\[(2πσ²)^(-1/2)\] exp(-y²/2σ² + yμ/σ² - μ²/2σ²)
>
>
>
> = exp(-y²/2σ² + yμ/σ² - μ²/2σ² + log\[(2πσ²)^(-1/2))
>
>
>
> = exp((-y²/2)(1/σ²) + (y)(μ/σ²) - (μ²/σ⁴)/(2/σ²) + (1/2) log(1/2π) + (1/2)log(1/σ²))
>
>
>
> Đặt η1 = 1/σ², η2 = μ/σ²,
>
>
>
> = exp((-y²/2)(η1) + (y)(η2) - η2²/2η1 + (1/2) log(1/2π) + (1/2)log(η1))
>
>
>
> = exp((-y²/2)(η1) + (y)(η2) + (1/2)log(η1) - η2²/2η1 + (1/2) log(1/2π))
>
>
>
> = exp((-y²/2)(η1) + (y)(η2) - \[-(1/2)log(η1) + η2²/2η1 - (1/2) log(1/2π)\])
>
>
>
> = 1 × exp((-y²/2)(η1) + (y)(η2) - \[-(1/2)log(η1) + η2²/2η1 - (1/2) log(1/2π)\])
>
>
>
> = b(y) exp(T(y)ᵀη - a(η))
>
>
>
> với b(y) = 1, η = (η1=1/σ², η2=μ/σ²)ᵀ và T(y) = (-y²/2, y)ᵀ
>
>
>
> a(η) = -(1/2)log(η1) + η2²/2η1 - (1/2) log(1/2π)
>
>
>
> n(μ, σ²):
>
>
>
> ---
>
>
>
> Xét σ² = 1:
>
>
>
> exp((-y²/2) + (1/2) log(1/2π) + (y)(μ) - (μ²/2))
>
>
>
> = exp((-y²/2)) exp((1/2) log(1/2π)) exp((y)(μ) - (μ²/2))
>
>
>
> = 1/√2π exp((-y²/2)) exp((y)(μ) - (μ²/2))
>
>
>
> ⇒ b(y) = 1/√2π exp((-y²/2))
>
>
>
> T(y) = y, η = μ, a(η) = μ²/2
>
>
>
> ---
>
>
>
>  Còn Bernouilli?
>
>
>
> pmf: p(y; p) = p^y (1-p)^(1-y) 
>
>
>
> = exp\[log (p^y (1-p)^(1-y))\]
>
>
>
> = exp\[y log p + (1-y) log (1-p)\]
>
>
>
> = exp\[y log p - y log (1-p) + log (1-p)\]
>
>
>
> = exp\[y(log p - log (1-p)) + log (1-p)\]
>
>
>
> = exp\[y(log \[p/(1-p)\] + log (1-p)\]
>
>
>
> = 1 × exp\[y × (log \[p/(1-p)\] -(-log (1-p))\] (1)
>
>
>
> Đặt η = log \[p/(1-p)\] = log\[(p-1+1)/(1-p)\] = log\[-1 + 1/(1-p)\]
>
>
>
> ⇔ exp(η) = -1 + 1/(1-p)
>
>
>
> ⇔ 1 + exp(η) = 1/(1-p)
>
>
>
> ⇔ log(1 + exp(η)) = log(1/(1-p))
>
>
>
> ⇔ log(1 + exp(η)) = -log(1-p)
>
>
>
> ⇒ (1) = 1 × exp\[y × (log \[p/(1-p)\] -(log(1 + exp(η)))\]
>
>
>
> có dạng b(y) exp(ηᵀT(y) - a(η))
>
>
>
> b(y) = 1, T(y) = y, η = log \[p/(1-p)\], a(η) = log(1 + exp(η))

📹 [Xem video trên YouTube](https://youtu.be/Ix1nGyr6gm4)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, trình bày mạch lạc từ tổng quan GLM đến việc tự biến đổi chi tiết dạng Exponential Family cho cả phân phối Bernoulli và Gaussian (bao gồm cả trường hợp 2 tham số ở footnote).
>
> **✓ Strengths**
> - Hiểu rõ và hệ thống hóa tốt bức tranh tổng quát: hồi quy tuyến tính và hồi quy logistic là các trường hợp riêng của GLM.
> - Tự lực biến đổi đại số chi tiết từng bước cho Bernoulli để tìm ra hàm sigmoid và log partition function mà không chỉ chép lại kết quả.
> - Mở rộng xuất sắc trường hợp Gaussian 2 tham số (Footnote 2) với việc chọn vector tham số tự nhiên và sufficient statistic chính xác trước khi rút gọn về sigma^2 = 1.
>
> **💡 Deeper notes**
> - Khi viết hàm log partition a(η), theo quy ước chặt chẽ nên biểu diễn hoàn toàn theo biến η (ví dụ a(η) = η²/2 thay vì μ²/2) để thể hiện đúng vai trò là hàm của natural parameter khi tính các moment (như E[Y] = a'(η)).

**🔗 See also:** [Normal family — derivation into exponential family form *(Statistical Inference - Casella)*](../statistical_inference_casella/34_exponential_families.md#node-7eyobyz)

<br>

<a id="node-sx55yiu"></a>

### 3.2 Constructing GLMs

> ▶ **Video 2/4** bắt đầu ở note này (note 2/4) · [↑ Video 1](#node-tr0tn5d) · [Video 3 ↓](#node-vvny8h9) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/b4gc5a4r0v8.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/xj2a5wvgscm.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/635eoe1v6aq.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/gb5z2t6lxkv.png" width="80%"></kbd></p>

> [!NOTE]
> Đoạn đầu đại khái là nêu một bài toán cụ thể ví dụ như dự đoán số người đến cửa hàng trong 1 giờ.
>
>
>
> Với đã biết Poisson là phân phối mà ý nghĩa của nó khá phù hợp với đại lượng này (từ Stat110, bài nói về Poisson process, đã biết Poisson paradigm có thể dùng để mô phỏng các đại lượng như số email gửi đến trong 1 giờ,...) và Poisson lại là thành viên của Exponential Family nên ta có thể dùng GLM để xây dựng mô hình dự đoán.
>
>
>
> PMF của Poisson: P(X=k) = exp(-λ) (λ^k) / k!, k ∈ {0,1,2,....".
>
> \
> E\[X\] = Var(X) = λ
>
>
>
> ---
>
>
>
> Hiểu đại ý là để xây dựng GLM, ta sẽ:
>
>
>
> Giả định Y|𝐱; 𝛉 \~ ExponentialFamily(η)
>
>
>
> Giả định η = 𝛉ᵀ𝐱
>
>
>
> h(𝐱) = E\[T(Y)|𝐱\], và phần lớn trường hợp T(Y) = Y (Cái này không phải giả định, mà chỉ là lựa chọn dùng mean của Y để dự đoán cho giá trị của y dựa trên x cho trước - theo Bishop, mình biết đây là point estimate của Y từ phân phối p(y|𝐱) sao cho minimize expected squared loss)
>
>
>
> Ý cuối đại ý rằng. việc ta giả định η = 𝛉ᵀ𝐱 thì đây là cái khó biện minh nhất, nên cứ coi đây là một lựa chọn thiết kế (ở dưới sẽ thấy, chính là ông đang dùng một loại link function đặc biệt: canonical link)
>
>
>
> ---
>
>
>
> Suy nghĩ:
>
>
>
> Liên hệ với định nghĩa của GLM trong sách Casella, thì 3 cái gạch đầu dòng trên không hẳn là định nghĩa của GLM.
>
>
>
> Vì theo định nghĩa GLM Casella: GLM bao gồm 3 cấu phần
>
>
>
>
>
> 1. Random component: là các random variables Y1,...Yn independent và giả định cho conditional distribution của chúng là exponential family.
>
>
>
> Chú y! Y1,...Yn chỉ (conditional independent) chứ không identically distributed
>
>
>
> Y1|𝐱1 \~ ExFa(η(𝐱1))
>
>
>
> Y2|𝐱2 \~ ExFa(η(𝐱2))
>
>
>
> Y1|𝐱1 độc lập (independent) Y2|𝐱2
>
>
>
> không i.i.d
>
>
>
> 2. Systematic component: là chính là tổ hợp tuyến tính của predictor: 𝛉ᵀ𝐱
>
>
>
> 3. Link function, là hàm g(.) nối E\[Y|𝐱\] với systematic component:
>
>
>
> Với linear regression, g là identity function
>
>
>
> Với logistic regression, g⁻¹(..) chính là hàm logistic sigmoid σ(.)
>
>
>
> ---
>
>
>
> Với cái khung chuẩn này thì ta hiểu cái giả định η = 𝛉ᵀ𝐱 chính là đang giả định g(E\[Y|𝐱\]) = η, theo định nghĩa của canonical link function là hàm link sao cho: g(E\[Y|𝐱\]) = natural param η) thì việc gs Andrew Ng đang giả định g(E\[Y|𝐱\]) = 𝛉ᵀ𝐱 cùng với g(E\[Y|𝐱\]) = η (để từ đó có η = 𝛉ᵀ𝐱) chính là đang dùng link function đặc biệt là canonical link (mang ý nghĩa gọn nhất, tiêu chuẩn, chính thống). Và khi đó cho phép nối thẳng từ 𝛉ᵀ𝐱 sang η: η = 𝛉ᵀ𝐱
>
>
>
> ---
>
>
>
> Canonical function:
>
>
>
> Với Bern(p): η = log(p/(1-p)) = logit(p) = logit(E\[Y|𝐱))
>
>
>
> ⇒ link function chính là logit(.), cũng chính là inverse của sigmoid σ⁻¹ (chứng minh bên dưới)
>
>
>
> Với 𝒩(μ, 1), η = μ, và đây cũng là E\[Y|𝐱\]. Nên ta có E\[Y|𝐱\] = η, coi như g(E\[Y|𝐱\]) = η với g là hàm identity.
>
>
>
> Và trong Bishop mình đã học khái niệm canonical link function: là hàm g sao cho g(E\[Y|𝐱\]) = η. Và g⁻¹ (là hàm g⁻¹(η) = E\[Y|𝐱\] gọi là canonical response function.
>
>
>
> Với normal, g/g⁻¹ là identity, với Bern, g/g⁻¹ là logit/sigmoid
>
>
>
> Từ đó linear regression ta có E\[Y|𝐱\] = μ = 𝛉ᵀ𝐱
>
>
>
> logistic regression ta có E\[Y|𝐱\] = p = σ(𝛉ᵀ𝐱)
>
>
>
> ---
>
>
>
> logit(.) = sigmoid⁻¹(.)
>
>
>
> η = log(p/(1-p)) ⇔ exp(η) = p/(1-p) ⇔ p = exp(η) - exp(η)p ⇔ p\[1 + exp(η)\] = exp(η)
>
>
>
> ⇔ p = exp(η)/\[1 + exp(η)\] = sigmoid(η) ⇔ E\[Y|𝐱\] = σ(η) ⇔ σ⁻¹(E\[Y|𝐱\]) = η.
>
>
>
> ---

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=Y9o39MwRPgE)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú xuất sắc, thể hiện sự hiểu biết sâu sắc khi liên hệ tài liệu của Andrew Ng với định nghĩa chuẩn tắc của GLM từ Casella và Bishop (canonical link function). Lập luận toán học và diễn giải trực giác hoàn toàn chính xác.
>
> **✓ Strengths**
> - Liên hệ và giải thích chuẩn xác rằng giả định $\eta = \theta^T x$ của Andrew Ng thực chất tương đương với việc chọn canonical link function $g(\mu) = \eta$.
> - Kết nối tốt góc nhìn lý thuyết quyết định (Bishop) để lý giải vì sao chọn $h(x) = \mathbb{E}[y|x]$ (ước lượng tối thiểu hóa expected squared loss).
> - Chứng minh biến đổi đại số giữa hàm logit và hàm sigmoid rất rõ ràng, chuẩn xác.
>
> **💡 Deeper notes**
> - Đối với phân phối chuẩn $\mathcal{N}(\mu, \sigma^2)$, tham số tự nhiên đầy đủ thực tế là $\eta = \mu / \sigma^2$ nếu coi $\sigma^2$ là tham số tỉ lệ (dispersion parameter), nhưng khi cố định $\sigma^2 = 1$ như ghi chú đã giả định thì $\eta = \mu$, hàm link đồng nhất hoàn toàn giữ nguyên bản chất.
> - Trong lý thuyết GLM tổng quát, $g(\mu) = \eta$ chỉ là trường hợp riêng (canonical link); người ta hoàn toàn có thể chọn các non-canonical link khác (ví dụ: probit link cho Bernoulli, log link cho Normal) tùy thuộc vào bài toán.

**🔗 See also:** [Poisson distribution — definition and PMF formula *(STAT110_Havard)*](../stat110_havard/lec_11_poisson_distribution.md#node-205orpm) · [GLM — three defining components *(Statistical Inference - Casella)*](../statistical_inference_casella/123_logistic_regression.md#node-64gqvcq) · [Section 4.3.6 — motivation and error gradient pattern *(Pattern Recognition Machine Learning_C.Bishop)*](../pattern_recognition_machine_learning_cbishop/436_canonical_link_function.md#node-tn8x82z) · [Logistic regression — definition via logit link *(Statistical Inference - Casella)*](../statistical_inference_casella/123_logistic_regression.md#node-2jk3h1m)

<br>

<a id="node-vvny8h9"></a>

#### Section 3.2.1 Ordinary Least Squares

> ▶ **Video 3–4/4** bắt đầu ở note này (note 3/4) · [↑ Video 2](#node-sx55yiu) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/i3fxgsvgjn.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/mu1z4gq02qk.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/xrjvh9nhj6g.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/90pz6t3pzz7.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/1q5y43mljci.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/eea2gwnfqj.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/u7vepo3j2yh.png" width="80%"></kbd></p>

> [!NOTE]
> Ôn lại:
>
>
>
> Y \~ ExponentialFamily(𝛈) có pdf/pmf có dạng:
>
>
>
> p(y; 𝛈) = b(y) exp(T(y)ᵀ𝛈 - a(𝛈))
>
>
>
> T(y) là sufficient statistic, nhiều trường hợp T(y) = y
>
>
>
> 𝛈: natural parameter
>
>
>
> ---
>
>
>
> Định nghĩa của GLM:
>
>
>
> g(E\[T(Y)|𝐱\]) = 𝛉ᵀ𝐱
>
>
>
> g: link function. g(E\[T(Y)|𝐱\]) = 𝛈 → canonical link
>
>
>
>
>
>
>
>
>
> ---
>
>
>
> Y {1,2....k}
>
>
>
> 𝐘 \~ Multinomial(n=5, k=3, 𝐩=(p1, p2, p3)), p1 + p2 + p3 = 1
>
>
>
> P(𝐘 = (2,1,2))
>
>
>
> P(𝐘 = (y1,y2,y3)) = \[n!/(y1!y2!y3!)\] (p1^y1)(p2^y2)(p3^y3)
>
>
>
> Multinomial(1, k=3, 𝐩=(p1, p2, p3))| Multinoulli
>
>
>
> P(𝐘 = (1,0,0)) = (p1^1)(p2^0)(p3^0) = p1
>
> P(𝐘 = (0,1,0)) = (p1^0)(p2^1)(p3^0) = p2
>
> P(𝐘 = (0,0,1)) = (p1^0)(p2^0)(p3^1) = p3
>
>
>
> P(𝐘 = (y1,y2,y3)) = (p1^y1)(p2^y2)(p3^y3)
>
>
>
> Y {1,2,3} P(Y=1) = p1, P(Y=2) = p2, P(Y=3) = p3
>
>
>
> P(Y = 1) = P(𝐘 = (1,0,0)ᵀ) = p1
>
> P(Y = 2) = P(𝐘 = (0,1,0)ᵀ) = p2
>
> P(Y = 3) = P(𝐘 = (0,0,1)ᵀ) = p3
>
>
>
> Y, 𝐘 \~ Multinomial(n=1, k, 𝐩 = (p1,p2,p3))
>
>
>
> Kronecker delta: δij = 𝐈{i=j} = 1 nếu i=j, 0 nếu i≠j,
>
>
>
> (Y = y) tương đương 𝐘 = (𝐈{y=1},𝐈{y=2},𝐈{y=3})ᵀ
>
>
>
> P(Y=y) = P(𝐘 = (𝐈{y=1},𝐈{y=2},𝐈{y=3})ᵀ)
>
>
>
> = p1^𝐈{y=1} p2^𝐈{y=2} p3^𝐈{y=3}
>
>
>
> P(Y=y) = p1^𝐈{y=1} p2^𝐈{y=2} ..pk^𝐈{y=k}
>
>
>
> Y, 𝐘 \~ Multinomial(n=1, k, 𝚽 = (φ1(𝐱), φ2(𝐱),...φk(𝐱)))
>
>
>
> P(Y=y|𝐱) = Πi=1:k φi(𝐱)^𝐈{y=i}
>
>
>
> = exp log (Πi=1:k φi(𝐱)^𝐈{y=i})
>
>
>
> = exp Σi=1:k log (φi(𝐱)^𝐈{y=i})
>
>
>
> = exp {log (φ1(𝐱)^𝐈{y=1}) + log (φ2(𝐱)^𝐈{y=2}) + ...+ log (φk(𝐱)^𝐈{y=k})}
>
>
>
> Thay 𝐈{y=k} = 1 - 𝐈{y=1} - 𝐈{y=2} - ....𝐈{y=k-1}
>
>
>
> .. = exp {log (φ1(𝐱)^𝐈{y=1}) + log (φ2(𝐱)^𝐈{y=2}) + ...+ log (φk(𝐱)^\[1 - 𝐈{y=1} - 𝐈{y=2} - ....𝐈{y=k-1}\])}
>
>
>
> = exp { 𝐈{y=1} log φ1(𝐱) + 𝐈{y=2} log φ2(𝐱) + ...+ \[1 - 𝐈{y=1} - 𝐈{y=2} - ....𝐈{y=k-1}\] log φk(𝐱)}
>
>
>
> = exp { 𝐈{y=1} log φ1(𝐱) - 𝐈{y=1}log φk(𝐱) + ... + 𝐈{y=k-1} log φk-1(𝐱) -𝐈{y=k-1}log φk(𝐱) + log φk(𝐱) }
>
>
>
> = exp { 𝐈{y=1} log (φ1(𝐱)/φk(𝐱)) + ... + 𝐈{y=k-1} log (φk-1(𝐱)/φk(𝐱)) + log φk(𝐱) }
>
>
>
> ⇒ pmf của Y có dạng của exponential family
>
>
>
> b(y) = 1, T(y) = (𝐈{y=1}, 𝐈{y=2}, ...,𝐈{y=k-1}), a(𝛈) = - log φk(𝐱)
>
>
>
> 𝛈 = {η1=log (φ1(𝐱)/φk(𝐱)), η2 = log (φ2(𝐱)/φk(𝐱)), ...., ηk-1 = log (φk-1(𝐱)/φk(𝐱))
>
>
>
> ---
>
>
>
> g(E\[T(Y)|𝐱\] = 𝛈
>
>
>
> E\[T(Y)|𝐱\] = (φ1(𝐱), φ2(𝐱),....., φk-1(𝐱))ᵀ
>
>
>
> 𝛈 = {η1=log (φ1(𝐱)/φk(𝐱)), η2 = log (φ2(𝐱)/φk(𝐱)), ...., ηk-1 = log (φk-1(𝐱)/φk(𝐱))
>
>
>
> η1=log (φ1(𝐱)/φk(𝐱)) ⇔ exp(η1)= φ1(𝐱)/φk(𝐱) ⇔ φk(𝐱) exp(η1)= φ1(𝐱)
>
>
>
> η2 = log (φ2(𝐱)/φk(𝐱)) ⇔ exp(η2) = φ2(𝐱)/φk(𝐱) ⇔ φk(𝐱) exp(η2) = φ2(𝐱)
>
>
>
> ..
>
>
>
> ηk-1 = log (φk-1(𝐱)/φk(𝐱) ⇔ φk(𝐱) exp(ηk-1) = φk-1(𝐱)
>
>
>
> ηk = log(φk(𝐱)/φk(𝐱)) (= 0) ⇔ φk(𝐱) exp(ηk) = φk(𝐱)
>
>
>
> Cộng vế theo vế:
>
>
>
> φk(𝐱) exp(η1) + φk(𝐱) exp(η2) ...+ φk(𝐱) exp(ηk-1) + φk(𝐱) exp(ηk) = φ1(𝐱) + φ2(𝐱) + .. φk-1(𝐱) + φk(𝐱)
>
>
>
> ⇔ φk(𝐱)\[exp(η1) + exp(η2) ...+ exp(ηk-1) + exp(ηk)\] = 1
>
>
>
> ⇔ φk(𝐱)\[Σi=1:k exp(ηi)\] = 1
>
>
>
> ⇒ φk(𝐱) = 1 / Σi=1:k exp(ηi)
>
>
>
> Lắp vào các đẳng thức: φk(𝐱) exp(η1)= φ1(𝐱), φk(𝐱) exp(η2) = φ2(𝐱),.....
>
>
>
> φ1(𝐱) = exp(η1) / Σi=1:k exp(ηi)
>
>
>
> φ2(𝐱) = exp(η2) / Σi=1:k exp(ηi)
>
>
>
> ...
>
>
>
> φk-1(𝐱) = exp(ηk-1) / Σi=1:k exp(ηi)
>
>
>
> ⇒ E\[T(Y)|𝐱\] = softmax(𝛈) ⇔ softmax⁻¹(E\[T(Y)|𝐱)\] = 𝛈
>
>
>
> Định nghĩa của GLM:
>
>
>
> g(E\[T(Y)|𝐱\]) = 𝚯𝐱 = (𝛉1ᵀ𝐱, 𝛉2ᵀ𝐱, ....𝛉k-1ᵀ𝐱)ᵀ
>
>
>
> g: link function
>
>
>
> softmax⁻¹(E\[T(Y)|𝐱\]) = 𝛈 → canonical link
>
>
>
> softmax⁻¹(E\[T(Y)|𝐱\]) = 𝚯𝐱
>
>
>
> ⇒ 𝛈 = (𝛉1ᵀ𝐱, 𝛉2ᵀ𝐱, ....𝛉k-1ᵀ𝐱)ᵀ
>
>
>
> η1 = 𝛉1ᵀ𝐱, η2 = 𝛉2ᵀ𝐱, .., η\_k-1 = 𝛉\_k-1ᵀ𝐱
>
>
>
> ηk = 0
>
>
>
> φ1(𝐱) = exp(η1) / Σi=1:k exp(ηi)
>
>
>
> =  exp(𝛉1ᵀ𝐱) / (exp(𝛉1ᵀ𝐱) + exp(𝛉2ᵀ𝐱) + ...+ exp(𝛉\_k-1ᵀ𝐱) + 1)
>
>
>
> =  exp(𝛉1ᵀ𝐱) / (exp(𝛉1ᵀ𝐱) + exp(𝛉2ᵀ𝐱) + ...+ exp(𝛉\_k-1ᵀ𝐱) + exp(𝛉kᵀ𝐱))
>
>
>
>  Đặt 𝛉k = 𝟎
>
>
>
> P(Y=1|𝐱) = φ1(𝐱) = exp(𝛉1ᵀ𝐱) / Σi=1:k exp(𝛉iᵀ𝐱)
>
>
>
> P(Y=2|𝐱) = φ2(𝐱) = exp(𝛉2ᵀ𝐱) / Σi=1:k exp(𝛉iᵀ𝐱)
>
>
>
>  ...
>
>
>
> P(Y=k-1|𝐱) = φk-1(𝐱) = exp(𝛉k-1ᵀ𝐱) / Σi=1:k exp(𝛉iᵀ𝐱)
>
>
>
> Xây dựng GLM cho bài toán multiclass classification
>
>
>
> GLM:
>
>
>
> g(E\[T(Y)|𝐱\]) = 𝚯𝐱
>
>
>
> Y phân phối gì: Multinomial(n=1, k, 𝐩=(φ1(𝐱), φ2(𝐱),...φk(𝐱))
>
>
>
> Thể hiện (express) pmf dưới dạng Exponential Family(eta): p(y; 𝛉) = b(y)exp\[T(y)ᵀ𝛈 - a(𝛈)\]
>
>
>
> 𝚽 = E\[T(Y)|𝐱\] = \[φ1(𝐱), φ2(𝐱),..., φk-1(𝐱)\] = softmax(𝛈)
>
>
>
> ⇔ softmax⁻¹(𝚽) = 𝛈
>
>
>
> g(𝚽) = 𝚯𝐱. 
>
>
>
> g: link function, nếu chọn g = softmax⁻¹ ⇒ softmax⁻¹(𝚽) = 𝛈 = 𝚯𝐱
>
>
>
> GLM: softmax⁻¹(𝚽) = 𝚯𝐱 ⇔ 𝚽 = softmax(𝚯𝐱)
>
>
>
> P(Y=1|𝐱) = exp(𝛉1ᵀ𝐱) / Σi=1:k exp(𝛉iᵀ𝐱)
>
> P(Y=2|𝐱) = exp(𝛉1ᵀ𝐱) / Σi=1:k exp(𝛉iᵀ𝐱)
>
> ...
>
> P(Y=k|𝐱) = 1 - Σi=1:k-1 exp(𝛉iᵀ𝐱) / Σj=1:k exp(𝛉jᵀ𝐱)
>
>
>
>
>
>
>
>
>
>
>
>
>
>
>
> ---
>
> ---
>
> ---
>
>
>
>
>
>
>
>
>
>
>
>
>
> Ta qua xây dựng GLM cho bài toán classification mà y có thể có nhiều giá trị rời rạc (multi-class classification)
>
>
>
> Cũng bắt đầu với gỉa định:
>
>
>
> 𝐱1, 𝐱2,...là các vector đã biết
>
>
>
> y1, y2,....là các observed values của random variables Y1, Y2,....độc lập. Với phân phối xác suất của Y|𝐱 được giả định như sau:
>
>
>
> P(Y=1|𝐱) = φ1(𝐱), ...P(Y=k-1|𝐱) = φ\_k-1(𝐱), P(Y=k|𝐱) = φk(𝐱) = 1-Σi=1:k-1 φi(𝐱)
>
>
>
> Viết gọn thành:
>
>
>
> P(Y=y|𝐱) = φ1(𝐱)^𝟏{1=y} ×...× φk-1(𝐱)^𝟏{k-1=y} × φk(𝐱)^(1-Σi=1:k-1 𝟏{i=y})
>
>
>
> Thử đưa về dạng exponential family: b(y) exp(𝛈ᵀT(y) - a(𝛈))
>
>
>
> .. = exp log \[φ1(𝐱)^𝟏{1=y} ×...× φk-1(𝐱)^𝟏{k-1=y} × φk(𝐱)^(1-Σi=1:k-1 𝟏{i=y})\]
>
>
>
> = exp {log φ1(𝐱)^𝟏{1=y} +...+ log φk-1(𝐱)^𝟏{k-1=y} + log φk(𝐱)^(1-Σi=1:k-1 𝟏{i=y})}
>
>
>
> Xét phần trong exp(.):
>
>
>
> = 𝟏{1=y} log φ1(𝐱) +...+ 𝟏{k-1=y} log φk-1(𝐱) + (1-Σi=1:k-1 𝟏{i=y}) log φk(𝐱)
>
>
>
> Đặt T(y) = (𝟏{1=y}, 𝟏{2=y},..)ᵀ
>
>
>
> = T(y)\_1 log φ1(𝐱) +...+ T(y)\_k-1 log φk-1(𝐱) + (1-Σi=1:k-1 T(y)\_i) log φk(𝐱)
>
>
>
> = T(y)\_1 log φ1(𝐱) +...+ T(y)\_k-1 log φk-1(𝐱) + log φk(𝐱) - log φk(𝐱) Σi=1:k-1 T(y)\_i
>
>
>
> = T(y)\_1 log φ1(𝐱) - T(y)\_1 log φk(𝐱) +...+ T(y)\_k-1 log φk-1(𝐱) - T(y)\_k-1 log φk(𝐱) + log φk(𝐱)
>
>
>
> = T(y)\_1 \[log φ1(𝐱) - log φk(𝐱)\] +...+ T(y)\_k-1 \[log φk-1(𝐱) - log φk(𝐱)\] + log φk(𝐱)
>
>
>
> = T(y)\_1 log \[φ1(𝐱)/φk(𝐱)\] +...+ T(y)\_k-1 log \[φk-1(𝐱) / φk(𝐱)\] + log φk(𝐱)
>
>
>
> = T(y)ᵀ𝛈 - a(𝛈)
>
>
>
> ⇒ P(Y=y|𝐱) = b(y) exp\[T(y)ᵀ𝛈 - a(𝛈)\]
>
>
>
> với 𝛈 = (log \[φ1(𝐱)/φk(𝐱)\], log \[φ2(𝐱)/φk(𝐱)\],....)ᵀ
>
>
>
> a(𝛈) = - log φk(𝐱)
>
>
>
> Do đó distribution của Y thuộc exponential family với 𝛈:
>
>
>
> 𝛈 = (log \[φ1(𝐱)/φk(𝐱)\],..., log \[φk-1(𝐱)/φk(𝐱)\])ᵀ
>
>
>
> ηi = log \[φi(𝐱)/φk(𝐱)\] ⇔ exp(ηi) = φi(𝐱)/φk(𝐱) ⇔ exp(ηi) = φi(𝐱)/φk(𝐱)
>
>
>
> exp(η1) = φ1(𝐱)/φk(𝐱), exp(η2) = φ2(𝐱)/φk(𝐱), ..., exp(ηk-1) = φk-1(𝐱)/φk(𝐱)
>
>
>
> đặt ηk = log\[φk(𝐱)/φk(𝐱)\] = log(1) = 0 ⇒ exp(ηk) =φk(𝐱)/φk(𝐱)
>
>
>
> Cộng vế theo vế ta có:
>
>
>
> ⇒ exp(η1)+..+exp(ηk) = Σi=1:k φi(𝐱)/φk(𝐱)
>
>
>
> ⇔ φk(𝐱) Σi exp(ηi) = Σi=1:k φi(𝐱)
>
>
>
> ⇔ φk(𝐱) Σi exp(ηi) = 1
>
>
>
> ⇔ φk(𝐱) = 1/Σi exp(ηi)
>
>
>
> Từ đó, exp(ηi) = φi(𝐱)/φk(𝐱) ⇔ exp(ηi) = φi(𝐱)/\[1/Σi exp(ηi)\] ⇔ φi(𝐱) = exp(ηi)/Σi exp(ηi)
>
>
>
> Như vậy:
>
>
>
> φi(𝐱) = exp(ηi)/Σi exp(ηi), i = 1,2,...k (đúng với cả i=k, vì exp(ηk)/Σi exp(ηi) = exp(0)/Σi exp(ηi) = 1/Σi exp(ηi))
>
>
>
>
>
> E\[T(Y)|𝐱\] = E\[(T(Y)\_1, ...T(Y)\_k-1)ᵀ\]
>
>
>
> = E\[(𝟏{1=Y}, 𝟏{2=Y},..)ᵀ\]
>
>
>
> = (E\[𝟏{1=Y}\], E\[𝟏{2=Y}\],..)ᵀ
>
>
>
> = (φ1(𝐱), φ2(𝐱),..,φk-1(𝐱))ᵀ
>
>
>
> = (exp(η1)/Σi exp(ηi), exp(η2)/Σi exp(ηi),..,exp(ηk-1)/Σi exp(ηi))ᵀ
>
>
>
> ---
>
>
>
> Thế giờ nếu ta làm theo GLM: g(E\[T(Y)|𝐱\]) = 𝚯ᵀ𝐱 = (𝛉1ᵀ𝐱, 𝛉2ᵀ𝐱,...,𝛉k-1ᵀ𝐱)ᵀ
>
>
>
> ---
>
>
>
> Ôn lại:
>
>
>
> Y|𝐱 \~ Bern(μ(𝐱)) = ExFa(η)
>
>
>
> logit(μ(𝐱)) = η
>
>
>
> g\[μ\] = 𝛉ᵀ𝐱
>
>
>
> dùng logit() cho link function: g(.) = logit(.) ⇒ g(μ) = η ⇒ η = 𝛉ᵀ𝐱
>
>
>
> và g\[μ\] = logit(μ) = 𝛉ᵀ𝐱 ⇒ μ = sigmoid(𝛉ᵀ𝐱)
>
>
>
> ---
>
>
>
> Quay lại đây, ta đã có ở trên:
>
>
>
> E\[T(Y)|𝐱\] = (φ1(𝐱),...φk-1(𝐱))ᵀ = (exp(η1)/Σi exp(ηi), exp(η2)/Σi exp(ηi),..,exp(ηk-1)/Σi exp(ηi))ᵀ
>
>
>
> gọi 𝛍(𝐱) là E\[T(Y)|𝐱\] = (φ1(𝐱),...φk-1(𝐱))ᵀ
>
>
>
> và softmax(𝛈) = (exp(η1)/Σi exp(ηi), exp(η2)/Σi exp(ηi),..,exp(ηk-1)/Σi exp(ηi))ᵀ
>
>
>
> ta có 𝛍(𝐱) = softmax(𝛈) ⇔ softmax⁻¹(𝛍(𝐱)) = 𝛈 (đây là softmax rút gọn)
>
>
>
> Theo khung GLM: g(E\[T(Y)|𝐱\]) = g(𝛍(𝐱)) = 𝚯ᵀ𝐱 = (𝛉1ᵀ𝐱, 𝛉2ᵀ𝐱,...,𝛉k-1ᵀ𝐱)ᵀ
>
>
>
> nên nếu ta chọn g(.) = softmax⁻¹(.) thì ta sẽ có g(𝛍(𝐱)) = 𝛈 = 𝚯ᵀ𝐱
>
>
>
> (lúc này softmax⁻¹(.) gọi là canonical link function)
>
>
>
> Và như vậy ta cũng có softmax⁻¹(𝛍(𝐱)) = 𝚯ᵀ𝐱 ⇔ 𝛍(𝐱) = softmax(𝚯ᵀ𝐱)
>
>
>
> ---
>
>
>
> Ôn lại multi-nomial:
>
>
>
> X \~ Bern(p): P(X=x): Xác suất chọn được kết quả x ∈ {0, 1} với P(X=1) = p
>
>
>
> X \~ Binomial(n, p): Story: Số trial success trong n iid Bern(p) trials.
>
>
>
> P(X=x): Xác suất sau n lần thử, có được x success
>
>
>
> P(X=k) = (n choose k) p^k (1-p)^(n-k)
>
>
>
> ⇒ Bern(p) cũng chính là Binomial(1, p).
>
>
>
> 𝐗 \~ Multinomial(n, 𝐩=(p1,p2,...pk)):
>
>
>
> P(𝐗=𝐱): Xác suất sau n lần bốc banh (có hoàn lại) chọn được x1 loại 1, x2 loại 2,....,xk loại k. Σi xi = n, Σi pi = 1.
>
>
>
> Theo đó Binomial(n, p) cũng là Multinomial(n, 𝐩=(p, 1-p))
>
>
>
> P(X=x) = P(𝐗 = (x, n-x)ᵀ): Xác suất sau n lần chọn, chọn được x loại success, n-x loại failure.
>
>
>
> Nếu n=1: P(𝐗=𝐱): Lúc này 𝐱 trở thành one-hot vector. và ví dụ 𝐱 = (0,1,...0) thì P(𝐗=𝐱) trở thành ý nghĩa là xác suất chọn được loại 2 trong k loại. Đây là phân phối Multinoulli.
>
>
>
> ---
>
>
>
> PMF của Binomial(n, p):
>
>
>
> Event X=x = union của mọi event có dạng chuỗi của x Success, n-x Failure
>
>
>
> Xác suất của một event:
>
>
>
> P(của một chuỗi cụ thể gồm x Success và n-x Failure)
>
>
>
> = P(Success)^x P(failure)^(n-x) do tính độc lập của các trial, = p^x (1-p)^(n-x)
>
>
>
> Các event này disjoint, nên P(X=x) = tổng xác suất của các event này = số lượng event kiểu này × p^x (1-p)^(n-x)
>
>
>
> với số lượng event kiểu này chính là số cách chọn bộ x vị trí từ n vị trí (vị trí để đặt success trial): n choose x
>
>
>
> ⇒ P(X=x) = (n choose x) p^x (1-p)^(n-x)
>
>
>
> ---
>
>
>
> PMF của Multi-nomial:
>
>
>
> P(X1 = x1, X2 = x2,..., Xk = xk)
>
>
>
> Xét event (X1 = x1, X2 = x2,..., Xk = xk), nó cũng là union của các event có dạng chuỗi gồm x1 lần chọn được loại 1, x2 lần chọn được loại 2,....,xk lần chọn được loại k.
>
>
>
> Xác suất của một chuỗi như vậy, do tính độc lập, cũng thành:
>
>
>
> (p1^x1)(p2^x2)..(pk^xk)
>
>
>
> và vì các chuỗi như vậy disjoint, ta cũng có xác suất P(𝐗=𝐱) = tổng xác suất các chuỗi này = số lượng × (p1^x1)(p2^x2)..(pk^xk)
>
>
>
> Và số lượng là: n!/x1!x2!..xk!
>
>
>
> (với binomial n choose x chính là n!/x!(n-x)!)
>
>
>
> Từ đó ta có pmf của Multinoulli: P(𝐗=𝐱) = (p1^x1)(p2^x2)..(pk^xk)

📹 Video 1: [Tự học CS229 (3, P3): Làm sao suy ra hồi quy softmax từ GLM?](https://www.youtube.com/watch?v=9O2CBbR0PUU)

📹 Video 2: [Làm sao xây dựng hàm log-likelihood cho hồi quy softmax?](https://www.youtube.com/watch?v=q8S0m34G3FU)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, tự triển khai đầy đủ từng bước biến đổi đại số đưa phân phối Categorical (Multinoulli) về dạng Exponential Family, giải hàm liên kết (link function) ra hàm Softmax và mở rộng kiến thức rất chuẩn xác về Multinomial.
>
> **✓ Strengths**
> - Tự biến đổi chi tiết từ biểu thức lũy thừa chỉ thị sang dạng tự nhiên của họ nghiệm mũ b(y)exp(ηᵀT(y) - a(η)) không bỏ sót bước.
> - Chứng minh chặt chẽ phép nghịch đảo từ link function η_i sang dạng hàm softmax phân phối xác suất φ_i với việc quy ước η_k = 0.
> - Phân biệt rất rõ ràng và chuẩn xác mối quan hệ giữa Bernoulli, Binomial, Multinoulli (Categorical) và Multinomial.
>
> **💡 Deeper notes**
> - Trong lý thuyết GLM thuần túy, để ma trận hiệp phương sai của T(y) không bị suy biến và tham số độc lập, người ta dùng k-1 tham số (chọn lớp thứ k làm mốc với θ_k = 0). Tuy nhiên trong thực tế triển khai mạng nơ-ron/thư viện ML hiện đại, người ta thường dùng đủ k bộ trọng số θ_1, ..., θ_k (overparameterized), vì hàm softmax có tính bất biến đối với phép cộng hằng số (translation invariance).

**🔗 See also:** [GLM — three defining components *(Statistical Inference - Casella)*](../statistical_inference_casella/123_logistic_regression.md#node-64gqvcq)

<br>

<a id="node-mk2gavg"></a>

##### Deriving the Softmax Response Function

<p align="center"><kbd><img src="assets/723qvhtlxpc.png" width="80%"></kbd></p>

> [!NOTE]
> Likelihood, log likelihood:
>
>
>
> Giả định về phân phối của dữ liệu.
>
>
>
> Dữ liệu (𝐱1, y1), (𝐱2, y2),....,(𝐱n, yn)
>
>
>
> Giả định 𝐱1, 𝐱2,...., 𝐱n là các vector đã biết
>
>
>
> y1,y2,....yn là các observed values của các random variables Y1, Y2,...Yn, độc lập (conditional independent)
>
>
>
> Yi \~ Multinouilli(k, 𝐩=(φ1(𝐱i), φ2(𝐱i),..., φk(𝐱i))
>
>
>
> φ1(𝐱) = exp(𝛉1ᵀ𝐱) / Σi=1:k exp(𝛉iᵀ𝐱), φ2(𝐱) = exp(𝛉2ᵀ𝐱) / Σi=1:k exp(𝛉iᵀ𝐱),...,
>
>
>
> φk-1(𝐱) = exp(𝛉k-1ᵀ𝐱) / Σi=1:k exp(𝛉iᵀ𝐱)
>
>
>
> φk(𝐱) = 1 - Σi=1:k-1 φi(𝐱)
>
>
>
> PMF của Y: P(Y=y|𝐱) = Πi=1:k φi(𝐱)^𝐈{y=i}
>
>
>
> ⇒  PMF của Y1: P(Y1=y1|𝐱1) = Πi=1:k φi(𝐱1)^𝐈{y1=i}
>
> PMF của Y2: P(Y2=y2|𝐱2) = Πi=1:k φi(𝐱2)^𝐈{y2=i}
>
> ...
>
> PMF của Yn: P(Yn=yn|𝐱n) = Πi=1:k φi(𝐱n)^𝐈{yn=i}
>
>
>
> Joint pmf của Y1,Y2,...Yn.
>
>
>
> Joint pmf của Y1, Y2,...Yn: P(Y1=y1, Y2=y2, ....,Yn=yn|𝐱1, 𝐱2,....𝐱n)
>
>
>
> vì Y1|𝐱1 Y2|𝐱2,...Yn|𝐱n độc lập
>
>
>
> P(Y1=y1, Y2=y2, ....,Yn=yn|𝐱1, 𝐱2,....𝐱n) = P(Y1=y1|𝐱1)P(Y2=y2|𝐱2)..P(Yn=yn|𝐱n)
>
>
>
> thế công thức vào
>
>
>
> = Πi=1:k φi(𝐱1)^𝐈{y1=i} × Πi=1:k φi(𝐱2)^𝐈{y2=i} × ..× Πi=1:k φi(𝐱n)^𝐈{yn=i}
>
>
>
> Lắp dữ liệu vô 
>
>
>
> P(Y1=y1, Y2=y2, ....,Yn=yn|𝐱1, 𝐱2,....𝐱n)|𝐱1,y1,𝐱2,y2,...𝐱n,yn = data
>
>
>
> ⇒ có hàm likelihood L(𝛉1, 𝛉2,....|𝒟)
>
>
>
> L(𝛉1, 𝛉2,....|𝒟) = Πi=1:k φi(𝐱1)^𝐈{y1=i} × Πi=1:k φi(𝐱2)^𝐈{y2=i} × ..× Πi=1:k φi(𝐱n)^𝐈{yn=i}
>
>
>
> = Πj=1:n {Πi=1:k φi(𝐱j)^𝐈{yj=i}}
>
>
>
> log Likelihood:
>
>
>
> log {Πj=1:n {Πi=1:k φi(𝐱j)^𝐈{yj=i}}}
>
>
>
> = Σj=1:n log {Πi=1:k φi(𝐱j)^𝐈{yj=i}} → l(𝚯) trong tài liệu
>
>
>
> = Σj=1:n Σi=1:k log {φi(𝐱j)^𝐈{yj=i}}
>
>
>
> = Σj=1:n Σi=1:k 𝐈{yj=i} log φi(𝐱j)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, bạn đã xây dựng lại biểu thức log-likelihood một cách bài bản từ các tiên đề xác suất (biến ngẫu nhiên, phân phối Multinoulli/Categorical, tính độc lập có điều kiện) trước khi lấy log.
>
> **🟡 Minor issues**
>
> **1.** *"φ1(𝐱) = exp(𝛉1ᵀ𝐱) / Σi=1:k exp(𝛉iᵀ𝐱)"*
>
> Cách dùng chỉ số i ở mẫu số (Σi=1:k) hơi trùng với chỉ số của lớp hoặc mẫu dữ liệu sau này; dùng một biến chạy khác như j (như trong tài liệu: Σj=1:k exp(θ_jᵀx)) sẽ chặt chẽ và tránh nhầm lẫn hơn.
>
>
> **✓ Strengths**
> - Hiểu rất rõ bản chất của hàm likelihood xuất phát từ hàm khối xác suất đồng thời (joint PMF) dưới giả định độc lập có điều kiện.
> - Biểu diễn chính xác hàm PMF dạng hàm chỉ thị (indicator) và khai triển chi tiết từ tích (likelihood) sang tổng (log-likelihood).
>
> **💡 Deeper notes**
> - Trong mô hình Softmax Regression, việc đặt tham số cho cả k lớp khiến mô hình bị thừa tham số (over-parameterized). Đặt θ_k = 0 hoặc suy ra φ_k = 1 - Σ φ_i là cách chuẩn hóa thường gặp trong GLM để đảm bảo tính định danh (identifiability).

<br>

