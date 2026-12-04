
We saw how to compute time-ordered [[Interacting QFT#Vacuum state and correlation functions|corelation functions]] for interacting field. We can relate these to quantities we will measure later. What if instead of looking for an $n$-point correlation function, we asked about the probability amplitude for some given scenario.

# LSZ reduction:

Consider a two-particle interaction, and consider the amplitude squared of finding $n$ particles after interaction. In a [[Interacting QFT#Feynman diagrams|Feynman diagram]], ![[Scattering and LSZ 2026-12-04 15.26.54.excalidraw]]We prepare two particles for interaction using creation operators $\hat a_\underline{k}^\dagger$ at $t=-\infty$. After time evolution, we will use annihilation operators $a_\underline{k}$ to project onto an "out" state at $t=+\infty$.

Since we are in the interaction picture, $a_\underline{k},a_\underline{k}^\dagger$ will depend on $t$:$$\Large a_\underline{k}^\dagger(t)=\int d^3x e^{-i\omega_\underline{k}t+i\underline{k}\cdot\underline{x}}\left(\sqrt{\frac{\omega_\underline{k}}{2}}\phi_I\left(t,\underline{x}\right)-\frac{i}{\sqrt{2\omega_\underline{k}}}\partial_t\phi_I(t,\underline{x})\right)$$We use this to define early/late time creation operators:$$\Large a_\underline{k}^{\text{in}\dagger}=\lim_{t\to-\infty}a_\underline{k}^\dagger(t),\,\,a_\underline{k}^{\text{out}\dagger}=\lim_{t\to+\infty}a_\underline{k}^\dagger(t)$$

A scattering process where we get exactly $2$ particles our can therefore be calculated with the expression$$\Large\begin{aligned}
\langle \text{out}|\text{in}\rangle&=\langle 0|a_\underline{k_1'}^\text{out}a_\underline{k_2'}^\text{out}U(+\infty,-\infty)a_\underline{k_1}^{\text{in}\dagger}a_{\underline{k}_2}^{\text{in}\dagger}|0\rangle\\
&=\langle 0|T(a_\underline{k_1}^\text{out}a_\underline{k_2}^\text{out}U(+\infty,-\infty)a_\underline{k_1}^{\text{in}\dagger}a_\underline{k_2}^{\text{in}\dagger})|0\rangle
\end{aligned}$$, which we will be able to calculate after learning about LSZ.

First we must ask how $a_\underline{k}^\text{out}$ relates to $a_\underline{k}^\text{in}$:$$\Large\begin{aligned}
a_\underline{k}^{\text{out}\dagger}-a_\underline{k}^{\text{in}\dagger}&=\int_\Re dt\partial_ta_\underline{k}^\dagger(t)\\
&=-\frac{i}{\sqrt{2\omega_\underline{k}}}\int d^4x\,e^{i\underline{k}\cdot\underline{x}}(\partial_t^2-\underline{\nabla}^2+m^2)\phi_I(t,\underline{x})\\
_{\text{introducing }M=m+\mathcal{O}(\lambda)}&=-\frac{i}{\sqrt{2\omega_\underline{k}}}\int d^4x\,e^{i\underline{k}\cdot\underline{x}}(-\partial_\mu\partial^\mu+M^2)\phi_I(t,\underline{x})\\
\implies a_\underline{k}^\text{out}-a_\underline{k}^\text{in}&=\frac{i}{\sqrt{2\omega_\underline{k}}}\int d^4x\,e^{-i\underline{k}\cdot\underline{x}}(-\partial_\mu\partial^\mu+M^2)\phi_I(t,\underline{x})
\end{aligned}$$Note that if we were in the free theory, the integrand is identically zero due to the EOMs.

## S-matrix:
We will find a probability matrix that dictates the probability amplitudes of two particles with momentum $\underline{k}_1,\underline{k}_2$ interacting two produces two particles with momentum $\underline{k}_1',\underline{k}_2'$. Writing our correlator with creation/annihilation operators in terms of a time-ordered point function, we find this mess:

For general $n$ to $r$ processes, we find:$$\Large\begin{aligned}
\langle \text{out}|\text{in}\rangle&=\frac{i^{n+r}}{\sqrt{\prod_{i=1}^n2\omega_{\underline{k}_i}\prod_{j=1}^r2\omega_{\underline{k}_j}}}\int\prod_{i=1}^nd^4x_ie^{i\underline{k}_i\cdot\underline{x}_i}\int\prod_{j=1}^r d^4x_je^{-i\underline{k}_j\cdot\underline{x}_j}\\
&\cdot\prod_{i=1}^n(-\partial_i^2+M^2)\prod_{j=1}^r(-\partial_j^2+M^2)\langle \Omega|T(\phi(x_1)\dots\phi(x_n)\phi(x_1')\dots\phi(x_n'))|\Omega\rangle
\end{aligned}$$This is much easier to calculate in momentum space rather than position space, as the derivative operators will simplify nicely.