# Project Overview

**Authors:** Yousef Eldeeb and Yehya Mohamed

## Research objective

This project investigates computational methods for prioritizing candidate virulence
factors in bacterial genomes. The research pipeline combines protein-sequence
representations from a fine-tuned ESM-2 model with evidence from sequence similarity
searches and conserved protein-domain annotations.

## Analysis workflow

1. **Gene prediction:** Prodigal identifies protein-coding genes and genomic coordinates
   from the input genome.
2. **Sequence representation:** The Stage 1 model generates learned representations and
   scores for predicted proteins.
3. **Evidence collection:** BLAST searches against VFDB and HMMER searches against a
   domain collection provide complementary annotation evidence.
4. **Evidence integration:** A learned meta-model combines the sequence representation
   with domain and homology features to rank candidate genes.
5. **Evaluation and interpretation:** The notebooks examine model performance,
   prediction evidence, and potential sources of false positives, including conserved
   housekeeping proteins.

Methods, reported results, and limitations are documented in the
[research paper draft](research_paper.md). The current results include analysis of one
target genome and do not establish generalization to other genomes or clinical use.

## Repository scope

The root-level notebooks contain research and validation analyses. Some inputs, model
checkpoints, and generated outputs are stored externally rather than committed here;
consult the [data and artifact guide](data_and_artifact_guide.md) for availability and
provenance. The separate [`web-app/`](web-app/) directory is a prototype and does not
implement the research pipeline described above.
