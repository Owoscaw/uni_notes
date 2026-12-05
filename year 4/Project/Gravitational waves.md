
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
\end{aligned}$$