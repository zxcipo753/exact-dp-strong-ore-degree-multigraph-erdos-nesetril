# The correspondence Erdős–Nešetřil conjecture for large Ore-degree: exact parity-sharp DP-strong edge coloring of loopless multigraphs

Qian Peng (corresponding author, [qianpeng@student.unimelb.edu.au](mailto:qianpeng@student.unimelb.edu.au)) and Peiwei Wu

December 13, 2026 · [Preprint](main.pdf) · [LaTeX source](main.tex) · [Standalone verifier](verify_exact_dp_strong_ore_multigraph_en.py) · [Citation](CITATION.cff) · [CC BY 4.0](LICENSE)

## Theorem 1

Let $G$ be a finite loopless multigraph. Count edge copies in the degrees and write $\theta(G)=\max_{uv\in E(G)}(d(u)+d(v))$, with value zero for an edgeless graph. Set

$$
\begin{gathered}
e_0=2^{-10^{166}},\quad \tau=10^{-80},\quad \beta=e_0^4,\quad
\eta=e_0^{10},\quad z=\eta^2,\\
\alpha=z^8,\quad \gamma=\alpha^{20},\quad
D_0=2\alpha^{-10000}=2^{1+1\,600\,000\cdot10^{166}} .
\end{gathered}
$$

For every integer $D=4a+r\ge D_0$ with $0\le r\le3$, if $\theta(G)\le D$, then

$$
\chi_{\mathrm{DP}}(L(G)^2)\le f_{\mathrm{Ore}}(D)
=5a^2+2ar+\lfloor r^2/4\rfloor .
$$

Two edge copies conflict when they share an endpoint or a joining edge connects their endpoints. Each copy has its own options. Every conflict may carry an arbitrary partial matching of forbidden option pairs. There is no cycle-consistency assumption, additive error, graph-order restriction or separate multiplicity bound.

The following complete simple five-cycle blow-ups attain the bound. All rows conflict pairwise, so identity matchings already force the stated number of options.

| $r$ | Cyclic sizes of the independent parts | Number of edges |
| ---: | --- | --- |
| 0 | $(a,a,a,a,a)$ | $5a^2$ |
| 1 | $(a+1,a,a,a,a)$ | $5a^2+2a$ |
| 2 | $(a+1,a+1,a,a,a)$ | $5a^2+4a+1$ |
| 3 | $(a+2,a+1,a,a,a)$ | $5a^2+6a+2$ |

## Two consequences

**Corollary 1.** For integer $\Delta\ge D_0/2$, taking $D=2\Delta$ gives $\chi_{\mathrm{DP}}(L(G)^2)\le\Delta^2+\lfloor\Delta/2\rfloor^2$ whenever $G$ has maximum degree at most $\Delta$. The examples at residues 0 and 2 are sharp for even and odd maximum degree, respectively.

**Corollary 2.** For every integer $D\ge1$, if $\theta(G)\le D$, then $\omega(L(G)^2)\le5D^2/16$. Equality holds exactly when $D=4a$ and $G$ has a component isomorphic to the complete simple blow-up $C_5[a,a,a,a,a]$. Every strong clique attaining equality is the full edge set of such a component.

For odd $D$, the integer bound is $\lfloor(5D^2-2)/16\rfloor$. This equals $\lfloor5D^2/16\rfloor$ because $5D^2$ has residue 5 or 13 modulo 16. Section 9 gives a self-contained proof using column zero and an independent derivation of the odd bound from [Lu, Qiao, Ying and Song, Theorem 1.3](https://arxiv.org/pdf/2611.38638v1#page=3).

## Proof guide

- **Sections 1–2** give the induction and the probability estimates. When every nearly complete set of rows has a reciprocal weight gap, sparse sampling eliminates incompatible changes. A dominator tree supplies an entering path and a return cycle with nonconflicting predecessors at their common end.
- **Section 3** replaces each vertex $v$ by $4d(v)$ clones. Filling the spare incidences gives a $D^2$-regular multigraph with $4D^2$ descendants per original copy. Closed conflict counts and missing conflicts scale exactly. Elementary extraction on the simple support and completion of the represented clone classes give five large parts in the original graph.
- **Sections 4–5** enlarge those parts and freeze the exterior. A pivot aligns choices on two nonconflicting rows when most triangle transports agree. Frequent discrepancies give compatible choices that forbid the same option at a postponed row.
- **Sections 6–7** use the signed deficit $h=5a+r-|C|$ and the spare incidences on intact vertices. The tight cases $h=1,2$ require counting all crossings at a shared exterior neighbor and both incidences of a surplus copy. A fixed order distributes nonneighbors over dyadic blocks, so random legal choices leave enough options for every unmarked extra.
- **Sections 8–9** prove the maximum-degree estimate and the all-degree clique theorem. The six columns and the failed-linkage calculation are embedded in one verifier. Exact cliques have no unlinked contributions. Vanishing defect at equality forces a simple regular component, and the induced five-cycle determines all its parts.
- **Section 10** records the computational inputs, auxiliary tests and scope of verification.

The proof develops the [maximum-degree correspondence argument](https://doi.org/10.5281/zenodo.25132272) and [Ore-degree list argument](https://doi.org/10.5281/zenodo.25129906). Related work covers [ordinary maximum degree](https://doi.org/10.5281/zenodo.25125693), [lists at maximum degree](https://doi.org/10.5281/zenodo.25127746), [ordinary Ore-degree](https://doi.org/10.5281/zenodo.25128160), [ordinary multigraph coloring](https://doi.org/10.5281/zenodo.25128587), [multigraph list coloring](https://doi.org/10.5281/zenodo.25129811) and [isolated choices for list edge coloring and hypergraph matchings](https://doi.org/10.5281/zenodo.25122068). No separate certificate is needed.

## Reproducing the calculation

Build the paper with `tectonic main.tex`. The standalone program [`verify_exact_dp_strong_ore_multigraph_en.py`](verify_exact_dp_strong_ore_multigraph_en.py) is 2,737,060 bytes. It uses only the Python 3 standard library (`array, base64, collections, fractions, functools, hashlib, itertools, zlib`), with zero file I/O, zero network access and no floating-point or random modules. The AST audit gave **0/0/0/0** for assertions, float or complex literals, true divisions, and disallowed I/O, OS, random or floating-point imports or names, respectively.

The recorded single-threaded runs used Python 3.13.5.

~~~sh
export OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 VECLIB_MAXIMUM_THREADS=1 MKL_NUM_THREADS=1
python3 -W error -I -B verify_exact_dp_strong_ore_multigraph_en.py
python3 -O -W error -I -B verify_exact_dp_strong_ore_multigraph_en.py
~~~

| Invocation | Exit | Wall time | Peak RSS (bytes) | Peak RSS (MiB) |
| --- | ---: | ---: | ---: | ---: |
| `python3 -W error -I -B` | 0 | 15.59 s | 95,682,560 | 91.25 |
| `python3 -O -W error -I -B` | 0 | 15.42 s | 95,748,096 | 91.31 |

Both runs produced byte-identical stdout of 1,168 bytes ending in `PASS\n` (hex `50 41 53 53 0a`).

| Object | Bytes | SHA-256 |
| --- | ---: | --- |
| Program | 2,737,060 | `f4e288f868e76155d1ccdd9364ab00f7706694dffc429bbdf90c39b18429a1cb` |
| Decoded integer payload | 6,412,487 | `370fed35f57c6c7dd52f6b2194acc0ec0632d111d62c62d691323efe42ee2240` |
| Standard output, both runs | 1,168 | `203211a1b677417a10d083580798a220542595923b2fd90a59f54e22c4304bf5` |

### Integer certificate

The six columns share 379,707 linked classes. The payload contains 12,789 degree records, 4,151 square vectors in 153 groups, 627 lower and 680 upper interval records, and 21 auxiliary records.

| Target | Positive per column | Zero per column | Negative per column |
| --- | ---: | ---: | ---: |
| $H_1$, column 0 | 366,550 | 13,157 | 0 |
| $H_2$, columns 1–4 | 377,649 | 2,058 | 0 |
| $H_2$, column 5 | 377,629 | 2,078 | 0 |

Every column has coefficients at least $10^{-8}$ times its scale on all 8 defect classes. The failed-linkage calculation checks 30 shapes, 22 touched, with 132 signed entries and 0 negative entries. The forward and inverse enumerations agree. The verifier rejected 68 distinct named negative controls.

**The finite computational input consists of the integer sign calculations for the six columns and the 30-shape failed-linkage table.** All graph-theoretic, probabilistic, lifting and extension arguments are analytic and have not been formally verified.

### Auxiliary checks

| Check | Count |
| --- | --- |
| Signed $y$ vectors | 7,776 |
| Signed part deviations of total absolute size 0 through 5 across four residues | 4, 40, 200, 680, 1,800, 4,008 (total 6,732) |
| Integral capacity profiles | 294,866 |
| Tight rotations for $(h,r)=(1,2),(1,3),(2,2),(2,3)$ | 5, 25, 1, 5 |
| Non-translation extensions | 94 (asymmetric 8, damaged 4, shared 4, sharp 26, surplus 28, tight 24) |
| Ordered triangle options | 45,990 (45,366 inconsistent) |
| Regular lifts | 732 (338 odd $D$, 665 with parallel edges, 1,241,432 descendant copies) |
| Reachable five-vertex digraphs | 46,592 |
| Sibling tests | 61,248 |
| Move samples | 384 (6,387 deleted, 845 retained) |
| Exhaustive induced vertex samples | 256 |
| Greedy histories | 115,424 across 32 neighborhoods |

The `sample_audit` routine exhausts all 256 induced vertex samples on three small graphs as a sanity check. The proof uses the regular lift and elementary five-part extraction for both simple graphs and multigraphs.

## Author contributions and use of AI

Qian Peng and Peiwei Wu conceived the research program, shaped the mathematical framework and proof strategy, and take responsibility for the content of the paper. An AI assistant (Antigravity) contributed to proof exploration, verification scripting, and manuscript drafting.
