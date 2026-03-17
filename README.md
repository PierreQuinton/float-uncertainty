# float-uncertainty
This is a small Rust training project about quantifying uncertainty on float numbers.

---
### Theory

A floating point number represent a quantity, it is an approximation of this quantity and cannot be
arbitrarily precise. A floating point number is made of a sign bit, few bits of exponent and the
rest is allocated to the significand precision. The amount allocated to each depends on the type of
float number, but roughly speaking, a float can represent numbers of the form
$x=\pm 1.a_1{}b\cdots{}a_k \times 2^{n}$ (the first part is in binary), where $a_i$ are bits of the significand precision, and $n$ is the exponent.

Any real number in the range $\Big[ x - u(x), x + u(x)\Big]$, with $u(x)=2^{n-k-1}$, would be rounded to the float $x$. We call $u(x)$ the uncertainty of $x$, because $0$ is special, we defien $u(0)=0$, and moreover the uncertainty is positive, so we have $u(-x)=u(x)$. In this project, we will represent a float by $x$ and $u$ its unsigned uncertainty in the tuple $(x, u)$. Now it is interesting to think about operations: Clearly, we do not want the uncertainty of $x_1+x_2$ to be $u(x_1+x_2)$, for instance, if $x_1=-x_2$, the only thing we know is that the represented real numbers are in the ranges $\Big[ x_1 - u(x_1), x_1 + u(x_1)\Big]$ and $\Big[ -x_1 - u(x_1), -x_1 + u(x_1)\Big]$, so the sum of those real numbers can be anything in $\Big[ - 2 u(x_1), 2 u(x_1)\Big]$, so the uncertainty is $2 u(x_1)$ which is very different from $0$. In general, we have $(x_1, u_1)+(x_2, u_2) = (x_1+ x_2, u_1, + u_2)$, and similarly, $(x_1, u_1)-(x_2, u_2) = (x_1 - x_2, u_1, + u_2)$.

For product, let us observe that $(x_1 \pm u_1)(x_2\pm u_2)=x_1 x_2 \pm x_1 u_2 \pm x_2 u_1 \pm u_1 u_2$. We will consider the term $u_1 u_2$ non-significative, this is because it will contribute to uncertainty only if $u_1$ and $u_2$ are large enough relative to $x_1$ and $x_2$. But in that case, we do detect that it is unsafe to use the number (more generaly, we only do order one approximation on operations). This means $(x_1, u_1)\times (x_2, u_2)=\big(x_1\times x_2, |x_1| u_1+|x_2| u_1\big)$.

Division is very sensitive, if $0$ is in the uncertainty interval of the denominator, then we have an explosion of uncertainty, and the only reasonable choice is $u=\infty$. Otherwise, if we compute $(x_1, u_1) / (x_2, u_2)$ and we have $u_2 < |x_2|$, then taking the order one Taylor approximation (w.r.t. $u_1$ and $u_2$) we get $\frac{x_1\pm u_1}{x_2\pm u_2}\approx \frac{x_1}{x_2} \pm \frac{u_1}{x_2}\pm\frac{u_2 x_1}{x_2^2}$. Therefore $(x_1, u_1) / (x_2, u_2)=\left(\frac{x_1}{x_2}, \frac{u_1}{|x_2|} + \frac{u_2 | x_1|}{x_2^2}\right)$.

Note that with both $\times$ and $/$, the interval is only approximated, and the approximations are only precise if the uncertainty are significantly smaller than the values. Still, the orders of magnitude provide some understanding of the uncertainty.

For a continuously differentiable function $f$, we have the first order Taylor approximation of $f$ at $x$ is $f(x\pm u)\approx f(x) \pm u f'(x)$, therefore we can define $f\big((x, u)\big) = \Big(f(x), u\big| f'(x)\big|\Big)$.


