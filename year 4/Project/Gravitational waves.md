
We begin our study of Gravitational Waves (GW) by looking at linearised theory, which we touched on when considering the [[year 4/Project/Geodesics#Newtonian limit|Newtonian limit]].

# Linearised theory:

We wish to study the expansion of [[Einstein's theory#Einstein's equation|Einstein's equation]] about Minkowskian spacetime$$\Large g_{\mu\nu}=\eta_{\mu\nu}+h_{\mu\nu},\,\,|h_{\mu\nu}|<<1$$to linear order in $h_{\mu\nu}$. The theory we will find from this is known as linearised theory. If we choose a coordinate system in which the above holds, we are left with a residual [[Abelian gauge theories#Gauge symmetry|gauge symmetry]].

Consider a coordinate transformation$$\Large x^\mu\to x'^\mu=x^\mu+\xi^\mu(x)$$, where the derivatives $|\partial_\mu\xi_\nu|$ are of (at most) the same order as $|h_{\mu\nu}|$. We then see:$$\Large\begin{aligned}
\implies x^\mu&=x'^\mu-\xi^\mu(x)\\
\implies \frac{\partial x^\rho}{\partial x'^\mu}&=\delta^\rho_\mu-\partial_\mu\xi^\rho+\mathcal{O}(\xi^2)\\
\implies g_{\mu\nu}&\to(\delta^\rho_\mu-\partial_\mu\xi^\rho)(\delta_\nu^\sigma-\partial_\nu\xi^\sigma)g_{\rho\sigma}\\
&\to g_{\mu\nu}-g_{\rho\nu}\partial_\mu\xi^\rho-g_{\mu\sigma}\partial_\nu\xi ^\sigma\\
_{\text{taylor exp. on }g_{\mu\nu}(x)}\implies g_{\mu\nu}'(x')&=g_{\mu\nu}(x')-\xi^\lambda\partial_\lambda g_{\mu\nu}(x')-\partial_\mu\xi_\nu-\partial_\nu\xi_\mu\\
&=g_{\mu\nu}-\partial_\mu\xi_\nu-\partial_\nu\xi_\mu\\
\implies\eta_{\mu\nu}+h_{\mu\nu}'(x')&=\eta_{\mu\nu}+h_{\mu\nu}(x')-\partial_\mu\xi_\nu-\partial_\nu\xi_\mu\\
\implies h_{\mu\nu}&\to h_{\mu\nu}-\partial_\mu\xi_\nu-\partial_\nu\xi_\mu
\end{aligned}$$We can also perform Lorentz transformations $x^\mu\to\Lambda^\mu_\nu x^\nu$$$\Large\begin{aligned}
g_{\mu\nu}&\to\Lambda_\mu^\rho\Lambda_\nu^\sigma g_{\rho\sigma}(x)\\
&=\Lambda_\mu^\rho\Lambda_\nu^\sigma(\eta_{\rho\sigma}+h_{\rho\sigma})\\
&=\eta_{\mu\nu}+\Lambda_\mu^\rho\Lambda_\nu^\sigma h_{\rho\sigma}\\
\implies h_{\mu\nu}&\to\Lambda_\mu^\rho\Lambda_\nu^\sigma h_{\rho\sigma}
\end{aligned}$$, showing $h_{\mu\nu}$ is a valid tensor under Lorentz transformations. Note boosts may break $|h_{\mu\nu}|<<1$, so we must be careful to limit ourselves to transformations preserving this condition. We can also show $h_{\mu\nu}$ is invariant under Poincare transformations, including infinitesimals. 

To linear order in $h_{\mu\nu}$, we find the Riemann tensor becomes$$\Large R_{\mu\nu\rho\sigma}=\frac{1}{2}(\partial_\nu\partial_\rho h_{\mu\sigma}+\partial_\mu\partial_\sigma h_{\nu\rho}-\partial_\mu\partial_\rho h_{\nu\sigma}-\partial_\nu\partial_\sigma h_{\mu\rho})$$, which is invariant under our residual gauge transformation. We can write the linearised EOMs compactly if we introduce$$\Large h=\eta^{\mu\nu}h_{\mu\nu},\,\,\bar h_{\mu\nu}=h_{\mu\nu}-\frac{1}{2}\eta_{\mu\nu}h$$, noting that $\bar h=\eta^{\mu\nu}\bar h_{\mu\nu}=h-2h=-h$ we write:$$\Large h_{\mu\nu}=\bar h_{\mu\nu}-\frac{1}{2}\eta_{\mu\nu}\bar h$$Using these together with our form of the Riemann tensor, we can compute the linearisation of the [[Curvature#Einstein tensor|Einstein tensor]]:$$\begin{aligned}
G_{\mu\nu}&=R_{\mu\nu}-\frac{1}{2}g_{\mu\nu}R\\
&=\frac{1}{2}(\partial_\mu\partial_\alpha h^\alpha_\nu+\partial_\nu\partial_\alpha h^\alpha_\mu-\square h_{\mu\nu}-\partial_\mu\partial_\nu h)-\frac{1}{2}g_{\mu\nu}R\\
R&=\eta^{\mu\nu}R_{\mu\nu}=\partial_\alpha\partial_\beta h^{\alpha\beta}-\square h\\
\implies  G_{\mu\nu}&=-\frac{1}{2}\square h_{\mu\nu}+\frac{1}{2}\eta_{\mu\nu}\square h+\frac{1}{2}(\partial_\mu\partial_\alpha h^\alpha_\nu+\partial_\nu\partial_\alpha h^\alpha_\mu-\partial_\mu\partial_\nu h-\eta_{\mu\nu}\partial_\alpha\partial_\beta h^{\alpha\beta})\\
\partial_\alpha\bar h^\alpha_\nu&=\partial_\alpha h^\alpha_\nu-\frac{1}{2}\partial_\nu h\\
\partial_\alpha h^\alpha_\nu&=\partial_\alpha\bar h^\alpha_\nu+\frac{1}{2}\partial_\nu h\\
\implies G_{\mu\nu}&=-\frac{1}{2}\square\left(\bar h_{\mu\nu}+\frac{1}{2}\eta_{\mu\nu}\bar h\right)+\frac{1}{2}\eta_{\mu\nu}\square h+\frac{1}{2}\left(\partial_\mu\left(\partial_\alpha\bar h^\alpha_\nu+\frac{1}{2}\partial_\nu h\right)+\partial_\nu\left(\partial_\alpha\bar h^\alpha_\mu+\frac{1}{2}\partial_\mu h\right)\right)\\
&-\frac{1}{2}\left(\eta_{\mu\nu}\partial_\beta\left(\partial_\alpha\bar h^{\alpha\beta}+\frac{1}{2}\partial^\beta h\right)+\partial_\mu\partial_\nu h\right)\\
&=-\frac{1}{2}\square\bar h_{\mu\nu}+\frac{1}{4}\eta_{\mu\nu}\square h+\frac{1}{2}(\partial_\mu\partial_\alpha\bar h^\alpha_\nu+\partial_\nu\partial_\alpha\bar h^\alpha_\mu+\partial_\mu\partial_\nu h)-\frac{1}{2}\left(\eta_{\mu\nu}\partial_\alpha\partial_\beta\bar h^{\alpha\beta}+\frac{1}{2}\eta_{\mu\nu}\square h\right)\\
&=-\frac{1}{2}\square\bar h_{\mu\nu}+\frac{1}{2}(\partial_\mu\partial_\alpha\bar h^\alpha_\nu+\partial_\nu\partial_\alpha\bar h^\alpha_\mu-\eta_{\mu\nu}\partial_\alpha\partial_\beta\bar h^{\alpha\beta})
\end{aligned}$$Note we are using $\square$ to denote the D'Alembert operator $-\frac{\partial^2}{\partial t^2}+\underline{\nabla}^2=\eta_{\mu\nu}\partial^\mu\partial^\nu=\partial_\mu\partial^\mu$. This makes the linearisation of Einstein's equations:$$\Large\square\bar h_{\mu\nu}+\eta_{\mu\nu}\partial^\rho\partial^\sigma\bar h_{\rho\sigma}-\partial^\rho\partial_\nu\bar h_{\mu\rho}-\partial^\rho\partial_\mu\bar h_{\nu\rho}=-16\pi GT_{\mu\nu}$$

## Lorentz gauge:
Observe that we can write our leftover gauge symmetry as$$\Large\begin{aligned}
\bar h_{\mu\nu}&\to\bar h_{\mu\nu}'=\bar h_{\mu\nu}-(\partial_\mu\xi_\nu+\partial_\nu\xi_\mu-\eta_{\mu\nu}\partial_\rho\xi^\rho)\\
\implies\partial^\nu\bar h_{\mu\nu}&\to(\partial^\nu\bar h_{\mu\nu})'=\partial^\nu\bar h_{\mu\nu}-\square\xi_\mu
\end{aligned}$$, so if the initial field configuration $h_{\mu\nu}$ is such that $\partial^\nu\hat h_{\mu\nu}=f_\mu(x)$ for some function $f_\mu$ we choose:$$\Large\square\xi_\mu=f_\mu(x)$$This allows us to impose the Lorentz gauge:$$\huge \partial^\nu\bar h_{\mu\nu}=0$$As the d'Alembert operator is invertible, we can always find solutions to our condition on $\xi$. Denoting by $G(x)$ a [[Green's method#General greens' function|Green's function]] of the operator$$\Large\square_xG(x-y)=\delta^4(x-y)$$, we can write the solution for $\xi$ as:$$\Large \xi_\mu(x)=\int d^4x\,G(x-y)f_\mu(y)$$
In our choice of gauge, the last three terms on the LHS of our linearised Einstein equation vanish by construction$$\Large \implies\square\bar h_{\mu\nu}=-16\pi GT_{\mu\nu}$$, we are left with a wave equation. Note that this choice of gauge also imposes $\partial^\nu T_{\mu\nu}=0$, the conservation of energy-momentum. This wave equation is how we compute the generation of GWs in linearised theory.

# Transverse-Traceless gauge:

To study how these waves propagate, as well as their interaction with test masses, we must look at our wave equation outside the source (where $T_{\mu\nu}0$):$$\huge \square\bar h_{\mu\nu}=0$$We have greatly simplified the form of the metric outside the source. Observing that $\partial^\nu\bar h_{\mu\nu}=0$ does not completely fix the gauge, we see that a further coordinate transformation $x^\mu\to x^\mu+\xi^\mu$ with $\square\xi_\mu=0$ does not break the condition on $\bar h_{\mu\nu}$. 

If we take $\square\xi_\mu=0$, we will also have $\square\xi_{\mu\nu}=0$ where$$\Large \xi_{\mu\nu}=\partial_\mu\xi_\nu+\partial_\nu\xi_\mu-\eta_{\mu\nu}\partial_\rho\xi^\rho$$, since $\square$ commutes with $\partial_\mu$ (at least in flat space). Then our transformation for $\hat h_{\mu\nu}$ dictates that from the $6$ independent components of $\hat h_{\mu\nu}$ satisfying $\square\hat h_{\mu\nu}=0$, we can subtract the functions $\xi_{\mu\nu}$ (which depend on $4$ independent arbitrary functions $\xi_\mu$ and will also satisfy $\square\xi_\mu=0$). That is, we can choose particular $\xi_\mu$ to impose four conditions on $h_{\mu\nu}$:
> We choose $\xi^0$ such that the trace $\hat h=0$, implying $\hat h_{\mu\nu}=h_{\mu\nu}$.
> We choose the three remaining $\xi^i$ such that $h^{0i}(x)=0$. Now the Lorentz gauge at $\mu=0$ imposes:$$\Large \partial^0h_{00}+\partial^ih_{0i}=0$$
> Since we chose $h^{0i}=0$, we must have $\partial^0h_{00}=0$. That is, $h_{00}$ is constant in time, corresponding to the Newtonian potential of the GW source.

All time-dependence is therefore captured by the GW itself so we may as well set $h_{00}=0$. We have set all $h_{0\mu}=0$ and so we are left with the spatial components $h_{ij}$, which must obey the condition set by the Lorentz gauge $\partial^jh_{ij}=0$. The vanishing-trace condition becomes $h^i_i=0$:$$\Large h^{0\mu}=0,\,\,h^i_i=0,\,\,\partial_jh_{ij}=0$$This is the definition of the Transverse-Traceless gauge, which we denote with $h_{ij}^{TT}$. Note we cannot impose this gauge inside the source, as we would not have $\square\bar h_{\mu\nu}=0$. 

## Plane wave solutions:
The equation for $\bar h_{\mu\nu}$ admits plane wave solutions $$\Large h_{ij}^{TT}(x)=e_{ij}(\underline{k})e^{ikx}$$, with $k^\mu=(\omega/c,\underline{k})$ and $\omega/c=|\underline{k}|$. The tensor $e_{ij}(\underline{k})$ appearing above is known as the polarisation tensor. We see from our TT gauge, the non-zero components of $h_{ij}^{TT}$ are in the plane transverse to the direction of propagation $\hat{\underline{n}}=\underline{k}/|\underline{k}|$. This is because the condition $\partial^jh_{ij}$ becomes $n^ih_{ij}=0$.

Choosing $\hat{\underline{n}}$ to lie along the $z$-axis, and imposing $h_{ij}$ be symmetric and traceless:$$\Large\begin{aligned}
h_{ij}^{TT}(t,z)&=\begin{pmatrix}h_+ & h_\times & 0\\
h_\times & -h_+ & 0\\
0 & 0 & 0\end{pmatrix}_{ij}\cos\left(\omega\left(t-\frac{z}{c}\right)\right)\\
\implies h_{ab}^{TT}(t,z)&=\begin{pmatrix}h_+ & h_\times\\
h_\times & -h_+\end{pmatrix}_{ab}\cos\left(\omega\left(t-\frac{z}{c}\right)\right)
\end{aligned}$$Here, $a,b$ runs over two indices in the transverse $(x,y)$ plane. $h_+,h_\times$ are called the amplitudes of the "plus" and "cross" polarisation of the wave. With this form of our metric, the element $ds^2$ becomes:$$\Large\begin{aligned}
ds^2&=-dt^2+dz^2+(1+h_+\cos(\omega(t-z/c)))dx^2\\
&+(1-h_+\cos(\omega(t-z/c)))dy^2+2h_\times\cos(\omega(t-z/c))dxdy
\end{aligned}$$

Given a plane wave solution $h_{\mu\nu}(x)$ propagating along $\underline{\hat{n}}$ (outside the sources) where we are in the Lorentz gauge, but not yet the TT gauge, we can find the form of the solution in the TT gauge as follows:
> First we introduce$$\Large P_{ij}(\underline{\hat{n}})=\delta_{ij}-n_in_j$$, a symmetric transverse ($n^iP_{ij}(\underline{\hat{n}})=0$) tensor. Note this is a projector ($P_{ik}P_{kj}=P_{ij}$) and has trace $P_{ii}=2$.
> From this, we construct the projection onto the TT gauge, known as the Lambda tensor:$$\Large \Lambda_{ij,kl}(\underline{\hat{n}})=P_{ik}P_{jl}-\frac{1}{2}P_{ij}P_{kl}$$This is a projector, transverse on all indices, is traceless wrt $(ij),(kl)$, and is symmetric under exchange $(ij)\leftrightarrow(kl)$:$$\Large\begin{aligned}
_\text{projector }\Lambda_{ij,kl}\Lambda_{kl,mn}&=\Lambda_{ij,mn}\\
_\text{transverse }n^i\Lambda_{ij,kl}=\dots=n^l\Lambda_{ij,kl}&=0\\
_\text{traceless }\Lambda_{ii,kl}=\Lambda_{ij,kk}&=0\\
_\text{exchange }\Lambda_{ij,kl}&=\Lambda_{kl,ij}
\end{aligned}$$Explicitly, we write it as:$$\Large\begin{aligned}
\Lambda_{ij,kl}(\underline{\hat{n}})&=\delta_{ik}\delta_{jl}-\frac{1}{2}\delta_{ij}\delta_{kl}-n_jn_l\delta_{ik}-n_in_k\delta_{jl}\\
&+\frac{1}{2}n_kn_l\delta_{ij}+\frac{1}{2}n_in_j\delta_{kl}+\frac{1}{2}n_in_jn_kn_l
\end{aligned}$$
> Finally, the GW in the TT gauge (in terms of the spatial components of $h_{\mu\nu}$) is given by:$$\Large h_{ij}^{TT}=\Lambda_{ij,kl}h_{kl}$$Since $h_{\mu\nu}$ was already in the Lorentz gauge, it follows that $\square h_{ij}^{TT}=0$.

More generally, we can write any symmetric tensor $S_{ij}$ in the TT gauge as$$\Large S_{ij}^{TT}=\Lambda_{ij,kl}S_{kl}$$, whilst maintaining symmetry.

## Plane wave expansion:
In the TT gauge, the EOM is $\square h_{ij}^{TT}=0$ and therefore we can take a Fourier expansion over the spatial components $h_{ij}^{TT}$:$$\Large h_{ij}^{TT}(x)=\int\frac{d^3k}{(2\pi)^3}(\mathcal{A}_{ij}(\underline{k})e^{ikx}+\mathcal{A}^*_{ij}(\underline{k})e^{-ikx})$$We can relate the four-vector $k^\mu$ to frequency $\omega$ and the wave-vector $\underline{k}$ by $k^\mu=(\omega/c,\underline{k})$ with $|\underline{k}|=\omega/c=(2\pi f)/c$ and $\underline{k}/|\underline{k}|=\underline{\hat{n}}$. Therefore we can write the volume element as$$\Large d^3k=|\underline{k}|^2d|\underline{k}|d\Omega=(2\pi)^3f^2df\,d\Omega$$, with $c=1$ and $f>0$. We denote $d^2\underline{\hat{n}}=d\cos\theta\,d\phi$ as the integration over the solid angle. Putting this all together:$$\Large h_{ij}^{TT}(x)=\int_0^\infty df\,f^2\int d^2\underline{\hat{n}}(\mathcal{A}_{ij}(f,\underline{\hat{n}})e^{-2\pi if(t-\underline{\hat{n}}\cdot\underline{x})}+\text{c.c.})$$