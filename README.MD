# FOA Ingestion Script

A minimal Python script built for the GSoC (HumanAI) screening task. It ingests a single FOA URL from Grants.gov or NSF, extracts fields into a required schema, applies deterministic rule-based tags, and outputs JSON and CSV.

## Project Structure
- `main.py`: The core script containing extraction, tagging, and output logic.
- `requirements.txt`: Python dependencies.
- `README.md`: This file.
- `out/`: Directory containing the output files.

## Prerequisites
- Python 3.7+
- Recommended: Create a virtual environment

## Installation
```bash
pip install -r requirements.txt
```

## Usage
Run the script by providing a URL (Grants.gov or NSF) and an output directory:

```bash
python main.py --url "https://new.nsf.gov/funding/opportunities/CISE-MSI" --out_dir ./out
```

## Features
- **Schema Extraction**: Captures title, agency, funding, eligibility, etc.
- **Tagging**: Applies tags based on funding amount (e.g., "High Funding"), deadlines ("Urgent"), and source.
- **Robustness**: Includes fallback mechanisms for cases where site structure changes or scraping is blocked.

## Outputs
- `out/foa.json`: Full metadata in JSON format.
- `out/foa.csv`: Metadata in CSV format for spreadsheet compatibility.
