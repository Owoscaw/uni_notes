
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
We will find a probability matrix that dictates the probability amplitudes of two particles with momentum $\underline{k}_1,\underline{k}_2$ interacting two produces two particles with momentum $\underline{k}_1',\underline{k}_2'$. Writing our correlator with creation/annihilation operators in terms of a time-ordered point function, we find this mess:$$\begin{aligned}
\langle 0|T(a_{\underline{k}_1'}^\text{out}a_{\underline{k}_2'}^\text{out}U(+\infty,-\infty)a_{\underline{k}_1}^{\text{in}\dagger}a_{\underline{k}_2}^{\text{in\dagger}})|0\rangle&=\frac{i^4}{4\sqrt{\omega_{\underline{k}_1}\omega_{\underline{k}_2}\omega_{\underline{k}_3}\omega_{\underline{k}_4}}}\int d^4x_1\int d^4x_2\int d^4x_3\int d^4x_4\\
&\cdot (-\partial_1^2+M^2)(-\partial_2^2+M^2)(-\partial_{1'}^2+M^2)(-\partial_{2'}^2+M^2)\\
&\cdot \langle 0|T(\phi_I(x_1)\phi_I(x_2)U(+\infty,-\infty)\phi_I(x_1')\phi_I(x_2'))|0\rangle
\end{aligned}$$This is the LSZ reduction for $2\to2$ scattering. For general $n$ to $r$ processes, we find:$$\Large\begin{aligned}
\langle \text{out}|\text{in}\rangle&=\frac{i^{n+r}}{\sqrt{\prod_{i=1}^n2\omega_{\underline{k}_i}\prod_{j=1}^r2\omega_{\underline{k}_j}}}\int\prod_{i=1}^nd^4x_ie^{i\underline{k}_i\cdot\underline{x}_i}\int\prod_{j=1}^r d^4x_je^{-i\underline{k}_j\cdot\underline{x}_j}\\
&\cdot\prod_{i=1}^n(-\partial_i^2+M^2)\prod_{j=1}^r(-\partial_j^2+M^2)\langle \Omega|T(\phi(x_1)\dots\phi(x_n)\phi(x_1')\dots\phi(x_n'))|\Omega\rangle
\end{aligned}$$This is much easier to calculate in momentum space rather than position space, as the derivative operators will simplify nicely. First, we write the Fourier transformation of the time-ordered correlation function:$$\langle\small \Omega|T(\tilde\phi(k_1)\dots\tilde\phi(k_n)\tilde\phi(k_1')\dots\tilde\phi(k_r'))|\Omega\rangle=\int\prod_{i=1}^Nd^4x_i e^{ik_ix_i}\int\prod_{j=1}^rd^4x_j'e^{-ik_jx_j}\langle \Omega|T(\phi(x_1)\dots\phi(x_n)\phi(x_1')\dots\phi(x_r'))|\Omega\rangle$$This makes our LSZ formula:$$\begin{aligned}
\langle \text{out}|\text{in}\rangle&=\frac{i^{n+r}}{\sqrt{2\omega_{\underline{k}_1}\dots2\omega_{\underline{k}_n}2\omega_{\underline{k}_1'}\dots2\omega_{\underline{k}_r'}}}(k_1^2+M^2)\dots(k_n^2+M^2)(k_1'^2+M^2)\dots(k_r'^2+M^2)\\
&\cdot \langle \Omega|T(\tilde\phi(k_1)\dots\tilde\phi(k_n)\tilde\phi(k_1)\dots\tilde\phi(k_r'))|\Omega\rangle
\end{aligned}$$We see that to determine the S-matrix element, we compute the momentum space time-ordered correlation function, multiply by $k_i^2+M^2$ for each incoming particle and $k_i'^2+M^2$ for each outgoing particle, and place the momenta on-shell (solving EOMs). 

The (non-trivial) contribution to an S-matrix element is captured by connected Feynman diagrams. For $n\to r$ processes, we construct the S-matrix element by first computing connected contributions for $n'\leq n$ incoming particles and $r'\leq r$ outgoing particles. Next we sum over all products of connected contributions subject to the condition that the total incoming and outgoing particles are $n,r$ respectively. One term in the sum will come from the connected Feynman diagram, while other will come from disconnected diagrams. We focus on the contribution from connected diagrams.

# Scattering in $\phi^4$ theory:

Let us consider a $2\to2$ scattering in $\phi^4$ theory. To implement the LSZ formula, we first find the Fourier transform$$\small\langle \Omega|T(\tilde\phi(k_1)\tilde\phi(k_2)\tilde\phi(k_1')\tilde\phi(k_2'))|\Omega\rangle_\text{conn}=\int d^4x_1\int d^4x_2\int d^4x_1'\int d^4x_2'e^{i(k_1x_1+k_2x_2+k_1'x_1'+k_2'x_2')}\cdot\langle\Omega|T(\phi\dots)|\Omega\rangle_\text{conn}$$and expand in powers of $\lambda$. 

At leading order, we have four external points with no vertices. We have seen that it is not possible to draw a connected Feynman diagram with these external points, so we see no contribution at leading order to the connected time-ordered correlation function. It is still insightful to look at the $S$-matric contribution though:
> At leading order we expect the free theory result, so we find the $S$-matrix element to be:$$\Large\begin{aligned}
\langle \text{out}|\text{in}\rangle_\text{free}&=\langle 0|a_{\underline{k}_1'}a_{\underline{k}_2'}a_{\underline{k}_1}^\dagger a_{\underline{k}_2}^\dagger |0\rangle\\
&=(2\pi)^6(\delta^{(3)}(\underline{k}_1'-\underline{k}_1)\delta^{(3)}(\underline{k}_2'-\underline{k}_2)+\delta^{(3)}(\underline{k}_1'-\underline{k}_2)\delta^{(3)}(\underline{k}_2'-\underline{k}_1))
\end{aligned}$$
> We see that incoming momenta are equal to outgoing momenta, so the LSZ formula is not directly applicable.

At $\mathcal{O}(\lambda)$, we have a single connected Feynman diagram![[Scattering and LSZ 2026-12-08 21.31.06.excalidraw]], from which position-space Feynman rules dictate:$$\Large \langle \Omega|T(\phi(x_1)\dots\phi(x_2'))|\Omega\rangle_\text{conn}=-i\lambda\int d^4z G(x_1-z)\dots G(x_2'-z)+\mathcal{O}(\lambda^2)$$

We wish to take the Fourier transform of this, so let us consider what happens to a single Feynman propagator:
> Substituting in our form of the Feynman propagator$$\Large G(y-x)=-i\int\frac{d^4k}{(2\pi)^4}\frac{e^{ik(y-x)}}{k^2+m^2-i\epsilon}$$, we compute:$$\Large\begin{aligned}
\int d^4xe^{\pm ikx}G(x-z)&=-i\int d^4xe^{\pm ikx}\int\frac{d^4p}{(2\pi)^4}\frac{e^{ip(x-z)}}{p^2+m^2-i\epsilon}\\
&=-i\int\frac{d^4p}{(2\pi)^4}\frac{e^{-ipx}}{p^2+m^2-i\epsilon}(2\pi)^4\delta^{(4)}(p\pm k)\\
&=-i\frac{e^{\pm ikz}}{k^2+m^2-i\epsilon}
\end{aligned}$$Note we integrated over $x$ using the exponential delta function identity and then used that delta function to set $p=\pm k$ and escape the last integral.

Fourier transforming over all four propagators will then yield:$$\small\begin{aligned}
\langle \Omega|T(\tilde\phi(k_1)\dots\tilde\phi(k_2'))|\Omega\rangle_\text{conn}&=-i\lambda\int d^4z\frac{(-i)^4e^{i(k_1+k_2-k_1'-k_2')z}}{(k_1^2+m^2-i\epsilon)\dots(k_2'^2+m^2-i\epsilon)}+\mathcal{O}(\lambda^2)\\
&=-i\lambda(2\pi)^4\delta^{(4)}(k_1+k_2-k_1'-k_2')\frac{(-i)^4}{(k_1^2+m^2-i\epsilon)\dots(k_2'^2+m^2-i\epsilon)}+\mathcal{O}(\lambda^2)
\end{aligned}$$Since we integrated over the position of the vertex, it is implied momentum is conserved at that vertex. That is, momentum in equals momentum out. Applying the LSZ reduction formula to this, noting $M=m+\mathcal{O}(\lambda)$, we see that factors of $i(k^2+M^2)=i(k^2+m^2)+\mathcal{O}(\lambda)$ cancel factors of $\frac{-i}{k^2+m^2-i\epsilon}$ (recalling $\epsilon$ is infinitesimal). Such cancellations apply to all orders in perturbation theory, however it remains to compute contributions left after these cancellations.

To compute these resultant terms, we restrict to a class of Feynman diagrams known as one-particle irreducible diagrams. These are diagrams such that we cannot create two separate diagrams by cutting a single internal leg. This leaves us with$$\Large \langle \text{out}|\text{in}\rangle=(2\pi)^4\delta^{(4)}(k_1+k_2-k_1'-k_2')\frac{-i\lambda}{4\sqrt{\omega_{\underline{k}_1}\omega_{\underline{k}_2}\omega_{\underline{k}_1'}\omega_{\underline{k}_2'}}}$$, the $S$-matrix element for $2\to2$ scattering in $\phi^4$ (at order $\lambda$). Much of the structure of this $S$-matrix comes from kinematics, we will always find that the delta function conserving momentum will show up for any connected Feynman diagram. 


## Momentum-space Feynman rules:
It is conventional to write$$\Large \langle \text{out}|\text{in}\rangle_\text{conn}=(2\pi)^4\delta^{(4)}(k_1+k_2-k_1'-k_2')\frac{1}{4\sqrt{\omega_{\underline{k}_1'}\omega_{\underline{k}_2'}\omega_{\underline{k}_1'}\omega_{\underline{k}_2'}}}i\mathcal{M}$$, where the prefactor contains terms we find via kinematics and the invariant matrix element $i\mathcal{M}$ captures dynamics. We often call $\mathcal{M}$ the scattering amplitude. We calculate this matrix element using the momentum space Feynman rules:
> To compute $n\to r$ $S$-matrix elements at $\mathcal{O}(\lambda^k)$, we draw $n+r$ external lines with $k$ vertices.
> Label each external line with an incoming/outgoing on-shell momentum and construct all connected Feynman diagrams (i.e. no vacuum bubble and no sub-diagrams).
> Assign an off-shell momentum $p$ to each internal line, writing a factor of:$$\Large \frac{-i}{p^2+m^2-i\epsilon}$$
> For each vertex, write a factor of $-i\lambda$ and impose conservation of momentum.
> Integrate over any internal momenta not fixed by conservation of momentum with the measure:$$\Large\int\frac{d^4p}{(2\pi)^4}$$
> Divide by the symmetry factor.

Pictorially, we write these rules as:![[Scattering and LSZ 2026-12-08 21.59.16.excalidraw]]

