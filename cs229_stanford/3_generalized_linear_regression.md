# 3. Generalized Linear Regression

📊 **Progress:** `1` Notes | `5` Screenshots | `1` AI Reviews

---
<a id="node-5w8gi2i"></a>

<br>

<a id="node-tr0tn5d"></a>

## Chapter 3 Generalized Linear Models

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

