# Ps1

📊 **Progress:** `4` Notes | `9` Screenshots | `3` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**4 note · 2 video** — mỗi video thường giảng vài note liền nhau, bắt đầu ở note có ▶. Bấm tên note để nhảy tới.

| # | Ghi chú | Video |
|:-:|:--|:--|
| 1 | [Linear Classifiers Logistic Regression and GDA](#node-0pvbfce) | [▶ Video 1](https://youtu.be/G3GpchlN0EI)<br><sub>Tự học CS229 (PS1, P1): Làm sao chứng minh hàm loss của Logistic Regression là hàm lồi?</sub> |
| 2 | [Logistic Regression via Newton's Method](#node-q2j3572) | [▶ Video 2](https://www.youtube.com/watch?v=TxZgQQbUmhA)<br><sub>Tự học CS229 (PS1, P2): Newton's method cho logistic regression: từ công thức đến code NumPy</sub> |
| 3 | [Gaussian Discriminant Analysis MLE](#node-k81z7g3) |  |
| 4 | [GDA Maximum Likelihood Estimation](#node-tklumm5) |  |

---

<a id="node-g24r6xu"></a>

<br>

<a id="node-0pvbfce"></a>

## Linear Classifiers Logistic Regression and GDA

> ▶ **Video 1/2** bắt đầu ở note này (note 1/4) · [Video 2 ↓](#node-q2j3572) · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/f41ab2xntgg.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zk9on9gu6a.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/iw77tlfuss.png" width="80%"></kbd></p>

> [!NOTE]
> Xây dựng lại hàm J(𝛉):
>
> Trước tiên, ôn lại logistic regression model:
>
>
>
> 𝐱1, 𝐱2,...𝐱n là vector đã biết
>
>
>
> y1,y2,....yn là observed values của Y1,Y2,...độc lập, \~ Bern(σ(𝛉ᵀ𝐱i))
>
>
>
> ---
>
>
>
> Joint pmf của Y1, Y2,....:
>
>
>
> P(Y1=y1,Y2=y2,...Yn=yn|𝐱1,𝐱2,..., 𝛉) = Πi P(Yi=yi|𝐱i, 𝛉)
>
>
>
> = Πi P(Yi=yi|𝐱i, 𝛉) = Πi \[σ(𝛉ᵀ𝐱i)^yi\] \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)
>
>
>
> Lắp data vào thì có hàm chỉ còn theo 𝛉, chính là likelihood function:
>
>
>
> L(𝛉|𝒟) = Πi \[σ(𝛉ᵀ𝐱i)^yi\] \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)
>
>
>
> ---
>
>
>
> Maximize likelihood tương đương maximize log likelihood:
>
>
>
> l(𝛉) = log L(𝛉|𝒟) = l(𝛉) = log \[Πi \[σ(𝛉ᵀ𝐱i)^yi\] \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)\]
>
>
>
> = Σi log \[\[σ(𝛉ᵀ𝐱i)^yi\] \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)\]
>
>
>
> = Σi {log \[σ(𝛉ᵀ𝐱i)^yi\] + log \[1-σ(𝛉ᵀ𝐱i)\]^(1-yi)}
>
>
>
> = Σi {yi log \[σ(𝛉ᵀ𝐱i)\] + (1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]}
>
>
>
> ---
>
>
>
> Maximize log likelihood lại tương đương minimize negative log likelihood:
>
>
>
> Negative log likelihood: - Σi {yi log \[σ(𝛉ᵀ𝐱i)\] + (1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]}
>
>
>
> (Đây cũng là binary cross entropy loss function)
>
>
>
> Nhân với 1/n ta có hàm J:
>
>
>
> J(𝛉) = -(1/n) Σi {yi log \[σ(𝛉ᵀ𝐱i)\] + (1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]}
>
>
>
> ---
>
>
>
> Kế hoạch: Hessian của J, tức ∇²J(𝛉) chính là matrix đạo hàm cấp hai của J(𝛉), và cũng là matrix đạo hàm cấp 1 (gọi là Jacobian) của hàm ∇J(𝛉). Nên ta sẽ đi tìm gradient ∇J(𝛉), rồi tìm Jacobian của nó, thì chính là Hessian của J.
>
>
>
> Trong note này, mình sẽ thử làm theo lối sau: vector hóa (vectorization) hàm J, rồi dùng cách làm vi phân để tìm ∇J và ∇²J.
>
>
>
> ---
>
>
>
>
>
> Vectorization J(𝛉): (thể hiện nó vector matrix)
>
>
>
> J(𝛉) = c Σi {yi log \[σ(𝛉ᵀ𝐱i)\]} + c Σi {(1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]}
>
>
>
> Xét Σi {yi log \[σ(𝛉ᵀ𝐱i)\]} = 𝐲ᵀ log\[σ(𝐗𝛉)\]
>
>
>
> Xét Σi {(1-yi) log \[1-σ(𝛉ᵀ𝐱i)\]} = (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> Vậy J(𝛉) = c 𝐲ᵀlog\[σ(𝐗𝛉)\] + c(𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> (ở đâu ra cái này mình có giải thích chi tiết trong video)
>
>
>
> ---
>
>
>
> Tiếp, theo cách làm vi phân để tìm ∇J. Nguyên tắc là thế này: với f(𝐱) là hàm vector → scalar, thì 𝐱 là vector, nên d𝐱 cũng là vector, và f là scalar nên df cũng là scalar. Và nguyên tắc của đạo hàm là df = linear operator act on d𝐱, thì trong trường hợp này, linear operator act on vector d𝐱 để ra được scalar df thì chỉ có thể là tích vô hướng của d𝐱 với vector nào đó, và vector đó chính là gradient. Nên chỉ cần đưa df về dạng vector nào đó tích vô hướng với d𝐱 thì vector đó chính là gradient.
>
>
>
> Và một ý quan trọng: trong quá trình đó, ta có thể bỏ các term bậc cao, ví dụ d𝐱ᵀ𝛉d𝐱. Đây cũng là lí do mà khi bên dưới ở chỗ d𝐮 = log (𝐡 + d𝐡) - log 𝐡 ≈ \[dh1/h1, dh2/h2,...\]ᵀ, mình dùng log(1 + ε) ≈ ε
>
>
>
> ---
>
>
>
> Đặt c = -1/n
>
>
>
> J(𝛉) = c \[𝐲ᵀlog\[σ(𝐗𝛉)\] + (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> Đặt g(𝛉) = 𝐲ᵀlog\[σ(𝐗𝛉)\], q(𝛉) = \[(𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> Ta đi tìm đạo hàm theo 𝛉 của từng hàm.
>
>
>
> (đây là điểm trong video mình đã kết luận rằng không cần thiết, cứ làm luôn một lần cũng được, khỏi phải tách)
>
>
>
> ---
>
> ∇\[g(𝛉)\]:
>
>
>
> như đã nói, ta cũng cố đưa về kết quả dg = \[vector nào đó\]ᵀ d𝛉, trong video, lúc đầu cố làm với 𝛉 ngay (nhưng bế tắc, sau đó nghĩ đến việc đặt biết trung gian, là bước đi hợp lí hơn)
>
>
>
> Đặt, 𝐯 = 𝐗𝛉, 𝐡 = σ(𝐗𝛉) = σ(𝐯), 𝐮 = log\[σ(𝐗𝛉)\] = log 𝐡, g = 𝐲ᵀ𝐮
>
>
>
> dg = g(𝐮 + d𝐮) - g(𝐮) = 𝐲ᵀd𝐮
>
>
>
> d𝐮 = log (𝐡 + d𝐡) - log 𝐡 ≈ \[dh1/h1, dh2/h2,...\]ᵀ
>
>
>
> ⇒ dg = y1 × dh1/h1 + y2 × dh2/h2 + ....
>
>
>
> = (y1/h1) dh1 + (y2/h2) dh2 + ...
>
>
>
> = Σi (yi/hi) dhi
>
>
>
> Việc tiếp theo là tìm dhi?
>
>
>
> hi = σ(vi) ⇒ dhi = σ'(vi) dvi
>
>
>
> ..= Σi (yi/hi) σ'(vi) dvi
>
>
>
> Việc tiếp theo là tìm dvi?
>
>
>
> vi = 𝛉ᵀ𝐱i ⇒ dvi = (𝛉+d𝛉)ᵀ𝐱i - 𝛉ᵀ𝐱i = 𝛉ᵀ𝐱i + d𝛉ᵀ𝐱i - 𝛉ᵀ𝐱i = d𝛉ᵀ𝐱i = 𝐱iᵀd𝛉
>
>
>
> ..= Σi (yi/hi) σ'(vi) 𝐱iᵀd𝛉
>
>
>
> Tới đây ta đã có: dg = Σi (yi/hi) σ'(vi) 𝐱iᵀd𝛉
>
>
>
> = Σi (yi/σ(𝛉ᵀ𝐱i)) σ(𝛉ᵀ𝐱i)(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀd𝛉
>
>
>
> = Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀd𝛉
>
>
>
> = y1(1- σ(𝛉ᵀ𝐱1)) 𝐱1ᵀd𝛉 + y2(1- σ(𝛉ᵀ𝐱2)) 𝐱2ᵀd𝛉 + ...
>
>
>
> = \[y1(1- σ(𝛉ᵀ𝐱1)) 𝐱1 + y2(1- σ(𝛉ᵀ𝐱2)) 𝐱2 + ...\]ᵀ d𝛉
>
>
>
> (Khúc này cố gắng thử xem có thể thu gọn cái này thành dạng matrix x vector gì đó ko, tức là bỏ cái sum đi, nhưng mà ko được, nên tạm dừng ở đây, để đi tính ∇q(𝛉).
>
>
>
> Tuy vậy cũng đã làm xong: vì dg = Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀd𝛉, đưa d𝛉 ra làm thừa số chung, ta có:
>
>
>
> = \[Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀ\]d𝛉
>
>
>
> = \[Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱i\]ᵀd𝛉 (dưa dấu transpose ra, ý là kiểu như: (aᵀ + bᵀ) = (a + b)ᵀ
>
>
>
> Tới đây ta đã có dạng dg = \[vector nào đó\]ᵀd𝛉 nên vector đó, Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱i, chính là gradient.
>
>
>
> ∇g(𝛉) = \[Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱i\]
>
>
>
> ---
>
>
>
> Xét ∇q(𝛉) với q = (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> Có kinh nghiệm rồi, làm tương tự thôi, đặt biến trung gian:
>
>
>
> 𝐯 = 𝐗𝛉
>
>
>
> 𝐡 = σ(𝐗𝛉) = σ(𝐯)
>
>
>
> 𝐫 = 𝟏-σ(𝐗𝛉) = 𝟏 - 𝐡
>
>
>
> 𝐤 = log\[𝟏-σ(𝐗𝛉)\] = log 𝐫
>
>
>
> ⇒ q = (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\] = (𝟏-𝐲)ᵀ𝐤
>
>
>
> ⇒ dq = (𝟏-𝐲)ᵀ(𝐤 + d𝐤) - (𝟏-𝐲)ᵀ𝐤 = (𝟏-𝐲)ᵀ𝐤 + (𝟏-𝐲)ᵀd𝐤 - (𝟏-𝐲)ᵀ𝐤
>
>
>
> = (𝟏-𝐲)ᵀd𝐤
>
>
>
> ---
>
>
>
> Tìm d𝐤?
>
>
>
> 𝐤 = log 𝐫 ⇒ d𝐤 = log (𝐫 + d𝐫) - log 𝐫
>
>
>
> = (dr1/r1, dr2/r2,....)ᵀ
>
>
>
> ⇒ dq = (𝟏-𝐲)ᵀd𝐤 = (1-y1) × dr1/r1 + (1-y2) × dr2/r2 + ...
>
>
>
> = Σi (1-yi) dri/ri = Σi \[(1-yi)/ri\] dri
>
>
>
> ---
>
>
>
> Đến đây cần tìm dri?
>
>
>
> ri = 1 - hi ⇒ dri = - dhi
>
>
>
> Đến đây cần tìm dhi?
>
>
>
> hi = σ(vi) ⇒ dhi = σ'(vi) dvi = σ(vi)\[1-σ(vi)\] dvi
>
>
>
>  .. dq = -Σi \[(1-yi)/ri\] σ(vi)\[1-σ(vi)\] dvi
>
>
>
>  Đến đây cần tìm dvi?
>
>
>
> vi(𝛉) = 𝛉ᵀ𝐱i ⇒ dvi = vi(𝛉+d𝛉) - vi(𝛉) = (𝛉+d𝛉)ᵀ𝐱i - 𝛉ᵀ𝐱i
>
>
>
> = 𝛉ᵀ𝐱i + d𝛉ᵀ𝐱i - 𝛉ᵀ𝐱i = d𝛉ᵀ𝐱i = 𝐱iᵀd𝛉
>
>
>
> .. ⇒ dq = -Σi \[(1-yi)/ri\] σ(vi)\[1-σ(vi)\] 𝐱iᵀd𝛉
>
>
>
> = -Σi \[(1-yi)/(1 - σ(vi))\] σ(vi)\[1-σ(vi)\] 𝐱iᵀd𝛉
>
>
>
> = -Σi (1-yi) σ(vi) 𝐱iᵀd𝛉
>
>
>
> Vậy, ta có:
>
>
>
> dq = -Σi (1-yi) σ(vi) 𝐱iᵀd𝛉 = \[-Σi (1-yi) σ(vi) 𝐱iᵀ\]d𝛉 = \[-Σi (1-yi) σ(vi) 𝐱i\]ᵀd𝛉
>
>
>
> ⇒ ∇q(𝛉) = -Σi (1-yi) σ(vi) 𝐱i
>
>
>
> ---
>
>
>
>  Quay lại hàm J, ở đây có thể dùng ∇J = c ∇g + c ∇q luôn, nhưng khúc này mình lại xài dg, dq, để có dJ, thật ra hơi thừa chỗ này.
>
>
>
> J(𝛉) = c \[𝐲ᵀlog\[σ(𝐗𝛉)\] + (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
>  g = 𝐲ᵀlog\[σ(𝐗𝛉)\]; q = (𝟏-𝐲)ᵀlog\[𝟏-σ(𝐗𝛉)\]
>
>
>
> dg = Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀd𝛉
>
>
>
> dq = -Σi (1-yi) σ(vi) 𝐱iᵀd𝛉
>
>
>
> dJ = c(dg + dq) = c(Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀd𝛉 -Σi (1-yi) σ(vi) 𝐱iᵀd𝛉)
>
>
>
> = c\[Σi yi(1- σ(𝛉ᵀ𝐱i)) 𝐱iᵀ - Σi (1-yi) σ(vi) 𝐱iᵀ\]d𝛉
>
>
>
> dJ = c \[𝐗ᵀ(𝐲 - 𝐡)\]ᵀd𝛉
>
>
>
> ⇒ ∇J(𝛉) = c𝐗ᵀ(𝐲 - σ(𝐗𝛉))
>
>
>
> ---
>
>
>
> Đi tìm Jacobian của hàm vector - vector ∇J(𝛉), nó cũng chỉ là 1 hàm số thôi
>
>
>
> Đặt 𝐯 = 𝐗𝛉
>
>
>
> 𝐡 = σ(𝐗𝛉) = σ(𝐯)
>
>
>
> ∇J = c𝐗ᵀ(𝐲 - 𝐡)
>
>
>
> d∇J = ∇J(𝐡 + d𝐡) - ∇J(𝐡)
>
>
>
> = c𝐗ᵀ(𝐲 - (𝐡 + d𝐡)) - c𝐗ᵀ(𝐲 - 𝐡)
>
>
>
> = -c𝐗ᵀd𝐡
>
>
>
> d𝐡?
>
>
>
> 𝐡 = σ(𝐯) ⇒ d𝐡 = \[σ'(v1)dv1, σ'(v2)dv2,....\]ᵀ
>
>
>
> ⇒ d∇J = -c𝐗ᵀd𝐡
>
>
>
> = -c\[σ'(v1) dv1 𝐱1 + σ'(v2) dv2 𝐱2 + ... \]
>
>
>
> = -c Σi σ'(vi) dvi 𝐱i
>
>
>
> dvi?
>
>
>
> vi = 𝛉ᵀ𝐱i ⇒ dvi = (𝛉+d𝛉)ᵀ𝐱i - 𝛉ᵀ𝐱i = d𝛉ᵀ𝐱i = 𝐱iᵀd𝛉
>
>
>
> ⇒ d∇J = -c Σi σ'(vi) 𝐱iᵀd𝛉 𝐱i
>
>
>
> = -c Σi σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] 𝐱iᵀd𝛉 𝐱i
>
>
>
> = -c Σi σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] 𝐱i𝐱iᵀd𝛉
>
>
>
> ⇒ Hessian = -c Σi σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] 𝐱i𝐱iᵀ
>
>
>
> = (1/n) Σi σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] 𝐱i𝐱iᵀ
>
>
>
> ---
>
>
>
> Chứng minh Hessian positive semi definite:
>
>
>
> zᵀAz ≥ 0 với mọi z ⇒ A p.s.d
>
>
>
> Xét 𝐳ᵀ\[(1/n) Σi σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] 𝐱i𝐱iᵀ\]𝐳
>
>
>
> = 𝐳ᵀ\[(1/n) Σi αi 𝐱i𝐱iᵀ\]𝐳 (với αi = σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\])
>
>
>
> = (1/n)𝐳ᵀ\[ Σi αi 𝐱i𝐱iᵀ𝐳\]
>
>
>
> = (1/n) Σi αi𝐳ᵀ𝐱i𝐱iᵀ𝐳 ≥ 0 với mọi 𝐳?
>
>
>
> αi = σ(𝛉ᵀ𝐱i)\[1-σ(𝛉ᵀ𝐱i)\] ≥ 0 do 0 &lt; σ(𝛉ᵀ𝐱i) &lt; 1
>
>
>
> Xét 𝐳ᵀ𝐱i𝐱iᵀ𝐳 = (𝐳ᵀ𝐱i) (𝐱iᵀ𝐳) = (𝐱iᵀ𝐳)² ≥ 0
>
>
>
> ⇒ αi𝐳ᵀ𝐱i𝐱iᵀ𝐳 ≥ 0 với i
>
>
>
> ⇒ Σi αi𝐳ᵀ𝐱i𝐱iᵀ𝐳 ≥ 0 với mọi 𝐳
>
>
>
> ⇒ (1/n) Σi αi𝐳ᵀ𝐱i𝐱iᵀ𝐳 ≥ 0 với mọi 𝐳
>
>
>
> ⇒ 𝐳ᵀ ∇²J(𝛉) 𝐳 ≥ 0 với mọi 𝐳 ⇒ ∇²J(𝛉) positive semi definite

📹 [Xem video trên YouTube](https://youtu.be/G3GpchlN0EI)

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, tự xây dựng lại toàn bộ từ hàm log-likelihood đến gradient, Hessian bằng phương pháp vi phân (differential) và chứng minh hoàn chỉnh tính bán xác định dương.
>
> **✓ Strengths**
> - Diễn giải mạch lạc nguồn gốc của hàm mất mát logistic regression từ nguyên lý Maximum Likelihood Estimation (MLE).
> - Sử dụng phương pháp vi phân cấp một và cấp hai (differential approach) rất thông minh và biến đổi chính xác đại số ma trận/vector.
> - Chứng minh chặt chẽ Hessian là ma trận bán xác định dương (PSD) thông qua dạng toàn phương z^T H z >= 0.
>
> **💡 Deeper notes**
> - Hessian có thể được thu gọn ở dạng ma trận thuần túy: H = (1/n) X^T D X, với D là ma trận đường chéo có D_ii = σ(θ^T x_i)(1 - σ(θ^T x_i)). Khi đó z^T H z = (1/n) (Xz)^T D (Xz) >= 0 ngay lập tức vì D có các phần tử trên đường chéo luôn dương.
> - Ở bước vi phân vi = x_i^T θ, quy ước x_i là vector cột thì dòng thứ i của ma trận X là x_i^T (tức X ∈ R^{n × d}).

<br>

<a id="node-q2j3572"></a>

### Logistic Regression via Newton's Method

> ▶ **Video 2/2** bắt đầu ở note này (note 2/4) · [↑ Video 1](#node-0pvbfce) · không còn video nào bắt đầu ở phía dưới · [🗺️ Bản đồ](#ban-do)

<p align="center"><kbd><img src="assets/s4c07jdxrcq.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/3fmixv4vswy.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/afu05q45ws.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/sqxa5qh7wol.png" width="80%"></kbd></p>

> [!NOTE]
> Đề bài (câu b):
>
>
>
> Cài logistic regression, huấn luyện bằng Newton's method. Bắt đầu từ 𝛉 = 0, chạy tới vòng đầu tiên k mà ‖𝛉k − 𝛉\_k-1‖ &lt; ε = 10⁻⁵. Lưu xác suất dự đoán trên tập validation ra file, vẽ dữ liệu validation cùng đường phân chia (chỗ p(y|𝐱) = 0.5).
>
>
>
> ---
>
>
>
> Kết quả:
>
>
>
> ds1: 8 vòng Newton, 𝛉\* = \[−2.40860, 1.03437, 0.24481\], độ chính xác trên validation 0.83
>
>
>
> ds2: 6 vòng Newton, 𝛉\* = \[−2.09729, 0.86658, 0.82840\], độ chính xác trên validation 0.86
>
>
>
> Hình ds1 và ds2: xem phần Ảnh thêm.
>
>
>
> Ta sẽ kiểm tra bằng 4 cách:
>
>
>
> \- Loss J giảm đều qua từng vòng rồi đứng yên.
>
>
>
> \- Chuẩn gradient tại 𝛉\* về gần 0 (3.9 × 10⁻¹¹ ở ds1), tức 𝛉\* là điểm cực tiểu.
>
>
>
> \- Decision boundary trên hình tách hai nhóm hợp lý.
>
>
>
> \- 𝛉\* trùng với scikit-learn tới 5 chữ số (`np.allclose` ra `True`).
>
>
>
> Đây cũng là dịp để thấy tận mắt cái gọi là quadraric convergence trong sách boyd và nocedal đã học: chuẩn gradient ở ds1 mấy vòng cuối là 3.2 × 10⁻² → 1.7 × 10⁻³ → 4.9 × 10⁻⁶ → 3.9 × 10⁻¹¹. Mỗi vòng số chữ số 0 gần như gấp đôi: (1.7 × 10⁻³)² ≈ 3 × 10⁻⁶. Đó là hội tụ bậc hai của Newton.
>
>
>
> ---
>
>
>
> Hàm fit, giải thích từng đoạn
>
>
>
> Bước 1: Khởi tạo
>
> `d = x.shape[1]` → d = số đặc trưng, kể cả cột 1 của hệ số chặn (= 3)
>
> `n = x.shape[0]` → n = số mẫu (= 800)
>
> `self.theta = np.zeros(d)` → đề bắt đầu từ 𝛉 = 0
>
>
>
> Bước 2: Vòng lặp và điều kiện dừng
>
> `while iterations == 0 or np.linalg.norm(self.theta - theta_old, ord=1) > self.eps:`
>
> Lúc đầu 𝛉 và 𝛉\_old đều bằng 0, nên ‖𝛉 − 𝛉\_old‖ = 0. Không có `iterations == 0` thì vòng lặp không chạy lần nào. `ord=1` là chuẩn L1, đúng như đề.
>
>
>
> Bước 3: Hessian, H = (1/n) Σᵢ σ(𝛉ᵀ𝐱ᵢ)\[1 − σ(𝛉ᵀ𝐱ᵢ)\] 𝐱ᵢ𝐱ᵢᵀ
>
> `H = np.zeros((d, d))`
>
> `for x_i in x:`
>
> `s_i = self.sigmoid(np.dot(self.theta, x_i))` → σ(𝛉ᵀ𝐱ᵢ)
>
> `H = H + s_i * (1 - s_i) * np.outer(x_i, x_i)` → σ(1−σ) 𝐱ᵢ𝐱ᵢᵀ, một ma trận d×d
>
> `H = H / n`
>
>
>
> Đại khái là ta lặp qua từng mẫu, đúng theo dấu Σ, để thấy mỗi mẫu đóng góp một ma trận 𝐱ᵢ𝐱ᵢᵀ (tích ngoài, `np.outer`). Vì σ(1−σ) &gt; 0 và nên H xác định dương, khả nghịch, và bước Newton luôn đi về phía cực tiểu.
>
>
>
> Bước 4: Gradient, ∇J(𝛉) = −(1/n) 𝐗ᵀ(𝐲 − σ(𝐗𝛉))
>
> `gradient = (-1) * x.T @ (y - self.sigmoid(x @ self.theta)) / n`
>
> Chỗ này viết dạng ma trận: `x @ self.theta` tính 𝛉ᵀ𝐱ᵢ cho cả 800 mẫu một lúc. 𝐲 − σ(𝐗𝛉) là sai số của từng mẫu, nhân 𝐗ᵀ là cộng dồn sai số theo từng đặc trưng.
>
>
>
> Bước 5: Newton, 𝛉 ← 𝛉 − H⁻¹∇J(𝛉)
>
> `newton_step = - np.linalg.inv(H) @ gradient`
>
> `theta_old = self.theta`
>
> `self.theta = self.theta + newton_step`
>
>
>
> Gradient cho biết hướng, Hessian cho biết độ cong, nên Newton biết bước bao xa. Vì vậy chỉ cần vài vòng, còn gradient descent phải hàng trăm vòng.
>
>
>
> Bước 6: Loss (chỉ để in ra theo dõi): J(𝛉) = −(1/n)\[𝐲ᵀ log σ(𝐗𝛉) + (𝟏 − 𝐲)ᵀ log(𝟏 − σ(𝐗𝛉))\]
>
> `p = np.clip(self.sigmoid(x @ self.theta), 1e-15, 1 - 1e-15)`
>
> `J = (-1/n) * (y.T @ np.log(p) + (np.ones(n) - y).T @ np.log(np.ones(n) - p))`
>
>
>
> ---
>
> Chỗ nào mình tự làm, chỗ nào nhờ AI:
>
>
>
> Tự làm: đọc đề, viết công thức Hessian, gradient, bước Newton, điều kiện dừng; dịch công thức ra code trong `fit`; viết `predict` và `main`.
>
>
>
> Hỏi AI (Claude), đều là công cụ và cú pháp:
>
>
>
> Chia file nháp thành ô bằng `# %%` để Shift+Enter chạy từng ô như Jupyter. - In chữ kèm giá trị (f-string), hàm tính rank, tạo ma trận 0 (`np.zeros((d, d))`, hai lớp ngoặc).
>
>
>
> Đọc vài lỗi: quên `self`, `save_path=None`, terminal đứng sai thư mục.
>
>
>
> Lỗi kích thước (3,) với (800,): AI chỉ ra lỗi nằm ở dòng loss, mình tự nghĩ ra vector số 1 phải dài bao nhiêu.
>
>
>
> Vì sao J ra NaN, cách kẹp bằng `np.clip`.
>
>
>
> Cách kiểm chứng bằng scikit-learn.
>
>
>
> ---
>
>
>
> Lỗi đã mắc để bạn rút kinh nghiệm:
>
>
>
> Lỗi 1: `NameError: util is not defined`: chạy ô thứ hai trước ô import. Sửa: chạy ô import trước (Run Above).
>
>
>
> Lỗi 2: `TypeError: takes 1 positional argument but 2 were given`: method trong class quên `self`. Sửa: `def sigmoid(self, u)`.
>
>
>
> Lỗi 3: `shapes (3,) (800,)`: viết `np.ones(d)` trong loss, mà vector số 1 phải dài bằng 𝐲. Sửa: `np.ones(n)`.
>
>
>
> Lỗi 4: J ra NaN mấy vòng cuối: máy làm tròn σ thành đúng 1.0 → log(0) = −∞ → 0 × (−∞) = NaN. Toán đúng, chỉ là máy làm tròn.
>
>
>
> Sửa: `np.clip(p, 1e-15, 1 - 1e-15)`.
>
>
>
> Lỗi 5: `'NoneType' object has no attribute 'write'`: `util.plot` luôn lưu hình, mà mình đưa `save_path=None`. Sửa: đưa tên file `.png`.
>
>
>
> Lỗi 6: `FileNotFoundError: ds1_train.csv`: terminal đứng ở thư mục khác. Sửa: chạy trong đúng thư mục chứa file.
>
>
>
> Lỗi 7: Ngoặc trong `while`: `(iterations == 0 or norm) > eps` chạy đúng nhờ may (True = 1, `or` trả về giá trị). Sửa: bỏ ngoặc.
>
>
>
> Bài học lớn nhất: đọc dòng cuối của lỗi trước, rồi in `.shape` của mọi thứ ra. Một nửa lỗi NumPy là lỗi kích thước.
>
>
>
> ---
>
> Code gọn trên GitHub: https://github.com/johntran-android/ml-from-scratch/tree/main/logistic-regression

📹 [Xem video trên YouTube](https://www.youtube.com/watch?v=TxZgQQbUmhA)

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, chi tiết và thể hiện sự hiểu sâu sắc từ khâu toán học, lập trình vectorized/numerical stability cho tới quan sát thực nghiệm về hội tụ bậc hai.
>
> **🟡 Minor issues**
>
> **1.** *"Vì σ(1−σ) > 0 nên H xác định dương, khả nghịch"*
>
> Về mặt chặt chẽ toán học, σ(1−σ) > 0 chỉ đảm bảo H là ma trận bán xác định dương (positive semi-definite). Để H thực sự xác định dương và khả nghịch, tập dữ liệu đầu vào X còn cần thoả mãn điều kiện đủ hạng cột (full column rank, rank(X) = d).
>
>
> **✓ Strengths**
> - Thực hiện trọn vẹn và chính xác tất cả các yêu cầu của bài tập: cài đặt Newton's method, chuẩn dừng L1, vẽ đường ranh giới quyết định chuẩn xác trên hai tập dữ liệu.
> - Quan sát thực nghiệm rất trực quan và đúng bản chất về tốc độ hội tụ bậc hai (quadratic convergence) của Newton's method thông qua độ giảm của chuẩn gradient.
> - Ghi chép debug rất thực tế và giá trị về các vấn đề phổ biến như underflow/overflow log (dùng np.clip), vectorization và kiểm tra kích thước ma trận.
>
> **💡 Deeper notes**
> - Hessian có thể được viết gọn dưới dạng ma trận mà không cần vòng lặp for: H = (1/n) * X.T @ S @ X, trong đó S là ma trận đường chéo với các phần tử s_i * (1 - s_i), giúp tăng tốc độ tính toán khi n lớn.

**🔗 See also:** [Section 2.3 Newton's Method](./2_classification_and_logistic_regression.md#node-5dco4w1)

<br>

<a id="node-k81z7g3"></a>

#### Gaussian Discriminant Analysis MLE

<p align="center"><kbd><img src="assets/3k5ji92t4cf.png" width="80%"></kbd></p>

> [!NOTE]
> p(Y=1|𝐱; 𝛉) = p(𝐱|y=1)p(y=1)/p(𝐱)
>
>
>
> = 𝒩(𝐱|𝛍1, 𝚺) Bern(y|φ)|y=1/p(𝐱)
>
>
>
> = (1/√2π)^D (1/√|𝚺|) exp\[-(1/2)(𝐱-𝛍1)ᵀ𝚺⁻¹(𝐱-𝛍1)\] φ / p(𝐱)
>
>
>
> Tương tự:
>
>
>
> p(Y=0|𝐱; 𝛉) = (1/√2π)^D (1/√|𝚺|) exp\[-(1/2)(𝐱-𝛍0)ᵀ𝚺⁻¹(𝐱-𝛍0)\] (1-φ) / p(𝐱)
>
>
>
> Chia (1) cho (2) vế theo vế:
>
>
>
> p(Y=1|𝐱; 𝛉)/p(Y=0|𝐱; 𝛉)
>
>
>
> = {exp\[-(1/2)(𝐱-𝛍1)ᵀ𝚺⁻¹(𝐱-𝛍1)\] φ} / {exp\[-(1/2)(𝐱-𝛍0)ᵀ𝚺⁻¹(𝐱-𝛍0)\] (1-φ)}
>
>
>
> ⇔ p(Y=1|𝐱; 𝛉)/\[1-p(Y=1|𝐱; 𝛉)\] = exp{-(1/2)\[(𝐱-𝛍1)ᵀ𝚺⁻¹(𝐱-𝛍1) - (𝐱-𝛍0)ᵀ𝚺⁻¹(𝐱-𝛍0)\]} \[φ/(1-φ)\]
>
>
>
> ⇔ p(Y=1|𝐱; 𝛉)/\[1-p(Y=1|𝐱; 𝛉)\]
>
>
>
> = exp{-(1/2)\[(𝐱-𝛍1)ᵀ𝚺⁻¹(𝐱-𝛍1) - (𝐱-𝛍0)ᵀ𝚺⁻¹(𝐱-𝛍0)\]} \[φ/(1-φ)\]
>
>
>
> = exp{-(1/2)\[𝐱ᵀ𝚺⁻¹𝐱-𝛍1ᵀ𝚺⁻¹𝐱-𝐱ᵀ𝚺⁻¹𝛍1+𝛍1ᵀ𝚺⁻¹𝛍1-(𝐱ᵀ𝚺⁻¹𝐱-𝛍0ᵀ𝚺⁻¹𝐱-𝐱ᵀ𝚺⁻¹𝛍0+𝛍0ᵀ𝚺⁻¹𝛍0)} \[φ/(1-φ)\]
>
>
>
> = exp{-(1/2)\[𝐱ᵀ𝚺⁻¹𝐱-𝛍1ᵀ𝚺⁻¹𝐱-𝐱ᵀ𝚺⁻¹𝛍1+𝛍1ᵀ𝚺⁻¹𝛍1-𝐱ᵀ𝚺⁻¹𝐱+𝛍0ᵀ𝚺⁻¹𝐱+𝐱ᵀ𝚺⁻¹𝛍0-𝛍0ᵀ𝚺⁻¹𝛍0)} \[φ/(1-φ)\]
>
>
>
> = exp{-(1/2)\[𝐱ᵀ𝚺⁻¹𝐱-𝐱ᵀ𝚺⁻¹𝐱-2𝛍1ᵀ𝚺⁻¹𝐱+2𝛍0ᵀ𝚺⁻¹𝐱+𝛍1ᵀ𝚺⁻¹𝛍1-𝛍0ᵀ𝚺⁻¹𝛍0\]} \[φ/(1-φ)\]
>
>
>
> 𝐱ᵀ𝚺⁻¹𝐱 và -𝐱ᵀ𝚺⁻¹𝐱 triệt tiêu nhau ⇒ đây là mấu chốt giúp trong exp{.} chỉ còn hàm tuyến tính theo 𝐱
>
>
>
> = exp{-(1/2)\[-2(𝛍1-𝛍0)ᵀ𝚺⁻¹𝐱+𝛍1ᵀ𝚺⁻¹𝛍1-𝛍0ᵀ𝚺⁻¹𝛍0\]} \[φ/(1-φ)\]
>
>
>
> = exp{(𝛍1-𝛍0)ᵀ𝚺⁻¹𝐱-(1/2)\[𝛍1ᵀ𝚺⁻¹𝛍1-𝛍0ᵀ𝚺⁻¹𝛍0\]} \[φ/(1-φ)\]
>
>
>
> = exp{(𝛍1-𝛍0)ᵀ𝚺⁻¹𝐱-(1/2)\[𝛍1ᵀ𝚺⁻¹𝛍1-𝛍0ᵀ𝚺⁻¹𝛍0\]} exp log\[φ/(1-φ)\]
>
>
>
> = exp{(𝛍1-𝛍0)ᵀ𝚺⁻¹𝐱-(1/2)\[𝛍1ᵀ𝚺⁻¹𝛍1-𝛍0ᵀ𝚺⁻¹𝛍0\] +log\[φ/(1-φ)\]}
>
>
>
> Đặt (𝛍1-𝛍0)ᵀ𝚺⁻¹ = 𝛉ᵀ, -(1/2)\[𝛍1ᵀ𝚺⁻¹𝛍1-𝛍0ᵀ𝚺⁻¹𝛍0\] +log\[φ/(1-φ)\] = θ0
>
>
>
> ⇒ p(Y=1|𝐱; 𝛉)/\[1-p(Y=1|𝐱; 𝛉)\] = exp(𝛉ᵀ𝐱 + θ0)
>
>
>
> ⇔ p(Y=1|𝐱; 𝛉) = exp(𝛉ᵀ𝐱 + θ0)\[1-p(Y=1|𝐱; 𝛉)\]
>
>
>
> ⇔ p(Y=1|𝐱; 𝛉) = exp(𝛉ᵀ𝐱 + θ0)-p(Y=1|𝐱; 𝛉)exp(𝛉ᵀ𝐱 + θ0)
>
>
>
> ⇔ p(Y=1|𝐱; 𝛉) + p(Y=1|𝐱; 𝛉)exp(𝛉ᵀ𝐱 + θ0) = exp(𝛉ᵀ𝐱 + θ0)
>
>
>
> ⇔ p(Y=1|𝐱; 𝛉)\[1 + exp(𝛉ᵀ𝐱 + θ0)\] = exp(𝛉ᵀ𝐱 + θ0)
>
>
>
> ⇔ p(Y=1|𝐱; 𝛉) = exp(𝛉ᵀ𝐱 + θ0)/\[1 + exp(𝛉ᵀ𝐱 + θ0)\]
>
>
>
> ⇔ p(Y=1|𝐱; 𝛉) = 1/\[1 + 1/exp(𝛉ᵀ𝐱 + θ0)\]
>
>
>
> ⇔ p(Y=1|𝐱; 𝛉) = 1/\[1 + exp\[-(𝛉ᵀ𝐱 + θ0)\]\] = sigmoid(𝛉ᵀ𝐱 + θ0)
>
>
>
> Chứng minh xong.
>
>
>
> ---
>
>
>
> Và cũng do đó, Decision boundary của GDA:
>
>
>
> p(𝐱|y=1)p(y=1) = p(𝐱|y=0)p(y=0)
>
>
>
> ⇔ p(y=1|𝐱) = p(y=0|𝐱)
>
>
>
> ⇔ p(y=1|𝐱) = 0.5
>
>
>
> ⇔ sigmoid(𝛉ᵀ𝐱 + θ0) = 0.5
>
>
>
> ⇔ 𝛉ᵀ𝐱 + θ0 = 0 → phương trình của Decision Boundary

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú xuất sắc! Bạn đã thực hiện đầy đủ, chính xác từng bước biến đổi đại số từ định lý Bayes, triệt tiêu số hạng bậc hai đến việc rút ra dạng hàm sigmoid và phương trình đường quyết định tuyến tính.
>
> **✓ Strengths**
> - Khai triển và biến đổi đại số ma trận rất chi tiết, nhận diện chính xác việc xᵀΣ⁻¹x triệt tiêu do hai lớp dùng chung ma trận hiệp phương sai Σ.
> - Xác định tường minh biểu thức của θ và θ₀ dưới dạng hàm của các tham số φ, Σ, μ₀, μ₁.
> - Mở rộng đúng đắn ý nghĩa của hàm sigmoid về mặt hình học để chỉ ra phương trình siêu phẳng phân chia (decision boundary) θᵀx + θ₀ = 0.
>
> **💡 Deeper notes**
> - Trong phép biến đổi đối xứng xᵀΣ⁻¹μ = μᵀΣ⁻¹x, điều này ngầm định Σ (và do đó Σ⁻¹) là ma trận đối xứng thực.
> - Lưu ý nhỏ về ký hiệu: ở bước đầu ghi (1/√2π)^D thay vì (2π)^(-d/2) (tương ứng D là số chiều không gian d trong đề bài), nhưng hoàn toàn đúng về mặt toán học vì hằng số chuẩn hóa này triệt tiêu khi lập tỉ số.

**🔗 See also:** [Gaussian Discriminant Analysis MLE](./4_generative_learning_algorithm.md#node-ut6304c)

<br>

<a id="node-tklumm5"></a>

##### GDA Maximum Likelihood Estimation

<p align="center"><kbd><img src="assets/8w25xdq5j19.png" width="80%"></kbd></p>

> [!NOTE]
> Đã làm trong note của lecture note

**🔗 See also:** [Gaussian Discriminant Analysis MLE](./4_generative_learning_algorithm.md#node-ut6304c)

<br>

