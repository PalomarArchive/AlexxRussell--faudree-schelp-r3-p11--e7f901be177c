# The three-colour Ramsey number of the eleven-vertex path

Alexander J. D. Russell · [ORCID 0009-0005-1759-4460](https://orcid.org/0009-0005-1759-4460) · Version 1.0.0 ([Zenodo DOI 10.5281/zenodo.25296294](https://doi.org/10.5281/zenodo.25296294))

[Read the paper](paper/r3-p11.pdf) · [LaTeX source](paper/r3-p11.tex) · [Palomar metadata](formalization.yaml)

We prove R₃(P₁₁) = 21, where P₁₁ is a simple path on eleven vertices. A colouring of K₂₀ gives the lower bound. In a colouring of K₂₁, a colour class has at least 70 edges. Analysing its connected components forces one of four graphs in its complement. Each contains a monochromatic eleven-vertex path in every two-colouring. The fourth consists of all cross edges of K₈,₁₃ together with a clique on seven vertices of its thirteen-vertex side. The Lean proof uses no SAT solver or external certificate.

## Build and verify the Palomar snapshot

This branch uses Lean 4.37.0 and the Mathlib revision pinned in [`lake-manifest.json`](lake-manifest.json). The [Challenge](R3P11Challenge.lean) and [Solution](R3P11Solution.lean) expose three declarations using the project-local Ramsey definition for the equality and symmetric colourings for the two explicit bounds.

```sh
lake exe cache get
lake build R3P11 R3P11Challenge R3P11Solution
```

The [Palomar mechanical preflight workflow](.github/workflows/palomar-preflight.yml) runs Comparator against [`comparator.json`](comparator.json) on the pinned commit. On Linux with Bubblewrap, run `lake comparator comparator.json` from the repository root for the local comparison. The selected declarations are `R3P11.ramsey_eq_21`, `R3P11.raw_upper_bound_21`, and `R3P11.raw_lower_bound_20`, with `propext`, `Classical.choice`, and `Quot.sound` permitted.

## Archived Lean 4.33.1 verification

Tag [`v1.0.0`](https://github.com/AlexxRussell/faudree-schelp-r3-p11/releases/tag/v1.0.0) and the [Zenodo archive](https://doi.org/10.5281/zenodo.25296294) contain the original `lean/src/` layout and build instructions. The archived run used the upstream Formal Conjectures Ramsey definition and recorded five headline checks in the [historical kernel receipt](lean/KERNEL_AUDIT_RECEIPT.txt). To replay it, use the archived checkout and follow its Lean instructions.

## Replaying the finite certificates

The supplement contains 14 refutations and four positive controls checking specific two-colour hosts and connected order-thirteen configurations. The manuscript gives the additional deductions for the Ramsey theorem.

Use a fresh copy, a C++20 compiler and Python 3.11 or newer. The reference gzip files are stored losslessly as hexadecimal text. The restoration step verifies all 18 original SHA-256 values before replay. Replaying needs no solver. It regenerates the replay report in the working copy.

```sh
cd verifier
shasum -a 256 -c SHA256SUMS
python3 -B restore.py
./replay.sh
```

For independent regeneration, use a separate copy, set `CADICAL` to a built CaDiCaL 3.1.0 source tree and run `./run.sh` there. Read the [report](verifier/REPORT.md) and [certificate specification](verifier/FORMAT.md). The manuscript lists the SHA-256 fingerprints of the 34 sources, the restored certificates and the twelve verifier programs. The two original reports retain their historical source hashes. Use the included `SHA256SUMS` for the portable scripts.

## Typesetting

With Tectonic 0.17.0 and its standard resources, run the following from the package root. All bibliography entries are in the TeX file.

```sh
tectonic --untrusted -r 2 paper/r3-p11.tex
```

## Licence

© 2026 Alexander J. D. Russell. All original files in this repository snapshot (including the Lean 4 formalization, verification scripts, manuscript files in `paper/`, and explanatory text) are released under the [MIT License](LICENSE), which permits redistribution and archiving of the full snapshot. (The separately archived immutable `v1.0.0` deposit on Zenodo also makes the manuscript available under CC BY 4.0.) External dependencies retain their own licences.
