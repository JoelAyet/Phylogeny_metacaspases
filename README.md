# Metacaspase analysis - corrected release

The current analysis uses one accession-indexed curation table and a reproducible local workflow. Start with **[the correction record](remediation_20260916/CHANGELOG.md)**, **[corrected methods](Materials%20%26%20Methods/Materials_and_Methods.md)** and **[figure captions](Final%20Figures/CAPTIONS.md)**.

## Current outputs

- `Data/curated/classification_master.tsv`: sequence hashes, taxonomy, catalytic evidence, explicit unresolved/tandem categories and HMM coordinates. Non-plant catalytic sites remain unresolved; their old labels are retained as legacy fields.
- `Analysis/reproducible/results/`: corrected datasets, memberships, 24 paired tests, model validation, structural selection, all AF3 samples, construct identities, and provenance.
- `Final Figures/`: corrected figures and presentation. Numbering retains links to the previous figure set; missing numbers are intentionally withdrawn, not missing build outputs.
- `Materials & Methods/`: synchronized Markdown and PDF methods.

## Rebuild the local analysis

Use Python 3.13 with packages pinned in `Analysis/reproducible/requirements.txt`:

```sh
python -m pip install -r Analysis/reproducible/requirements.txt
python Analysis/reproducible/run.py
```

This verifies frozen inputs, reconstructs sequence/structure tables, synchronizes catalytic tracks, exports the curated unrooted plant display tree, runs regression tests and regenerates all corrected scientific figures. It does not download data, submit HPC jobs or rerun tree inference. Input drift fails explicitly; review and re-curate changed inputs rather than automatically refreshing their hashes.

Generate the methods with a Python environment containing pandas and ReportLab (document versions are in `requirements-documents.txt`):

```sh
python Analysis/reproducible/documents.py
```

Presentation source and the validated export receipt are in `remediation_20260916/deck_build/`. The presentation builder uses the bundled Artifact Tool runtime; it reads the same result tables. This is a separate artifact dependency, not needed for the scientific rebuild.

## Data and evidence boundaries

Raw FASTA and original workbooks remain unchanged. The original screen and loop measurement tables are frozen legacy inputs; use the reconciled outputs for analysis. Before-HMM, HMM-segment and after-HMM coordinates are distinct from historical screen regions. Conserved/substituted describe sequence evidence, not measured catalytic activity. Species pairing does not eliminate phylogenetic dependence.

Non-plant site curation, validated loop homology, rooting/model sensitivity, genomic-locus reconciliation and experimental mechanisms remain open. The corrections remove or limit unsupported claims; they do not supply those missing experiments.

## Historical material

`audit_20260915/` and `blind_audit_20260910/` are historical evidence, not active release generators. Do not run their old publication-writing scripts against the corrected release. The pre-change backup is `remediation_20260916/before_changes.zip`; superseded figures, slides and methods are in `remediation_20260916/superseded_publication/`. Old analysis figure directories also contain historical exports; only `Final Figures/` is the current figure set.

The existing Git working tree had substantial local changes before this correction. Nothing has been committed, staged, pushed or deployed.
