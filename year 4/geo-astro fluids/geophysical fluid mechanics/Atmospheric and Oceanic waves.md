
# Review:

Let us recall some of our technology around wave solutions and how we manipulate them. First, let us consider a sinusoidal plane wave:$$\Large\psi(\underline{x},t)=\mathcal{M}\cos(\underline{k}\cdot\underline{x}-\omega t)+\mathcal{N}\sin(\underline{k}\cdot\underline{x}-\omega t)$$Here, $\underline{k}$ is a three-vector called the wave vector, $|\underline{k}|$ is the wave number, and we think of the argument of $\cos,\sin$ as an angle $\theta=\underline{k}\cdot\underline{x}-\omega t$. Writing $A^2=\mathcal{M}^2+\mathcal{N}^2$, we can write the plane wave solution as a single cosine term:$$\Large\psi(\underline{x},t)=A\cos(\underline{k}\cdot\underline{x}-\omega t+\phi_0)$$Here, we define $\phi_0$ as the initial phase shit related to $\mathcal{M},\mathcal{N},A$ by:$$\Large \cos\phi_0=\frac{\mathcal{M}}{A},\,\,\sin(\phi_0)=\frac{\mathcal{N}}{A}$$Note we also write this as the real part of a complex exponential:$$\Large\psi(\underline{x},t)=\Re(Ce^{i(\underline{k}\cdot\underline{x}-\omega t)})$$We also define the wavelength $\lambda=2\pi/|\underline{k}|$ and the wave period $T=2\pi/\omega$. Plane wave solutions tend to be the solution for [[Partial differential equations#Hyperbolic PDEs|hyperbolic]] PDEs. We often use a PDE to find a dispersion relation between $\omega$ and $\underline{k}$. In generality, these relations may involve $\underline{x},t$ as well:$$\Large\text{PDE}\implies\omega=\Omega(\underline{k};\underline{x},t)$$Recall our notions of phase $c_p$ and group $c_g$ velocities. If $c_p$ is independent of $\underline{k}$, the wave will be non-dispersive and the wave will hold its shape throughout time. To arrive at group velocity, consider the sum of two plane waves with different wavenumbers (and therefore $\omega$):$$\Large \psi=A(e^{i(k_1x-\omega_1t)}+e^{i(k_2x-\omega_2t)})$$Consider the case where $\omega_1,\omega_2$ are close together, $(\omega_1,\omega_2)\to(\omega+\Delta\omega,\omega-\Delta\omega)$:$$\Large\begin{aligned}
\psi&=A(e^{i((k+\Delta k)x-(\omega+\Delta\omega)t)}+e^{i((k-\Delta k)x-(\omega-\Delta \omega)t)})\\
&=Ae^{i(kx-\omega t)}(e^{i(\Delta k\,x-\Delta \omega\,t)}+e^{i(-\Delta kx+\Delta\omega\,t)})\\
&=2\cos(x\Delta k-t\Delta\omega)Ae^{i(kx-\omega t)}
\end{aligned}$$We see that the amplitude of the superposition is modulated by the $\cos$ factor in the front. This envelope will propagate with group velocity $c_g$. In the limit $\Delta k,\Delta\omega\to0$, this defines our group velocity:$$\huge c_g=\underline{\nabla}_k\omega$$Group velocity is important, as it is the velocity at which mass/energy will propagate.

# Poincare waves:

Recall the timescale for [[Geostrophic theory#Quasigeostrophy|QG]] $T=\mathcal{L}/U$. With a different timescale with small [[Geostrophic theory#Rossby number and Rotating fluids Taylor-Proudman theorem geostrophic balance|Rossby number]], we can still find wave dynamics (in the shallow water equations). Placing $z$ at the mean free-surface level, we start with the shallow water equations:$$\Large\begin{aligned}
\frac{\partial \underline{v}}{\partial t}+(\underline{v}\cdot\underline{\nabla})\underline{v}+\underline{f}\times\underline{v}&=-g\underline{\nabla}_H\eta\\
\frac{\partial \eta}{\partial t}+H\underline{\nabla}_H\cdot\underline{v}+\underline{\nabla}_H\cdot(\eta\underline{v})&=0
\end{aligned}$$Let us nondimensionalise this with the following:$$\Large (x,y)=\mathcal{L}(x^*,y^*),\,\,(u,v)=U(u^*,v^*),\,\,t=\frac{1}{f_0}t^*,\,\,\eta=\frac{f_0\mathcal{L}U}{g}\eta^*,\,\,f=\frac{1}{f_0}f^*$$This is similar to the scaling for geostrophic theory, however with a characteristic timescale $1/f_0$ as opposed to the advective timescale $\mathcal{L}/U$. Proceeding to nondimensionalise,$$\Large\begin{aligned}
\frac{\partial \underline{v}^*}{\partial t^*}+\text{Ro}(\underline{v}^*\cdot\underline{\nabla}_H^*)\underline{v}^*+\underline{f}_0^*\times\underline{v}^*&=-\underline{\nabla}^*_H\eta^*\\
\frac{\partial \eta^*}{\partial t^*}+\left(\frac{\mathcal{L}_d}{\mathcal{L}}\right)^2\underline{\nabla}_H^*\cdot\underline{v}^*+\text{Ro}\underline{\nabla}_H^*\cdot(\eta^*\underline{v}^*)&=0
\end{aligned}$$which, in the small Rossby number limit, becomes:$$\Large\begin{aligned}
\frac{\partial \underline{v}^*}{\partial t^*}+\underline{f}_0^*\times\underline{v}^*&=-\underline{\nabla}^*_H\eta^*\\
\frac{\partial \eta^*}{\partial t^*}+\left(\frac{\mathcal{L}_d}{\mathcal{L}}\right)^2\underline{\nabla}_H^*\cdot\underline{v}^*&=0
\end{aligned}$$These are the linearised shallow water equations, which we redimensionalise:$$\Large\begin{aligned}
\frac{\partial \underline{v}}{\partial t}+\underline{f}\times\underline{v}&=-g\underline{\nabla}_H\eta\\
\frac{\partial \eta}{\partial t}+H\underline{\nabla}_H\cdot\underline{v}&=0
\end{aligned}$$We have essentially recovered linear equations with the timescale $1/f_0$, small Rossby limit, and $\mathcal{L}_d\approx\mathcal{L}$. Therefore, wave solutions will be admitted and we can analyse the wave dynamics.

Now let us use our wave ansatz $u=\tilde u e^{i\theta},v=\tilde ve^{i\theta},\eta=\tilde\eta e^{i\theta}$. Substituting this in to each component of the linearised shallow water equations:$$\Large\begin{aligned}
-i\omega\tilde v e^{i\theta}-f\tilde v e^{i\theta}&=-g(ik_x)\tilde\eta e^{i\theta}\\
-i\omega\tilde v e^{i\theta}+f\tilde u e^{i\theta}&=-g(ik_y)\tilde\eta e^{i\theta}\\
-i\omega\tilde\eta e^{i\theta}+H(ik_x)\tilde ue^{i\theta}+H(ik_y)\tilde v e^{i\theta}&=0\\
\implies\begin{pmatrix}-i\omega & -f & ik_xg\\
f & -i\omega & ik_yg\\
ik_xH & ik_yH & -i\omega\end{pmatrix}\begin{pmatrix}\tilde u\\
\tilde v\\
\tilde \eta\end{pmatrix}&=0
\end{aligned}$$The only nontrivial solution for this is given by setting the determinant of the matrix to $0$:$$\Large\begin{aligned}
\implies (-i\omega)(-\omega^2+k_y^2gH)+f(-i\omega f+k_xk_ygH)+ik_xg(ifk_yH-k_xH\omega)&=0\\
-i\omega(-\omega^2+k_y^2gH)-i\omega f^2-i\omega k_x^2gH&=0\\
\omega(\omega^2-ghk_y^2-ghk_x^2-f^2)&=0
\end{aligned}$$This has roots given by:$$\Large \omega(\underline{k})=\begin{cases}0  \\
\pm\sqrt{f^2+gH(k_x^2+k_y^2)}\end{cases}$$We have found our dispersion relation, so let us proceed by finding phase and group velocity:$$\Large\begin{aligned}
\underline{c}_p&=\frac{\omega(\underline{k})}{|\underline{k}|}\frac{\underline{k}}{|\underline{k}|}=\frac{\pm\sqrt{f^2+gH(k_x^2+k_y^2)}}{k_x^2+k_y^2}\underline{k}\\
\underline{c}_g&=\left(\frac{\partial \omega}{\partial k_x},\frac{\partial \omega}{\partial k_y}\right)=\left(\frac{\pm gHk_x}{\sqrt{f^2+gH\left(k_x^2+k_y^2\right)}},\frac{\pm gHk_y}{\sqrt{f^2+gH(k_x^2+k_y^2)}}\right)\\
&=\left(\frac{gHk_x}{\omega},\frac{gHk_y}{\omega}\right)=\frac{gH}{\pm\sqrt{f^2+gH(k_x^2+k_y^2)}}\underline{k}\\
\frac{|\underline{c}_g|}{|\underline{c}_p|}&=\frac{gH/\omega}{\omega/|\underline{k}|^2}=\frac{gH|\underline{k}|^2}{\omega^2}=\frac{gH(k_x^2+k_y^2)}{f^2+gH(k_x^2+k_y^2)}=\frac{\mathcal{L}_d^2(k_x^2+k_y^2)}{1+\mathcal{L}_d^2(k_x^2+k_y^2)}
\end{aligned}$$
# Inertia-gravity waves:

Now let us consider wave dynamics in the full [[Stratification#Boussinesq equations|Boussinesq]] system, we will find what we call inertia-gravity waves associated with the two restoring effects we saw earlier; buoyancy and Coriolis force. We follow a similar argument to justify linearising the Boussinesq equation for fast-timescale motion. We also consider small disturbances propagating in a fluid initially at rest, neglecting quadratic nonlinear terms. In the hydrostatic Boussinesq approximation, the linear equations are$$\Large\begin{aligned}
\frac{\partial \underline{v}}{\partial t}+\underline{f}\times\underline{v}&=-\frac{1}{\rho_0}\underline{\nabla}_Hp\\
b&=\frac{1}{\rho_0}\frac{\partial p}{\partial z}\\
\underline{\nabla}_H\cdot\underline{v}+\frac{\partial w}{\partial z}&=0\\
\frac{\partial b}{\partial t}+N^2w&=0
\end{aligned}$$where $b$ is buoyancy, $N$ is buoyancy frequency, and $w$ is vertical velocity.

Using a plane-wave ansatz$$\Large\begin{aligned}
u=\tilde u e^{i(\underline{k}\cdot\underline{x}-\omega t)},\,\,v&=\tilde ve^{i(\underline{k}\cdot \underline{x}-\omega t)},\,\,w=\tilde we^{i(\underline{k}\cdot\underline{x}-\omega t)}\\
b=\tilde be^{i(\underline{k}\cdot\underline{x}-\omega t)}&,\,\,p=\tilde p e^{i(\underline{k}\cdot \underline{x}-\omega t)}
\end{aligned}$$we find our dispersion relation(s):$$\Large\begin{aligned}
-i\omega\tilde u-f\tilde v&=-\frac{1}{\rho_0}ik_x\tilde p\\
-i\omega\tilde v+f\tilde u&=-\frac{1}{\rho_0}ik_y\tilde p\\
\tilde b&=\frac{1}{\rho_0}ik_z\tilde p\\
ik_x\tilde u+ik_y\tilde v+ik_z\tilde w&=0\\
-i\omega\tilde b+N^2\tilde w&=0\\
\implies\begin{pmatrix}-i \omega & -f & \frac{k_x}{k_z}\\
f & -i\omega & \frac{k_y}{k_z}\\
-N^2\frac{k_x}{k_z} & -N^2\frac{k_y}{k_z} & -i\omega\end{pmatrix}\begin{pmatrix}\tilde u\\
\tilde v\\
\tilde b\end{pmatrix}&=0
\end{aligned}$$Where we eliminated $\tilde p$ and $\tilde w$. We now find our singular dispersion relation from the characteristic equation of the matrix:$$\begin{aligned}
\begin{vmatrix}-i \omega & -f & \frac{k_x}{k_z}\\
f & -i\omega & \frac{k_y}{k_z}\\
-N^2\frac{k_x}{k_z} & -N^2\frac{k_y}{k_z} & -i\omega\end{vmatrix}&=-i\omega\left(-\omega^2+N^2\left(\frac{k_y}{k_z}\right)^2\right)+f\left(-i\omega f+N^2\frac{k_xk_y}{k_z^2}\right)\\
&+\frac{k_x}{k_z}\left(-N^2\frac{k_y}{k_z}f-i\omega N^2\frac{k_x}{k_z}\right)\\
&=i\omega\left(-\omega^2+f^2+N^2\frac{k_x^2+k_y^2}{k_z^2}\right)=0\\
\implies \omega=0,\,\,\omega&=\pm\sqrt{f^2+N^2\frac{k_x^2+k_y^2}{k_z^2}}
\end{aligned}$$We turn our attention to non-zero frequencies, as these will actually describe wave propagation. Writing $k_h^2=k_x^2+k_y^2$ we see that the frequency for a given wavevector $\underline{k}$ depends only on the ratio $k_h/k_z$. Defining $\theta$ to be the angle between $\underline{k}$ and $\underline{e}_z$, we see that$$\Large \frac{k_h}{k_z}=\tan\theta$$all wavevectors with the same $\theta$ will therefore have the same frequency:![[Atmospheric and Oceanic waves 2026-12-01 14.35.34.excalidraw]]From the definition of group velocity, it must be perpendicular to surfaces of constant $\omega$ and so it appears normal to these cones. Phase velocity is parallel to $\underline{k}$ and therefore points along the cone, that is energy/information propagates perpendicular to crest/trough propagation. We can see this explicitly by calculating $\underline{c}_g$ and checking that it has vanishing inner product with $\underline{k}$.

# Rossby waves:

Another important kind of waves in the ocean/atmosphere are known as Rossby waves. These have large spatial scales, and are therefore sometimes called planetary waves. These play a key role in weather patterns.

The restoring mechanism for Rossby waves comes from the variation of Coriolis force with latitude (i.e. the [[Rotating fluids#Tangent-plane approximation|$\beta$-effect]]). As usual, we will start from a set of linear equations and derive a dispersion relations from them. We begin with the [[Geostrophic theory#Quasigeostrophy|quasigeostrophic]] potential vorticity equation:$$\Large \frac{Dq}{Dt}=0,\,\,q=\underline{\nabla}_H^2\psi+f_0+\beta y-\frac{1}{\mathcal{L}_d^2}\psi$$Note that this is for the shallow-water regime, which we are restricting our attention to as many properties are shared with the Boussinesq system. In this system, $\mathcal{L}_d=\sqrt{gH}/f_0$.

We linearise the QG PV equation about a time-independent basic state. We assume a uniform zonal (east-west) basic flow, appropriate for the strong zonal jets we observe in large-scale atmospheric and ocean flows. Therefore, we decompose the flow into a zonal mean $\bar\psi$ and a perturbation $\psi'$:$$\Large\begin{aligned}
\psi&=\bar\psi(y)+\psi'(x,y,t)=-\bar u y+\psi'(x,y,t)\\
u&=\bar u-\frac{\partial \psi'}{\partial y},\,\,v=\frac{\partial \psi'}{\partial x}
\end{aligned}$$Here, $\bar u$ is a constant zonal velocity and we have used $\bar v=0$. Having written these down, we write the PV as:$$\Large q=\underline{\nabla}_H^2\psi'+f_0+\beta y+\frac{\bar uy}{\mathcal{L}_d^2}-\frac{\psi'}{\mathcal{L}_d^2}$$Substituting these into the QG PV equation and neglecting products of perturbative terms, we find:$$\begin{aligned}
\frac{\partial }{\partial t}\left(\underline{\nabla}_H^2\psi'-\frac{\psi'}{\mathcal{L}_d^2}\right)+\left(\bar u-\frac{\partial \psi'}{\partial y}\right)\frac{\partial }{\partial x}\left(\underline{\nabla}_H^2\psi'-\frac{\psi'}{\mathcal{L}_d^2}\right)-\frac{\partial \psi'}{\partial x}\frac{\partial }{\partial y}\left(\underline{\nabla}_H^2\psi'+\beta y+\frac{\bar uy}{\mathcal{L}_d^2}-\frac{\psi'}{\mathcal{L}}_d^2\right)&=0\\
\left(\frac{\partial }{\partial t}+\bar u\frac{\partial }{\partial x}\right)\left(\underline{\nabla}_H^2\psi'-\frac{\psi'}{\mathcal{L}_d^2}\right)+\frac{\partial \psi'}{\partial x}\left(\beta+\frac{\bar u}{\mathcal{L}_d^2}\right)&=0
\end{aligned}$$We now substitute the wave ansatz $\psi'=\bar\psi e^{i(k_xx+k_yy-\omega t)}$ to arrive at the dispersion relation:$$\begin{aligned}
\left(\frac{\partial }{\partial t}+\bar u\frac{\partial }{\partial x}\right)\left(-(k_x^2+k_y^2)\psi'-\frac{\psi'}{\mathcal{L}_d^2}\right)+ik_x\psi'\left(\beta+\frac{\bar u}{\mathcal{L}_d^2}\right)&=0\\
\implies i\omega\left((k_x^2+k_y^2)+\frac{1}{\mathcal{L}_d^2}\right)-ik_x\bar u\left((k_x^2+k_y^2)+\frac{1}{\mathcal{L}_d^2}\right)+ik_x\left(\beta+\frac{\bar u}{\mathcal{L}_d^2}\right)&=0\\
\implies(\omega-k_x\bar u)\left((k_x^2+k_y^2)+\frac{1}{\mathcal{L}_d^2}\right)&=-k_x\left(\beta+\frac{\bar u}{\mathcal{L}_d^2}\right)\\
\implies \omega=\bar uk_x-k_x\frac{\beta +\bar u/\mathcal{L}_d^2}{k_x^2+k_y^2+1/\mathcal{L}_d^2}
\end{aligned}$$
When the horizontal scale of the motion is much smaller than $\mathcal{L}_d$, it makes sense to consider $\mathcal{L}_d\to\infty$. This limit reduces the dispersion relation to:$$\Large \omega=\bar uk_x-\frac{\beta k_x}{k_x^2+k_y^2}$$The scalar phase speed in the $x$-direction is then$$\Large c_{p,x}=\frac{\omega}{k_x}=\bar u-\frac{\beta}{k_x^2+k_y^2}$$, so we see negative phase speed for all wavenumbers in the absence of a mean flow ($\bar u=0$). Note if we choose an eastward-pointing background flow with $\bar u=\frac{\beta}{k_x^2+k_y^2}$ we have $0$ phase speed and the Rossby wave pattern is stationary.

The group velocity of Rossby waves in this limit is:$$\Large \underline{c}_g=\left(\frac{\partial \omega}{\partial k_x},\frac{\partial \omega}{\partial k_y}\right)=\left(\bar u+\frac{\beta(k_x^2-k_y^2)}{\left(k_x^2+k_y^2\right)^2},\frac{2k_xk_y\beta}{(k_x^2+k_y^2)^2}\right)$$A key difference between Rossby and inertia-gravity waves is that phase and group velocities are not perpendicular, the angle between them is dependent of wavenumber and background flow. Comparing the two, we see that the $x$-component of group velocity can be written as the $x$-component of phase velocity plus a corrective term:$$\Large \underline{c}_g\cdot\underline{e}_x=\underline{c}_p\cdot\underline{e}_x+\frac{2k_x^2\beta}{(k_x^2+k_y^2)^2}$$This is an interesting result, group velocity is shifted eastward relative to phase velocity. To highlight this. consider a stationary Rossby wave ($\mathcal{L}_d\to\infty,\,\,\omega=0$). Although the wave is fixed in space, we see wave packets transport energy and mass eastward:![[Atmospheric and Oceanic waves 2026-12-03 21.23.29.excalidraw]]

Considering a heuristic argument, we can gain greater insight into Rossby waves. Consider a line of fluid parcels at a fixed latitude (represented by the solid material line above) that is disturbed to take the shape $\eta(t=0)$. In the PV limit $\mathcal{L}_d\to\infty$, absolute vorticity $\zeta+f_0+\beta y$ must be conserved and so parcels displaced north ($+y$) must gain a negative relative vorticity ($\zeta<0$). These vorticity anomalies induce a velocity field that pushes neighboring parcels westward, causing the disturbed material line to evolve into the dashed perturbed line. 