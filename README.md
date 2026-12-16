# Knot invariants inside cluster algebras

An expository paper, slide deck, and interactive web app written for a course on cluster algebras. The material walks through how a knot diagram gives rise to a quiver and a distinguished cluster (the *knot cluster*) in the associated cluster algebra, and how knot invariants can be recovered from it, following the work of Bazier-Matte and Schiffler.

## Contents

| File | Description |
| --- | --- |
| `main.tex`, `main.pdf` | Expository paper, *Knot invariants inside cluster algebras* |
| `figures.tex` | TikZ figures used by the paper |
| `knotcluster.bib` | Bibliography |
| `slides/slides.tex`, `slides/slides.pdf` | Presentation slides accompanying the paper |
| `Knot quivers and the knot cluster.html` | Self-contained interactive app (built with Claude) that computes knot quivers and knot clusters using the methods of the first reference below. Open it in any web browser. |

## App

The App can be downloaded and run locally via the included HTML file, it is also hosted on my personal website at:

https://knotcluster.gallaghermath.com/

The app is produced with Claude. 



## References

This work is based on:

- Véronique Bazier-Matte and Ralf Schiffler, *Knot theory and cluster algebras*, Adv. Math. 408 (2022), Paper No. 108609. [arXiv:2110.14740](https://arxiv.org/abs/2110.14740)
- Véronique Bazier-Matte and Ralf Schiffler, *Knot theory and cluster algebras II: The knot cluster*. [arXiv:2405.16592](https://arxiv.org/abs/2405.16592)

```bibtex
@article{BazierMatteSchiffler2022,
  author  = {Bazier-Matte, V{\'e}ronique and Schiffler, Ralf},
  title   = {Knot theory and cluster algebras},
  journal = {Advances in Mathematics},
  volume  = {408},
  pages   = {108609},
  year    = {2022},
  eprint  = {2110.14740},
  archivePrefix = {arXiv}
}

@misc{BazierMatteSchiffler2024,
  author  = {Bazier-Matte, V{\'e}ronique and Schiffler, Ralf},
  title   = {Knot theory and cluster algebras {II}: The knot cluster},
  year    = {2024},
  eprint  = {2405.16592},
  archivePrefix = {arXiv}
}
```

## Building

The paper and slides compile with a standard LaTeX distribution, for example:

```sh
latexmk -pdf main.tex
cd slides && latexmk -pdf slides.tex
```

## Author

Connor Gallagher
