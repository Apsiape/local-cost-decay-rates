When a local cost makes decay rates computable
Version 1.0.0, December 2026

Why can we often calculate a pulse's decay rate when a very weak slow mode could escape observation? Spectral gaps of lattice models can be undecidable, so the answer must come from physical structure. We study translation-invariant selfadjoint lattice systems with computable finite-range terms that each annihilate a specified computable product vacuum. Their sum is nonnegative on finite changes of that vacuum. We count sites outside their vacuum state. Given a positive lower bound on the energy cost per occupied site, a box of side L with vacuum exterior determines the excitation gap within a computable error K/L^2. At a noncomputable gap, every normalized minimizing sequence orthogonal to the vacuum loses all weight at bounded count. A one-site pulse reads such a gap in a fixed rational plane model. With a positive cost, a computable local probe orthogonal to the vacuum has an individually computable rate whenever its spectral edge is at most three times the gap. Two environments give each site the same noise process in law, yet only one yields a computable decay rate for the averaged pulse. In a directed chain, a single bit can have a noncomputable rate despite a cost per site. For one pulse, every computable planner faces arbitrarily late blocks with arbitrarily little chance of choosing even one sufficiently long observation. Yet one deterministic numerical guess per precision index can hit the requested accuracy somewhere in every block from k through 4k.

The manuscript is main.pdf. The LaTeX sources are main.tex and the section files. The bibliography is in references.tex. The figure uses TikZ.

Build from this directory with Python 3.9 or later and pdfLaTeX installed.
python build.py
The script builds in a fresh temporary directory and copies the clean PDF to main.pdf.
