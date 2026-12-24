# Linear-Sized Containers, Partition Universality, and Size-Ramsey Numbers of Bounded-Degree Uniform Hypergraphs

**Author:** Linh V. H. Le (ORCID: [0009-0009-4743-5806](https://orcid.org/0009-0009-4743-5806))  
**Zenodo Archive (Concept DOI):** [https://doi.org/10.5281/zenodo.25516210](https://doi.org/10.5281/zenodo.25516210)  
**Source Problem:** [arXiv:2612.15401](https://arxiv.org/abs/2612.15401)  
**Read:** [Overview](OVERVIEW.pdf) · [Research Note](RESEARCH_NOTE.pdf)

## Quick Idea (Overview)

[![Research Overview](OVERVIEW.png)](OVERVIEW.pdf)

**Download:** [Overview PDF](https://github.com/linh-math-proofs/hypergraph-k-density-partition-universality-and-size-ramsey/raw/main/OVERVIEW.pdf) · [Research Note PDF](https://github.com/linh-math-proofs/hypergraph-k-density-partition-universality-and-size-ramsey/raw/main/RESEARCH_NOTE.pdf) · [Preview PDFs on Zenodo](https://doi.org/10.5281/zenodo.25516210)

Campos, Dahia, Marciano, and Mota recently used containers for linear-sized graphs to prove sharp partition universality in G(N, p) and new size-Ramsey bounds for bounded-degree graphs. We prove the k-uniform analogue for every k ≥ 3. For every k-graph H on at most n vertices with maximum degree Δ and k-density at most θ ≥ 1/(k − 1), we construct containers for H-free k-graphs on N ≥ Cn vertices with fingerprints of size O(N^{k − 1/θ} (log N)^2). Consequently, if p ≥ C N^{−1/θ} (log N)^2, then with high probability every t-colouring of G^(k)(N, p) has a colour class containing all such H; for a positive-density set of degrees Δ the logarithm disappears at the top threshold. We compute the extremal k-density of bounded-degree k-graphs exactly, and we show that, for fixed k ≥ 3, Δ ≥ 2, and t ≥ 2, every n-vertex k-graph H with Δ(H) ≤ Δ has size-Ramsey number at most n^{k − k/Δ + o(1)}, which matches the standard counting lower bound for universality in the exponent. The mechanism is a lift of H to a sparse higher-uniformity hypergraph inside random cliques.

## Repository layout

| path | what |
|---|---|
| [`OVERVIEW.pdf`](OVERVIEW.pdf) / [`OVERVIEW.tex`](OVERVIEW.tex) | Short standalone Overview of the result, obstruction, and proof mechanism |
| [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) / [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) | Complete self-contained Research Note (PDF and LaTeX source) |
| [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE) | Citation metadata and Apache-2.0 license |

## Notes

- **AI assistance.** The proof search, computational verification, and exposition were developed with extensive assistance from AI language models. AI systems are not authors; the author takes full responsibility for the released work.

## License

This repository is licensed under the Apache License, Version 2.0 (SPDX: `Apache-2.0`); see [`LICENSE`](LICENSE).

## Citation

Citation metadata is also provided in [`CITATION.cff`](CITATION.cff):

```bibtex
@misc{le_2026_hypergraph_k_density_partition_universality_and_size_ramsey,
  author       = {Linh V. H. Le},
  title        = {Linear-Sized Containers, Partition Universality, and Size-Ramsey Numbers of Bounded-Degree Uniform Hypergraphs},
  year         = {2026},
  doi          = {10.5281/zenodo.25516210},
  url          = {https://doi.org/10.5281/zenodo.25516210}
}
```
