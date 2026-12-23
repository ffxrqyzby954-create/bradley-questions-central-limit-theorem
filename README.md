# Two questions of Bradley on the central limit theorem for stationary signs

**Zhouding Liu** · Preprint · 23 December 2026

[Read the five-page note](./Bradley_Two_Questions.pdf) · [LaTeX source](./Bradley_Two_Questions.tex) · [Citation information](./CITATION.cff)

Fix a finite order $k \ge 5$. Can any $k$ steps of a strictly stationary walk be independent, yet no subsequence of its normalized sums converge to a Gaussian law? The note gives an example with fair $\pm 1$ steps, a causal representation and a trivial double tail.

## Earlier work cited in this note

> **Reference [5]** · Liu, Z. (2026). *Scaling limits of stationary walks with k-wise independent steps*. Zenodo. [https://doi.org/10.5281/zenodo.25565942](https://doi.org/10.5281/zenodo.25565942)

The proof draws on the random partitions and conditional sampling in Sections 15 and 17 of the [earlier paper](https://github.com/ffxrqyzby954-create/scaling-limits-k-wise-independent-walks/blob/main/Scaling_limit.pdf). Page 5 of this note explains how Theorem 15.2 of that paper, together with a resampling argument, already answers Bradley’s first question. The self-contained proof here uses one construction to answer both questions.

[Earlier paper on GitHub](https://github.com/ffxrqyzby954-create/scaling-limits-k-wise-independent-walks) · [Zenodo record for the earlier paper](https://zenodo.org/records/25565942)

## Bradley’s two questions

Richard C. Bradley posed both questions in [*ALEA* **7** (2010), 377–450](https://alea.impa.br/articles/v7/07-19.pdf).

| Question | Answer in Theorem 1 |
| --- | --- |
| [Page 379](https://alea.impa.br/articles/v7/07-19.pdf#page=3) · Can a strictly stationary counterexample retain causality and a trivial double tail at every prescribed order of independence $k \ge 6$? | **Yes.** For each such $k$, the normalized sums have no Gaussian subsequential limit. |
| [Page 383](https://alea.impa.br/articles/v7/07-19.pdf#page=7) · With the variance and first absolute moment conditions retained, can five-wise independence, causality and a trivial double tail replace strong mixing in the theorem of Dehling, Denker and Philipp? | **No.** The same construction has variance $n$ for the sum of $n$ signs and satisfies the absolute moment condition strictly. |

## What separates the sums from a Gaussian?

Write $W_n=(\xi_1+\cdots+\xi_n)/\sqrt n$. For every integer $r\ge 3$, the construction gives $(2r-1)$-wise independent signs with

$$
\limsup_{n\to\infty}\mathbb{E}[W_n^{2r}] < (2r-1)!!,
\qquad
\liminf_{n\to\infty}\mathbb{E}|W_n| > \sqrt{2/\pi}.
$$

For example, with seven-wise independence the sixth moment tends to the Gaussian value of 15, while the eighth moment stays strictly below 105 in the limit superior.

**Proposition 3** shows that the prediction error has optimal order $m^{-1/2}$. The construction attains this order using the current input and the previous $m$ inputs. Even a predictor allowed to see the next $m$ inputs cannot improve the order.

## Cite this note

Liu, Z. (2026). *Two questions of Bradley on the central limit theorem for stationary signs*. [Preprint on GitHub](https://github.com/ffxrqyzby954-create/bradley-questions-central-limit-theorem).

The Zenodo DOI above identifies the earlier paper cited as reference [5].
