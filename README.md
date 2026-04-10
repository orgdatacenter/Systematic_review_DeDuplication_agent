# Systematic Review Deduplication Agent

An automated bibliographic deduplication tool that removes duplicate records across multiple academic database exports using a hierarchical, multi-strategy matching algorithm — no API key required.

Part of the **Agentic AI-Powered Systematic Review Pipeline** described in:
> *"Agentic AI for Systematic Reviews: A Four-Agent Pipeline for Deduplication, Screening, Extraction, and Validation"*

**Related Repositories:**
- [Screening Agent](https://github.com/ORG-Karur-DataCenter/Systematic_review_screening_agent)
- [Extraction Agent](https://github.com/ORG-Karur-DataCenter/Systematic_review_extraction_agent)
- [Validation & Healing Agent](https://github.com/ORG-Karur-DataCenter/Sys_review_extraction_validation_agent)

---

## Features

- **Multi-format support**: PubMed (`.txt`/`.nbib`), RIS (`.ris`), BibTeX (`.bib`), CSV, tab-delimited Web of Science exports
- **Hierarchical matching** (4-tier):
  1. **DOI match** — normalized, handles `doi.org/` prefix variants
  2. **PMID match** — exact PubMed identifier
  3. **Exact title match** — case/character normalized
  4. **Fuzzy title similarity** — 95% threshold, or 85% with year match
- **Cross-database deduplication** — intra-file and inter-file duplicate removal
- **Abstract preservation** — full abstract text retained for downstream screening
- **No API key needed** — runs entirely offline

---

## Installation

```bash
git clone https://github.com/ORG-Karur-DataCenter/Systematic_review_DeDuplication_agent.git
cd Systematic_review_DeDuplication_agent
pip install -r requirements.txt
```

**Requirements:** `pandas`, `openpyxl`, `fuzzywuzzy`, `python-Levenshtein`

---

## Usage

### 1. Add Your Database Exports

Place all exported search result files in this directory. Supported extensions: `.txt`, `.bib`, `.ris`, `.csv`, `.nbib`, `.ciw`, `.enw`

```
dedup_agent/
├── pubmed_results.nbib
├── embase_results.ris
├── scopus_results.bib
└── wos_results.txt
```

### 2. Run Deduplication

```bash
python deduplicate_files.py
```

This will:
- Auto-detect all supported files in the folder
- Deduplicate within each file and across all files
- Save output files with `_deduplicated` suffix (e.g., `pubmed_results_deduplicated.ris`)
- Generate a merged master file with all unique records

### 3. Verify Results

```bash
python count_records.py   # Count records in input files
python verify_clean.py    # Count records in deduplicated output
```

---

## Project Structure

```
dedup_agent/
├── deduplicate_files.py       # Main deduplication engine
├── count_records.py           # Record counter for input files
├── verify_clean.py            # Verification for output files
├── requirements.txt           # Python dependencies
├── LICENSE                    # MIT License
└── README.md                  # This file
```

---

## Matching Logic

| Priority | Strategy | Description |
|---|---|---|
| 1 | DOI Match | Extracts and normalizes DOI; handles `doi.org/`, `https://doi.org/` variants |
| 2 | PMID Match | Exact match on PubMed ID |
| 3 | Exact Title | Strip special characters, lowercase, compare |
| 4 | Fuzzy Title | `fuzzywuzzy` ratio ≥ 95%, or ≥ 85% if publication years also match |

Files are processed in **alphabetical order** for reproducible, deterministic results.

---

## Output

- `*_deduplicated.*` — Individual deduplicated files per database
- `merged_deduplicated.*` — Combined unique records across all databases
- Console summary: per-database counts, total duplicates removed, final unique count

---

## License

MIT License — see [LICENSE](LICENSE) for details.
