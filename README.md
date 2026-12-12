# When a local cost makes decay rates computable

Seth Douglas and Nidhal Mghirbi. Preprint, version 1.0.0, December 2026. [Archive DOI](https://doi.org/10.5281/zenodo.25118500) (all versions); version 1.0.0: [10.5281/zenodo.25118501](https://doi.org/10.5281/zenodo.25118501).

## Abstract

Why can we often calculate a pulse's decay rate when a very weak slow mode could escape observation? Spectral gaps of lattice models can be undecidable, so the answer must come from physical structure. We study translation-invariant selfadjoint lattice systems with computable finite-range terms that each annihilate a specified computable product vacuum. Their sum is nonnegative on finite changes of that vacuum. We count sites outside their vacuum state. Given a positive lower bound on the energy cost per occupied site, a box of side L with vacuum exterior determines the excitation gap within a computable error K/L^2. At a noncomputable gap, every normalized minimizing sequence orthogonal to the vacuum loses all weight at bounded count. A one-site pulse reads such a gap in a fixed rational plane model. With a positive cost, a computable local probe orthogonal to the vacuum has an individually computable rate whenever its spectral edge is at most three times the gap. Two environments give each site the same noise process in law, yet only one yields a computable decay rate for the averaged pulse. In a directed chain, a single bit can have a noncomputable rate despite a cost per site. For one pulse, every computable planner faces arbitrarily late blocks with arbitrarily little chance of choosing even one sufficiently long observation. Yet one deterministic numerical guess per precision index can hit the requested accuracy somewhere in every block from k through 4k.

## Results

- **Theorem A (Cost and escape).** On ℤᵈ choose a computable orthonormal basis of a finite spin space with a distinguished vacuum label 0. Work in ℓ² of finite changes x of the constant vacuum Ω, with n_x = |supp x| and N multiplication by n_x. Use all translates of finitely many computable Hermitian matrices h_ν on patches B_ν. Each kills its local vacuum on both sides. Assume their sum H is nonnegative on finite vectors. All minima below exclude Ω. Write G(s) = inf(H + sN), G = G(0), G_L(s) = min P_L(H + sN)P_L restricted to ran P_L, where s ≥ 0 and P_L retains nonempty configurations inside a cube of side L. This compression keeps boundary diagonals. Write G_L = G_L(0). Given a rational a > 0 with H ≥ aN, one can compute K with 0 ≤ G_L − G ≤ K/L². The power is sharp for these compressions. Without assuming a cost, if G is noncomputable, every normalized minimizing sequence off the vacuum satisfies Pr(N ≤ B) → 0 for each fixed B.

- **Theorem B (One fixed material and a range of rates).** There is a rational translation-invariant finite-range positive-term model on ℤ² with 1 ≤ G ≤ 17/16 of degree 0′. A one-site preparation and measurement in real dissipative time give a contrast 0 < C_s(t) ≤ e^(−(1+s)t) with R_s(t) ↓ G(s) and computable finite readings for computable s, t ≥ 0 (the log rate uses t > 0). Varying the table realizes every right-c.e. value in [1, 1+1/64] at zero field, uniformly from an index of a program generating decreasing rational approximations.

- **Theorem C (Matched one-site histories).** Use the material H♯ of (8). At each site let a binary loss S_x(t) charge one unit for occupation when it is on. Average the pulse before taking its logarithm. For rational 0 < p ≤ 2⁻¹⁶ there is a reversible four-state nearest-neighbor controller in product equilibrium on the plane. It mixes exponentially on bounded space-time windows. Its losses at each fixed time are independent fair bits. Compare with independent copies of its entire one-site path law. The two averaged exponents satisfy F_loc = G + g ≡_T 0′, F_ind ≥ G + 5/8, F_ind − F_loc > 3/8. Both the controller gap g and F_ind are uniformly computable from p.

- **Theorem D (Coordinate sectors).** In the setting of Section 2, let 𝒞 be a nonempty union of connected components of the nonzero off-diagonal graph off the vacuum. Write D for the bottom on 𝒞. If some normalized minimizing sequence (ψ_j) there satisfies limsup_j ‖𝟙_{N ≤ B} ψ_j‖² > 0 for some finite B, then D is individually computable. A cost H ≥ aN on 𝒞 suffices. With nonpositive off-diagonals a single basis probe sees the bottom of its component.

- **Theorem E (Two groups).** For the selfadjoint system of Section 2 with H ≥ aN, a > 0, let f be a nonzero local vector orthogonal to the vacuum with computable coefficients. Its spectral edge R is individually computable if R ≤ 3G, with arbitrary signs and phases.

- **Theorem F (A directed one-bit reading).** There is a stationary nearest-neighbor process on the line with finitely many bits per site, rational rates, fair independent bits at equilibrium and cost a = 1, for which the normalized connected autocorrelation C(t) = 𝔼[(−1)^X(0) (−1)^X(t)] of one physical bit X has an exponent of degree 0′. Its finite readings are computable at computable times. Every character reached from this bit occupies at most 20 sites, and at most four during the trips determining the rate. Symmetrizing the updates makes the exponent computable.

- **Theorem G (Finite choice).** For a task let D(k, n) mean that resource level n ≥ 1 misses precision k ≥ 1. Require that a miss persists with greater precision or less resource, that some level works at each precision, and that misses have enumerable finite witnesses. Call the task hard if no total computable budget b(k) avoids every miss. Fix a nonempty finite list of hard tasks as above. At each date a computable randomized planner halts almost surely and offers any finite list of tagged levels. A win means at least one succeeds for its own task. For any computable endpoints F(k) ≥ k, positive computable rational thresholds η(j) and floor K, one can find k ≥ K with finite evidence that Pr(any win at date j) < η(j) (k ≤ j ≤ F(k)). Starts may be restricted to any given infinite computably enumerable set.

- **Theorem H (Forecast threshold).** A forecast is a rational tagged by one of a fixed finite tuple of numbers in [0, 1]. Success means some forecast is within 2⁻ʲ of its target. Let the computable cap B(j) be a positive integer and 0 < η(j) ≤ 1 a computable rational. For computable F(k) ≥ k put c_j = ⌊B(j)/η(j)⌋, W(k) = ∑_{j=k}^{F(k)} c_j. If W is bounded on an infinite subsequence, every almost surely halting computable planner obeying the caps, for every tuple of noncomputable targets, has arbitrarily late blocks with success probability below η(j) at every date. If W(k) → ∞, there exist a schedule-dependent left-c.e. target of degree 0′ and an almost surely halting computable randomized planner obeying the caps and having success probability at least η(j) at some date j in every block.

Cubitt, Pérez-García and Wolf [13, Thm. 3] and Bausch et al. [4, Thm. 1] prove undecidability across families of lattice Hamiltonians. Xu et al. [27, pp. 3–4] give upper certificates and undecidability results for the bulk gap. On corner-fixed open cubes, gap undecidability also survives spatially varying Hermitian errors on 3 × 3 × 3 blocks below a fixed fraction of the interaction strength, held fixed across inputs and sizes [15, Thm. I], whereas the per-site cost used here is absent from that construction. Here we ask for the value of a positive gap for one fixed interaction and prescribed state. Inverse-square scales already occur in frustration-free gap criteria [16, Thm. 3] and critical finite-size bounds, with logarithmic corrections in the general setting of [20, Thm. 1.4]. Our estimate controls the additive error in a vacuum compression and permits local terms of either sign. Error control for spectra and spectral measures of infinite operators is classified by the Solvability Complexity Index hierarchy [5, 12, 11]. Here a per-site cost supplies such a bound for the gap.

Uncomputable asymptotic rates have precedents. Hochman and Meyerovitch [18, Thm. 1.1] characterize the entropies of multidimensional shifts of finite type by right enumerability. Bodart and Osin [6, Lemma 1.2 and Remark 1.3] exhibit a failure of computability for random-walk spectral radii on finitely presented groups. Here a finite table encodes the long-time decay of a specified local signal.

## Scope

- In the computably specified pulse and spin constructions, the finite-time signals are computable at computable times and fields.
- For static disorder this assertion concerns the disorder average. A reading in a particular frozen sample can instead be computed relative to the sample's multipliers.
- **Proposition 3.2 (A deadline for escape).** For the degree-0′ example, given B and rational 0 < δ < 1, one can compute a time after which the conditional probability of N ≤ B stays below δ, given no jump since preparation of o. This also holds for the annealed law, with disorder sampled before conditioning; no deadline is claimed for a frozen sample.

## Archive contents

- `paper/main.pdf` is the manuscript. `paper/` also contains its LaTeX sources, the plain-text abstract, the portable builder and a plain-text description.
- From the archive root, verify all entries in `SHA256SUMS` with `sha256sum -c SHA256SUMS`.

## Build the paper

From `paper/`, with Python 3.9 or later and pdfLaTeX installed, run

```sh
python build.py
```

The script builds in a fresh temporary directory, rejects final warnings and box defects, and copies the PDF to `main.pdf`.

To build directly, run three passes from `paper/`.

```sh
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error main.tex
```

## Note on AI assistance

The language models Claude Opus 5.5, Claude Fable 5.2, GPT-6.2 Sol and GPT-6.2 Astra assisted with this work. The authors take responsibility for every claim (see "How this work was done" in the paper).

## Citation and license

Douglas, Seth, and Nidhal Mghirbi (2026). *When a local cost makes decay rates computable*. Version 1.0.0. Zenodo. https://doi.org/10.5281/zenodo.25118501. [Citation metadata](CITATION.cff)

The paper and documentation are licensed under CC BY 4.0. The build script `paper/build.py` is available under MIT or Apache-2.0, at your option. [Licensing details](RIGHTS.md)
