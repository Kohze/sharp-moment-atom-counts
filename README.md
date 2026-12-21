# Sharp atom counts for moment matching and Gaussian transport

**Published research report** · 22 December 2026 · 53 pages · v1.0.1

**Robin Gounder** (Vaionex Corporation) and **Samuel Schmidt** (Vaionex Corporation and Cornell University)

Correspondence may be sent to [robin@vaionex.com](mailto:robin@vaionex.com).

[Read the PDF](Transport-Design.pdf) · [LaTeX source](Transport-Design.tex) · [BibTeX](Transport-Design.bib) · [Source archive](https://github.com/Kohze/sharp-moment-atom-counts/releases/download/v1.0.1/Transport-Design-source.zip) · [Immutable release](https://github.com/Kohze/sharp-moment-atom-counts/releases/tag/v1.0.1) · [Zenodo](https://zenodo.org/records/25505130)

## Result and scope

We count how many sites from an arbitrary dense set suffice for matching interior moment data under translations, scalar dilations or lower triangular changes of coordinates. Generic lower bounds on countable sets match the construction. A further theorem prescribes covariance in an integer lift.

The count is generically sharp under the stated assumptions. The lift construction has its own rank and support conditions. The full existence argument requires independent review.

## Reproduction

Compile `Transport-Design.tex` in this directory with pdfLaTeX three times. The source is self-contained and uses the standard article class. The references are included in the file.

Run `python -B verify.py` in this directory and compare the output with [checks.txt](checks.txt). Use Python 3.11 with assertions enabled. The tested scientific Python versions are listed in the [environment section](#environment).

The [Lean guide](lean/README.md) maps results to their formal statements. From that folder run `python verify.py --cache --replay`. The project has 27 proof modules and 106 named declarations. These checks cover selected arguments.

## Environment

A TeX distribution with pdfLaTeX, Latin Modern, the AMS packages, mathtools, geometry, hyperref, microtype, booktabs and TikZ suffices for the paper. The reference Python environment used Python 3.11.5, NumPy 1.26.4, SciPy 1.11.1, SymPy 1.14.0, mpmath 1.3.0 and python-flint 0.9.0. Only the packages imported by each program are required. Printed floating point values can differ between platforms. Formal checks use Lean 4.34.1 with the mathlib revision pinned in the package. They cover selected results. A complete formalization of the manuscript remains open.

## Publication and verification

The authors published this report on 22 December 2026. This edition updates the publication details, citations and archival links. The mathematical results are unchanged from the [previous GitHub edition](https://github.com/Kohze/sharp-moment-atom-counts/releases/tag/v1.0.0).

Compile Transport-Design.tex three times with pdfLaTeX. The archive includes the PDF, source, citation files and supporting material. See [CITATION.cff](CITATION.cff) for the preferred citation.

The repository and the release each have their own SHA256SUMS file. The source archive includes a manifest for its contents. To verify the GitHub release attestation, run

```sh
gh release verify v1.0.1 --repo Kohze/sharp-moment-atom-counts
```

## Disclosure

OpenAI tools assisted with mathematical development, computation and manuscript preparation. The report describes this assistance. Independent mathematical review and assessment of priority remain pending.
