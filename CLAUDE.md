# CLAUDE.md

## Project Overview

This is an academic research tool for detecting **chiasmus** (a literary/rhetorical device) in text files. It orchestrates two external NLP tools via bash scripts to form a processing pipeline. Created by the Augmented Criticism Lab, Department of English, University of Calgary (October 2017).

## Repository Structure

```
.
├── chiasmusScript.bash    # Main script — processes a single .txt file
├── chiasmusMultiple.bash  # Batch wrapper — runs chiasmusScript on all .txt files
├── README.txt             # Setup and usage documentation
├── CLAUDE.md              # This file
├── coreNLP/               # (external, not committed) Stanford CoreNLP installation
└── chiasmusDetector/      # (external, not committed) Dubremetz chiasmusDetector
```

## Processing Pipeline

1. **Input:** Plain `.txt` file
2. **CoreNLP annotation:** Tokenize, sentence-split, POS-tag, and lemmatize → produces `.xml` output
3. **Chiasmus detection:** Python script (`MainS.py`) analyzes the annotated XML → produces `.chiasmus.xml`
4. **XSLT transform:** Renders chiasmus results in readable format → produces `.xslt` output

## External Dependencies

These must be downloaded separately and placed as sibling directories:

- **Stanford CoreNLP** — <https://stanfordnlp.github.io/CoreNLP/> → place in `coreNLP/`
- **chiasmusDetector** — <https://github.com/mardub1635/chiasmusDetector/> → place in `chiasmusDetector/`
- **Java** — required to run CoreNLP
- **Python 2.7** — managed via `pyenv` (specifically 2.7.14)
- **xsltproc** — for the XSLT transformation step

## Usage

```bash
# Single file
sh chiasmusScript.bash fileName.txt

# All .txt files in the directory
sh chiasmusMultiple.bash
```

## Key Conventions

- **Language:** Bash scripts; no build system, package manager, or test suite
- **Path configuration:** `chiasmusScript.bash` contains hardcoded paths (lines 17, 23, 29) that must be updated to match the user's local directory structure
- **Naming:** Files use camelCase (`chiasmusScript`, `ullyotProps`); output files use descriptive suffixes (`.chiasmus.xml`, `.xslt`)
- **Python version:** Scripts use `pyenv` to switch to Python 2.7.14 before running the detector
- **No tests or CI/CD:** This is a research tool without automated testing or continuous integration

## Notes for AI Assistants

- The hardcoded paths (`/Users/ullyot/Sandbox/`) in `chiasmusScript.bash` are user-specific and need to be parameterized or updated for any new environment.
- The `coreNLP/` and `chiasmusDetector/` directories are not committed to the repo — they are external dependencies.
- Python 2.7 is end-of-life; any modernization effort should consider upgrading to Python 3.
- Variables in the bash scripts are unquoted in several places (e.g., `$inputFileName`, `$originalDirectory`), which will break on filenames containing spaces.
