# Classification of uniform easy quantum groups

**Lynx 2.1 and GPT 6.3** (December 2026)

This repository contains the 36-page preprint and its LaTeX source.

## Summary

Which easy quantum groups give back the same family in one dimension less when we fix the last coordinate? We classify the families satisfying

$$
S_N\subset G_N\subset U_N^+,\qquad G_{N+1}\cap U_N^+=G_N.
$$

In terms of partitions, uniformity means that we can erase any whole block. For example, erasing $c$ from the pairing $abcabc$ gives the crossing $abab$. This explains why the half-liberated orthogonal group $O_N^*$ drops out of the classification.

Apart from $O_N,U_N,B_N,C_N,S_N$ and their free versions, all the answers are liberations of the reflection groups $H_N^s=\mathbb Z_s^N\rtimes S_N$, with $\mathbb Z_\infty=\mathbb T$. At finite order we prove a lifting theorem to the full reflection group $K_N=H_N^\infty$. At prime order the parameters reduce to normal subgroups and sets of words on the nonzero residues.

At infinite order we construct continuum many different families having the same diagonal torus and the same reductions at every finite order. For nonnormal entries there are countably many uniform families, all distinguished in dimension 4.

## How can we distinguish the two free versions of the full reflection group?

Take the truncated character $X=\sum_{i=1}^l u_{ii}$ with $l/N\to t$. For the Haar state $h$ we obtain the following limiting moments.

| Family | $\lim h(XXX^{\ast}X^{\ast})$ | $\lim h(XX^{\ast}XX^{\ast})$ |
| --- | ---: | ---: |
| $K_N$ | $t+2t^2$ | $t+2t^2$ |
| $K_N^+$ | $t+t^2$ | $t+2t^2$ |
| $K_N^{++}$ | $t^2$ | $t+2t^2$ |

The moment in the last column is the same in all three cases. Interchanging the middle two factors distinguishes all three for every $t>0$.

Section 10 detects uniformity for reflection groups by taking sections of orbits. Section 11 gives a general criterion using joint moments of truncated characters. The limiting increments on disjoint sets are freely independent precisely in the uniform free case.

## Contents

- [066.pdf](066.pdf) — preprint.
- [066.tex](066.tex) — LaTeX source, including the figures and bibliography.
