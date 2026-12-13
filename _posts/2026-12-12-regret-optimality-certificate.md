---
title: "Regret as an Optimality Certificate for Stochastic Optimization"
permalink: /blog/regret-optimality-certificate/
date: 2026-12-12
excerpt: "Connecting online learning regret to statistical optimality certification."
header:
  teaser: notes/regret-certificate.svg   # cover image used on /blog/
tags:
  - optimization
read_time: false
share: false
related: false
comments: false
# PDF: to replace it, upload a file with the same name at
# https://github.com/Yaoshengtai/Yaoshengtai.github.io/upload/master/files/notes
---

# Regret as an Optimality Certificate for Stochastic Optimization
{: .note-title}

{::nomarkdown}
{% raw %}
<p class="note-byline">Shengtai Yao · Stanford MS&amp;E · <a href="/files/notes/Regret_as_an_Optimality_Certificate_for_Stochastic_Optimization.pdf">PDF version</a></p>

<div class="note-body">
<h2 data-number="1" id="stochastic-optimization-and-certification"><span
class="header-section-number">1</span> Stochastic Optimization and
Certification</h2>
<p>Consider the stochastic optimization problem <span
class="math display">\[v^* := \min_{x \in X} f(x),
    \qquad
    f(x) := \mathbb{E}_{\xi}[F(x,\xi)],\]</span> where <span class="math inline">\(X \subseteq
\mathbb{R}^d\)</span> is a compact convex set and <span
class="math inline">\(f\)</span> is convex. Note that convexity is
required only for the expected objective <span
class="math inline">\(f\)</span>, rather than for every realization
<span class="math inline">\(F(\cdot,\xi)\)</span>.</p>
<p>Evaluating <span class="math inline">\(f\)</span> and its
subgradients exactly is generally intractable, as doing so requires
computing expectations over the underlying distribution of <span
class="math inline">\(\xi\)</span>. However, for a given decision <span
class="math inline">\(x \in X\)</span> and a realization <span
class="math inline">\(\xi\)</span>, the sample-level function value
<span class="math inline">\(F(x,\xi)\)</span> and stochastic subgradient
<span class="math inline">\(G(x,\xi)\)</span> are tractable. We assume
access to a stochastic first-order oracle of the following form: <span
class="math display">\[\begin{array}{c}
        x \\
        \xi
    \end{array}
    \quad \longrightarrow \quad
    \boxed{
        \begin{gathered}
            \text{Stochastic} \\
            \text{First-Order Oracle}
        \end{gathered}
    }
    \quad \longrightarrow \quad
    \begin{array}{c}
        F(x,\xi) \\
        G(x,\xi)
    \end{array}\]</span> where the oracle satisfies <span
class="math display">\[\mathbb{E}_{\xi}[F(x,\xi)] = f(x),
    \qquad
    \mathbb{E}_{\xi}[G(x,\xi)] \in \partial f(x).\]</span></p>
<p>Much of stochastic optimization focuses on obtaining an approximate
solution <span class="math inline">\(\hat{x}_N\)</span> using <span
class="math inline">\(N\)</span> oracle calls, together with a
convergence guarantee of the form <span
class="math display">\[\mathbb{E}[f(\hat{x}_N)-v^*]
    \leq \varepsilon_N,
    \qquad \varepsilon_N \to 0.\]</span> While such guarantees
characterize the performance of an algorithm, they do not necessarily
provide an informative estimate of the quality of a particular solution
obtained in practice. Instead, we are interested in <em>statistical
optimality certification</em>: given a confidence level <span
class="math inline">\(1-\alpha\)</span>, can we construct computable
bounds <span class="math inline">\(L_N\)</span> and <span
class="math inline">\(U_N\)</span> such that <span
class="math display">\[\mathbb{P}\left(
        L_N \leq v^* \leq f(\hat{x}_N) \leq U_N
    \right) \geq 1-\alpha?\]</span> In particular, with probability at least <span
class="math inline">\(1-\alpha\)</span>, <span
class="math display">\[0\leq f(\hat{x}_N)-v^*\leq U_N-L_N.\]</span></p>
<p>An informative certificate must therefore satisfy two
requirements:</p>
<ul>
<li><p><strong>Validity:</strong> the interval achieves the prescribed
coverage probability.</p></li>
<li><p><strong>Tightness:</strong> the interval width decreases as more
oracle information becomes available.</p></li>
</ul>
<p>In this article, we explore how such certificates can be constructed
directly from a stochastic approximation trajectory, and how their
tightness is governed by a familiar quantity from online learning:
<em>Regret</em>.</p>
<h2 data-number="2" id="statistical-bound-estimators"><span
class="header-section-number">2</span> Statistical Bound Estimators</h2>
<p>Two classical approaches to stochastic optimization are Sample
Average Approximation (SAA) and Stochastic Approximation (SA). The
former approximates the objective function, while the latter works with
the true objective but replaces exact first-order information with
stochastic oracle queries made sequentially along the iterates.</p>
<h3 data-number="2.1" id="sample-average-approximation"><span
class="header-section-number">2.1</span> Sample Average
Approximation</h3>
<p>Sample Average Approximation (SAA) replaces the expected objective
with its empirical counterpart. Given <span
class="math inline">\(N\)</span> i.i.d. samples <span
class="math inline">\(\xi_1,\ldots,\xi_N\)</span>, we solve <span
class="math display">\[v_N := \min_{x\in X}
    \underbrace{\frac{1}{N}\sum_{t=1}^N F(x,\xi_t)}_{f_N(x)},
    \qquad
    \hat{x}_N \in \arg\min_{x\in X} f_N(x).\]</span></p>
<p>An appealing feature of SAA is that its optimal value naturally
provides a lower bound in expectation: <span
class="math display">\[\mathbb{E}[v_N]
    = \mathbb{E}\left[\min_{x\in X} f_N(x)\right]
    \leq \min_{x\in X}\mathbb{E}[f_N(x)]
    = v^*.\]</span> Meanwhile, any feasible solution provides an upper
bound. Consequently, <span class="math display">\[\boxed{
        \mathbb{E}[v_N] \leq v^* \leq f(\hat{x}_N).
    }\]</span> Under suitable moment conditions, asymptotic confidence
bounds can be constructed via the central limit theorem (CLT), by
estimating <span class="math inline">\(\mathbb{E}[v_N]\)</span> through
independent replications of the SAA problem and estimating <span
class="math inline">\(f(\hat{x}_N)\)</span> using fresh Monte Carlo
samples.</p>
<p>The main drawback of SAA is its computational cost. As the sample
size grows, evaluating the empirical objective and its full gradient
becomes increasingly expensive. Statistical certification through
independent replications further increases this cost by requiring
multiple empirical optimization problems to be solved. Stochastic
Approximation offers an alternative by processing samples
sequentially.</p>
<h3 data-number="2.2" id="stochastic-approximation"><span
class="header-section-number">2.2</span> Stochastic Approximation</h3>
<p>Starting from a deterministic point <span
class="math inline">\(x_1\in X\)</span>, at each iteration <span
class="math inline">\(t\)</span>, we draw a fresh sample <span
class="math inline">\(\xi_t\)</span>, independent of the previous
observations, and query the stochastic oracle at <span
class="math inline">\(x_t\)</span> to obtain <span
class="math display">\[F_t := F(x_t,\xi_t),
    \qquad
    G_t := G(x_t,\xi_t).\]</span> For example, projected stochastic
gradient descent updates the iterate according to <span
class="math display">\[x_{t+1} = \Pi_X(x_t-\gamma_t G_t),\]</span> where
<span class="math inline">\(\gamma_t&gt;0\)</span> is the step size.
After <span class="math inline">\(N\)</span> oracle queries, we consider
the averaged solution <span class="math display">\[\bar{x}_N :=
\frac{1}{N}\sum_{t=1}^N x_t.\]</span></p>
<p>Let <span
class="math inline">\(\mathcal{F}_t:=\sigma(\xi_1,\ldots,\xi_t)\)</span>
denote the sampling history up to iteration <span
class="math inline">\(t\)</span>, with <span
class="math inline">\(\mathcal{F}_0\)</span> being the trivial
sigma-algebra. Since <span class="math inline">\(x_t\)</span> depends
only on past observations, it is <span
class="math inline">\(\mathcal{F}_{t-1}\)</span>-measurable. The oracle
assumptions therefore imply <span
class="math display">\[\mathbb{E}[F_t\mid\mathcal{F}_{t-1}]=f(x_t),
    \qquad
    g_t:=\mathbb{E}[G_t\mid\mathcal{F}_{t-1}]
    \in\partial f(x_t).\]</span></p>
<p>While SA avoids solving an entire empirical optimization problem, it
does not directly provide the lower-bound estimator available in SAA.
Our goal is therefore to construct statistical bounds using only the
information collected along the SA trajectory <span
class="math inline">\(\{(x_t,F_t,G_t)\}_{t=1}^N\)</span>. The following
construction is independent of the specific update rule and requires
only that the iterates are feasible and adapted to the sampling history,
with <span class="math inline">\(x_t\)</span> chosen before observing
<span class="math inline">\(\xi_t\)</span>.</p>
<p><strong class="note-lead">Upper bound.</strong> By convexity and Jensen’s inequality, <span
class="math display">\[v^* \leq f(\bar{x}_N)
    \leq \frac{1}{N}\sum_{t=1}^N f(x_t)
    =: U_N^0.\]</span> Although <span
class="math inline">\(U_N^0\)</span> is intractable, replacing the exact
function values with their stochastic counterparts yields the computable
estimator <span class="math display">\[\boxed{
        \hat{U}_N := \frac{1}{N}\sum_{t=1}^N F_t.
    }\]</span></p>
<p><strong class="note-lead">Lower bound.</strong> By the subgradient inequality, for any <span
class="math inline">\(x\in X\)</span>, <span class="math display">\[f(x)
\geq f(x_t)+\langle g_t,x-x_t\rangle.\]</span> Averaging these affine
minorants over the trajectory and taking the minimum over <span
class="math inline">\(X\)</span>, we obtain <span
class="math display">\[v^* \geq
    \min_{x\in X}\frac{1}{N}\sum_{t=1}^N
    \left[f(x_t)+\langle g_t,x-x_t\rangle\right]
    =: L_N^0.\]</span> Again, replacing the exact oracle information
with its stochastic counterparts yields <span
class="math display">\[\boxed{
        \hat{L}_N :=
        \min_{x\in X}\frac{1}{N}\sum_{t=1}^N
        \left[F_t+\langle G_t,x-x_t\rangle\right].
    }\]</span> Unlike the SAA lower-bound estimator, computing <span
class="math inline">\(\hat{L}_N\)</span> requires only solving a linear
optimization problem over <span class="math inline">\(X\)</span>.</p>
<p>The ideal bounds satisfy the pathwise inequality <span
class="math display">\[L_N^0 \leq v^* \leq f(\bar{x}_N) \leq
U_N^0.\]</span> Although this ordering need not hold for their
stochastic counterparts, the latter preserve the desired ordering in
expectation: <span class="math display">\[\boxed{
        \mathbb{E}[\hat{L}_N]
        \leq v^*
        \leq \mathbb{E}[f(\bar{x}_N)]
        \leq \mathbb{E}[\hat{U}_N].
    }\]</span></p>
<p>We have thus obtained statistical bound estimators without solving a
sample average optimization problem. The next step is to turn these
expectation bounds into high-probability guarantees.</p>
<h2 data-number="3" id="statistical-confidence-bounds"><span
class="header-section-number">3</span> Statistical Confidence
Bounds</h2>
<p>The estimators constructed above provide bounds in expectation, but
not statistical guarantees for an individual run. Although oracle
observations along an SA trajectory are generally dependent, conditional
unbiasedness allows us to exploit martingale concentration.</p>
<p>Define the function value and subgradient errors <span
class="math display">\[\delta_t := F_t-f(x_t),
    \qquad
    \Delta_t := G_t-g_t.\]</span> By conditional unbiasedness, <span
class="math display">\[\mathbb{E}[\delta_t\mid\mathcal{F}_{t-1}]=0,
    \qquad
    \mathbb{E}[\Delta_t\mid\mathcal{F}_{t-1}]=0.\]</span> For the upper
estimator, Jensen’s inequality gives <span
class="math display">\[f(\bar{x}_N)-\hat{U}_N
    \leq U_N^0-\hat{U}_N
    =-\frac{1}{N}\sum_{t=1}^N\delta_t.\]</span> For the lower estimator,
fixing an optimal solution <span
class="math inline">\(x^*\in\arg\min_{x\in X}f(x)\)</span>, we obtain
<span class="math display">\[\begin{aligned}
    \hat{L}_N-v^*
    &amp;\leq \frac{1}{N}\sum_{t=1}^N
    \left[F_t+\langle G_t,x^*-x_t\rangle\right]-v^*\\
    &amp;= \frac{1}{N}\sum_{t=1}^N
    \underbrace{
        \left[f(x_t)+\langle g_t,x^*-x_t\rangle-v^*\right]
    }_{\leq 0\text{ by convexity}}
     + \frac{1}{N}\sum_{t=1}^N
    \underbrace{
        \left[\delta_t+
        \langle\Delta_t,x^*-x_t\rangle\right]
    }_{\eta_t}\\
    &amp;\leq \frac{1}{N}\sum_{t=1}^N\eta_t.
\end{aligned}\]</span> Since <span class="math inline">\(x^*\)</span> is
fixed and <span class="math inline">\(x_t\)</span> is <span
class="math inline">\(\mathcal{F}_{t-1}\)</span>-measurable, <span
class="math inline">\(\mathbb{E}[\eta_t\mid\mathcal{F}_{t-1}]=0\)</span>.
Since both bounds reduce to controlling averages of scalar martingale
differences, we can treat them within a unified concentration
framework.</p>
<p>Let <span class="math inline">\(\{Z_t\}_{t=1}^N\)</span> be a scalar
martingale difference sequence. Under a given noise assumption with
scale <span class="math inline">\(s\)</span>, we seek a one-sided
confidence radius <span class="math inline">\(r_N(s,p)\)</span> such
that <span class="math display">\[\mathbb{P}\left(
        \frac{1}{N}\sum_{t=1}^N Z_t
        &gt; r_N(s,p)
    \right)\leq p.\]</span> Different noise assumptions lead to
different concentration inequalities and confidence radii. Let <span
class="math inline">\(\mathbb{E}_{t-1}[\cdot]:=\mathbb{E}[\cdot\mid\mathcal{F}_{t-1}]\)</span>.
Several standard choices are summarized below.</p>
<div class="note-table"><table>
<caption><span class="note-caption-label">Table 1:</span> Confidence radii under different noise assumptions.</caption>
<thead>
<tr>
<th>Noise assumption</th>
<th>Concentration tool</th>
<th><span
class="math inline">\(r_N(s,p)\)</span></th>
</tr>
</thead>
<tbody>
<tr>
<td><span class="math inline">\(|Z_t|\leq
s\)</span> a.s.</td>
<td>Azuma–Hoeffding</td>
<td><span class="math inline">\(\displaystyle
s\sqrt{\frac{-2\log(p)}{N}}\)</span></td>
</tr>
<tr>
<td><span
class="math inline">\(\mathbb{E}_{t-1}[e^{\lambda Z_t}]
        \leq e^{\lambda^2s^2/2}\)</span>, <span
class="math inline">\(\lambda\in\mathbb{R}\)</span></td>
<td>Chernoff</td>
<td><span class="math inline">\(\displaystyle
s\sqrt{\frac{-2\log(p)}{N}}\)</span></td>
</tr>
<tr>
<td><span
class="math inline">\(\mathbb{E}_{t-1}[e^{\lambda Z_t}]
        \leq e^{\lambda^2s^2/2}\)</span>, <span
class="math inline">\(|\lambda|&lt;1/s\)</span></td>
<td>Bernstein</td>
<td><span class="math inline">\(\displaystyle
s\left(
            \sqrt{\frac{-2\log(p)}{N}}
            -\frac{\log(p)}{N}
        \right)\)</span></td>
</tr>
<tr>
<td><span
class="math inline">\(\mathbb{E}_{t-1}[Z_t^2]\leq s^2\)</span></td>
<td>Chebyshev</td>
<td><span
class="math inline">\(\displaystyle\frac{s}{\sqrt{Np}}\)</span></td>
</tr>
</tbody>
</table></div>
<p>Let <span class="math inline">\(D:=\sup_{x,y\in X}\|x-y\|\)</span>.
Assume that <span class="math inline">\(\delta_t\)</span> and <span
class="math inline">\(\langle\Delta_t,u_t\rangle\)</span>, for any
predictable <span class="math inline">\(u_t\)</span> with <span
class="math inline">\(\|u_t\|\leq 1\)</span>, satisfy the same noise
assumption in the table with known scales <span
class="math inline">\(\sigma_F\)</span> and <span
class="math inline">\(\sigma_G\)</span>, respectively. Then <span
class="math inline">\(-\delta_t\)</span> and <span
class="math inline">\(\eta_t\)</span> satisfy the corresponding
assumption with scales <span class="math inline">\(\sigma_F\)</span> and
<span class="math inline">\(\sigma_F+D\sigma_G\)</span>.</p>
<p>By martingale concentration and a union bound, the confidence bounds
<span class="math display">\[\boxed{
    \begin{aligned}
        L_N := \hat{L}_N
        -r_N(\sigma_F+D\sigma_G,\alpha/2), \quad
        U_N := \hat{U}_N
        +r_N(\sigma_F,\alpha/2)
    \end{aligned}
    }\]</span> satisfy <span class="math display">\[\boxed{
        \mathbb{P}\left(
            L_N\leq v^*\leq f(\bar{x}_N)\leq U_N
        \right)\geq 1-\alpha.
    }\]</span></p>
<p>For fixed <span class="math inline">\(\alpha\)</span>, all four
assumptions yield statistical corrections of order <span
class="math inline">\(O(N^{-1/2})\)</span>. The validity of the
certificate is thus independent of the specific SA update rule. Its
tightness, however, depends on the optimization algorithm.</p>
<h2 data-number="4" id="regret-as-an-optimality-certificate"><span
class="header-section-number">4</span> Regret as an Optimality
Certificate</h2>
<p>Having established the validity of the confidence interval, we now
examine its width. By construction, <span class="math display">\[U_N-L_N
    = \hat{U}_N-\hat{L}_N+\varepsilon_L+\varepsilon_U,\]</span> where
<span class="math inline">\(\varepsilon_L\)</span> and <span
class="math inline">\(\varepsilon_U\)</span> denote the statistical
corrections derived above. The key observation is that <span
class="math display">\[\begin{aligned}
    \hat{U}_N-\hat{L}_N
    = \frac{1}{N}\sum_{t=1}^N\langle G_t,x_t\rangle
    - \min_{x\in X}\frac{1}{N}
        \sum_{t=1}^N\langle G_t,x\rangle
    = \frac{\mathcal{R}_N}{N},
\end{aligned}\]</span> where <span class="math display">\[\mathcal{R}_N
:=
    \sum_{t=1}^N\ell_t(x_t)
    -\min_{x\in X}\sum_{t=1}^N\ell_t(x)\]</span> is precisely the
cumulative regret with respect to the linear losses <span
class="math inline">\(\ell_t(x):=\langle G_t,x\rangle\)</span>.
Consequently, <span class="math display">\[\boxed{
        U_N-L_N
        =
        \underbrace{\frac{\mathcal{R}_N}{N}}
        _{\text{Average regret}}
        +
        \underbrace{\varepsilon_L+\varepsilon_U}
        _{\text{Statistical uncertainty}}.
    }\]</span></p>
<p>This identity separates optimization from statistical inference. For
fixed confidence levels and noise scales, the statistical corrections
are <span class="math inline">\(O(N^{-1/2})\)</span> under all the noise
assumptions considered above. We can therefore leverage classical regret
guarantees from online convex optimization. For instance, Online
Gradient Descent and Online Mirror Descent admit <span
class="math inline">\(O(\sqrt{N})\)</span> regret upper bounds for the
linear losses considered here under standard boundedness and geometric
assumptions. Consequently, for a fixed confidence level <span
class="math inline">\(1-\alpha\)</span>, with probability at least <span
class="math inline">\(1-\alpha\)</span>, <span
class="math display">\[\boxed{
        0\leq f(\bar{x}_N)-v^*
        \leq U_N-L_N
        =O(N^{-1/2}).
    }\]</span> More generally, any algorithm with a sublinear regret
upper bound yields an asymptotically vanishing certificate width on this
event.</p>
<p>In short, concentration guarantees validity, while regret controls
tightness.</p>

<h2 id="references">References</h2>
<ol class="note-refs">
<li>W.-K. Mak, D. P. Morton, and R. K. Wood. Monte Carlo bounding techniques for determining solution quality in stochastic programs. <em>Operations Research Letters</em>, 24(1–2):47–56, 1999.</li>
<li>G. Lan, A. Nemirovski, and A. Shapiro. Validation analysis of mirror descent stochastic approximation method. <em>Mathematical Programming</em>, 134(2):425–458, 2012.</li>
<li>F. Orabona. <em>A Modern Introduction to Online Learning</em>. arXiv:1912.13213, 2019.</li>
</ol>
</div>
{% endraw %}
{:/nomarkdown}
