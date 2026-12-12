---
title: The Riemann hypothesis — what it asks, and the attempts to solve it
description: In 1859 Bernhard Riemann linked the prime numbers to the zeros of ζ(s) and conjectured that every non-trivial zero has real part 1/2. What the conjecture says, why it matters, and 167 years of attempts to settle it.
abstract: |
  In November 1859 Bernhard Riemann published a ten-page paper on the distribution of prime numbers.
  Midway through it he suggested that every non-trivial zero of his zeta function ζ(s) lies on the
  vertical line Re(s) = 1/2, and set the proof aside as dispensable for his immediate purpose. The
  conjecture is still open 167 years later.

  Its hold on mathematics comes from a direct link between complex analysis and arithmetic: the real
  parts of those zeros fix the size of the error in the Prime Number Theorem. This article develops the
  statement from Euler's product to von Mangoldt's explicit formula, then follows the main attempts to
  resolve it—from classical mollifiers and finite-field geometry to random matrices, noncommutative
  spaces, heat flow, trillion-zero checks, and Guth and Maynard's 2024–2026 zero-density breakthrough.
pubDate: 2026-12-12
tags: [mathematics, number-theory, history]
msc: [11M26, 11M06, 11N05, 01A55]
relatedMath: [basel-problem]
---

In November 1859, at thirty-three, Bernhard Riemann sent a ten-page paper to the Berlin Academy of
Sciences [1]. Its title promised an investigation of the number of primes below a given magnitude, and
it turned out to be the only paper on number theory he ever published. Halfway through the text he
paused over the zeros of a complex function he had just extended to the whole plane, remarked that all
of them probably lie on a single vertical line, and moved on:

> One would, of course, like to have a rigorous proof of this; however, after a few fleeting vain
> attempts, I have provisionally put aside the search for it, as it appears dispensable for the
> immediate objective of my investigation. [1, 2]

One hundred and sixty-seven years later, that side remark is still the most famous open question in
mathematics. David Hilbert placed it eighth on his 1900 list of problems for the twentieth century.[^hilbert]
A century later, in 2000, the Clay Mathematics Institute made it one of seven Millennium Prize
Problems, with a \$1 million prize for either a proof or a counterexample.

The story has two halves: first why the location of complex roots should tell us anything about prime
numbers, and then how mathematicians have tried to prove or refute Riemann's guess from 1885 to 2026.

## From primes to the zeta function

### Counting primes

Every whole number above 1 factors into primes in a single way, yet the primes themselves—2, 3, 5, 7,
11, 13, 17, …—follow no obvious rule. Twin primes like 11 and 13 appear back to back, while long runs
of composite numbers occur as far out as you look.

Smooth out the local irregularity and order returns. Let $\pi(x)$ denote the number of primes less
than or equal to $x$. In the 1790s, a teenage Carl Friedrich Gauss noticed in his tables of primes
that the density of primes near $x$ behaves like $1/\ln x$; Adrien-Marie Legendre, then in his
forties, reached a closely related estimate in 1798. Gauss proposed approximating $\pi(x)$ by the
logarithmic integral,

$$
\operatorname{li}(x) = \operatorname{p.v.}\!\int_0^x \frac{dt}{\ln t},
$$

taken as a Cauchy principal value across the singularity at $t = 1$.[^offset-li] In 1896 Jacques
Hadamard [4] and Charles-Jean de la Vallée Poussin [5] independently proved the Prime Number Theorem:
$\pi(x)/\operatorname{li}(x) \to 1$ as $x \to \infty$. That settles the average trend. What remains
is the error term $\pi(x) - \operatorname{li}(x)$: how far can the true prime count wander from the
smooth curve?

### Euler's product and Riemann's extension

The tool that connects primes to complex analysis began with Leonhard Euler in 1737 [3]. For any real
number $s > 1$, the series $\sum_{n=1}^{\infty} n^{-s}$ converges—at $s = 2$ it is the Basel sum
$\pi^2/6$, treated in the companion article on this site.

> [!DEFINITION] The Riemann zeta function
> For a complex number $s = \sigma + it$ with $\sigma > 1$, define
>
> $$
> \begin{aligned}
> \zeta(s) &= \sum_{n=1}^{\infty} \frac{1}{n^s} \\
> &= 1 + \frac{1}{2^s} + \frac{1}{3^s} + \frac{1}{4^s} + \cdots.
> \end{aligned}
> $$

Euler proved that this sum over all positive integers rewrites as a product over the primes alone.

> [!THEOREM] Euler, 1737 [3]
> For every complex number $s$ with $\operatorname{Re}(s) > 1$,
>
> $$
> \begin{aligned}
> \zeta(s) &= \sum_{n=1}^{\infty} \frac{1}{n^s} \\
> &= \prod_{p \text{ prime}} \frac{1}{1 - p^{-s}}.
> \end{aligned} \label{eq:euler-product}
> $$

The identity $\eqref{eq:euler-product}$ is the Fundamental Theorem of Arithmetic in analytic disguise.
Expanding each factor $(1 - p^{-s})^{-1} = 1 + p^{-s} + p^{-2s} + \cdots$ and multiplying them out
generates every $n^{-s}$ once, because every integer $n \ge 1$ has a single prime factorisation.

Euler kept $s$ real. Riemann's break with the past in 1859 was to let $s$ roam across the complex
plane [1]. The sum in Definition 1 fails to converge once $\operatorname{Re}(s) \le 1$, but
Riemann constructed its unique analytic continuation to every complex number except a simple pole at
$s = 1$. He also proved a reflection symmetry linking $s$ to $1 - s$:

$$
\begin{aligned}
\zeta(s) &= 2^s \pi^{s-1} \sin\!\left(\frac{\pi s}{2}\right) \\
&\qquad \times \Gamma(1 - s)\,\zeta(1 - s).
\end{aligned}
$$

Multiplying by the right gamma and exponential factors removes both the pole and the zeros from the
sine factor. Setting $\xi(s) = \frac12 s(s-1)\pi^{-s/2}\Gamma(s/2)\zeta(s)$ produces an entire
function satisfying

$$
\xi(s) = \xi(1 - s). \label{eq:functional}
$$

Equation $\eqref{eq:functional}$ folds the complex plane across the vertical line
$\operatorname{Re}(s) = \frac12$.

### The critical strip and the hypothesis

With $\zeta(s)$ defined across the plane, we can ask where it vanishes. Three regions behave
differently.

At negative even integers $s = -2, -4, -6, \dots$, the factor $\sin(\pi s / 2)$ vanishes while the
remaining factors stay finite. These are the trivial zeros, and they hold no mystery. For
$\operatorname{Re}(s) > 1$, the convergent Euler product $\eqref{eq:euler-product}$ cannot vanish
because none of its factors is zero. In 1896 Hadamard [4] and de la Vallée Poussin [5] proved that
$\zeta(1 + it) \ne 0$ for every real $t$, which was the exact analytic fact required to prove the
Prime Number Theorem.

By $\eqref{eq:functional}$, having no zeros on $\operatorname{Re}(s) \ge 1$ rules out non-trivial
zeros on $\operatorname{Re}(s) \le 0$ as well. Every remaining zero—every non-trivial zero—must lie
inside the open vertical band $0 < \operatorname{Re}(s) < 1$, the critical strip. Because
$\zeta(\bar{s}) = \overline{\zeta(s)}$ and $\xi(s) = \xi(1-s)$, any zero off the midpoint line
$\operatorname{Re}(s) = \frac12$ would force a symmetric quartet of zeros around the strip.

Riemann conjectured that no such quartet exists.

> [!REMARK] The Riemann hypothesis (1859)
> Every non-trivial zero $\rho$ of $\zeta(s)$ has real part $\operatorname{Re}(\rho) = \frac12$.

The vertical line $\operatorname{Re}(s) = \frac12$ is the critical line. The first three non-trivial
zeros in the upper half-plane sit at

$$
\begin{aligned}
\rho_1 &\approx \tfrac12 + 14.134725\,i, \\
\rho_2 &\approx \tfrac12 + 21.022040\,i, \\
\rho_3 &\approx \tfrac12 + 25.010858\,i,
\end{aligned}
$$

with conjugate partners $\bar{\rho}_k$ mirrored below the real axis.

## Why the zeros govern the primes

### The explicit formula

It is easier to count prime powers with a logarithmic weight than to count primes outright. Chebyshev
introduced $\psi(x) = \sum_{p^k \le x} \ln p$, which jumps by $\ln p$ at every prime power $p^k$.
Riemann's 1859 paper derived a direct formula expressing prime counts through the zeros of $\zeta(s)$,
and Hans von Mangoldt supplied a complete proof in 1895 [2].

> [!THEOREM] Riemann, 1859; von Mangoldt, 1895 [1, 2]
> For every real $x > 1$ that is not a prime power,
>
> $$
> \begin{aligned}
> \psi(x) &= x - \sum_{\rho} \frac{x^\rho}{\rho} \\
> &\quad - \ln(2\pi) \\
> &\quad - \tfrac12 \ln(1 - x^{-2}),
> \end{aligned} \label{eq:explicit}
> $$
>
> where the sum runs over all non-trivial zeros $\rho$ of $\zeta(s)$, paired as $\rho$ and $\bar{\rho}$
> in order of increasing $|\operatorname{Im}(\rho)|$. At a prime power $x = p^k$, the right-hand side
> equals the midpoint $\frac12\bigl(\psi(x^+) + \psi(x^-)\bigr)$.

Look at a single term $x^\rho / \rho$ in $\eqref{eq:explicit}$. Writing $\rho = \beta + i\gamma$, we
have

$$
\begin{gathered}
x^\rho = x^\beta e^{i\gamma \ln x} \\
= x^\beta\bigl(\cos(\gamma\ln x) + i\sin(\gamma\ln x)\bigr).
\end{gathered}
$$

Each pair of conjugate zeros contributes a real cosine wave in the variable $\ln x$. Its imaginary
part $\gamma$ sets the frequency; its real part $\beta$ sets the amplitude $x^\beta$. Adding all of
those waves together cancels out the smooth curve $x$ between primes and builds the sharp vertical
steps at every prime power.

The consequence for the error term is immediate. If every non-trivial zero has $\beta = \frac12$,
then no individual wave grows faster than $\sqrt{x}$, matching the square-root cancellation of a fair
coin toss. If a single zero sat off the line at, say, $\beta = 0.75$, its wave would grow like
$x^{0.75}$ and force persistent biases in how primes distribute.

### The sharpest error bound

Switching back from $\psi(x)$ to $\pi(x)$ turns the Riemann hypothesis into an exact inequality for
the prime count. Helge von Koch proved in 1901 that the hypothesis is equivalent to the asymptotic
estimate $|\pi(x) - \operatorname{li}(x)| = O(\sqrt{x}\ln x)$ [6]. Seventy-five years later, Lowell
Schoenfeld made the implied constant explicit [7].

> [!THEOREM] von Koch, 1901; Schoenfeld, 1976 [6, 7]
> The Riemann hypothesis holds if and only if, for all $x \ge 2657$,
>
> $$
> |\pi(x) - \operatorname{li}(x)| < \frac{1}{8\pi}\sqrt{x}\ln x. \label{eq:schoenfeld}
> $$

The cutoff 2657 is sharp. At $x = 2656$ we have $|\pi(2656) - \operatorname{li}(2656)| \approx 16.47$
against a right-hand side of $16.17$; one integer later, at $x = 2657$, the error drops to $15.60$
against $16.17$. Section 8 includes a short program that checks both numbers.

The stakes go beyond $\pi(x)$. Hundreds of results across analytic number theory, algebraic number
theory and algorithm design—from deterministic primality tests under the Generalized Riemann
Hypothesis for Dirichlet $L$-functions to bounds on prime gaps and class numbers—currently carry the
prefix "Assuming RH".

## First attempts and classical analysis

### The Mertens detour

The first high-profile claim of a proof arrived in 1885, twenty-six years after Riemann's paper.
Thomas Joannes Stieltjes wrote to Charles Hermite announcing that he had bounded the summatory Möbius
function $M(x) = \sum_{n \le x} \mu(n)$ by $|M(x)| < C\sqrt{x}$ for some constant $C$. Because that
bound implies the Riemann hypothesis, the claim caused real excitement. Stieltjes never published the
proof, and after his death in 1894 no valid argument turned up in his papers.

Franz Mertens tabulated $M(x)$ up to 10,000 in 1897 and conjectured the tighter inequality
$|M(x)| < \sqrt{x}$ for every $x > 1$. Checks through the billions backed it up. Almost a century
later, in 1985, Andrew Odlyzko and Herman te Riele disproved the Mertens conjecture outright [8]. They
computed the first 2,000 zeta zeros to high precision and fed the first 70 into the Lenstra–Lenstra–Lovász
lattice basis reduction algorithm, proving that $M(x)/\sqrt{x}$ exceeds $1.06$ infinitely often (and
drops below $-1.009$ infinitely often).

Their proof produced no explicit counterexample. Greg Hurst verified in 2018 that $|M(x)| < \sqrt{x}$
holds without exception up to $10^{16}$ [9], while the best known upper bounds on the first violation
still sit near $e^{1.59 \times 10^{40}}$. The Mertens episode left analytic number theorists with a
lasting distrust of numerical extrapolation: a pattern can hold for ten quadrillion integers and still
fail.

### Clearing the strip and counting zeros on the line

With a full proof out of reach, analysts attacked two weaker questions: push zeros away from the edges
of the critical strip, and force as many as possible onto the centre line.

Three years after clearing the boundary $\operatorname{Re}(s) = 1$, de la Vallée Poussin carved out
a zero-free region inside the strip of width proportional to $1/\ln t$. In 1958 Ivan Vinogradov and
Nikolai Korobov widened that margin to order $1/\bigl((\ln t)^{2/3}(\ln\ln t)^{1/3}\bigr)$. Nearly
seventy years later, no one has improved the asymptotic shape of that zero-free region, nor proved
even the existence of a single vertical strip $\operatorname{Re}(s) > 1 - \delta$ free of zeros.

Progress on the critical line itself moved faster. G. H. Hardy proved in 1914 that infinitely many
non-trivial zeros lie on $\operatorname{Re}(s) = \frac12$ [10]. Atle Selberg went further in 1942,
proving that a positive proportion of all non-trivial zeros sit on the line, though his explicit
fraction was tiny [11]. Norman Levinson introduced a mollifier in 1974—an auxiliary Dirichlet
polynomial tuned to cancel the wild fluctuations of $\zeta(s)$—and proved that more than one-third
($34.74\%$) of the zeros lie on the critical line [12]. J. Brian Conrey pushed Levinson's method past
two-fifths ($40.77\%$) in 1989 [13], and in 2020 Kyle Pratt, Nicolas Robles, Alexandru Zaharescu and
Dirk Zeindler reached five-twelfths ($41.72\%$) [14]. Even with that machinery, more than half the
zeros remain unaccounted for analytically.

### Riemann's rescued notes and Rademacher's retraction

For decades readers assumed Riemann had guessed the location of the zeros from symmetry alone. After
his death at thirty-nine in 1866, his housekeeper burned many of the papers in his study before
colleagues could collect them. In the late 1920s Carl Ludwig Siegel examined the surviving sheets of
Riemann's _Nachlass_ in Göttingen and published what he found in 1932 [15]. Hidden in cramped notes
was an asymptotic expansion—now the Riemann–Siegel formula—along with hand calculations of the first
several zeros to high accuracy. Riemann had not been guessing blind.

Siegel also intervened in one of the sharpest false alarms in the problem's history. In early 1945
Hans Rademacher, then at the University of Pennsylvania, thought he had disproved the Riemann
hypothesis. Word went to the _Transactions of the American Mathematical Society_ to hold the presses
after Siegel checked the early calculations. Just before printing, Siegel caught a flaw in how
Rademacher handled the multi-valued branches of a complex logarithm. Rademacher wired a retraction at
the last moment.[^time-1945]

## Five roads toward a proof

Classical analysis has steadily narrowed the room around the critical line, yet most number theorists
doubt that mollifiers or zero-free regions alone can settle the conjecture. Over the past century,
five distinct programs have tried to reframe the problem in another language.

### Operators and random matrices

Around 1914, David Hilbert and George Pólya independently noticed an algebraic rewrite. Write each
non-trivial zero as $\rho_n = \frac12 + i\gamma_n$. Claiming that every $\rho_n$ sits on the critical
line is the same as claiming that every $\gamma_n$ is a real number. In functional analysis and
quantum physics, real spectra come from self-adjoint operators on a Hilbert space. Find one
self-adjoint operator $H$ whose eigenvalues are the numbers $\gamma_n$, and the Riemann hypothesis
drops out of spectral theory in a line.

For fifty years the Hilbert–Pólya idea had no concrete evidence behind it. That changed over afternoon
tea at the Institute for Advanced Study in Princeton in 1972. Hugh Montgomery had been studying the
spacings between zeta zeros and, assuming RH, had derived the pair-correlation density [16]

$$
1 - \left(\frac{\sin(\pi u)}{\pi u}\right)^2. \label{eq:gue}
$$

He showed $\eqref{eq:gue}$ to the physicist Freeman Dyson, who recognised it on sight: it is the exact
pair-correlation function for eigenvalues of large random Hermitian matrices in the Gaussian Unitary
Ensemble (GUE), used in nuclear physics to model the energy levels of chaotic quantum systems without
time-reversal symmetry. Between the late 1980s and 2001, Andrew Odlyzko computed millions of zeros
around the $10^{20}$-th and $10^{22}$-nd zero and plotted their spacings against $\eqref{eq:gue}$.
The zeros repel one another just as GUE eigenvalues do.

Michael Berry and Jon Keating proposed in 1999 that the missing Hilbert–Pólya operator should be a
quantisation of the classical Hamiltonian $H = xp$ on a suitable phase space [17]. Later refinements,
including PT-symmetric operators studied in 2017, capture pieces of the spectrum, yet nobody has
produced a domain and inner product that make the operator genuinely self-adjoint with the exact
Riemann zeros as eigenvalues.

### Finite fields and the missing base

A direct analogue of the Riemann hypothesis has already been proved—not for the integers $\mathbb{Z}$,
but for polynomial rings $\mathbb{F}_q[t]$ over a finite field of $q$ elements. Irreducible
polynomials act like primes, and algebraic varieties over $\mathbb{F}_q$ carry zeta functions built
from their point counts over finite extensions.

Emil Artin formulated the function-field Riemann hypothesis in 1924. Helmut Hasse proved it for
elliptic curves in 1933. André Weil proved it for every algebraic curve over a finite field in the
1940s—sketching the proof while imprisoned in Rouen in 1940—and in 1949 stated the Weil conjectures
for varieties of arbitrary dimension. Alexander Grothendieck built the machinery of schemes and étale
cohomology in the 1960s to house Weil's program, and in 1974 Pierre Deligne completed the proof of the
final, hardest conjecture, the full Riemann hypothesis over finite fields [18].

The reason Weil's and Deligne's proofs do not carry straight over to $\zeta(s)$ is geometric. For a
curve $C$ over $\mathbb{F}_q$, Weil forms the product surface $C \times_{\mathbb{F}_q} C$ and applies
an intersection-theory positivity theorem (the Castelnuovo–Severi inequality) to the graph of the
Frobenius map. In Grothendieck's language, $\mathbb{Z}$ corresponds to the curve
$\operatorname{Spec}(\mathbb{Z})$. Taking its self-product over $\mathbb{Z}$ collapses straight back
to $\operatorname{Spec}(\mathbb{Z})$, leaving no surface to intersect.

To build a surface, mathematicians—starting with Jacques Tits and later Yuri Manin, Christophe Soulé,
Alain Connes and Caterina Consani—have looked for an underlying "field with one element", $\mathbb{F}_1$,
beneath $\mathbb{Z}$. A working geometry over $\mathbb{F}_1$ in which
$\operatorname{Spec}(\mathbb{Z}) \times_{\mathbb{F}_1} \operatorname{Spec}(\mathbb{Z})$ supports
cohomology and a Frobenius operator remains an open dream rather than a finished theory.

### Noncommutative geometry

Since the mid-1990s Alain Connes has tried to join the spectral idea of Hilbert–Pólya with the
geometric structure of Weil [19]. Working on the adele class space $\mathbb{A}_\mathbb{Q}/\mathbb{Q}^\times$,
whose quotient topology breaks classical geometry, Connes uses operator algebras to turn Weil's
explicit formula into a Lefschetz trace formula. In this picture the zeta zeros appear as an
absorption spectrum—missing lines cut from a continuum—and the Riemann hypothesis becomes equivalent
to the positivity of a Weil distribution on the space.

In work during the 2020s with Caterina Consani and Henri Moscovici, Connes linked this framework to
the scaling site of $\mathbb{F}_1$ geometry and to prolate spheroidal wave operators, classic
differential operators studied at Bell Labs in the 1960s for band-limited signals. Truncated versions
of those operators reproduce the low-lying Riemann zeros with striking precision, though passing from
finite cutoffs to the infinite positivity statement needed for RH remains open.

### Heat flow, divisor sums and polynomials

A fourth line of attack rewrites the conjecture in elementary or analytic clothes. Two arithmetic
criteria use the sum-of-divisors function $\sigma(n) = \sum_{d \mid n} d$. Guy Robin proved in 1984
that RH holds if and only if $\sigma(n) < e^\gamma n \ln\ln n$ for every $n > 5040$, where
$\gamma \approx 0.5772$ is the Euler–Mascheroni constant [20]. Jeffrey Lagarias removed the exception
threshold in 2002 [21]: writing $H_n = 1 + \frac12 + \cdots + \frac1n$, RH holds if and only if every
integer $n \ge 1$ satisfies

$$
\sigma(n) \le H_n + e^{H_n}\ln(H_n).
$$

A second reformulation deforms $\xi(s)$ under a backward heat equation, yielding a one-parameter
family $H_t(z)$ that recovers $\xi$ at $t = 0$. N. G. de Bruijn (1950) and Charles Newman (1976)
showed there exists a single real threshold $\Lambda$—the de Bruijn–Newman constant—such that $H_t$
has only real zeros if and only if $t \ge \Lambda$. Thus RH is equivalent to $\Lambda \le 0$. Newman
conjectured the complementary lower bound $\Lambda \ge 0$, adding that if RH is true, it is "only
barely so".

> [!THEOREM] Rodgers and Tao, 2020; Platt and Trudgian, 2021 [22, 23, 24]
> The de Bruijn–Newman constant satisfies
>
> $$
> 0 \le \Lambda \le 0.2.
> $$

Brad Rodgers and Terence Tao proved $\Lambda \ge 0$ in 2018 (published in 2020) [22]. That leaves RH
equivalent to the exact equality $\Lambda = 0$, closing off any proof strategy that needs a safety
margin in the heat flow. On the upper side, the collaborative Polymath15 project pushed $\Lambda$
below $0.22$ in 2019 [23], and Platt and Trudgian's 2021 zero verification tightened it to $0.2$ [24].

A third reformulation comes from George Pólya (1927): RH holds if and only if every Jensen polynomial
$J^{d,n}(X)$ formed from the Taylor coefficients of $\xi$ has all real roots (is hyperbolic). In 2019
Michael Griffin, Ken Ono, Larry Rolen and Don Zagier proved that for every fixed degree $d \ge 1$,
$J^{d,n}(X)$ is hyperbolic for all sufficiently large shifts $n$ [25]. That settles the asymptotic tail
for every degree, leaving the finitely many small-$n$ polynomials at arbitrarily large degrees.

### Zero-density estimates and Guth–Maynard

Short of proving that no zeros lie off the critical line, analysts bound how many exceptions could
exist. Let $N(\sigma, T)$ count the non-trivial zeros $\beta + i\gamma$ with $\beta \ge \sigma$ and
$0 < \gamma \le T$. The Riemann hypothesis says $N(\sigma, T) = 0$ for every $\sigma > \frac12$; upper
bounds on $N(\sigma, T)$ are called zero-density estimates.

Albert Ingham proved a zero-density bound in 1940 yielding $N(\frac34, T) \ll T^{3/5 + o(1)}$ [26].
Martin Huxley combined Ingham's bound with the Halász–Montgomery method in 1972 to obtain
$N(\sigma, T) \ll T^{\frac{12}{5}(1-\sigma) + o(1)}$ across the strip [27]. Plugging Huxley's bound
into the explicit formula established the Prime Number Theorem in short intervals—the asymptotic count
$\pi(x + y) - \pi(x) \sim y / \ln x$—for every interval length $y \ge x^{7/12 + \varepsilon}$
($7/12 \approx 0.583$).[^baker-harman-pintz]

For more than eighty years nobody improved Ingham's exponent $3/5 = 0.6$ at $\sigma = \frac34$. In May
2024—published in the _Annals of Mathematics_ in March 2026—Larry Guth and James Maynard broke that
barrier [29]. Drawing on ideas inspired by harmonic analysis and incidence geometry, they found a new
way to control how often Dirichlet polynomials take large values.

> [!THEOREM] Guth and Maynard, 2026 [29]
> For $\frac12 \le \sigma \le 1$,
>
> $$
> N(\sigma, T) \ll T^{\frac{30(1-\sigma)}{13} + o(1)}. \label{eq:guth-maynard}
> $$
>
> In particular, the Prime Number Theorem holds in short intervals $[x, x + y]$ whenever
> $y \ge x^{17/30 + \varepsilon}$ for any $\varepsilon > 0$.

Equation $\eqref{eq:guth-maynard}$ lowers Huxley's linear factor from $12/5 = 2.4$ to
$30/13 \approx 2.308$, cuts Ingham's exponent at $\sigma = \frac34$ from $0.6$ to
$15/26 \approx 0.577$, and shrinks the asymptotic short-interval threshold from $x^{7/12}$ to
$x^{17/30}$ ($17/30 \approx 0.567$). Both authors stressed that this does not prove the Riemann
hypothesis. It does show that eighty-year-old walls around $\zeta(s)$ can still yield to new tools.

## Checking trillions of zeros

Direct computation has run alongside theory since the start of the twentieth century. Jørgen Pedersen
Gram computed the first 15 zeros by hand in 1903. E. C. Titchmarsh and L. J. Comrie verified 1,041
zeros on Hollerith punched-card machines in 1936. Alan Turing programmed the Manchester Mark 1 in June
1950—hoping, he admitted, to find a counterexample—and extended the check to 1,104 zeros (height
$t < 1540$) before hardware trouble cut the run short [30]. His 1953 paper left a more durable tool:
Turing's method uses averages of the argument of $\zeta(\frac12 + it)$ to prove rigorously that no
zeros slipped past between detected sign changes.

Electronic machines pushed the frontier rapidly: 1.5 billion zeros by Jan van de Lune, Herman te Riele
and Dik Winter in 1986, then 10 trillion ($10^{13}$) zeros by Xavier Gourdon and Patrick Demichel in
2004 using floating-point arithmetic. Dave Platt and Timothy Trudgian closed the rigour gap in 2021
with interval arithmetic, certifying that every single one of the first 12,363,153,437,138 non-trivial
zeros—up to height $T = 3{,}000{,}175{,}332{,}800$—lies on the critical line and is simple [24].

Twelve trillion checks are still not a proof, for two reasons.

Doubly logarithmic terms grow at a crawl. Several error quantities around $\zeta(s)$ scale like
$\ln\ln T$, and at $T = 3 \times 10^{12}$ we have $\ln\ln T \approx 3.36$. That is barely past the
starting line. J. E. Littlewood proved in 1914 that $\pi(x) - \operatorname{li}(x)$ changes sign
infinitely often, yet $\pi(x) < \operatorname{li}(x)$ holds for every $x$ up to $10^{19}$ (proved by
Jan Büthe in 2018 [31]) and at every isolated point ever computed up to $10^{29}$. The first sign
change is guaranteed only below roughly $1.397 \times 10^{316}$.[^skewes]

Close pairs of zeros pose a sharper threat. D. H. Lehmer found a pair near $t \approx 7005.06$ in 1956
separated by just $0.038$, about $5\%$ of the average spacing at that height [32]. At such a near miss,
the real-valued Hardy function $Z(t)$ barely crosses zero before turning back. If $Z(t)$ ever stopped
just short of the axis at a higher altitude, a pair of zeros would split off the critical line and
refute the conjecture on the spot. Computation can falsify RH in an instant; it can never confirm it
for all $t$.

## False proofs and what they teach

Besides Stieltjes (1885) and Rademacher (1945), two modern attempts show why even strong
mathematicians stumble here.

After proving the sixty-eight-year-old Bieberbach conjecture in 1984, Louis de Branges spent decades
developing a Hilbert-space framework aimed at the Riemann hypothesis. His program was mathematically
substantive, yet in 2000 J. Brian Conrey and Xian-Jin Li constructed explicit counterexamples proving
that the positivity conditions his method requires fail for $\zeta(s)$ itself [33]. Eighteen years
later, in September 2018, the eighty-nine-year-old Michael Atiyah presented a five-page purported
proof at the Heidelberg Laureate Forum using a "Todd function" linked to the fine-structure constant;
specialists quickly judged the argument incomplete and logically unconvincing.

The Rodgers–Tao theorem explains why this keeps happening. Because $\Lambda \ge 0$, any proof of RH
must hit $\Lambda = 0$ on the nose. Arguments built on coarse positivity bounds or rough perturbations
cannot survive a margin of zero.

## A century and a half in outline

The main turns of the story sit side by side in Table 1.

| Year | Author(s) | Result or attempt |
|--:|---|---|
| 1737 | L. Euler | Introduces $\zeta(s)$ for real $s > 1$ and proves the Euler product [3]. |
| 1859 | B. Riemann | Extends $\zeta(s)$ to $\mathbb{C}$, proves $\xi(s)=\xi(1-s)$, states RH [1]. |
| 1885 | T. J. Stieltjes | Claims a Mertens-type bound implying RH; no proof is ever found. |
| 1896 | Hadamard; de la Vallée Poussin | Prove $\zeta(1+it)\ne 0$ and the Prime Number Theorem [4, 5]. |
| 1901 | H. von Koch | Proves RH is equivalent to $|\pi(x)-\operatorname{li}(x)| = O(\sqrt{x}\ln x)$ [6]. |
| 1914 | G. H. Hardy; Hilbert & Pólya | Infinitely many zeros on $\operatorname{Re}(s)=\frac12$ [10]; spectral idea. |
| 1932 | C. L. Siegel | Recovers the Riemann–Siegel formula from Riemann's Göttingen notes [15]. |
| 1940 | A. E. Ingham | Zero-density bound $N(\frac34, T) \ll T^{3/5+o(1)}$ [26]. |
| 1942 | A. Selberg | Proves a positive proportion of zeros lie on the critical line [11]. |
| 1945 | H. Rademacher | Retracts a claimed disproof after Siegel finds a logarithm branch error. |
| 1953 | A. M. Turing | Extends check to 1,104 zeros on Manchester Mark 1; Turing's method [30]. |
| 1973 | H. L. Montgomery | Pair correlation of zeros matches GUE random matrices (with Dyson) [16]. |
| 1974 | P. Deligne | Proves the Weil conjectures (RH for varieties over finite fields) [18]. |
| 1974–89 | N. Levinson; J. B. Conrey | Raise critical-line zero proportion past $1/3$ [12] and $2/5$ [13]. |
| 1985 | Odlyzko & te Riele | Disprove the Mertens conjecture via LLL and zeta zeros [8]. |
| 1999 | A. Connes; Berry & Keating | Noncommutative trace formula [19]; chaotic $xp$ Hamiltonian [17]. |
| 2019 | Griffin, Ono, Rolen & Zagier | Prove hyperbolicity of Jensen polynomials $J^{d,n}(X)$ for large $n$ [25]. |
| 2020 | Pratt, Robles, Zaharescu & Zeindler | Push critical-line zero proportion past $5/12$ ($41.72\%$) [14]. |
| 2020 | B. Rodgers & T. Tao | Prove Newman's conjecture $\Lambda \ge 0$, so RH $\iff \Lambda = 0$ [22]. |
| 2021 | D. Platt & T. Trudgian | Certify $12.36 \times 10^{12}$ zeros via interval arithmetic; $\Lambda \le 0.2$ [24]. |
| 2026 | L. Guth & J. Maynard | Break Ingham's 1940 bound ($30(1-\sigma)/13$); short-interval PNT to $x^{17/30}$ [29]. |

Table: Major results, checks and turning points around the Riemann hypothesis, 1737–2026.

Strip away the specialised machinery and the difficulty comes down to one collision: $\zeta(s)$ sits
where addition ($\sum n^{-s}$) meets multiplication ($\prod (1 - p^{-s})^{-1}$). Mathematics handles
additive structure and multiplicative structure well on their own; almost every stubborn open problem
in number theory lives where the two interfere. Even without a proof, the search for one has built
much of modern complex analysis, analytic number theory, étale cohomology and noncommutative geometry.

## Try it

Two claims from the article take less than fifty lines of TypeScript to verify directly. The first
evaluates $|\zeta(\frac12 + it)|$ using Borwein's Chebyshev acceleration of the alternating Dirichlet
eta series $\eta(s) = (1 - 2^{1-s})\zeta(s)$, summed from the smallest term up to avoid cancellation;
the second checks Schoenfeld's threshold $\eqref{eq:schoenfeld}$ at $x = 2656$ and $x = 2657$.

```ts title="riemann.ts"
/** Evaluate |zeta(1/2 + i*t)| via Borwein's accelerated eta series (valid for Re(s) > 0). */
function zetaCriticalAbs(t: number, n = 36): number {
  const c = new Float64Array(n + 1);
  c[0] = 1;
  for (let k = 0; k < n; k++) {
    c[k + 1] = (c[k] * 4 * (n + k) * (n - k)) / ((2 * k + 1) * (2 * k + 2));
  }
  let total = 0;
  for (let k = 0; k <= n; k++) total += c[k];
  let tail = 0;
  let etaRe = 0;
  let etaIm = 0;
  for (let k = n - 1; k >= 0; k--) {
    tail += c[k + 1];
    const m = k + 1;
    const mag = tail / total / Math.sqrt(m);
    const sign = k % 2 === 0 ? 1 : -1;
    etaRe += sign * mag * Math.cos(-t * Math.log(m));
    etaIm += sign * mag * Math.sin(-t * Math.log(m));
  }
  const dRe = 1 - Math.SQRT2 * Math.cos(-t * Math.LN2);
  const dIm = -Math.SQRT2 * Math.sin(-t * Math.LN2);
  const denom = dRe * dRe + dIm * dIm;
  return Math.hypot((etaRe * dRe + etaIm * dIm) / denom, (etaIm * dRe - etaRe * dIm) / denom);
}

/** Count primes <= limit with a Sieve of Eratosthenes. */
function pi(limit: number): number {
  const comp = new Uint8Array(limit + 1);
  let count = 0;
  for (let p = 2; p <= limit; p++) {
    if (comp[p]) continue;
    count++;
    for (let m = p * p; m <= limit; m += p) comp[m] = 1;
  }
  return count;
}

/** Cauchy principal value li(x) = li(2) + integral_2^x dt / ln(t) by Simpson's rule. */
function li(x: number, steps = 10_000): number {
  const h = (x - 2) / steps;
  let sum = 1 / Math.LN2 + 1 / Math.log(x);
  for (let i = 1; i < steps; i++) sum += (i % 2 === 1 ? 4 : 2) / Math.log(2 + i * h);
  return 1.0451637801174928 + (sum * h) / 3;
}

for (const t of [14.13472514, 21.02203964, 25.01085758, 18]) {
  console.log(`|zeta(1/2 + ${t}i)| = ${zetaCriticalAbs(t).toExponential(3)}`);
}
for (const x of [2656, 2657]) {
  const err = Math.abs(pi(x) - li(x));
  const bound = (Math.sqrt(x) * Math.log(x)) / (8 * Math.PI);
  console.log(`x=${x}: |pi(x)-li(x)|=${err.toFixed(4)}, bound=${bound.toFixed(4)}`);
}
```

Running `node riemann.ts` confirms that $|\zeta(\frac12 + it)|$ plunges to $10^{-9}$ at the first
three zeros while sitting above $2$ between them, and that Schoenfeld's inequality crosses from false
to true between 2656 and 2657.

```text frame="terminal" title="Output"
|zeta(1/2 + 14.13472514i)| = 1.376e-9
|zeta(1/2 + 21.02203964i)| = 1.397e-9
|zeta(1/2 + 25.01085758i)| = 1.984e-10
|zeta(1/2 + 18i)| = 2.337e+0
x=2656: |pi(x)-li(x)|=16.4701, bound=16.1679
x=2657: |pi(x)-li(x)|=15.5970, bound=16.1717
```

## References

1. B. Riemann, “Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse,” _Monatsberichte der
   Königlichen Preußischen Akademie der Wissenschaften zu Berlin_ (November 1859), 671–680.
2. H. M. Edwards, _Riemann's Zeta Function_, Academic Press, New York, 1974 (reprinted Dover, 2001).
   Includes an English translation of [1].
3. L. Euler, “Variae observationes circa series infinitas,” _Commentarii academiae scientiarum
   Petropolitanae_ 9 (1744), 160–188. Written in 1737; Eneström index E72; facsimile in the
   [Euler Archive](https://scholarlycommons.pacific.edu/euler-works/72/).
4. J. Hadamard, “Sur la distribution des zéros de la fonction ζ(s) et ses conséquences arithmétiques,”
   _Bulletin de la Société Mathématique de France_ 24 (1896), 199–220.
   [doi:10.24033/bsmf.545](https://doi.org/10.24033/bsmf.545)
5. C.-J. de la Vallée Poussin, “Recherches analytiques sur la théorie des nombres premiers,” _Annales
   de la Société Scientifique de Bruxelles_ 20 (1896), 183–256.
6. H. von Koch, “Sur la distribution des nombres premiers,” _Acta Mathematica_ 24 (1901), 159–182.
   [doi:10.1007/BF02403071](https://doi.org/10.1007/BF02403071)
7. L. Schoenfeld, “Sharper bounds for the Chebyshev functions θ(x) and ψ(x). II,” _Mathematics of
   Computation_ 30 (1976), 337–360.
   [doi:10.1090/S0025-5718-1976-0457374-X](https://doi.org/10.1090/S0025-5718-1976-0457374-X)
8. A. M. Odlyzko and H. J. J. te Riele, “Disproof of the Mertens conjecture,” _Journal für die reine
   und angewandte Mathematik_ 357 (1985), 138–160.
   [doi:10.1515/crll.1985.357.138](https://doi.org/10.1515/crll.1985.357.138)
9. G. Hurst, “Computations of the Mertens function and improved bounds on the Mertens conjecture,”
   _Mathematics of Computation_ 87 (2018), 1013–1028.
   [doi:10.1090/mcom/3275](https://doi.org/10.1090/mcom/3275)
10. G. H. Hardy, “Sur les zéros de la fonction ζ(s) de Riemann,” _Comptes Rendus de l'Académie des
    Sciences_ 158 (1914), 1012–1014.
11. A. Selberg, “On the zeros of Riemann's zeta-function,” _Skrifter utgitt av Det Norske
    Videnskaps-Akademi i Oslo I_ (1942), no. 10, 1–59.
12. N. Levinson, “More than one third of zeros of Riemann's zeta-function are on σ = 1/2,” _Advances
    in Mathematics_ 13 (1974), 383–436.
    [doi:10.1016/0001-8708(74)90074-7](https://doi.org/10.1016/0001-8708(74)90074-7)
13. J. B. Conrey, “More than two fifths of the zeros of the Riemann zeta function are on the critical
    line,” _Journal für die reine und angewandte Mathematik_ 399 (1989), 1–26.
    [doi:10.1515/crll.1989.399.1](https://doi.org/10.1515/crll.1989.399.1)
14. K. Pratt, N. Robles, A. Zaharescu and D. Zeindler, “More than five-twelfths of the zeros of ζ are
    on the critical line,” _Research in the Mathematical Sciences_ 7 (2020), article 2.
    [doi:10.1007/s40687-019-0199-8](https://doi.org/10.1007/s40687-019-0199-8)
15. C. L. Siegel, “Über Riemanns Nachlaß zur analytischen Zahlentheorie,” _Quellen und Studien zur
    Geschichte der Mathematik, Astronomie und Physik, Abt. B: Studien_ 2 (1932), 45–80.
16. H. L. Montgomery, “The pair correlation of zeros of the zeta function,” _Proceedings of Symposia
    in Pure Mathematics_ 24 (1973), 181–193.
    [doi:10.1090/pspum/024/9944](https://doi.org/10.1090/pspum/024/9944)
17. M. V. Berry and J. P. Keating, “The Riemann zeros and eigenvalue asymptotics,” _SIAM Review_ 41
    (1999), 236–266. [doi:10.1137/S0036144598347497](https://doi.org/10.1137/S0036144598347497)
18. P. Deligne, “La conjecture de Weil. I,” _Publications Mathématiques de l'IHÉS_ 43 (1974), 273–307.
    [doi:10.1007/BF02684373](https://doi.org/10.1007/BF02684373)
19. A. Connes, “Trace formula in noncommutative geometry and the zeros of the Riemann zeta function,”
    _Selecta Mathematica (N.S.)_ 5 (1999), 29–106.
    [doi:10.1007/s000290050042](https://doi.org/10.1007/s000290050042)
20. G. Robin, “Grandes valeurs de la fonction somme des diviseurs et hypothèse de Riemann,” _Journal
    de Mathématiques Pures et Appliquées_ 63 (1984), 187–213.
21. J. C. Lagarias, “An elementary problem equivalent to the Riemann hypothesis,” _The American
    Mathematical Monthly_ 109 (2002), 534–543.
    [doi:10.1080/00029890.2002.11919883](https://doi.org/10.1080/00029890.2002.11919883)
22. B. Rodgers and T. Tao, “The de Bruijn–Newman constant is non-negative,” _Forum of Mathematics, Pi_
    8 (2020), e6. [doi:10.1017/fmp.2020.6](https://doi.org/10.1017/fmp.2020.6)
23. D. H. J. Polymath, “Effective approximation of heat flow evolution of the Riemann ξ function, and
    a new upper bound for the de Bruijn–Newman constant,” _Research in the Mathematical Sciences_ 6
    (2019), article 31. [doi:10.1007/s40687-019-0193-1](https://doi.org/10.1007/s40687-019-0193-1)
24. D. Platt and T. Trudgian, “The Riemann hypothesis is true up to 3·10¹²,” _Bulletin of the London
    Mathematical Society_ 53 (2021), 792–797.
    [doi:10.1112/blms.12460](https://doi.org/10.1112/blms.12460)
25. M. Griffin, K. Ono, L. Rolen and D. Zagier, “Jensen polynomials for the Riemann zeta function and
    other sequences,” _Proceedings of the National Academy of Sciences_ 116 (2019), 11103–11110.
    [doi:10.1073/pnas.1902572116](https://doi.org/10.1073/pnas.1902572116)
26. A. E. Ingham, “On the estimation of N(σ, T),” _The Quarterly Journal of Mathematics_ os-11 (1940),
    201–202. [doi:10.1093/qmath/os-11.1.201](https://doi.org/10.1093/qmath/os-11.1.201)
27. M. N. Huxley, “On the difference between consecutive primes,” _Inventiones Mathematicae_ 15 (1972),
    164–170. [doi:10.1007/BF01418933](https://doi.org/10.1007/BF01418933)
28. R. C. Baker, G. Harman and J. Pintz, “The difference between consecutive primes, II,” _Proceedings
    of the London Mathematical Society_ 83 (2001), 532–562.
    [doi:10.1112/plms/83.3.532](https://doi.org/10.1112/plms/83.3.532)
29. L. Guth and J. Maynard, “New large value estimates for Dirichlet polynomials,” _Annals of
    Mathematics_ 203 (2026), 623–675.
    [doi:10.4007/annals.2026.203.2.6](https://doi.org/10.4007/annals.2026.203.2.6)
30. A. M. Turing, “Some calculations of the Riemann zeta-function,” _Proceedings of the London
    Mathematical Society_ (3) 3 (1953), 99–117.
    [doi:10.1112/plms/s3-3.1.99](https://doi.org/10.1112/plms/s3-3.1.99)
31. J. Büthe, “An analytic method for bounding ψ(x),” _Mathematics of Computation_ 87 (2018),
    1991–2009. [doi:10.1090/mcom/3264](https://doi.org/10.1090/mcom/3264)
32. D. H. Lehmer, “On the roots of the Riemann zeta-function,” _Acta Mathematica_ 95 (1956), 291–298.
    [doi:10.1007/BF02401102](https://doi.org/10.1007/BF02401102)
33. J. B. Conrey and X.-J. Li, “A note on some positivity conditions related to zeta and L-functions,”
    _International Mathematics Research Notices_ 2000 (2000), no. 18, 929–940.
    [doi:10.1155/S1073792800000489](https://doi.org/10.1155/S1073792800000489)

[^hilbert]: Hilbert is often quoted as saying that if he awoke after sleeping a thousand years, his
    first question would be whether the Riemann hypothesis had been proved.

[^offset-li]: Analytic number theorists also write the offset integral
    $\operatorname{Li}(x) = \int_2^x dt / \ln t$, which differs from $\operatorname{li}(x)$ by the
    constant $\operatorname{li}(2) \approx 1.045$. The cutoff $x \ge 2657$ in Theorem 4 belongs
    specifically to $\operatorname{li}(x)$.

[^time-1945]: In April 1945 _Time_ magazine reported the anticlimax under the headline “As You Were”.

[^baker-harman-pintz]: Proving the mere existence of at least one prime in a short interval is easier
    than establishing the asymptotic count: using sieve methods, Baker, Harman and Pintz pushed
    existence down to $x^{0.525}$ in 2001 [28].

[^skewes]: The first upper bound on this crossover was Stanley Skewes's 1933 number
    $e^{e^{e^{79}}}$; modern calculations by Bays, Hudson, Saouter and Demichel place a crossing near
    $1.397 \times 10^{316}$.
