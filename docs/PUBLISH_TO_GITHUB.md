# Reproducing the marketplace checks

Use Python 3.12 and a fresh checkout. Run these commands from the repository root.

```bash
python -m unittest discover -s tests -v
python src/pipeline.py --mode synthetic
python src/validate_results.py --db data/marketplace.sqlite
```

The test suite covers ingestion, edge cases and command-line behaviour. The pipeline builds the SQLite database and writes reports to `reports/synthetic/`. The final command recalculates all nine analyses from the source tables using Python and decimal arithmetic.

The [GitHub Actions workflow](../.github/workflows/ci.yml) runs the synthetic checks on Ubuntu and Windows. The [validation record](VALIDATION.md) reports the separate historical Olist run. The data guide explains [how to obtain the source files](../data/README.md).

Keep original CSVs, local databases, customer-level outputs and credentials out of version control. The [archive record](ARCHIVE.md) identifies the released files and checksums. The [rights statement](../RIGHTS.md) distinguishes the code from the separately licensed data.
