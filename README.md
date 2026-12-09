<h1 align="center">Cake-cutting applied to genomic fragments with repeated sequences</h1>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25014552"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25014552.svg" alt="DOI"></a>
</p>

Poster and abstract presented at the **XV Argentinian Conference in Bioinformatics and Computational Biology
(XVCAB2C)**, held on 11–12 November 2026 in Ciudad Autónoma de Buenos Aires, Argentina.

**Authors**

- Iván Fernández¹ ([ORCID 0009-0001-2987-5244](https://orcid.org/0009-0001-2987-5244))
- Javier Marenco² ([ORCID 0000-0003-2694-4758](https://orcid.org/0000-0003-2694-4758))
- Tomás Tetzlaff¹

¹ Universidad Nacional de General Sarmiento\
² Universidad Torcuato Di Tella

## Contents

| File                           | Description                    |
|--------------------------------|--------------------------------|
| [`poster.pdf`](poster.pdf)     | Poster presented at XVCAB2C    |
| [`abstract.pdf`](abstract.pdf) | One-page abstract submitted    |

## Abstract

We use the squeezing technique within an evolutionary algorithm to solve the discrete cake-cutting problem, applying
it to genomic strands with repeated sequences. For *k* sequences of interest, the procedure automatically finds *k*
portions that satisfy fair division criteria, ensuring that each genome portion is specialized in one of the repeated
sequences. We explain the implications in this context of theoretical results regarding uniqueness, algorithmic
complexity, and the existence of solutions. We apply our procedures to real sequences to illustrate their use.

**Keywords:** discrete cake-cutting, envy-free allocation, evolutionary algorithms, repeated genomic sequences,
bioinformatics

## Code

The evolutionary algorithm with squeezing is implemented in
[DerivadaDX/CakeCuttingCLI](https://github.com/DerivadaDX/CakeCuttingCLI).

## How to cite

The poster and abstract are archived on Zenodo with DOI
[10.5281/zenodo.25014552](https://doi.org/10.5281/zenodo.25014552):

> Fernández, I., Marenco, J., & Tetzlaff, T. (2026). *Cake-cutting applied to genomic fragments with repeated
> sequences* [Poster]. XV Argentinian Conference in Bioinformatics and Computational Biology (XVCAB2C), Ciudad Autónoma
> de Buenos Aires, Argentina. https://doi.org/10.5281/zenodo.25014552

See also [`CITATION.cff`](CITATION.cff), or use the "Cite this repository" button on GitHub.

## License

The poster and abstract are licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
See [`LICENSE`](LICENSE).
