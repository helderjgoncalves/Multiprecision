# Multiprecision

Part of my MSc thesis, *Towards an efficient lattice basis reduction implementation* (Universidade do Minho, carried out at TU Darmstadt's Institute for Scientific Computing), advised by Alberto Proença and Artur Mariano.

`MP-Comparison` is the thesis's baseline benchmark for multiple-precision arithmetic. It times NTL's arbitrary-precision floating point (`RR`) at precisions from 80 to 900 bits: addition, subtraction, multiplication and division, each also in place (`a = a + b`), plus square root, x² and xʸ. Every operation runs five times, with the cache cleared before each run. The operands for each precision are in `Inputs/`.

The thesis's own multiple-precision library was measured against baselines like this one; the library itself isn't in this repository.
