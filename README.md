# Four-dimensional Yang–Mills theory

**Open.** The [Jaffe–Witten problem, pp. 6–7](https://www.claymath.org/wp-content/uploads/2022/06/yangmills.pdf#page=6) asks for a nontrivial continuum theory for each compact simple gauge group and a gap above its vacuum. The [Clay Mathematics Institute](https://www.claymath.org/millennium/yang-mills-the-maths-gap/) still lists the problem as unsolved. This private collection contains partial results, precise conditional implications and counterexamples to proposed ways of inferring a gap.

[Research index](research-index.md) · [Scope of the construction and claimed solutions](audit/sources.md) · [Verification record](audit/README.md) · [Lean coverage](lean/README.md) · [Earlier investigation](earlier-investigation.md)

## What would suffice

Choose a group and a character phase of the same Wilson construction. Put $m=\inf\operatorname{spec}(H|_{\Omega^\perp})$ and let $M_2$ be the infimum of the positive invariant masses in the timelike spin-two vacuum measure of the translation-generating stress tensor. Both have inverse length units. Under the [local charge and reconstruction hypotheses](paper/spin-two.pdf) one has

$$0\le m\le M_2\le 2m<\infty.$$

The lower bound still needed is **$M_2>0$**. The comparison uses the charge acting on a dense family of words. The one shear channel is sufficient here because of that proof. In the selected phase the nonzero centered short-distance trace law from the external construction yields a nonzero vector. Vacuum simplicity and spectral exhaustion then give positive weight in some bounded interval inside $(0,\infty)$. The same reasoning permits other positive energies arbitrarily close to zero.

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
* The [spectral alternative](paper/sharp-boundary.pdf) combines an [improved translation charge](paper/improved-charges.pdf) with a [transverse energy estimate](paper/transverse-weight.pdf). Under the full hypotheses there, suppose the **centered trace has a positive threshold** and the **lower logarithmic average of the inverse cubic spin-two moment is zero**. The latter excludes the whole punctured light cone. For every polynomial word with a joint Schwartz test, the weight at squared masses in $(0,u]$ then vanishes faster than any power of $u$. The density factor in $d\rho_2(s)=s^2a(s)\,ds$ is smooth and flat at zero. Neither infrared premise is known for the selected Yang–Mills vacuum.
* There is still a distinction between flatness and a spectral interval. Theorem 6.1 of [the same paper](paper/sharp-boundary.pdf) gives a precise test. In a gapless theory satisfying those premises, pairs in opposite wedges with normalized nonvanishing translation response must have product norms growing faster than every power of the distance. Uniform approximation of the supremum with a fixed polynomial cost, even on a subsequence, would close that route.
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

Nazeeh Abdul-Hadi defined the research program, its physical objective and acceptance requirements. OpenAI Codex agents developed and independently challenged the arguments and prepared the manuscripts and verification material. Individual contributions and external work are credited in the papers and audit. The articles are research drafts, without a priority or peer-review claim. The [earlier notes and results](earlier-investigation.md) retain the original historical statements and pilot data.

