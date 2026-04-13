<p align="center">
  <h1 align="center">Systematic Review Deduplication Agent</h1>
  <p align="center">
    Automated cross-database bibliographic deduplication.<br>
    Drop your exports in, get unique records out. No API key needed.
  </p>
</p>

<p align="center">
  <a href="https://org-karur-datacenter.github.io/SR_Deduplication/"><img src="https://img.shields.io/badge/🌐%20Try%20It%20Online-Live%20App-4f46e5?style=for-the-badge" alt="Try it online"></a>
  <img src="https://img.shields.io/badge/Python-3.7%2B-blue?style=for-the-badge&logo=python" alt="Python 3.7+">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
  <img src="https://img.shields.io/badge/No%20API%20Key-Offline-orange?style=for-the-badge" alt="No API Key">
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> •
  <a href="#how-it-works">How It Works</a> •
  <a href="#output">Output</a> •
  <a href="#advanced">Advanced</a> •
  <a href="#contributing">Contributing</a>
</p>

---

## 🌐 Browser Interface — No Install Needed

> **Want to try it right now?** Use the interactive web app — no Python, no terminal, no setup.
>
> 👉 **[Launch the Deduplication App](https://org-karur-datacenter.github.io/SR_Deduplication/)**
>
> Upload your bibliographic files directly in the browser and get deduplicated results instantly.
> Works with `.txt`, `.nbib`, `.ris`, `.bib`, `.csv`, `.ciw`, `.enw` — all processed 100% locally in your browser.

---

> Part of the **Agentic AI-Powered Systematic Review Pipeline**
>
> **Deduplication Agent** →
> [Screening Agent](https://github.com/ORG-Karur-DataCenter/Systematic_review_screening_agent) →
> [Extraction Agent](https://github.com/ORG-Karur-DataCenter/Systematic_review_extraction_agent) →
> [Validation Agent](https://github.com/ORG-Karur-DataCenter/Sys_review_extraction_validation_agent)

---

## Quickstart

### 1. Install

```bash
git clone https://github.com/ORG-Karur-DataCenter/Systematic_review_DeDuplication_agent.git
cd Systematic_review_DeDuplication_agent
pip install -r requirements.txt
```

### 2. Add Your Database Exports

Drop all your exported search result files into this directory:

```
dedup_agent/
├── pubmed_results.nbib
├── embase_results.ris
├── scopus_results.bib
└── wos_results.txt
```

### 3. Run

```bash
python deduplicate_files.py
```

That's it. Duplicates are removed within and across all files. Unique records are saved.

---

## How It Works

```
                    ┌──────────────────────────┐
                    │   deduplicate_files.py    │
                    └────────┬─────────────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐  ┌───────────┐  ┌──────────┐
        │ Step 1   │  │  Step 2   │  │ Step 3   │
        │ Auto-    │  │ 4-tier    │  │ Export   │
        │ detect   │  │ matching  │  │ unique   │
        │ all files│  │ algorithm │  │ records  │
        └──────────┘  └───────────┘  └──────────┘
```

### 4-Tier Matching Algorithm

Each pair of records is compared through a hierarchical cascade:

| Priority | Strategy | Description | Threshold |
|----------|----------|-------------|-----------|
| 1 | **DOI Match** | Normalized DOI comparison | Exact |
| 2 | **PMID Match** | PubMed identifier | Exact |
| 3 | **Exact Title** | Case/character normalized title | Exact |
| 4 | **Fuzzy Title** | Similarity ratio with year check | ≥95%, or ≥85% + year match |

A match at **any tier** marks the record as a duplicate. The first occurrence is kept; subsequent duplicates are removed.

---

## Supported Formats

| Format | Extension | Source |
|--------|-----------|--------|
| PubMed | `.txt`, `.nbib` | PubMed, MEDLINE |
| RIS | `.ris` | Embase, Scopus, CINAHL |
| BibTeX | `.bib` | Scopus, Google Scholar |
| CSV | `.csv` | Any database |
| Web of Science | `.ciw` | Web of Science |
| EndNote | `.enw` | EndNote exports |

All formats are auto-detected — no configuration needed.

---

## Output

```bash
# Input
pubmed_results.nbib          (450 records)
embase_results.ris           (380 records)
scopus_results.bib           (290 records)

# Output
pubmed_results_deduplicated.nbib     (450 → 420 unique)
embase_results_deduplicated.ris      (380 → 310 unique)
scopus_results_deduplicated.bib      (290 → 240 unique)
merged_deduplicated.xlsx             (1120 → 685 unique across all)
```

Console summary shows per-database counts, total duplicates removed, and final unique count.

---

## Advanced

### Verify Results

```bash
python count_records.py    # Count records in original input files
python verify_clean.py     # Count records in deduplicated output
```

### Processing Order

Files are processed in **alphabetical order** for deterministic, reproducible results. The first occurrence of a duplicate is always kept.

### Abstract Preservation

Full abstract text is preserved in deduplicated output — no data is lost during deduplication.

---

## Project Structure

```
dedup_agent/
├── deduplicate_files.py       # Main deduplication engine
├── count_records.py           # Record counter (input files)
├── verify_clean.py            # Record counter (output files)
├── requirements.txt           # pandas, openpyxl, fuzzywuzzy
├── LICENSE                    # MIT License
└── README.md                  # This file
```

---

## Requirements

- Python 3.7+
- `pandas`, `openpyxl`, `fuzzywuzzy`, `python-Levenshtein`
- No API key, no internet connection, no LLM — runs fully offline

---

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

<p align="center">
  <sub>Built for systematic reviewers. Zero duplicates, zero API costs.</sub>
</p>
