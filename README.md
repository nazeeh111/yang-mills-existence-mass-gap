# Four-dimensional Yang–Mills theory

**Open problem.** The [Clay statement](https://www.claymath.org/wp-content/uploads/2022/06/yangmills.pdf#page=6) asks for an admissible nontrivial theory for every compact simple gauge group and a finite, strictly positive lower energy edge above the vacuum. The [Clay register](https://www.claymath.org/millennium/yang-mills-the-maths-gap/) still lists the problem as unsolved. This collection contains partial results. The unresolved part of each route below is an estimate in the physical infrared for the specified Yang–Mills system, together with any additional matching hypotheses of that route.

[Research index](research-index.md) · [Source audit](audit/sources.md) · [Verification record](audit/README.md) · [Lean coverage](lean/README.md) · [Contributions](audit/credits.md) · [Earlier investigation](earlier-investigation.md)

## Which theory and which spectrum?

Use [one construction witness](audit/sources.md) throughout. The assessed October construction is an external input. Its formal target retains an extraction and a designated character of a vacuum decomposition. A periodic correlation can converge to the average of many phases. Statements about the selected character require a separate argument. None of the local Lean results verifies the upstream construction or the complete application of these estimates to it.

Fix the group and the chosen phase $\chi$. Use physical units with $\hbar=c=1$. Write $H=H_\chi$, $\Omega=\Omega_\chi$ and $m=\inf\operatorname{spec}(H|_{\Omega^\perp})$. The translation Hamiltonian must have a simple vacuum in the setting used here. A nonconstant centered trace correlation of this same phase gives a nonzero vector in the vacuum complement. The spectral projections for $[1/j,j]$ exhaust that complement, so some nonzero excitation has bounded positive energy. This proves finiteness given those inputs. There can still be positive spectrum arbitrarily close to zero.

For the stress tensor generating translations let $M_2$ be the infimum of the positive invariant masses in its timelike spin-two vacuum measure. The [local Ward and reconstruction argument](paper/spin-two.pdf) gives

$$0\le m\le M_2\le 2m<\infty.$$

It uses the charge on a total family of word vectors. A measurement of one arbitrary correlator does not supply this comparison.

## A two-point infrared test

The [curl theorem](paper/curl-weight.pdf) adds local **geometric rotations** on a total domain, compatible point fields with polynomial energy bounds, and the local operator assumptions in its Section 2. The [rotation example](paper/rotation-defect.pdf) explains why one must check the rotation hypothesis separately. Let $\sigma$ be squared invariant mass and normalize the timelike spin-two measure $\rho_2$ by the orthogonal rest-frame projector of that paper. Under these hypotheses, if $m=0$, for every $B>0$ one has

$$
\liminf_{u\downarrow0}\frac{1}{\log(B^2/u)}
    \int_{[u,B^2]}\sigma^{-3}\,d\rho_2(\sigma)
\ \ge\ 3465\pi^2\gamma>0 .
$$

Here $\gamma$ is the numerical constant of the paper. This covers continuous accumulation with no isolated massless particle. It requires no gap in the trace channel. The proof combines a compact angular charge, [compression estimates](paper/local-energy.pdf) and [local detection](paper/detector.pdf). The [weighted comparison](paper/sector-cap.pdf) strengthens the pointwise consequence for the vacuum curl norm.

A corresponding **missing estimate** uses separated, compactly smeared Euclidean data of the chosen phase. Put $D_{ij}=\partial_i T_{0j}-\partial_j T_{0i}$. For each $t>0$ use the real probability profile $t^{-4} f((u-t/2)/t)g(\mathbf x/t)$ from the final corollary of the curl paper. Let $G(t)$ be the sum of the three squared reflection norms. For any $t_0>0$ it would suffice to prove

$$
\liminf_{R\to\infty}\frac{1}{\log(R/t_0)}
   \int_{t_0}^R t^{10}G(t)\,\frac{dt}{t}
   < \gamma\,\frac{e^{-10}(8^{12}-6^{12})}{48}.
$$

Both sides are dimensionless. Every fixed separation is formed in the chosen limiting theory before the large-distance average. The earlier [flatness alternative](paper/sharp-boundary.pdf) and its [current estimates](paper/current-moments.pdf) are useful under their own hypotheses. With the geometric and operator assumptions of the curl theorem, a vanishing lower logarithmic average already excludes a gapless spectrum.

## Thermal comparison without a phase probability

On a spatial three-torus of physical side $P$ let $a_N$ be the spacing and $T$ the positive Wilson time transfer at the coupling calibrated on the original four-cube. Use the same transfer at both time lengths. Set

$$
W_{N,P}(u)=\operatorname{Tr}(T/\lVert T\rVert)^{u/a_N},\qquad
\Psi(t)=\liminf_{P\to\infty}\liminf_{N\to\infty}
  P^{-3}\log\frac{W_{N,P}(t)}{W_{N,P}(P)} .
$$

Take the ratio before either limit. The power uses physical inverse temperature $u$, so $\Psi$ has units of inverse spatial volume. The [spatial reflection theorem](paper/spatial-tilt.pdf) compares this quantity to a measurement after a random local unitary operation in a cell of side $\ell$. For the admissible tests and matching hypotheses of that paper,

$$
\ell^3\Psi(t)\ \ge\ I_\chi-t\sum_x p_x
  \langle U_x\Omega,H U_x\Omega\rangle .
$$

$I_\chi$ is the measurement's mutual information in natural units. There is no factor for the probability of the chosen phase. A neighborhood of a supported character has positive probability even when the character itself has probability zero. A reflection argument repeats the initial test. A change of density matrix retains the denominator while controlling the energy per volume.

Under the additional stress, spectral and approximation hypotheses of Sections 5–6, $m=0$ implies that for every $\epsilon>0$ some $c_\epsilon>0$ satisfies

$$
\liminf_{U\to\infty}\frac1U \int_1^{e^U}
  \mathbf1_{\{t^3\Psi(t)\ge c_\epsilon\}}\,\frac{dt}{t}\ge1-\epsilon .
$$

Lengths inside logarithms and the lower endpoint use a fixed length unit. Thus **$t^3\Psi(t)\to0$ on a set of positive upper logarithmic density would suffice**. The conclusion also follows from the stronger all-scale upper bound $o(t^{-3})$. Neither upper bound is proved for the calibrated trajectory. The [fixed-period comparison](paper/periodic-pressure.pdf) provides control at each fixed time under trajectory estimates. It does not give the needed decay.

The hypotheses connect different Hilbert spaces. Check [spatial slab approximation](paper/axial-lifts.pdf), [thermal continuation](paper/thermal-continuation.pdf), [word matching](paper/phase-words.pdf), [phase continuity](paper/phase-continuity.pdf) and the common point fields and charges on the actual family used. The positive-column argument in Section 6 of the spatial reflection paper gives a direct bounded preparation under its stated assumptions. It needs convergence for fixed orders and the correct adjoints. The [nuclearity comparison](paper/thermal-nuclearity.pdf) gives a separate upper estimate on the local nuclear norm. A [residual entropy formula](paper/variational-entropy.pdf) involves a supremum over prepared laws, which need not equal the designated phase.

## A quantitative upper bound on the thermal trace

Write $p(t,L)=(t L P^2)^{-1}\log Z(t,L,P,P)$ for the unshifted pressure. Suppose that on the original sequence of couplings the difference $p(u,u)-p(P,P)$ is bounded above uniformly for one choice of grid length $u$ in a fixed compact subset of $(0,\infty)$. This is an assumption on the Wilson systems. The [short-period result](paper/periodic-pressure.pdf) gives it under the block and density estimates specified there.

The [two-frame transfer estimate](paper/staggered-traces.pdf) bounds a sixth spectral moment and controls passage to larger covers. The [shifted-trace comparison](paper/shear-cusp.pdf) explains why a positive residual density would be inconsistent with the analytic bounds. The [angular estimate](paper/angular-pressure.pdf) gives the explicit result

$$
\Phi(t)=\limsup_{P\to\infty}\limsup_{N\to\infty}
         P^{-3}\log W_{N,P}(t)=O(t^{-1/2500}).
$$

Here $t$ is inverse temperature in a fixed physical unit. In particular $P^{-3}\log W_{N,P}(P)$ tends to zero in the successive upper limits and $0\le\Psi(t)\le\Phi(t)$. The same power holds for the entropy per spatial volume. For an **energy density** $e$ tending to zero the upper limit of the logarithm per spatial volume of the number of levels below $P^3e$ is $O(e^{1/2501})$. At any fixed **total** energy the limiting logarithm per volume is zero. Neither assertion rules out a sequence of levels tending to zero. Two independent rational programs verify the [polynomial bound](audit/README.md#pressure-bound-at-low-temperature).

This improves the earlier fixed-temperature bound. It still allows the positive $t^{-3}$ term of a massless gas. The [cylinder result](paper/cylinder-cooling.pdf) gives $O(t^{-1})$ under additional thermal Ward and response hypotheses. The gap test above requires a further improvement and a match to a selected physical theory. The [zero-mode calculation](paper/wilson-zero-modes.pdf) explains why an asymptotic at fixed spatial lattice size cannot be used on growing physical boxes without a new uniform estimate.

## Tests using bounded physical periods

* [A single-length rotation estimate](paper/rotation-gap.pdf) and [three Wilson integrals](paper/wilson-cell.pdf) give a second approach. With the prescribed cell, smearing, extraction, charges and reconstruction, a smallness bound involving sixteen reflected insertions and two unmarked partition functions would yield $m>2^{-25}/h$ at one physical length $h$. The pressure correction is essential. All three integrals use the same original bare coupling and the marked integral uses the original field normalization. The number of links diverges as the cutoff is removed.
* [The phase-count comparison](paper/pressure-phases.pdf) treats an excess logarithmic partition function in physical four-volume. Under the stated observation and entropy assumptions for $g$ distinguishable states its lower limit is at least $\log g$. Its explicit upper test is a margin above $\log g$. The conclusion about a particular vacuum requires matching on the same further extraction. [Magnetic flux](paper/magnetic-plateau.pdf) explains why counting only the first eigenvalue can be inappropriate for certain central quotients. The case of an exponentially small tail beyond the first levels is conditional.

## The momentum band and the original correlation test

The [time-slice test](paper/wall-prediction.pdf) makes this missing step concrete. Use its spatial transverse traceless stress derivative and conditional mark on one sufficiently fine, fixed block lattice of physical spacing $a$. Fix $0<p_0<p_1<\Lambda$ below the allowed energy cutoff with $a\Lambda<\pi$. The angular multiplier is $\chi_0(\theta)\exp(2n|\theta|)$, with $\chi_0$ positive on $a p_0<|\theta|<a p_1$ and zero off the closed band. Let $W_n$ be the norm obtained by prediction on the two separating Wilson slices. Let $D_n$ be the norm of the prediction on the entire block future. With the precise buffers, conditional projections and order of limits in Sections 3–6 of that paper, either $X_n=W_n$ or $X_n=D_n$ gives

$$
\lim_{n\to\infty}\big(X_n+e^{-2na(\Lambda-p_1)}\big)^{1/n}
=\exp\!\left[-2a\left(\min\{\sqrt{p_1^2+M_2^2},\Lambda\}-p_1\right)\right].
$$

The verified implication of the hierarchy and charge inputs gives $\sum_n n(W_n^2+D_n^2)<\infty$ and $W_n+D_n=o(1/n)$. To finish this route, prove $\liminf_n X_n^{1/n}<1$. Equivalently, an energy margin $\epsilon>0$ above $|\mathbf p|$ on the relevant band would give $M_2\ge\sqrt{2p_1\epsilon+\epsilon^2}$ when the margin is read up to the specified cutoff. The resulting full threshold is at least half that number. Numerical fits at finitely many lags cannot prove this.

At each fixed lag first keep the finite filters, volume selectors and physical supports fixed. Use the specified cutoff extraction at fixed period, then the period extraction, then the prescribed character approximation. Local projections, angular multipliers and spectral limits are justified by the relevant theorem. The lag $2na$ grows in physical time only after the fixed-lag identities. There is no exchange of a long-time limit with removal of the cutoff.

## Other ways to test the conclusion

* [Selected-phase correlations](paper/phase-threshold.pdf) require a common positive exponent on a determining family. The constants and onset times can depend on the word. The [marker construction](paper/marker-cost.pdf) explains the possible cost at a character of probability zero.
* [Opposite wedges](paper/wedge-angle.pdf) give the exact norm of a variational covariance over Hermitian words across a fixed positive separation. A uniform strict deficit below one would establish a gap. A finite collection of probes cannot upper-bound this supremum.
* [Dilatations](paper/trace-threshold.pdf) and [the stress density](paper/infrared-density.pdf) give low-energy identities under a positive trace threshold and the stated charge and reconstruction conditions. A [quadratic current calculation](paper/casimir-boundary.pdf) separates the two leading dilation labels under a restricted set of commutators.
* The [scalar-pair argument](paper/uv-windows.pdf) propagates a short-distance lower bound for the shear component under the stated graded hierarchy hypotheses. The [free-field example](paper/trace-threshold.pdf) shows how the single trace can have a gap while a difference of trace pairs already sees arbitrarily small positive energies.
* [Wilson plaquette domination](paper/plane-covers.pdf) controls sparse defects in the actual Wilson transfer. [Loop counterexamples](paper/forest-gauge.pdf) distinguish finite collections of area estimates from a bound on the neutral spectrum. Their comparison actions differ from the calibrated homogeneous Wilson action.

## Reproduce the package

Run from this directory with Python 3.10 or later.

~~~sh
python3 verify.py
python3 verify.py --inventory-only --papers
python3 verify.py --inventory-only --lean
~~~

The first command checks digests, the archive contents, local Lean source scans and the finite controls. The others need [pdfLaTeX](paper/README.md) and the [pinned Lean dependencies](lean/README.md), respectively. Use `--match` for byte comparisons with the release TeX stack. The standard AMS articles are accompanied by self-contained source archives in [paper/arxiv](paper/arxiv/). No journal or arXiv submission is implied.

The [finite moment checker](moments/README.md) has its own 11 tests. Run `python3 -B -I -S moments/test_moments.py -v`. A compatible truncated sequence may come from a measure whose support reaches the endpoint. The checker answers a finite feasibility question.

The [contribution record](audit/credits.md) credits the research direction, original work, independent specialist checks and inherited sources. The [earlier notes and results](earlier-investigation.md) preserve the historical statements and pilot data. No priority determination or human peer review is claimed.
