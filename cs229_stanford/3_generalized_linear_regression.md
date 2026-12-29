# 3. Generalized Linear Regression

📊 **Progress:** `2` Notes | `10` Screenshots | `2` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note · 2 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [Chapter 3 Generalized Linear Models](#node-tr0tn5d) | [▶ Video 1](https://youtu.be/Ix1nGyr6gm4)<br><sub>Tự học CS229 (3, P1): Làm sao đưa phân phối chuẩn và Bernoulli về họ hàm mũ?</sub> |
| 2 | [3.2 Constructing GLMs](#node-sx55yiu) | [▶ Video 2](https://www.youtube.com/watch?v=Y9o39MwRPgE)<br><sub>Tự học CS229 (3, P2): Làm sao suy ra hồi quy tuyến tính và logistic từ GLM?</sub> |
| 3 | [Section 3.2.1 Ordinary Least Squares](#node-vvny8h9) |  |

---

<a id="node-5w8gi2i"></a>

<br>

<a id="node-tr0tn5d"></a>

## Chapter 3 Generalized Linear Models

> ▶ **Video 1/2** bắt đầu ở note này (note 1/3) · [Video 2 ↓](#node-sx55yiu) · [🗺️ Bản đồ](#ban-do)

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

> ▶ **Video 2/2** bắt đầu ở note này (note 2/3) · [↑ Video 1](#node-tr0tn5d) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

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

<p align="center"><kbd><img src="assets/bjcwum1trks.png" width="80%"></kbd></p>

<br>

