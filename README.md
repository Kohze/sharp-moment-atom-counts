# Sharp atom counts for moment matching and Gaussian transport

**Robin Gounder** (Vaionex Corporation) and **Samuel Schmidt** (Vaionex Corporation and Cornell University)

Correspondence may be sent to [robin@vaionex.com](mailto:robin@vaionex.com).

Research preprint · 21 December 2026 · 53 pages

[Read the PDF](https://github.com/Kohze/sharp-moment-atom-counts/releases/download/v1.0.0/Transport-Design.pdf) · [LaTeX source](Transport-Design.tex) · [BibTeX](Transport-Design.bib) · [Source package](https://github.com/Kohze/sharp-moment-atom-counts/releases/download/v1.0.0/Transport-Design-source.zip) · [Release](https://github.com/Kohze/sharp-moment-atom-counts/releases/tag/v1.0.0)

## Result and scope

We count how many sites from an arbitrary dense set suffice for matching interior moment data under translations, scalar dilations or lower triangular changes of coordinates. Generic lower bounds on countable sets match the construction. A further theorem prescribes covariance in an integer lift.

The count is generically sharp under the stated assumptions. The lift construction has its own rank and support conditions. The full existence argument requires independent review.

## Reproduction

Compile `Transport-Design.tex` in this directory with pdfLaTeX three times. The source is self-contained and uses the standard article class. The references are included in the file.

Run `python -B verify.py` in this directory and compare the output with [checks.txt](checks.txt). Use Python 3.11 with assertions enabled. The tested scientific Python versions are listed in the [environment section](#environment).

The [Lean guide](lean/README.md) maps results to their formal statements. From that folder run `python verify.py --cache --replay`. The project has 27 proof modules and 106 named declarations. These checks cover selected arguments.

## Environment

A TeX distribution with pdfLaTeX, Latin Modern, the AMS packages, mathtools, geometry, hyperref, microtype, booktabs and TikZ suffices for the paper. The reference Python environment used Python 3.11.5, NumPy 1.26.4, SciPy 1.11.1, SymPy 1.14.0, mpmath 1.3.0 and python-flint 0.9.0. Only the packages imported by each program are required. Printed floating point values can differ between platforms. Formal checks use Lean 4.34.1 with the mathlib revision pinned in the package. They cover selected results. A complete formalization of the manuscript remains open.

## Files and history

This edition is also part of the [21 December collection](https://github.com/Kohze/mathematics-manuscripts-2026-12-20/releases/tag/transport-papers-2026-12-21). The collection and this paper release use identical PDFs and LaTeX sources. An [earlier edition](https://github.com/Kohze/mathematics-manuscripts-2026-12-20/releases/tag/transport-design-2026-12-21) remains available.

The [repository manifest](SHA256SUMS) covers tracked files other than itself. The manifest on the release page covers the individual downloads. The source package has a separate manifest, and includes the paper as it appears in the collection. Run the following to verify the GitHub release attestation.

```sh
gh release verify v1.0.0 --repo Kohze/sharp-moment-atom-counts
```

## Disclosure

OpenAI tools assisted with mathematical development, computation and manuscript preparation. Each manuscript describes the role of this assistance. These are research preprints. Independent mathematical review and assessment of priority remain outstanding.
