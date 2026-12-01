# mitueberlieferung

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710186.svg)](https://doi.org/10.5281/zenodo.24710186)

Code and data behind

> Elisabeth de Bruijn & Mike Kestemont, *Bodel und das Modell. Textuelle Vielfalt und
> Textgemeinschaften in der handschriftlichen Überlieferung französischer und
> deutscher Heldenerzählungen* (in review).

Does Jean Bodel's *matière* scheme (Britain / France / Rome) structure which French and
German chivalric narratives were copied together in the same manuscripts?

## Layout

```
00-export.ipynb              pull from the LostMa Heurist database, resolve matière,
                             write data/
01-networks.ipynb            the analysis: co-appearance networks, matière homophily,
                             Bayesian cohesion models, communities; writes docs/figures/
01-networks-no-ambras.ipynb  sensitivity analysis: the same notebook with the Ambraser
                             Heldenbuch removed (paper, n. 9 of the 25 Nov 2026 revision);
                             writes docs/figures/no_ambras/
data/                        {lang}_works.xlsx      one row per work, matière resolved
                             {lang}_linkage.json    one row per witness, work ↔ manuscript
                             {lang}_works_EdB.xlsx  hand-kept correction sheet
                             heurist_sync.txt       date of the LostMa snapshot
                             network_comparison*.csv  Table 1 of each analysis notebook
docs/PREPROCESSING.md        the export pipeline and every column it writes
docs/figures/                the figures as used in the paper
```

The manuscript itself is not part of this repository.

## Data

The corpus is the LostMa snapshot of 26 August 2026 (`data/heurist_sync.txt`): 313 French
and 143 German works with all their manuscript witnesses. Matière is resolved from the
storyverse hierarchy where the database allows and corrected by hand where it does not
(28 corrections in French, 5 in German, recorded in the `override` column of
`data/{lang}_works_EdB.xlsx`). The German
*Heldendichtung* flag exists only in `data/german_works_EdB.xlsx`; it has no counterpart
in Heurist.

## Reproducing

```
conda env create -f environment.yml
conda activate mitueberlierung
```

(The conda env keeps the older spelling `mitueberlierung`, as pinned in
`environment.yml`; only the repository was renamed.)

`requirements.txt` pins every package, including the commit of `Heurist-analyser`, to the
versions the notebooks were last run with.

- `01-networks.ipynb` reads only `data/` and runs top to bottom in under a minute; every
  number and figure in the paper comes from it (the paper's figure numbers match the
  notebook's, table numbers are the notebook's own). The model cells are seeded, so the
  committed outputs reproduce exactly.
- `00-export.ipynb` rebuilds `data/` from the raw Heurist tables. It reads a local cache
  (`lostma.db`, not committed) and, if there is none, downloads one — which needs a LostMa
  Heurist login in a `credentials` file (copy `credentials.example`). To change a matière,
  edit `override` in `data/{lang}_works_EdB.xlsx` and re-run the notebook's last cell.

## Citing

See [`CITATION.cff`](CITATION.cff); the Zenodo deposit metadata is in
[`.zenodo.json`](.zenodo.json). Please cite both this repository and the article.

This repository is archived on Zenodo: [10.5281/zenodo.24710186](https://doi.org/10.5281/zenodo.24710186)
(all versions; this version, 1.0.0: [10.5281/zenodo.24710187](https://doi.org/10.5281/zenodo.24710187)).

The underlying corpus metadata are published separately: de Bruijn et al. 2026,
*Medieval European Chivalric Narratives – Metadata on Stories, Texts and Witnesses*,
v1.0alpha, [10.5281/zenodo.18793812](https://doi.org/10.5281/zenodo.18793812).

## Licence

The code, the data and the documentation in this repository are licensed under
[CC BY 4.0](LICENSE).

The derived tables in `data/` are an extract of the LostMa Heurist database, assembled
within the ERC-funded LostMa project (grant agreement 101117408). The published dataset
(de Bruijn et al. 2026, above) is itself CC BY 4.0, so the extract is released here under
the same terms; cite that dataset alongside this repository.

## AI assistance

The notebook code, its documentation and this repository's text were written with the
help of Anthropic's Claude Opus models, used through Claude Code, and reviewed by the
authors. The research questions, the matière assignments and the paper are the authors' own.
