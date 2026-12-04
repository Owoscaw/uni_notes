
Now we have [[QFT in canonical formalism|quantised a free massive complex scalar field]], we will look at QFTs with interactions. We will mostly look at interacting theories of real scalar fields, whose action is:$$\Large S[\phi]=\int d^4x\left(-\frac{1}{2}\partial_\mu\phi\partial^\mu\phi-\frac{m^2}{2}\phi^2\right)$$After quantising, we find the Fourier expansion:$$\Large\phi(t,\underline{x})=\int\frac{d^3k}{(2\pi)^3}\frac{1}{\sqrt{2\omega_\underline{k}}}(a_\underline{k}e^{-i\omega_\underline{k}t+i\underline{k}\cdot\underline{x}}+a_\underline{k}^\dagger e^{i\omega_\underline{k}t-i\underline{k}\cdot \underline{x}})$$Note that particles in the real scalar theory are their own antiparticles, so no $b$-type operators. These operators satisfy the usual [[QFT in canonical formalism#Equal-time commutation relations|commutation relations]]$$\Large [a_\underline{k},a_\underline{k'}^\dagger]=(2\pi)^3\delta^{(3)}(\underline{k}-\underline{k'})$$, and the [[QFT in canonical formalism#Normal ordering|normal ordered]] Hamiltonian takes form:$$\Large :H_0:=\int\frac{d^3k}{(2\pi)^3}\omega_\underline{k}a_\underline{k}^\dagger a_\underline{k}\equiv H_0$$We can construct our Fock space by introducing the vacuum state annihilated by $a_\underline{k}$ and introducing particle/multiparticle states by acting with $a_\underline{k}^\dagger$. These are eigenstates of the Hamiltonian, and will have eigenvalues given by:$$\Large [H_0,a_\underline{k}]=-\omega_\underline{k}a_\underline{k},\,\,[H_0,a_\underline{k}^\dagger]=\omega_\underline{k}a_\underline{k}^\dagger$$

The simplest example of an interacting QFT is $\phi^4$ theory, with action:$$\Large S[\phi]=\int d^4x\left(-\frac{1}{2}\partial_\mu\phi\partial^\mu\phi-\frac{m^2}{2}\phi^2-\frac{\lambda}{4!}\phi^4\right)$$This additional quartic term forces the action to no longer be quadratic in $\phi$, allowing particles to interact with one another. $\lambda$ is known as the coupling constant, and is varied to control the strength of the interaction. We assume it is small and expand in powers of $\lambda$. At leading order, we just recover the action for a free massive scalar field. We then try to solve the interacting theory order by order in $\lambda$, known as [[Perturbation theory|perturbation theory]]. 

More generally, we consider theories like$$\Large S[\phi]=\int d^4x\left(-\frac{1}{2}\partial_\mu\phi\partial^\mu\phi-\frac{m^2}{2}\phi^2+\sum_{n\geq3}\frac{\lambda_n}{n!}\phi^n\right)$$with coupling constants $\lambda_n$. Since we set $\hbar=c=1$ a while ago, we measure time length and mass by a single mass scale. We denote the mass dimension of a quantity by square brackets, and we have $[\text{mass}]=-[\text{time}]=-[\text{length}]=1$ so that $[\hbar]=[c]=0$. The action should have the same units as $\hbar$, i.e. vanishing mass dimension $[S]=0$:
> $x$ is a spacetime point so $[x]=-1\implies[d^4x]=-4$ and $[\partial_\mu]=1$. In order for each term in the action to result in mass dimension $0$, we must have:$$\Large [\phi]=1,\,\,[m]=1,\,\,[\lambda_n]=4-n$$

Since the couplings carry mass dimension, we need them to be small wrt another object with the same mass dimension. Considering a process at some energy scale $E$, the dimensionless quantity we want is:$$\huge \lambda_nE^{n-4}$$For $n<4$, this quantity is small at high energies and large at low energies. We call such couplings $\lambda_{\{1,2,3\}}$ relevant, as they dictate low energy behaviour. In relativistic theory we have $E\geq m$, so we can make the combination small by taking $\lambda_{\{1,2,3\}}<<m$. For $n=4$, the combination does not depend on energy scale, we say the coupling is marginal and take $\lambda_4<<1$. Typically, high energy interactions are unavoidable in QFT so irrelevant operators lead to non-renormalisable theories.

# Interaction:

We start studying interactions by splitting the Hamiltonian of $\phi^4$ theory into a free and interacting part:$$\Large\begin{aligned}
H&=\int d^3x\left(\frac{1}{2}\pi^2+\frac{1}{2}\underline{\nabla}\phi\cdot\underline{\nabla}\phi+\frac{1}{2}m^2\phi^2+\frac{\lambda}{4!}\phi^4\right)\\
&=\int d^3x\left(\frac{1}{2}\pi^2+\frac{1}{2}\underline{\nabla}\phi\cdot\underline{\nabla}\phi+\frac{1}{2}m^2\phi^2\right)+\frac{\lambda}{4!}\int d^3x\phi^4\\
&=H_0+H_\text{int}
\end{aligned}$$If we know some operator at a reference time $t_0$, the Heisenberg picture allows us to find the time evolution of the operator:$$\Large\mathcal{O}_H(t)=e^{iH(t-t_0)}\mathcal{O}_H(t_0)e^{-iH(t-t_0)}=e^{iH(t-t_0)}\mathcal{O}_S e^{-iH(t-t_0)}$$Where we take the Schrodinger picture operator to be the Heisenberg picture operator evaluated at $t_0$, denoting each by $\mathcal{O}_S,\mathcal{O}_H(t)$ respectively. Note this implies $H_H=H_S$ and so we drop the subscript. Similarly, states evolve as:$$\Large |\psi_S(t)\rangle=e^{-iH(t-t_0)}|\psi_S(t_0)\rangle=e^{-iH(t-t_0)}|\psi_H\rangle$$
These forms of time evolution require exponentiation of the Hamiltonian, which is difficult due to the interaction terms. We do know how to exponentiate $H_0$, which we used to find the Fourier expansion form of the free theory previously. Therefore we define $\mathcal{O}_I(t)$ to be the operator time-evolved using only the Schrodinger picture free Hamiltonian $H_{0S}$:$$\Large \mathcal{O}_I(t)=e^{iH_{0S}(t-t_0)}\mathcal{O}_Se^{-iH_{0S}(t-t_0)}$$This defines our interaction picture, hence the subscript $I$. We can now relate the Heisenberg picture operator to the interaction picture operator by:$$\Large\begin{aligned}
\mathcal{O}_I(t)&=e^{iH_{0S}(t-t_0)}e^{-iH(t-t_0)}\mathcal{O}_H(t)e^{iH(t-t_0)}e^{-iH_{0S}(t-t_0)}\\
\implies |\psi_I(t)\rangle&=e^{iH_{0S}(t-t_0)}|\psi_S(t)\rangle\\
&=e^{iH_{0S}(t-t_0)}e^{-iH(t-t_0)}|\psi_H\rangle
\end{aligned}$$This picture we defined is a hybrid of the Heisenberg and Schrodinger pictures, with operators evolving by $H_0$ and states evolving by $H_\text{int}$.

We can now construct our interaction picture field, an operator in the interacting QFT. Parametrising the field and it's conjugate momentum as$$\Large\begin{aligned}
\phi_S(\underline{x})&=\int\frac{d^3k}{(2\pi)^3}\frac{1}{\sqrt{2\omega_\underline{k}}}(a_\underline{k}e^{-i\omega_\underline{k}t_0+i\underline{k}\cdot\underline{x}}+a_\underline{k}^\dagger e^{i\omega_\underline{k}t_0-i\underline{k}\cdot\underline{x}})\\
\pi_S(\underline{x})&=-i\int\frac{d^3k}{(2\pi)^3}\sqrt{\frac{\omega_\underline{k}}{2}}(a_\underline{k}e^{-i\omega_\underline{k}t_0-i\underline{k}\cdot\underline{x}}+a_\underline{k}^\dagger e^{i\omega_\underline{k}t_0-i\underline{k}\cdot\underline{x}})
\end{aligned}$$, we find we can write the free Schrodinger Hamiltonian as:$$\Large H_{0S}=\int\frac{d^3k}{(2\pi)^3}\omega_\underline{k}a_\underline{k}^\dagger a_\underline{k}$$

Time dependence of the field and free Hamiltonian take a complex form in the Heisenberg picture, however in our interaction picture, they take a simpler form:
> Starting from the canonical commutation relations$$\Large\begin{aligned}
[\phi(\underline{x}),\phi(\underline{y})]=[\pi(\underline{x}),\pi(\underline{y})]&=0,\,\,[\phi(\underline{x}),\pi(\underline{y})]=i\delta^{(3)}(\underline{x}-\underline{y})\\
\implies[a_\underline{k},a_\underline{k'}^\dagger]=(2\pi)^3\delta^{(3)}(\underline{k}-\underline{k}')&,\,\,[H_{0S},a_\underline{k}^\dagger]=\omega_\underline{k}a_\underline{k}^\dagger,\,\,[H_{0S},a_\underline{k}]=-\omega_\underline{k}a_\underline{k}
\end{aligned}$$, with remaining commutators vanishing. 
> Therefore, the interaction picture field in our interacting theory is given by$$\Large\phi_I(t,\underline{x})=\int\frac{d^3k}{(2\pi)^3}\frac{1}{\sqrt{2\omega_\underline{k}}}(a_\underline{k}e^{-\omega_\underline{k}t+i\underline{k}\cdot\underline{x}}+a_\underline{k}^\dagger e^{i\omega_\underline{k}t-i\underline{k}\cdot\underline{x}})$$, the same form as the Heisenberg picture.

Here, we have evolved the field only with the free Hamiltonian which we have studied extensively. It remains to relate the Heisenberg picture to the interaction picture, which we do as follows:$$\Large\begin{aligned}
\mathcal{O}_H(t)&=e^{iH(t-t_0)}\mathcal{O}_H(t_0)e^{-iH(t-t_0)}\\
&=e^{iH(t-t_0)}e^{-iH_{0S}(t-t_0)}\mathcal{O}_H(t_0)e^{iH_{0S}(t-t_0)}e^{-iH(t-t_0)}\\
&=U^\dagger(t,t_0)\mathcal{O}_I(t)U(t,t_0)
\end{aligned}$$Where we have used the time evolution operator, defined next.
## Time evolution operator:
The relation between the Heisenberg and interaction pictures suggest that it will be useful to define the time evolution operator$$\Large U(t,t_0)=e^{iH_{0S}(t-t_0)}e^{-iH(t-t_0)}$$such that:$$\Large\mathcal{O}_I(t)=U(t,t_0)\mathcal{O}_H(t)U^\dagger(t,t_0),\,\,|\psi_I(t)\rangle=U(t,t_0)|\psi_H\rangle$$This can be thought of as the full Hamiltonian evolution minus the free theory Hamiltonian evolution. Note:$$\Large\begin{aligned}
i\frac{\partial }{\partial t}U(t,t_0)&=e^{iH_{0S}(t-t_0)}(-H_{0S}+H)e^{-iH(t-t_0)}\\
&=e^{iH_{0S}(t-t_0)}H_{\text{int }S}e^{-iH_{0S}(t-t_0)}U(t,t_0)\\
&=H_{\text{int }I}(t)U(t,t_0)\\
_\text{where }H_{\text{int }I}(t)&=e^{iH_{0S}(t-t_0)}H_{\text{int }S}e^{-iH_{0S}(t-t_0)}
\end{aligned}$$This is a differential equation of the form:$$\Large\begin{aligned}
i \frac{d}{dt}F(t)&=\alpha(t)F(t)\\
F(t)&=A\exp\left(-i\int_{t_0}^t \alpha(T')dT'\right)
\end{aligned}$$We would naively assume that we can solve this with$$\Large \tilde U(t,t_0)=\exp\left(-i\int_{t_0}^tH_I(t')dt'\right)$$subject to $\tilde U(t_0,t_0)=\mathbb{1}$, however it turns out that the correct solution is given by Dyson's formula, $$\Large U(t,t_0)= T\exp\left(-i\int_{t_0}^tH_I(t')dt'\right)$$, where $T$ is the [[Propagators and Causality#Feynman propagator|time ordering]] operator. Now we can expand the exponential of our operator to write:$$\Large\begin{aligned}
U(t,t_0)&=T\left(\mathbb{1}-i\int_{t_0}^tH_I\left(t'\right)dt'-\frac{1}{2}\int_{t_0}^tdt_1H_I(t_1)\int_{t_0}^tdt_2H_I(t_2)\right)+\mathcal{O}(\lambda^3)\\
&=\mathbb{1}-i\int_{t_0}^tH_I(t')dt'-\frac{1}{2}T\left(\int_{t_0}^tdt_1H_I(t_1)\int_{t_0}^tdt_2H_I(t_2)\right)+\mathcal{O}(\lambda^3)
\end{aligned}$$Note that the first two terms were already time-ordered trivially, so we only need to look at the second-order term:$$\begin{aligned}
T\left(\int_{t_0}^tdt_1H_I(t_1)\int_{t_0}^tdt_2H_I(t_2)\right)&=T\left(\int_{t_0}^tdt_1\int_{t_0}^{t_1}dt_2 H_I(t_1)H_I\left(t_2\right)+\int_{t_0}^tdt_1\int_{t_1}^tdt_2H_I(t_1)H_I(t_2)\right)\\
&=\int_{t_0}^tdt_1\int_{t_0}^{t_1}dt_2H_I(t_1)H_I(t_2)+\int_{t_0}^tdt_1\int_{t_1}^tdt_2H_I(t_2)H_I(t_1)
\end{aligned}$$Here, we used the notion of time ordering to split the integrals so that we integrate earlier times first, and later times second:![[Interacting QFT 2026-11-20 17.26.57.excalidraw]]

We can generalise this to:$$\Large\begin{aligned}
U(t_2,t_1)&=\begin{cases}T\exp(-i\int_{t_1}^{t_2}dt'H_I(t')) & t_2>t_1\\
T\exp(i\int_{t_2}^{t_1}dt'H_I(t')) & t_1>t_2 \end{cases}\\
&=e^{iH_{0S}(t_2-t_0)}e^{-iH(t_2-t_1)}e^{-iH_{0S}(t_1-t_0)}
\end{aligned}$$This makes it clear what we are doing:
> First, we evolve according to the free Hamiltonian from time $t_0$ to $t_1$.
> Next, we evolve according to the full Hamiltonian from time $t_1$ to $t_2$.
> Lastly, we "undo" the time evolution from the free Hamiltonian from time $t_0$ to $t_2$.

It is intuitive to see that this will leave behind the time evolution associated with the full Hamiltonian between times $t_1,t_2$. Note in general, one would systematically compute the form of $U$according to a Feynman diagram. Our operator in this form has the following properties:
> $U(t_1,t_1)=\mathbb{1}$
> $U(t_1,t_2)U(t_2,t_3)=U(t_1,t_3)$, composition
> $(U(t_1,t_2))^\dagger=U(t_2,t_1)=U(t_1,t_2)^{-1}$, unitarity


# Vacuum state and correlation functions:

It remains to relate the ground state $|0\rangle$ of the free Hamiltonian in the Schrodinger picture $H_{0S}$ to $|\Omega\rangle$, the vacuum associated with the full theory. Similarly to the free vacuum, we want $|\Omega\rangle$ to satisfy $H |\Omega\rangle=E_0 |\Omega\rangle$, where $H$ is the full Hamiltonian and we normalise such that $\langle \Omega|\Omega\rangle=1$. The full vacuum state will evolve non-trivially in time, so we define far past/distant future state as:$$\Large |0\rangle=\lim_{t\to-\infty}|0_I(t)\rangle,\,\, \langle 0|=\lim_{t\to+\infty}\langle 0_I(t)|$$We claim that$$\Large\begin{aligned}
\lim_{s\to-\infty}\langle \psi_I(t)|U(t,s)|0\rangle&= \langle \psi_H|\Omega\rangle \langle \Omega|0_H\rangle\\
\lim_{t\to+\infty}\langle 0|U(t,s)|\psi_I(t)\rangle&=\langle 0_H|\Omega\rangle \langle \Omega|\psi_H\rangle
\end{aligned}$$for arbitrary interaction picture states $\langle \psi_I(t)|,|\psi_I(s)\rangle$:
> To show this, we write the LHS of the first claim in the Schrodinger picture as$$\Large \lim_{s\to-\infty}\langle \psi_S(t)|e^{-iH(t-s)}|0_S(s)\rangle$$and insert a complete set of energy eigenstates$$\Large 1=|\Omega_S(s)\rangle  \langle \Omega_S(s)|+\sum_n |n_S(s)\rangle \langle n_S(s)|$$where the sum over $n$ represents the sum and integration over all states other than the vacuum.
> We also assume a mass gap, that is the energies of all other states are strictly greater than $E_0$, the vacuum energy. Therefore we have:$$\begin{aligned}
\lim_{s\to-\infty}\langle \psi_S(t)|e^{-iH(t-s)}&\left(|\Omega_S(s)\rangle \langle \Omega_S(s)|+\sum_n |n_S(s)\rangle \langle n_S(s)|\right)|0_S(s)\rangle\\
&=\lim_{s\to-\infty}e^{-iE_0(t-s)}\langle \psi_S(t)|\Omega_S(s)\rangle \langle \Omega_S(s)|0_S(s)\rangle\\
&+\sum_n \lim_{s\to-\infty}e^{-iE_n(t-s)} \langle \psi_S(t)|n_S(s)\rangle \langle n_S(s)|0_S(s)\rangle
\end{aligned}$$
> Now $E_n-E_0>0$, we have$$\Large\lim_{t\to\infty(1-i\epsilon)}e^{-i(E_n-E_0)}=0$$and so:$$\Large \lim_{s\to-\infty}\frac{e^{-iE_n(t-s)}}{e^{-iE_0(t-s)}}\to\lim_{s\to-\infty}\frac{e^{-iE_n(t-s)}}{e^{-iE_0(t-s)}}e^{\epsilon s(E_n-E_0)}=0$$Therefore contributions from all other states are incomparable to the contribution from the vacuum in the limit, so we drop the sum over $n$ to leave:$$\lim_{s\to-\infty}e^{-iE_0(t-s)}\langle \psi_S(s)|\Omega_S(s)\rangle \langle \Omega_S(s)|0_S(s)\rangle=\lim_{s\to-\infty}\langle \psi_S(t)|e^{-iH(t-s)}|\Omega_S(s)\rangle \langle \Omega_S(s)|0_S(s)\rangle$$As required.

Equivalently, we can write:$$\Large |\Omega\rangle=\lim_{t\to\infty(1-i\epsilon)}\frac{e^{-iHT}|0_H\rangle}{e^{-iE_0t}\langle \Omega|0_H\rangle}$$We now have the formalism needed to write an expression for the time-ordered correlation function $\langle \Omega|T(\phi(y)\phi(x))|\Omega\rangle$ in the interaction picture, where $\phi$ denotes the Heisenberg picture field. Recalling the relations between operators and states in the Heisenberg and interaction pictures with our recently proven identities for $|\Omega\rangle$, we find:$$\Large \langle \Omega|T(\phi(y)\phi(x))|\Omega\rangle=\frac{\langle 0|T(\phi_I(y)\phi_I(x)U(+\infty,-\infty))|0\rangle}{\langle 0_H|\Omega\rangle \langle \Omega|0_H\rangle}$$To show this:
>Let $T(\phi(y)\phi(x))|\Omega\rangle=|\psi_H(y,x)\rangle$, that is a Heisenberg picture state depending on $x,y$.
>We now use our identity to give:$$\Large\begin{aligned}
\langle \Omega|\psi_H(y,x)\rangle&=\frac{\langle 0|U(+\infty,s)|\psi_I(s;y,x)\rangle}{\langle 0_H|\Omega\rangle}\\
&=\frac{\langle 0|U(+\infty ,s)U(s,t_0)|\psi_H(y,x)\rangle}{\langle 0_H|\Omega\rangle}\\
&=\frac{\langle 0|U(+\infty,t_0)|\psi_H(y,x)\rangle}{\langle 0_H|\Omega\rangle}
\end{aligned}$$
> Using the rewritten form of our identity for $\langle 0_H|\Omega\rangle \langle \Omega|0_H\rangle$:$$\Large\begin{aligned}
|\Omega\rangle=\frac{U(t_0,-\infty)|0\rangle}{\langle \Omega|0_H\rangle},&\langle \Omega|=\frac{\langle 0|U(+\infty,t_0)}{\langle 0_H|\Omega\rangle}\\
\implies\langle \Omega|T(\phi(x)\phi(y))|\Omega\rangle&=\frac{\langle 0|U(+\infty,t_0)T(\phi(y)\phi(x))U(t_0,-\infty)|0\rangle}{\langle 0_H|\Omega\rangle \langle \Omega|0_H\rangle}
\end{aligned}$$
> Further assuming $y^0>x^0$ (WLOG), together with the relation between Heisenberg/interaction pictures operators, we find$$\begin{aligned}
\langle \Omega|T(\phi(x)\phi(y))|\Omega\rangle&=\frac{\langle 0|U(+\infty,t_0)U^\dagger(y^0,t_0)\phi_I(y)U(y^0,t_0)U^\dagger(x^0,t_0)\phi_I(x)U(x^0,t_0)U(t_0,-\infty)|0\rangle}{\langle 0_H|\Omega\rangle \langle \Omega|0_H\rangle}\\
&=\frac{\langle 0|U(+\infty,y^0)\phi_I(y)U(y^0,x^0)\phi_I(x)U(x^0,-\infty)|0\rangle}{\langle 0_H|\Omega\rangle \langle \Omega|0_H\rangle}\\
&=\frac{\langle 0|T(\phi_I(y)\phi_I(x)U(+\infty,-\infty))|0\rangle}{\langle 0_H|\Omega\rangle \langle \Omega|0_H\rangle}
\end{aligned}$$where we used the properties of the time evolution operator to combine:$$\Large\begin{aligned}
(+\infty,t_0),(y^0,t_0)\to(+\infty,y^0),\,\,&(x^0,t_0),(t_0,-\infty)\to(x^0,-\infty)\\
(+\infty,y^0),(x^0,-\infty)&\to(+\infty,-\infty)
\end{aligned}$$
> Observing that our use of time ordering will automatically put operators in their right place, this is the same result we would have found for $x^0>y^0$.

Similarly, we can show$$\Large 1=\langle \Omega|\Omega\rangle=\frac{\langle 0|U(+\infty,-\infty)|0\rangle}{\langle 0_H|\Omega\rangle \langle \Omega|0_H\rangle}$$which we use in our result proven above to write:$$\Large \langle \Omega|T(\phi(y)\phi(x))|\Omega\rangle=\frac{\langle 0|T(\phi_I(y)\phi_I(x)U(+\infty,-\infty))|0\rangle}{\langle 0|U(+\infty,-\infty)|0\rangle}$$Using our integral equation for the time evolution operator, we then find:$$\Large \langle \Omega|T(\phi(y)\phi(x))|\Omega\rangle=\frac{\langle 0|T(\phi_I(y)\phi_I(x)\exp(-i\int_{-\infty}^{+\infty}dt'H_I(t')))|0\rangle}{\langle 0|T(\exp(-i\int_{-\infty}^{+\infty}dt'H_I(t')))|0\rangle}$$

Since $H_I$ is a polynomial in the field $\phi_I$, we can expand these exponentials to any order in $\lambda$. The computation of this correlation function then reduces to computing expectation values of time ordered products of the field $\phi_I$ in the free vacuum $|0\rangle$. This is our desired relation between $|\Omega\rangle$ and $|0\rangle$.

## Relating time ordering and [[QFT in canonical formalism#Normal ordering|normal ordering]]:
Let us start with the product of two fields. writing a field in the interaction picture as:$$\Large\begin{aligned}
\phi_I(x)&=\phi_I^+(x)+\phi_I^-(x)\\
\phi_I^+(x)&=\int\frac{d^3k}{(2\pi)^3}\frac{1}{\sqrt{2\omega_\underline{k}}}a_\underline{k}e^{+i\underline{k}\cdot\underline{x}}\\
\phi_I^-(x)&=\int\frac{d^3k}{(2\pi)^3}\frac{1}{\sqrt{2\omega_\underline{k}}}a_\underline{k}^\dagger e^{-i\underline{k}\cdot\underline{x}}
\end{aligned}$$Noting that the time dependence of the interaction picture field is the same as the free field as we evolve it using the Schrodinger picture field with the free Hamiltonian, we have:$$\Large \phi_I^+(x)|0\rangle=0,\,\,\langle 0|\phi_I^-(x)=0$$
Now let us construct the time ordered product for $y^0>x^0$:$$\Large T(\phi_I(y)\phi_I(x))=(\phi_I^+(y)+\phi_I^-(y))(\phi_I^+(x)+\phi_I^-(x))$$To normal order the RHS we move $\phi_I^-(x)$ to the left and $\phi_I^+(y)$ to the right. These have a non-vanishing commutator and so:$$\Large T(\phi_I(y)\phi_I(x))=\begin{cases}:\phi_I(y)\phi_I(x):+[\phi_I^+(y),\phi_I^-(x)] & y^0>x^0 \\
:\phi_I(y)\phi_I(x):+[\phi_I^+(x),\phi_I^-(y)] & x^0>y^0\end{cases}$$

## Wick's theorem:
It is useful to introduce the following notation for the contraction of these fields$$\Large\begin{aligned}\wick{\phi_I(y)\phi_I(x)}&=\begin{cases}[\phi_I^+(y),\phi_I^-(x)] & y^0>x^0 \\
[\phi_I^+(x),\phi_I^-(y)] & y^0<x^0\end{cases}\\
\implies T(\phi_I(y)\phi_I(x))&=:\phi_I(y)\phi_I(x):+\wick{\phi_I(y)\phi_I(x)}
\end{aligned}$$, known as the Wick contraction.

Taking the expectation value of this relation in the free vacuum, the contribution from the normal-ordered product will vanish and we are left with the [[Propagators and Causality#Feynman propagator|Feynman propagator]] on the LHS. This leaves us with$$\Large \langle 0|\wick{\phi_I(y)\phi_I(x)}|0\rangle=G(y-x)$$, which we often drop the $\langle 0|0\rangle$ from. We have essentially split time-ordered products into parts that vanish and parts that do not under taking the expectation value in the free vacuum. 

Wick's theorem tells us how to do this process for an arbitrary number of fields. It states$$\Large T(\phi_I(x_n)\dots\phi_I(x_1))=\sum {}^\text{all possible contractions of 2 fields with}_\text{uncontracted fields normal ordered}$$, that is we sum all possible ways of taking a Wick contraction for the time-ordered product and then normal order the fields that we don't contract. For three fields, this is:$$\Large\begin{aligned} T(\phi_I(x_3)\phi_I(x_2)\phi_I(x_1))&=:\phi_I(x_3)\phi_I(x_2)\phi_I(x_1):+:\phi_I(x_3):\wick{\phi_I(x_2)\phi_I(x_1)}\\
&+\wick{\phi_I(x_3)\phi_I(x_1)}:\phi_I(x_2):+\wick{\phi_I(x_3)\phi_I(x_2)}:\phi_I(x_1):
\end{aligned}$$One can prove Wick's theorem by replacing contractions with Feynman propagators and using induction.

### Expectation corollary:
Now we understand the relation between time and normal ordering, we can use this technology to simplify expectation values as any term with uncontracted fields will vanish due to normal ordering:$$\Large \langle 0|T(\phi_I(x_n)\dots\phi_I(x_1))|0\rangle=\sum\text{terms with ALL fields contracted}$$For two fields, this becomes:$$\Large\begin{aligned} \langle 0|T(\phi_I(y)\phi_I(x))|0\rangle&=\langle 0|(:\phi_I(y)\phi_I(x):+\wick{\phi_I(y)\phi_I(x)})|0\rangle\\
&=G(y-x)\langle 0|0\rangle\\
&=G(y-x)\end{aligned}$$Note for the expectation of time ordering of an odd number of fields, we will always get $0$ (at least in $\phi^4$ theory). Therefore let us write down this sum for four fields:$$\begin{aligned} \langle 0|T(\phi_I(x_4)\dots\phi_I(x_1))|0\rangle&=\wick{\phi_I(x_4)\phi_I(x_3)}\wick{\phi_I(x_2)\phi_I(x_1)}+\wick{\phi_I(x_4)\phi_I(x_2)}\wick{\phi_I(x_3)\phi_I(x_1)}\\
&+\wick{\phi_I(x_4)\phi_I(x_1)}\wick{\phi_I(x_3)\phi_I(x_2)}\\
&=G(x_4-x_3)G(x_2-x_1)+G(x_4-x_2)G(x_3-x_1)\\
&+G(x_4-x_1)G(x_3-x_2)
\end{aligned}$$
We can represent such relations using diagrams, typically we represent the Feynman propagator by a line between two points. The expectation value of the time ordered $n$ field product is then the sum over all possible diagrams with each point connected to EXACTLY one other point by a line:![[Interacting QFT 2026-11-24 23.30.44.excalidraw]]

# Feynman diagrams:

Feynman diagrams are the systematic manner we developed to systematically compute time ordering in the interaction picture. With our new machinery, let us finally compute:$$\Large \langle \Omega|T(\phi(y)\phi(x))|\Omega\rangle=\frac{\langle 0|T(\phi_I(y)\phi_I(x)\exp(-i\int_{-\infty}^{+\infty}dt'H_I(t')))|0\rangle}{\langle 0|T\exp(-i\int_{-\infty}^{+\infty}dt'H_I(t'))|0\rangle}=\frac{N}{D}$$To do this, we expand the exponential in terms of $\lambda$ to get an expression like $N=N_0+\lambda N_1+\dots,D=D_0+\lambda D_1+\dots$ in terms of the integral over the fields:$$\Large \exp(\dots)=\mathbb{1}-\frac{i\lambda}{4!}\int d^4z\phi_I(z)^4+\frac{1}{2}\left(-\frac{i\lambda}{4!}\right)^2\int d^4z_1\phi_I(z_1)^4\int d^4z_2\phi_I(z_2)^4+\mathcal{O}(\lambda^3)$$Let us do this, painfully:$$\Large\begin{aligned}
N_0&=\langle 0|T(\phi_I(y)\phi_I(x))|0\rangle=G(y-x)\\
N_1&=-\frac{i}{4!}\int d^4z\langle 0|T(\phi_I(y)\phi_I(x))\phi_I^4(z)|0\rangle\\
&=-\frac{i}{4!}\int d^4z(G(y-x)G(0)^2\text{ 3 ways}+G(y-z)G(x-z)G(0)\text{ 12 ways})
\end{aligned}$$$N_1$ in terms of Feynman diagrams looks like:![[Interacting QFT 2026-11-27 15.43.53.excalidraw]]Note $G(0)$ causes a singularity, and the art of removing these is known as renormalisation and regularisation. Let us proceed with our calculation:$$\Large\begin{aligned}
N_1&=-\frac{i}{4!}\int d^4z(3G(y-z)G(0)^2+12G(y-z)G(x-z)G(0))\\
&=-\frac{i}{4!}\int d^4z(N_1^\text{disc}+N_1^\text{conn})
\end{aligned}$$For the full numerator, the $\phi_I(y)\phi_I(x)$ produce what we call "external legs" while the $k$ fields in the integrals produce $k$ vertices each with $4$ legs. The way to systematically compute the full numerator is then given by connecting all $2+4k$ legs in all possible ways. If we wanted an $n$ point contraction instead of $2$ points, we would do the same for all $n+4k$ legs.

It remains to calculate the denominator:$$\Large\begin{aligned}
D&=\langle 0|U(-\infty,+\infty)|0\rangle=\langle 0|T\left(\mathbb{1}-\frac{i\lambda}{4!}\int d^4z\phi_I^4(z)+\mathcal{O}(\lambda^2)\right)\\
D_0&=\langle 0|0\rangle=1\\
D_1&=-\frac{i}{4!}\int d^4z \langle 0|\phi_I^4(z)|0\rangle=-\frac{i}{8}\int d^4z\,G(0)^2
\end{aligned}$$Where we use the symmetry factor, which we will talk about now.

## Symmetry factor:
Consider a correlation function for $n$-fields at a given order in our perturbative expansion $\lambda^k$$$\Large \langle 0|T\left(\Phi_I(y_1)\dots\phi_I(y_n)\frac{H_\text{int}^k}{k!}\right)|0\rangle$$, we can do this by drawing a Feynman diagram:
> Write all inequivalent Feynman diagrams with labelled external points $y_1,\dots,y_n$.
> For each line connecting two points, we have a Feynman propagator $G(y-x)$.
> For each vertex we write $-i\lambda\int d^4z$.
> Divide by the symmetry factor of the Feynman diagram.

This symmetry factor comes from the fact that different contractions can lead to the same Feynman diagram. A vertex will have $n$ total lines, and so we get $n!$ permutations of these lines and must therefore divide through by $n!$. When we expanded the exponential, we also divide through by $k!$ at $k$th order. The overall factor $1/S$ will therefore be the correct constant, and originates from the symmetry of Feynman diagrams.

In our example before, the integral would be invariant under swapping the endpoints of the loop:![[Interacting QFT 2026-12-01 10.23.13.excalidraw]]Diving through by this factor is consistent with the result we found by hand (noting we divide further by $4!$). More generally, we have the rules:
> We define $g$ as the number of permutations of fully internal vertices (i.e. they do not connect to external lines) that given identical diagrams. If only the trivial permutation gives the same diagram, set $g=1$.
> Let $d$ be the number of "double bubbles" (like we saw with $z$ in the first diagram).
> Let $\beta$ be the number of lines connecting a vertex to itself.
> Let $\alpha_n$ for $n=1,\dots,4$ be the number of pairs of vertices connected by $n$ lines.
> The symmetry factor is then given by:$$\Large S=g(2^d)(2^\beta)\prod_{n=1}^4(n!)^{\alpha_n}$$

Let us appreciate this with a more complex example:![[Interacting QFT 2026-12-01 10.30.29.excalidraw]]

The last diagram we computed is equivalent to $D_1$, the second term in our expansion of the denominator. Now let us return to our calculation of the correlation function:$$\Large\begin{aligned}
 \langle \Omega|T(\phi(y)\phi(x))|\Omega\rangle&=\frac{N_0+\lambda N_1+\dots}{D_1+\lambda D_1+\dots}\\
&=\frac{N_0}{D_0}+\lambda\left(\frac{N_1}{D_0}-\frac{N_0 D_1}{D_0}\right)+\mathcal{O}(\lambda^2)\\
N_0&=G(y-x)\\
N_1&=N_1^\text{disc}+N_1^\text{conn}\\
&=N_0 D_1+N_1^\text{conn}\\
\implies \langle \Omega|T(\phi(y)\phi(x))|\Omega\rangle&=\frac{N_0}{D_0}+\lambda\frac{N_1^\text{conn}}{D_0}+\mathcal{O}(\lambda^2)
\end{aligned}$$Note that the expansion of the denominator cancelled the disconnected part of $N_1$. This suggests:$$\Large\begin{aligned}
\langle \Omega|T(\phi(y)\phi(x))|\Omega\rangle&=\frac{\sum\text{all FD with 2 ext. legs}}{\sum\text{all vacuum bubble diagrams}}\\
&=\sum\text{all FD with 2 ext. legs and no vacuum bubbles}
\end{aligned}$$To see this equality, let us denote the numerator by $N_k$ and notice:
> We saw we can split this sum in the form$$\Large N_k=\tilde N_kD_0+\tilde N_{k-1}D_1+\dots+\tilde N_0D_k$$, where:$$\Large \tilde N_l=\sum\text{all FD w/}n\text{ ext. legs, }l\text{ vertices, no vacuum bubbles}$$To hammer this point in, we draw these out for $n=k=2$:![[Interacting QFT 2026-12-04 15.13.17.excalidraw]]
> Recalling our numerator expansion for the correlation function, we see:$$\Large\begin{aligned}
N&=N_0+\lambda N_1+\dots\\
&=\tilde N_0+\lambda(\tilde N_1D_0+\tilde N_0D_1)+\lambda^2(\tilde N_2+\tilde N_1 D_1+\tilde N_0D_2)+\dots\\
&=\sum_{k=0}^\infty\lambda^k\sum_{k_1=0}^k\tilde N_{k_1}D_{k-k_1}\\
&=\sum_{k_1=0}^\infty\lambda^{k_1}\tilde N_{k_1}\cdot\sum_{k_2=0}^\infty\lambda^{k_2}D_{k_2}
\end{aligned}$$Notice that the rightmost factor is simply the denominator in our perturbative expansion!
> Therefore we can write:$$\Large \langle \Omega|T(\phi(x_1)\dots\phi(x_n))|\Omega\rangle=\frac{N}{D}=\sum_{k=0}^\infty\lambda^k\tilde N_k$$This is exactly the sum over all FD with $n$ external legs and no vacuum bubbles:$$\Large \langle \Omega|T(\phi(x_1)\dots\phi(x_n))|\Omega\rangle=\sum_k\text{all FD w/ }n\text{ external legs, }k\text{ vertices, no bubbles}$$