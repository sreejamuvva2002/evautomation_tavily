# Tavily Crawler (PDF + HTML downloader)

This script runs a Tavily web search, exports results to an Excel registry (RAG-friendly columns), and can download **PDFs + HTML pages** (and other file types) into a folder.

## Setup (macOS/Linux)
```bash
cd Taviliy
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# edit .env and paste your real key
nano .env
```

## Run: Georgia EV battery manufacturing suppliers (downloads + Excel)
```bash
python tavily_crawler.py "Georgia EV battery manufacturing suppliers" \
  -n 20 \
  --search-depth basic \
  -d downloads_georgia_ev_battery_suppliers \
  --download-mode all \
  -o georgia_ev_battery_manufacturing_suppliers.xlsx
```

## Notes
- `--download-mode all` downloads **HTML + PDFs + anything else** returned.
- Increase `--max-download-mb` if you see large-file skips (default: 50 MB).

## GNEM 3-Stage PDF Pipeline
This repo now includes a score-driven GNEM pipeline in `gnem_pipeline.py`:
1. Stage 1: Tavily retrieval + metadata relevance scoring vs GNEM golden summary.
2. Stage 2: Metadata-threshold filtering + PDF acquisition.
3. Stage 3: First-page extraction + summary scoring + final filtering.

### Regenerate GNEM-focused query set (1000 queries)
```bash
python generate_gnem_queries.py --output queries_1000.txt
```

### Run full pipeline from Tavily
```bash
python gnem_pipeline.py \
  --queries-file queries_1000.txt \
  --max-queries 1000 \
  --max-results 20 \
  --search-depth basic \
  --metadata-target-ratio 0.5 \
  --final-target-ratio 0.5 \
  --metadata-threshold 58 \
  --first-page-threshold 56 \
  --final-threshold 60
```

### Run pipeline on existing metadata + local PDFs (offline validation)
```bash
python gnem_pipeline.py \
  --input-metadata-xlsx runs/gnem_corpus_registry.xlsx \
  --local-pdf-dir corpus_gnem_battery \
  --sample-size 50 \
  --metadata-target-ratio 1.0 \
  --disable-metadata-rule-gate \
  --metadata-threshold 20 \
  --first-page-threshold 35 \
  --final-threshold 40
```

### Strict relevance mode (recommended for production)
```bash
python gnem_pipeline.py \
  --queries-file queries_1000.txt \
  --max-queries 1000 \
  --max-results 20 \
  --search-depth advanced \
  --metadata-target-ratio 0.5 \
  --final-target-ratio 0.5 \
  --metadata-threshold 58 \
  --first-page-threshold 56 \
  --final-threshold 60
```

### LLM-enhanced first-page validation (recommended)
Use a local Ollama model to summarize and score first pages with higher semantic accuracy.
```bash
python gnem_pipeline.py \
  --input-metadata-xlsx runs/gnem_corpus_registry.xlsx \
  --local-pdf-dir corpus_gnem_battery \
  --sample-size 50 \
  --metadata-threshold 20 \
  --disable-metadata-rule-gate \
  --llm-provider ollama \
  --llm-model tinyllama:latest \
  --llm-base-url http://localhost:11434 \
  --llm-timeout 60 \
  --llm-max-text-chars 2500 \
  --llm-first-page-weight 0.75 \
  --first-page-threshold 45 \
  --final-threshold 50
```

If you want OpenAI instead of Ollama, set:
- `--llm-provider openai`
- `--llm-base-url https://api.openai.com`
- `--llm-api-key <YOUR_KEY>`

Notes:
- Ensure the Ollama model exists locally (`ollama list`), or pull it first (for example `ollama pull tinyllama:latest`).
- If responses time out on larger models, increase `--llm-timeout` (for example `--llm-timeout 180`).

The pipeline writes stage outputs into `pipeline_runs/<timestamp>/`:
- `stage1_all_candidates.xlsx`
- `stage1_dedup_best_by_url.xlsx`
- `stage2_selected_by_metadata.xlsx`
- `stage2_acquired_pdfs.xlsx`
- `stage3_first_page_scored.xlsx`
- `stage3_final_selected_pdfs.xlsx`
- `pipeline_report.json`
