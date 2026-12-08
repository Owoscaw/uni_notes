
Before we take a stab at turbulence, let us recall the [[Dynamics of viscous fluids#The Reynolds number|Reynolds number]]:$$\huge\text{Re}=\frac{\mathcal{UL}}{v}$$This is an important dimensionless quantity, central to the study of turbulence. Note $v/\mathcal{U}$ has units of length and measures the scale at which molecular viscosity is significant, while $\mathcal{L}$ typically denotes the largest dynamically active scales. Therefore the Reynolds number measures the ratio between the largest and smallest spatial scales. 

A definition of turbulence still illudes physicists even today, so we tend to characterise it through these principle features:
> Randomness and Chaos: Turbulent motion is irregular and unpredictable. Turbulent systems are highly sensitive to initial conditions, arbitrarily small perturbations may evolve into dramatically different states. Because of this, deterministic prediction of particle trajectories or field values are not feasible.
> Enhanced mixing/diffusivity: Turbulence boosts the transport of momentum, heat, and other scalar quantities.
> Wide range of spatial scales: Turbulence is associated with an excitation in a continuum of Fourier modes, while a flow with only a small number of active modes is not turbulent (even if it is chaotic). It follows that turbulence is associated with high $\text{Re}$ flows.
> Nonlinear interaction: Turbulence requires the nonlinear interaction terms in the Navier-Stokes equations to be dynamically significant so that energy (and other invariants) can be transferred between scales.

# 3D isotropic turbulence:

Modern theory of isotropic turbulence involves the transfer of energy from large to small vortices, a process known as the energy cascade. To quote Richardson,$$\Large\begin{aligned}
&\text{Big whirls have little whirls that feed on their velocity,}\\
&\text{and little whirls have lesser whirls, and so on to viscosity!}
\end{aligned}$$
Building on this idea, Kolmogorov introduced a theory predicting how energy is distributed across scales, which we directly apply to small-scale atmospheric and oceanic motions. This theory relies on four assumptions:
> Isotropy - statistical properties of the flow are invariant under rotations
> Homogeneity - translational invariance
> Large $\text{Re}$
> Locality of energy transfer

![[Geophysical turbulence 2026-12-07 18.16.54.excalidraw]]
The above shows the concept of the "energy waterfall" as well as the theory presented by Kolmogorov, which we will discuss now.

To describe the distribution of energy amongst Fourier modes, let $\hat{\underline{u}}(\underline{k})$ be the Fourier transform of the velocity field. Modal kinetic energy at wavenumber $\underline{k}$ is defined as$$\Large \mathcal{E}(\underline{k})=\frac{1}{2}\hat{\underline{u}}(\underline{k})\cdot\hat{\underline{u}}(\underline{k})^*$$, from which [[Fourier Series#Parseval's Theorem|dictates]]:$$\Large E_\text{total}=\frac{1}{V}\int_V\frac{1}{2}\underline{u}(\underline{x})\cdot\underline{u}(\underline{x})d\underline{x}=\int\mathcal{E}(\underline{k})d\underline{k}$$Isotropy implies that modes with equal $|\underline{k}|=k$ have statistically identical energies, motivating the definition of the energy spectrum:$$\Large E(k)=\oint_{S_k}\mathcal{E}(\underline{k})ds$$Here, $S_k$ denotes the sphere of radius $k$ in Fourier space. We can calculate the volume integral in the last term as in our expression for $E_\text{total}$ by integrating over the this spherical shell and summing each shell togegther:$$\Large\implies E_\text{total}=\int_0^\infty E(k)dk$$This is physically interpreted as $E(k)dk$ representing kinetic energy per unit mass contained in wavenumbers in $[k,k+dk]$.

If the flow is statistically stationary, energy conservation dictates that the rate at which energy is injected into the flow $\epsilon$ must equal the rate at which it is dissipated by viscosity. The energy spectrum may depend on several quantities, including:$$\Large E=f(F,\epsilon,k,v)$$
We have applied two of Kolmogorov's assumptions (Isotropy and Homogeneity), let us insert Locality:
> Locality dictates energy is transferred between modes of similar wavenumber (statistically). 
> Forcing acts at large scales, whilst viscosity acts at small scales so we have a wide range of scales at which neither forcing nor dissipation apply (as shown above).
> This implies $E$ has form$$\Large E=f_i(\epsilon,k)=_\text{dimensional analysis}C\epsilon^mk^n$$, where $C$ is a dimensionless constant. 
> With dimensions$$\Large[E]=L^3T^{-2},\,\,[\epsilon]=L^2T^{-3},\,\,[k]=L^{-1}$$, we match powers of $L,T$ to find the Kolmogorov spectrum:$$\Large E(k)=C\epsilon^{2/3}k^{-5/3}$$
> This $k^{-5/3}$ law holds for the energy spectrum of any sufficiently isotropic turbulent flow.


# 2D turbulence:

Consider the [[Dynamics of viscous fluids#The Navier-Stokes equations|Navier-Stokes equation]] in 2D with no rotation, viscosity, or forcing:$$\Large\begin{aligned}
\frac{\partial \underline{v}}{\partial t}+(\underline{v}\cdot\underline{\nabla})\underline{v}&=-\frac{1}{\rho}\underline{\nabla}_Hp\\
\underline{\nabla}\cdot\underline{v}&=0
\end{aligned}$$Taking the curl of this and writing $\xi=\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}$ for vertical vorticity, we find that:$$\huge \frac{D\xi}{Dt}=0$$
Conservation of vorticity as well as energy implies a fundamentally different quantity:
> If vorticity is conserved for each fluid particle, the volume-averaged enstrophy$$\Large Z_\text{total}=\frac{1}{V}\int_V\frac{1}{2}\zeta(\underline{x})\zeta(\underline{x})d\underline{x}=\frac{1}{2}\int\hat\zeta(\underline{k})\hat\zeta(\underline{k})^*d\underline{k}$$is also conserved. 
> We also find an analogous enstrophy spectrum, given by$$\Large Z(k)=\frac{1}{2}\int_{S_k}\hat\zeta(\underline{k})\hat\zeta(\underline{k})^*ds$$(with $S_k$ as before) which we relate to the energy spectrum via$$\Large Z(k)=k^2E(k)$$, coming from the definition of vorticity.
> Combining all of this, we find:$$\Large Z_\text{total}=\int_0^\infty Z(k)dk=\int_0^\infty k^2E(k)dk$$

Enstrophy is also injected into the flow via forcing and is dissipated by velocity, by analogy with energy we also define the enstrophy flux $\eta$ as the rate of enstrophy transfer across scales. In inertial (unaffected by forcing/dissipation), both $\epsilon,\eta$ should remain constant. Dimensional analysis then dictates:$$\Large\eta=\mathcal{A}k^2\epsilon$$
Conservation of energy and statistically stationary flow implies the energy flux $\epsilon$ remains constant across wavenumbers in an inertial range. A similar argument holds for $\eta$, however constant $\epsilon$ does not necessitate constant $\eta$. Similarly, constant $\eta$ does not necessitate constant $\epsilon$, each could vary with $k$. Therefore, energy and enstrophy fluxes cannot share an inertial range.

When $\epsilon=0,\eta\neq0$, energy spectrum depends only on enstrophy flux and wavenumber. Using the same dimensional analysis as the derivation of the Kolmogorov spectrum, we find$$\Large E(k)=C_\eta\eta^{2/3}k^{-3}$$where $C_\eta$ is a dimensionless constant. Conversely if $\epsilon\neq0,\eta=0$, energy spectrum follow Kolmogorov's formula:$$\Large E(k)=\begin{cases}C_\eta\dots  & \epsilon=0,\eta\neq0 \\
C_\epsilon\epsilon^{2/3}k^{-5/3} & \epsilon\neq0,\eta=0\end{cases}$$
## Numerical example:
Before we consider which inertial range dominates in a given 2D flow, we look for physical intuition from a Navier-Stokes simulation localised on the wavenumber $k_i=20$ and setting $F=0$:![[Geophysical turbulence 2026-12-07 23.43.24.excalidraw]]Here, $a,b,c$ represent the vorticity field initially, at intermediate time, and at the end time of the simulation. On the right is the energy spectrum on a logarithmic scale:
> We initially see a peak at the intermediate scale (around $1/k_i$).
> Over time, smaller vortices (as shown in $a$) transfer energy to larger ones (as shown in $c$).
> Larger vortices correspond to smaller values of $k$, and so we see that they become the most energetic structures (ash shown on the right).

This kind of energy transfer is known as the inverse cascade, as opposed to the forward cascade seen in 3D turbulence. To make this notions more rigorous, let us analyse the evolution of energy distribution in wavenumber space. For sufficiently narrow initial energy spectrums, we define the characteristic wavenumber:$$\Large k_i=\frac{\int kE(k)dk}{\int E(k)dk}=\frac{\int kE(k)dk}{E_\text{total}}$$
A fundamental characteristic of turbulence is mixing, explaining the spread of this narrow spectrum in wavenumber space. Strong nonlinear interactions cause energy transfer to other scales, which we quantify with:$$\Large\begin{aligned}
W&=\int(k-k_i)^2E(k)dk\\
&=\int k^2E(k)dk-2k_i\int kE(k)dk+k_i^2\int E(k)dk\\
_\text{recalling defns}&=(Z_\text{total})-2k_i(k_iE_\text{total})+k_i^2(E_\text{total})\\
\implies&W=Z_\text{total}-k_i^2E_\text{total}
\end{aligned}$$Since both energy and enstrophy are conserved in 2D turbulence, differentiating the above wrt $t$ gives:$$\Large\begin{aligned}
\frac{dW}{dt}&=\frac{dZ_\text{total}}{dt}-\frac{d}{dt}(k_i^2E_\text{total})\\
&=0-E \frac{dk_i^2}{dt}-k_i^2\frac{dE}{dt}\\
\implies \frac{dk_i^2}{dt}&=-\frac{1}{E}\frac{dW}{dt}
\end{aligned}$$
Initial spreading of the energy spectrum implies $\frac{dW}{dt}>0$, so $\frac{dk_i^2}{dt}<0$ and we see a decrease in $k_i$ over time. This indicates that the typical length scale of vortices increases, consistent with our intuition.

## Forced equations:
We have so far considered the unforced Navier-Stokes equations, consider forcing the flow at an intermediate scale $k_F$. We expect energy to cascade upwards for $k<k_F$, and therefore enstrophy must cascade downwards from $k>k_F$. This dynamic between energy and enstrophy is known as the dual cascade, pictured below:![[Geophysical turbulence 2026-12-08 00.17.04.excalidraw]]In order for statistical stationarity to hold, we must have that energy is dissipated at scales much larger than forcing scales.