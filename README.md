# Nix

I look for gaps between what scientific software, datasets, and benchmarks claim to measure and what they actually compute, and contribute fixes upstream where I can.

## Selected contributions

- **Concepticon** — Corrected a concept relation whose target ID pointed to HOW instead of MISTAKE ([#1561](https://github.com/concepticon/concepticon-data/pull/1561)). Proposed and, with the maintainer's encouragement, added an ID–gloss consistency check to pyconcepticon to detect this class of error automatically ([#51](https://github.com/concepticon/pyconcepticon/pull/51)). Both merged.

- **IEANTN** (Explicit Analytic Number Theory Network) — Designated an existing Lean-verified proof contributed by another author as the justification for a conclusion that had rested on a numerical computation ([#321](https://github.com/teorth/IEANTN/pull/321)). Merged.

- **last30days** — Fixed cross-brand misattribution of Trustpilot review evidence caused by Unicode normalization collisions, with regression tests ([#1773](https://github.com/mvanhorn/last30days-skill/pull/1773)). Merged.

- **mir_eval** — Reported a reproducible case where the Average Overlap Ratio is negative for matched notes that do not overlap, outside its documented range of [0, 1] ([Open issue #448](https://github.com/mir-evaluation/mir_eval/issues/448)).

## Research artifacts

**Optimization–evaluation consistency in a quantum TSP benchmark**

In the MBF–QUARK TSP workflow, the D-Wave branch optimizes a closed tour using a QUBO but scores an open path, allowing two rotations of the same tour to receive different scores. The experiments used a classical simulated annealer.

[Zenodo DOI](https://doi.org/10.5281/zenodo.25084128) · [Issue #2](https://github.com/QUARK-framework/QUARK-plugin-tsp/issues/2)

**Weight-space retrieval in Theta under matched structure**

A six-checkpoint pilot with Theta-200M examining whether exact model-type retrieval survives weight reinitialization or shuffling when tensor structure is held fixed, alongside an analysis of the sampling assumptions underlying the reported chance baseline.

[Zenodo DOI](https://doi.org/10.5281/zenodo.25059915) · [Research artifact](https://github.com/Nixnoesis/theta-b1p-retrieval-study/releases/tag/v1.0.0) · [Issue #12](https://github.com/weightspacelabs/theta/issues/12) · [Issue #13](https://github.com/weightspacelabs/theta/issues/13)

These artifacts include experimental configurations, recorded results, and materials for reproduction. 

*AI assistance was utilized.*
