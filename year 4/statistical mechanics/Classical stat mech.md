
We have studied [[Ensembles and Kinetic theory#Microstates, Macrostates, and Ensembles|ensembles]] as probability densities, we now wish to associate a given density $\rho$ with a macrostate $M$. We do this with a few different ensembles:
> We define the Microcanonical ensemble$$\huge M=(E,V,N)$$, characterised by energy $E$, volume $V$, and # of particles $N$.
> We define the Canonical ensemble$$\huge M=(T,V,N)$$, where $T$ is temperature.
> We define the Grand canonical ensemble$$\huge M=(T,V,\mu)$$, where $\mu$ is the chemical potential.

For now we focus on the first, the Microcanonical ensemble.

# Microcanonical ensemble:

This is most appropriate for an isolated system with fixed energy, volume, and # of particles. As we have fixed energy, all accessible microstates will have:$$\huge H(q,p)=E\text{ conserved}$$We saw [[Ensembles and Kinetic theory#Classical Hamiltonian mechanics|phase space]] $\mathcal{P}$ was $6N$ dimensional (in $\Re^3$), and so the above defines a $6N-1$ dimensional hypersurface. All microstates on this hypersurface are equally probable, so we require$$\Large \rho_{E,V,N}=\frac{1}{\mathcal{N}(E,V,N)}\delta(H(q,p)-E)$$, where $\mathcal{N}$ can be thought of as the # of microstates. $\rho$ is still a probability density, and so normalisation imposes:$$\Large \int d\mu\rho=1\iff\mathcal{N}(E,V,N)=\int_\mathcal{P}d\mu\,\delta(H(q,p)-E)$$Note $\mathcal{N}$ is manifestly dimensional, so a more apt description is the "area" of the hypersurface in $\mathcal{P}$. Defining$$\Large u(E)=\int_\mathcal{P}d\mu\,\theta(E-H(q,p))$$, where $\theta$ is the Heaviside step function, we see that:$$\Large \frac{d\theta(x)}{dx}=\delta(x)\implies \mathcal{N}(E)=\frac{d u(E)}{dE}$$

We can also define the Microcanonical ensemble using infinitesimal energy ranges by$$\Large \rho_{[E,E+dE]}(q,p)=\frac{\theta(E+dE-H(q,p))-\theta(E-H(q,p))}{\mathcal{N}([E,E+dE])}$$, where the denominator calculated the volume of phase space where $E<H<E+dE$ and the numerator evaluated to $1$ if $E<H<E+dE$ and $0$ otherwise. Taking the limit $dE\to0$:$$\Large\lim_{dE\to0}\rho_{[E,E+dE]}=\frac{\frac{d}{dE}\theta(E-H(q,p))dE}{\frac{d}{dE}u(E)dE}=\frac{\delta(E-H(q,p))}{\mathcal{N}(E)}$$

## Statistical entropy:
Boltzmann claims we have a more intuitive definition of [[Thermodynamics#Entropy and the arrow of time|entropy]] at the $\mu$-state level$$\Large S(E,V,N)=k_B\log(\Omega(E,V,N))$$, where $\Omega$ is the # of accessible $\mu$-states on the $H=E$ hypersurface. This is related to $\mathcal{N}(E,V,N)$ by:$$\Large \Omega(E,V,N)=\frac{\mathcal{N}(E,V,N)}{\mathcal{N}_0}$$Here, $\mathcal{N}_0$ is the area per microstate along the hypersurface. Generally, $\Omega$ grows with $N$ (# of particles). The constant $k_B$ in our new entropy definition is known as Boltzmann's constant, which has units $\text{JK}^{-1}$ (energy). We mentioned the correlation between lack of information and entropy, which we gain new insight on via our $\mu$-state understanding. Larger entropy is associated with less certainty about the $\mu$-state we are in. Note $\mathcal{N}_0$ here is necessitated by$$\Large \mathcal{N}=\int_\mathcal{P}d\mu\,\delta(H-E)=\int_\mathcal{P}\prod_I(dq_idp_i)\delta(H-E)\sim\text{pos}^{3N}\text{mom}^{3N}$$, a dimension full quantity. Re-scaling $\mathcal{N}_0$ has the overall effect of shifting entropy $S$ by a constant. This $\mathcal{N}_0$ appears as we are trying to use classical physics to describe an inherently quantum world, in which there is no such notion as phase space (due to the uncertainty principle). We do not need $\mathcal{N}_0$ in a quantum description, as states allowed by $E=H$ will be discrete and we find a discrete "PDF" for the microcanonical ensemble:$$\Large p_n=\frac{1}{\Omega(E)}\delta_{E,E_N}$$
## Second and zeroth laws of thermodynamics:
We proceed by ignoring $\mathcal{N}_0$, i.e. working in a quantum statistical mechanics formalism. Consider two isolated sub-systems with Hamiltonians $H_1,H_2$ and initial energy $E_1^0,E_2^0$. We can then find the total # of accessible microstates to simply be:$$\Large \Omega(E_1^0,E_2^0)=\Omega(E_1^0)\Omega(E_2^0)$$We can then find the combined initial entropy of the system:$$\Large\begin{aligned}
S_0=S(E_1^0,E_2^0)&=k_B\log(\Omega(E_1^0)\Omega(E_2^0))\\
&=S_1(E_1^0)+S_2(E_2^0)
\end{aligned}$$Now we allow these systems to exchange energy while:
> holding total energy fixed:$$\Large E=E_1+E_2=E_1^0+E_2^0$$
> holding the Hamiltonian fixed:$$\Large H=H_1+H_2+\epsilon H_\text{int}$$Noting the presence of our [[Interacting QFT#Interaction|interaction]] Hamiltonian, which we typically neglect as contributions from it are negligible.

Before this exchange, we had constraints $H_1=E_1^0,H_2=E_2^0$ and so we localised to a $\text{codim-}2$ hypersurface in phase space. After, we had but one constraint $H=H_1+H_2=E=E_1^0+E_2^0$ and so we are now localised to a $\text{codim-}1$ hypersurface. We now have many more $\mu$-states accessible to us, and so entropy must have increased. This is the second law of thermodynamics at the $\mu$-scopic scale.

More quantitatively, we can write$$\Large\begin{aligned}
\Omega(E)&=\sum_{E_1}\Omega_1(E_1)\Omega_2(E-E_1)\\
&\sim\int dE_1\Omega_1(E_1)\Omega_2(E-E_1)\\
&\sim\int dE_1\exp\left(\frac{1}{k_B}(S_1(E_1)+S_2(E-E_1))\right)\\
_{\text{using }\int\text{ of large }\exp}\exp\left(\frac{S(E)}{k_B}\right)&\approx\exp\left(\frac{1}{k_B}(S_1(E_*)+S_2(E-E_*))\right)\\
&\approx\exp\left(\frac{S_\text{max}}{k_B}\right)
\end{aligned}$$, where we borrowed some knowledge about [[Elements of Probability#Mathematical interlude - Integrals of large exponentials|integrals of large exponentials]]. We know that $E_*$ maximises $S(E_1,E-E_1)$ and so we proceed:$$\Large\begin{aligned}
\frac{\partial }{\partial E_1}(S_1(E_1)+S_2(E-E_1))\vert_{E_1=E_*}&=0\\
\implies S_\text{max}\geq S_0=S(E_1^0,E_2^0)&=S_1(E_1^0)+S_2(E-E_1^0)
\end{aligned}$$That is, $E_1\to E_*$ reaches a new equilbrium after we allow the systems to exchange energy. We have been provided with a $\mu$-scopic definition of equilibrium, the place where entropy is maximised. Computing the partial derivatives in the first line$$\Large\begin{aligned}
\implies S_1'(E_*)&=S_2'(E-E_*)\\
_\text{recalling}\frac{1}{T}&=\left(\frac{\partial S}{\partial E}\right)_{V,N}\\
\implies S_1'(E_*)=\frac{1}{T_1}&=\frac{1}{T_2}=S'_2(E-E_*)\\
\implies T_1&=T_2
\end{aligned}$$, we have arrived at the zeroth law!

We have found that entropy is equivalent to the number of accessible states on a microscopic scale, while inverse temperature if the derivative of this wrt energy. Let us now consider two systems at slightly different temperatures brought into contact:
> Although energy is exchanged, total energy is conserved and so:$$\Large\delta E_1+\delta E_2=0$$
> Assuming these changed in energy are small, we examine the total change in entropy:$$\Large\begin{aligned}
\delta S&=\frac{\partial S_1(E_1)}{\partial E}\delta E_1+\frac{\partial S_2(E_2)}{\partial E}\delta E_2\\
&=\left(\frac{\partial S_1(E_1)}{\partial E}-\frac{\partial S_2(E_2)}{\partial E}\right)\delta E_1\\
&=\left(\frac{1}{T_1}-\frac{1}{T_2}\right)\delta E_1>0
\end{aligned}$$We have said this is positive as entropy never decreases. 
> We therefore see that if $\delta E_1<0$ we must have $T_1>T_2$ and vice versa, i.e. energy flows from the hotter system to the colder.

## Thermodynamic stability:
So far, we have only extremised entropy, never verified that the extremum was a minimum. Let us therefore compute the second derivative$$\Large \frac{\partial^2S}{\partial E^2}=\frac{\partial }{\partial E}\frac{1}{T}=-\frac{1}{T^2}\frac{\partial T}{\partial E}=-\frac{1}{T^2C_V}$$, where we kept all $V,N$ fixed and $C_V$ is [[Thermodynamics#Energy, heat, and the 1st Law|specific heat capacity]] at a fixed volume. Therefore this derivative is negative if $C_V>0$, this is intuitive as adding energy should make the temperature increased. If this is satisfied, we say the system is thermodynamically stable.

## Work and the first law:
Now let us consider the first law of thermodynamics in the microcanonical ensemble. Consider an energetically isolated system, dependent on volume $V$, # of particles $N$, etc. We denote these by a vector of generalised displacements $\underline{x}=(V,N,\dots)$. Changing coordinates $\underline{x}\to\underline{x}+d\underline{x}$, we see work $\dbar W=\underline{y}\cdot d\underline{x}$ is done on the system where $\underline{y}$ is the vector of conjugate generalised forces.

The system is isolated, so we have:$$\Large dE=\dbar W=\underline{y}\cdot d\underline{x}$$Let us see how the entropy changed under such transformation:$$\Large\begin{aligned}
dS(E,\underline{x})&=S(E+\underline{y}\cdot d\underline{x},\underline{x}+d\underline{x})-S(E,\underline{x})\\
&=S(E+\underline{y}\cdot d\underline{x},\underline{x}+d\underline{x})-S(E,\underline{x}+d\underline{x})+S(E,\underline{x}+d\underline{x})-S(E,\underline{x})\\
&=\left(\frac{\partial S}{\partial E}|_\underline{x}+\frac{\partial S}{\partial \underline{x}}|_E\right)\cdot d\underline{x}
\end{aligned}$$Now we imagine allowing these coordinates to change. In our case, the system will maximise entropy by changing $\underline{x}\to\underline{x}+d\underline{x}$, unless the entropy was already maximised (i.e. bracketed term vanishes). Therefore, if we are in equilibrium we have:$$\Large \frac{\partial S}{\partial E}|_\underline{x}+\frac{\partial S}{\partial \underline{x}}|_E=0\implies \frac{\partial S}{\partial\underline{x}}|_E=-\frac{\underline{y}}{T}$$
Now let us consider a more general variation, where we allow energy to change also. In this case we have:$$\Large\begin{aligned}
dS(E,\underline{x})&=S(E+dE,\underline{x}+d\underline{x})-S(E,\underline{x})\\
&=S(E+dE,\underline{x}+d\underline{x})-S(E,\underline{x}+d\underline{x})+S(E,\underline{x}+d\underline{x})-S(E,\underline{x})\\
&=\frac{\partial S}{\partial E}|_\underline{x}dE+\frac{\partial S}{\partial \underline{x}}|_Ed\underline{x}\\
&=\frac{1}{T}(dE-\underline{y}\cdot d\underline{x})\\
\implies dE&=TdS+\underline{y}\cdot d\underline{x}
\end{aligned}$$We have recovered the first law of thermodynamics in differential form. Note that the second term becomes $-p\,dV$ if the only generalised displacement is $V$.

# The ideal gas:

We can now derive the properties of the ideal gas ($PV=Nk_BT$) from first principles (yay!). Consider $N$ gas molecules confined in a box of volume $V$, the Hamiltonian is then the sum of $N$ single-particle Hamiltonians:$$\Large H+\sum_{I=1}^N\left(\frac{\underline p_I^2}{2m}+U(\underline{q}_I)\right)$$Here, potential energy $U(\underline{q}_I)=0$ if $\underline{q}_I$ is inside the box and infinite otherwise. Boltzmann dictates the probability for the whole system is:$$\Large \rho_{E,V,N}(q,p)=\frac{1}{\mathcal{N}(E,V,N)}\delta(H(q,p)-E)$$We now calculate the entropy of an ideal gas and compare to thermodynamics.

## Calculating $\mathcal{N}$:
We start by looking at the accessible volume in phase space $\mathcal{N}$:$$\Large\begin{aligned}
\mathcal{N}(E,V,N)&=\int_\mathcal{P}\prod_{I=1}^Nd^3q_I\,d^3p_I\delta(H(q,p)-E)\\
&=\int_\mathcal{P}\prod_{I=1}^N d^3q_I\,d^3p_I\delta\left(\sum_{I=1}^N\left(\frac{\underline{p}_I^2}{2m}+U(\underline{q}_I)\right)-E\right)\\
&=V^N\int\prod_{I=1}^Nd^3p_I\delta\left(\sum_{I=1}^N\frac{\underline{p}_I^2}{2m}-E\right)
\end{aligned}$$Note we integrated over $q_I$ in the last line to pull out a factor of $V^N$, which makes sense if you think about it. Let us think about this integral, we are integrating over a $3N$ dimensional vector $\underline{p}_I$. $\sum_I\underline{p}_I^2$ can therefore be considered to be the square distance from the origin in $3N$ dimensional space. It makes sense that this integral is spherically symmetric. This suggests that we should switch to polar coordinates, with our "radius"$$\Large p=\sqrt{\sum_{I=1}^N\underline{p}_I^2}$$and our $3N-1$ angular integration variables we will call $\theta_{3N-1}$. In general, the integration measure will transform by the Jacobian determinant:$$\Large\begin{aligned}
x_1,\dots,x_N\to y_1,\dots,y_N\implies\prod_idx_i&=\begin{vmatrix}\frac{\partial x_1}{\partial y_1} & \dots & \frac{\partial x_1}{\partial y_N}\\
\vdots & \ddots & \vdots\\
\frac{\partial x_N}{\partial y_1} & \dots & \frac{\partial x_N}{\partial y_N}\end{vmatrix}\prod_idy_i\\
\implies\prod_{I=1}^Nd^3p_I&=d^{3N-1}\theta_{3N-1}dp\,p^{3N-1}
\end{aligned}$$For $N=1$ this reproduces the normal relation between Euclidean and polar coordinates in $\Re^3$.
We find our integral becomes:$$\Large\begin{aligned}
\mathcal{N}(E,V,N)&=V^n\int d^{3N-1}\theta_{3N-1}dp\,p^{3N-1}\delta\left(\frac{p^2}{2m}-E\right)\\
&=V^N\Omega_{3N}\int dp\,p^{3N-1}\delta\left(\frac{p^2}{2m}-E\right)
\\
_\text{where }\Omega_{3N}&=\int d^{3N-1}\theta_{3N-1}
\end{aligned}$$We could introduce $\Omega_{3N}$ due to the integrand being independent of any angle. Here, $\Omega_{3N}$ can be thought of as the surface area of a $3N-1$ dimensional sphere in $3N$ dimensions. 

To finish this integral, we change variables $\epsilon=\frac{p^2}{2m}\implies d\epsilon=\frac{p}{m}dp=\frac{\sqrt{2m\epsilon}}{m}dp$:$$\Large \mathcal{N}(E,V,N)=V^N\Omega_{3N}\int d\epsilon\frac{m}{\sqrt{2m\epsilon}}(\sqrt{2m\epsilon})^{3N-1}\delta(\epsilon-E)$$Finally we can evaluate the delta function to escape the integral and arrive at:$$\Large \mathcal{N}(E,V,N)=V^N\Omega_{3N}\frac{1}{2E}(2mE)^{3N/2}$$One can find that:$$\Large \Omega_M=\frac{2\pi^{M/2}}{\Gamma(M/2)},\,\,\Gamma(z)=\int_0^\infty dt\,t^{z-1}e^{-t}$$Putting this all together, we have:$$\Large \mathcal{N}(E,V,N)=V^N\frac{2\pi^{3N/2}}{2E\Gamma(3N/2)}(2mE)^{3N/2}$$
## Finding entropy:
Recall entropy is given by:$$\Large S(E,V,N)=k_B\log\Omega(E,V,N),\,\,\Omega(E,V,N)=\frac{\mathcal{N}(E,V,N)}{\mathcal{N}_0}$$We are yet to deal with $\mathcal{N}_0$, which we attack with a dimensional argument. Noting $\mathcal{N}$ has dimensions $(\text{length}\cdot\text{momentum})^{3N}/\text{energy}$ and that we want $\Omega$ to be dimensionless, we must have that $\mathcal{N}_0$ has the same dimension. We therefore choose$$\Large \mathcal{N}_0=\frac{h^{3N}}{E}f(N)$$, where $h$ is a constant of units $\text{length}\cdot\text{momentum}$. When we quantum mechanics all over ourselves, we find that $h$ is actually Planck's constant and can be thought of as the "area of a single state". $f(N)$ is a dimensionless function of the number of particles $N$, which we leave arbitrary for now.

We are finally ready to calculate entropy:$$\Large\begin{aligned}
S(E,V,N)&=k_B\log\Omega(E,V,N)\\
&=k_B\log\left(V^N\frac{2\pi^{3N/2}}{\Gamma\left(3N/2\right)2E}\frac{(2mE)^{3N/2}}{\frac{h^{3N}}{E}f(N)}\right)\\
&=Nk_B\log\left(\frac{V(2\pi mE)^{3/2}}{h^3}\right)-k_B\log\Gamma\left(\frac{3N}{2}\right)-k_B\log f(N)
\end{aligned}$$I don't like the Gamma function being here, so let us use its relation to the factorial and Stirling's formula to write$$\Large \log\Gamma\left(\frac{3N}{2}\right)\approx\frac{3N}{2}\left(\log\frac{3N}{2}-1\right)=\frac{3N}{2}\log\frac{3N}{2e}$$, for large $N$ of course. Substituting this into the above, we find our expression for entropy of an ideal gas with energy $E$, number of particles $N$, each with mass $m$:$$\Large S=Nk_B\log\left(\frac{V}{h^3}\left(\frac{4\pi em}{3}\frac{E}{N}\right)^{3/2}\right)-k_B\log f(N)$$
## Implications:
Let us see what this formula implies for certain macroscopic quantities. We start by looking at temperature$$\Large \frac{1}{T}=\frac{\partial S}{\partial E}|_{V,N}=\frac{\partial }{\partial E}(Nk_B\log E^{3/2}+\dots)=\frac{3}{2}\frac{Nk_B}{E}$$, which we usually invert to write $E$ as a function of $T$:$$\Large \implies E=\frac{3}{2}Nk_BT$$The factor of $3$ in the numerator comes from the fact we work in $3$ dimensions, the whole prefactor would be $d/2$ in $d$ dimensions. This makes sense, as the particle is free to move in more dimensions and so a higher energy is associated to the same temperature.

Now let us find pressure, which we already have an expression for in terms of entropy:$$\Large\begin{aligned}
dE&=TdS-pdV\\
\implies dS&=\frac{dE}{T}+\frac{p}{T}dV\\
\implies \frac{p}{T}&=\frac{\partial S}{\partial V}|_{E,N}\\
&=\frac{\partial }{\partial V}(Nk_B\log V+\dots)\\
&=\frac{Nk_B}{V}\\
\implies pV&=Nk_BT
\end{aligned}$$We have successfully recovered macroscopic properties of the ideal gas from microscopic properties of individual molecules obeying Hamiltonian mechanics.

## Gibbs paradox:
We expect entropy to be an extensive quantity, that is, it scales like $N$ (at large $N$). Both $V,E$ are extensive so let us rewrite our expression for entropy:$$\Large S=Nk_B\left(\frac{3}{2}\log\left(\frac{E}{N}\right)+\log V+\log\text{const}\right)-k_B\log f(N)$$The $\log V$ term in the brackets causes $S$ to scale like $N\log N$, breaking extensivity. This is known as the Gibbs paradox, and to remedy it we must fix $f(N)$.

The lack of extensivity hints at a deeper problem, setting $f(N)=1$ we can write the expression for entropy as:$$\Large\begin{aligned}
_\text{defining }\sigma&=\frac{3}{2}\log\left(\frac{4\pi em}{3h^2}\log\frac{E}{N}\right)\\
\implies S(E,V,N)&=Nk_B(\log V+\sigma)
\end{aligned}$$Note that $\sigma$ depends only on the ratio $E/N$. Now consider two boxes of gas with two sets of particles and volumes $(E_1,V_1,N_1),(E_2,V_2,N_2)$ which we set to the same temperature. From our recently derived formula, we find$$\Large\frac{3}{2}k_BT=\frac{E_1}{N_1}=\frac{E_2}{N_2}$$that the energy per particle is the same for both gasses. Let us calculate the initial entropy$$\Large S_i=S_1+S_2=N_1k_B(\log V_1+\sigma_1)+N_2k_B(\log V_2+\sigma_2)$$, noting that as $\sigma$ depends only on energy per particle we have $\sigma_1=\sigma_2=\sigma$. Now let us put the boxes into contact so that $V=V_1+V_2$. As we set the gasses to equal temperature, this will not change after mixing. Final entropy is therefore:$$\Large S_f=N_1k_B\log(V_1+V_2)+N_2k_B\log(V_1+V_2)+k_B(N_1\sigma_1+N_2\sigma_2)$$We see that the only change in entropy comes from the extra freedom associated with the particle positions. Such change is called the entropy of mixing:$$\Large\Delta S_\text{mix}=S_f-S_i=N_1k_B\log\left(\frac{V}{V_1}\right)+N_2k_B\log\left(\frac{V}{V_2}\right)$$

Now, if these gasses were identical (same density), we would expect entropy to be unchanged after mixing. We have explicitly calculated a change in entropy and so we have a paradox. Because the particles are indistinguishable, we should not be able to tell the initial and final states apart. This is to say, we may have overcounted entropy by a factor of $N!$ (permutations of particles amongst each other). 

To account for this, we set $f(N)=N!$ and use Stirling's formula to write $\log N!\approx N\log(N/e)$:$$\Large\implies S=Nk_B\left(\log\left(\frac{V}{N}\frac{1}{h^3}\left(\frac{4\pi e}{3}\frac{mE}{N}\right)^{3/2}\right)+1\right)\sim N$$We can use this to find another expression for the entropy of mixing for indistinguishable particles. Instead of a final state expressed in terms of $N_1,N_2$, we will find a state in terms of the total number of particles $N=N_1+N_2$:$$\Large
\frac{1}{k_B}\Delta S_\text{mix}=(N_1+N_2)\log\frac{V_1+V_2}{N_1+N_2}-N_1\log\frac{V_1}{N_1}-N_2\log\frac{V_2}{N_2}=0
$$This is what we expect, entropy should remain constant for the mixing of indistinguishable gasses. Note that from our Hamiltonian perspective, we had $H(q_i,p_i)$ for each particle and therefore we treated them as distinguishable. This lead to setting $f(N)=N!$, which we could've avoided by choosing our integration measure to be:$$\Large d\mu=\frac{1}{h^{3N}N!}\prod_idq_idp_i$$
Defining the thermal wavelength $\lambda$ with$$\Large \frac{1}{\lambda^3}=\frac{1}{h^3}\left(\frac{4\pi}{3}\frac{mE}{N}\right)^{3/2}$$, we can write entropy as$$\Large S=Nk_B\left(\log\frac{V}{N\lambda^3}+\frac{5}{2}\right)$$, known as the Sackur-tetrode equation.

# Misc calculations:

We can think of chemical potential $\mu$ as the conjugate variable to $N$, characterised through the first law$$\Large dE=TdS-pdV+\mu dN$$, from which one can derive:$$\Large\begin{aligned}
\frac{\mu}{T}&=-\frac{\partial S}{\partial N}|_{V,E}\\
_\text{ideal gas}\implies\mu&=-\frac{S}{N}+\frac{5}{2}k_B
\end{aligned}$$
We can also find the unconditional PDF $p(\underline{p}_1)$ of a single particle, for $N$ particles in a box:$$\Large\begin{aligned}
p(\underline{p}_1)&=\int d^3q_1\prod_{i=2}^Nd^3q_i\,d^3p_i\rho_{E,V,N}(q_i,p_i)\\
\rho_{E,V,N}(q_i,p_i)&=\frac{1}{N}\delta(H(q_i,p_i)-E)
\end{aligned}$$If particle $1$ has momentum $\underline{p}_1$, the total energy of the other particles must be $E-\frac{\underline{p}_1^2}{2m}$:$$\Large\begin{aligned}
\implies\int\prod_{i=2}^Nd^3q_id^3p_i\delta(H(q_i,p_i)-E)&=\int\prod_{i=2}^Nd^3q_id^3p_i\delta\left(H(q_{i\geq2},p_{i\geq2})-E+\frac{\underline{p}_1^2}{2m}\right)\\
&=\mathcal{N}\left(E-\frac{\underline{p}_1^2}{2m},V,N-1\right)\\
\implies p(\underline{p}_1)&=V\frac{\mathcal{N}(E-\frac{\underline{p}_1^2}{2m},V,N-1)}{\mathcal{N}(E,V,N)}\\
&=c\frac{(2mE-\underline{p_1}^2)^{3(N-1)/2}}{(2mE)^{3N/2}}\\
&=c\left(1-\frac{\underline{p}_1^2}{2mE}\right)^{3(N-1)/2}\frac{1}{(2mE)^{3/2}}\\
&=c\left(1-\frac{\underline{p}_1^2}{3mk_BTN}\right)^{3(N-1)/2}\frac{1}{(2mE)^{3/2}}\\
&\to c\exp\left(-\frac{\underline{p_1}^2}{2mk_BT}\right)
\end{aligned}$$Note that the proportionality constant $c$ can depend on $E,V,N$, this just characterises the large $N$ limit.