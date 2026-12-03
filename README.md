# Chinburg-s-Conjecture-papaer-joint-with-Hokken-Ringeling


This GitHub repository contains supplementary material for the paper "Relating Mahler Measures and Dirichlet (L)-Values: New Evidence for Chinburg's Conjectures" by David Hokken, Mahya Mehrabdollahei, and Berend Ringeling.
The repository consists of ten Jupyter notebooks:

"Commands" contains a collection of functions culminating in permissible_algo(a, b). Given two polynomials (a) and (b), this function determines whether
$$
P = a(x)(y^2+1)+b(x)y
$$
is permissible. This notebook is a prerequisite for running each of the other notebooks in the repository.

"CheckPermissible" provides an independent test function that determines whether a given polynomial is permissible and, if it is not, identifies the specific conditions that fail.

"Cyclotomic16Shifted" contains a table of all $\ell$-shifted polynomials $F$, for $\ell \leq 16$, such that $F$ is a product of cyclotomic polynomials and a power of $x$.

The files "Chinburgn" (where n denotes an integer) contains the search algorithm for permissible polynomials of the form
$
P = a(x)(y^2+1)+b(x)y,
$
where $a$ and $b$ are ($n$)-shifted reciprocal polynomials.
