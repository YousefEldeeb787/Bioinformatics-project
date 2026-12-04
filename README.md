# Virulence Factor Discovery in Bacterial Genomes

This repository contains research notebooks and documentation for a computational
pipeline that prioritizes candidate bacterial virulence factors. The research workflow
combines protein-language-model representations with sequence-homology and protein-domain
evidence. The project authors are Yousef Eldeeb and Yehya Mohamed. A separate web
application prototype is retained in `web-app/`.

## Research workflow

The current research workflow uses Prodigal gene calls, an ESM-2-based protein
representation, and a learned model to combine sequence and annotation evidence. Its
reported results, methods, and limitations are described in the
[research paper draft](research_paper.md). The draft reports experiments on one target
genome and identifies important limitations, including housekeeping-protein matches and
the need for validation on independently annotated genomes. The reported performance
should therefore be interpreted in the context of those limitations, not as clinical or
diagnostic validation.

### Recommended notebook

Use [`final_leakage_aware_virulence_pipeline.ipynb`](final_leakage_aware_virulence_pipeline.ipynb)
as the primary notebook for a clean, updated analysis. It incorporates the identified
pipeline corrections, including coordinate-aware Prodigal gene calls, consistent domain
features, homology-aware data splits, BLAST leakage checks, and multi-seed evaluation.
Set the notebook's smoke-test option to `True` and run it first; then disable smoke mode
for the full run. This notebook requires the external input files listed in its
introduction and a hosted environment with the required compute and tools.

The notebook addresses known analysis and implementation issues; it does not resolve
open scientific limitations such as validation on independently annotated genomes.
Reconcile the manuscript's reported results with the outputs from a full run before
publication.

### Notebooks

| Notebook | Purpose |
|---|---|
| [`esm2_virulence_model_training.ipynb`](esm2_virulence_model_training.ipynb) | Train the ESM-2-based model and run the research workflow. |
| [`esm2_virulence_model_results_and_diagnostics.ipynb`](esm2_virulence_model_results_and_diagnostics.ipynb) | Load trained artifacts and analyze predictions and model behavior. |
| [`final_leakage_aware_virulence_pipeline.ipynb`](final_leakage_aware_virulence_pipeline.ipynb) | Recommended current end-to-end rerun with leakage-aware validation and documented corrections. |
| [`prodigal_genome_validation_and_housekeeping_analysis.ipynb`](prodigal_genome_validation_and_housekeeping_analysis.ipynb) | Validate Prodigal gene calls and examine housekeeping-family matches. |
| [`legacy_orf_virulence_analysis.ipynb`](legacy_orf_virulence_analysis.ipynb) | Earlier ORF-based analysis, retained for historical comparison. |

These notebooks were developed for a hosted notebook environment and may rely on
research data and model artifacts stored outside this repository. See the
[data and artifact guide](data_and_artifact_guide.md) and
[data-source links](Data_links.txt) before running them. Notebook execution may require
additional tools and packages beyond those in the root
[`requirements.txt`](requirements.txt).

## Repository contents

| Path | Description |
|---|---|
| [`research_paper.md`](research_paper.md) | Detailed manuscript draft describing methods, reported results, and limitations. |
| [`project_overview.md`](project_overview.md) | Concise overview of the research objective and pipeline. |
| [`data_and_artifact_guide.md`](data_and_artifact_guide.md) | Guide to the project data and externally stored artifacts. |
| [`Data_links.txt`](Data_links.txt) | External project-data and database links. |
| [`virulence_factor_pipeline_poster.pdf`](virulence_factor_pipeline_poster.pdf) | Project poster. |
| [`web-app/`](web-app/) | Separate web application prototype and its setup documentation. |

Large datasets, trained weights, and intermediate analysis artifacts are not all
included in this repository. Consult the data guide for their availability and
provenance. Confirm the applicable database and dataset terms before redistribution or
publication.

## Web application prototype

The `web-app/` directory contains a separate interactive prototype with its own
implementation and setup instructions in [`web-app/README.md`](web-app/README.md).
Its features and scoring approach are not interchangeable with the research workflow
described in the manuscript.

## Setup

For the small set of root-level Python dependencies:

```bash
python -m pip install -r requirements.txt
```

For notebook-specific dependencies and external tools, use the relevant notebook setup
cells and consult the data guide. To run the web application, follow
[`web-app/START_HERE.md`](web-app/START_HERE.md).

## Publication and reproducibility

This repository contains a research-paper draft, not a published article. Before
publication, verify all reported metrics against the final analysis, document the
versions and provenance of external datasets and model artifacts, and provide the
validation needed to support claims about generalization. No DOI or formal citation is
available in this repository.

## Authors

- Yousef Eldeeb · [@YousefEldeeb787](https://github.com/YousefEldeeb787)
- Yehya Mohamed . [@Yehya Mohmed](https://github.com/YM1prg)
