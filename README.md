# Persian News Similarity Detector

**A Persian-language news collection, similarity analysis, and event comparison system for Telegram and Bale Messenger.**

Persian News Similarity Detector is a university Data Mining project designed to collect, store, preprocess, and compare Persian news articles from Telegram and Bale Messenger.

The project explores multiple approaches to news similarity detection, ranging from traditional count-based Bag of Words and TF-IDF models to multilingual sentence embeddings and hybrid event-aware matching.

Beyond measuring textual similarity, the system extracts and compares explicit event evidence, including dates, numbers, locations, named entities, and negation patterns, helping distinguish lexical similarity from potential factual contradictions.

It also provides a Persian RTL web interface for browsing collected news, comparing articles, and inspecting analysis results.

## Key Features

- **Multi-platform collection:** Bounded news collection from Telegram and Bale Messenger using their respective APIs.
- **Persistent storage:** SQLite database with SQLAlchemy, source management, duplicate protection, and collection checkpoints.
- **Persian text preprocessing:** Configurable normalization and tokenization pipelines.
- **Multiple similarity approaches:**
  - Count-based Bag of Words + Cosine Similarity
  - Word-level TF-IDF
  - Character-level TF-IDF
  - Multilingual MiniLM sentence embeddings
  - Hybrid event-aware matching
- **Event evidence analysis:** Extraction and comparison of explicit numbers, dates, times, locations, named entities, and negation evidence.
- **Experimental evaluation:** Synthetic datasets, grouped development splits, held-out evaluation, model comparisons, and reproducible reports.
- **Persian web interface:** Responsive RTL Streamlit workspace for news browsing and comparison.
- **Command-line interface:** Independent commands for collection, preprocessing, evaluation, comparison, and database inspection.
- **Offline-first analysis:** Existing models and artifacts can be used locally without requiring external inference APIs.

## System Architecture

The application is organized into independent layers:

| Layer | Responsibility |
|---|---|
| Collectors | Telegram and Bale news collection |
| Services | Collection orchestration and persistence |
| Database | SQLite storage and repository operations |
| Preprocessing | Persian normalization and tokenization |
| Classical models | Bag of Words and TF-IDF |
| Semantic models | Multilingual sentence embeddings |
| Event analysis | Structured evidence extraction and comparison |
| Hybrid matching | Combining lexical, semantic, and event evidence |
| Evaluation | Dataset validation, model evaluation, and reporting |
| User interface | Persian RTL Streamlit application |
| CLI | Command-line access to application functionality |

The architecture separates platform-specific collection logic from storage and analysis, allowing similarity methods to operate independently of messaging platforms.

## Similarity Methods

### 1. Bag of Words + Cosine Similarity

A true count-based Bag of Words implementation using scikit-learn's `CountVectorizer` and explicit cosine similarity calculation.

Each document is represented by raw unigram frequencies using a shared vocabulary.

This implementation serves as the professor's classical baseline and is intentionally independent of TF-IDF.

### 2. TF-IDF

Two classical lexical similarity models are implemented:

- Word-level TF-IDF
- Character-level TF-IDF

Both models use cosine similarity and support independently fitted, locally persisted model artifacts.

Configuration selection and threshold estimation use grouped development data rather than the held-out test data.

### 3. Semantic Similarity

The semantic baseline uses:

`sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`

The model generates multilingual sentence embeddings and compares their cosine similarity.

It supports batch inference, candidate ranking, bounded embedding caching, and local model reuse.

### 4. Event Evidence Comparison

Textual similarity alone cannot reliably distinguish reports about the same event from reports that contain similar language but conflicting facts.

The event analysis component extracts explicit evidence such as:

- Numbers and quantities
- Dates and times
- Location mentions
- Labeled names
- Negation evidence

It identifies matching features, discrepancies, and missing information without claiming to establish factual truth.

### 5. Hybrid Event Matching

The hybrid engine combines lexical similarity, semantic similarity, and structured event evidence.

Its decisions are:

- `likely_same_event`
- `uncertain`
- `likely_different_event`

The system supports pairwise comparison, batch inference, and candidate ranking.

Importantly, similarity scores are not calibrated probabilities, and the engine can abstain when available evidence is insufficient.

**Current research limitation:** The hybrid engine has not yet demonstrated reliable real-world event discrimination. Its synthetic diagnostic evaluation showed substantial abstention, and independent evaluation on real, human-annotated news remains necessary.

## Persian Web Interface

The application includes a Persian-language, right-to-left Streamlit interface called **هم‌خبر**.

It provides two main views:

**News Comparison (مقایسه اخبار)**

- Select one stored Telegram article and one Bale article.
- Search and preview original article text.
- Compare selected articles using the existing hybrid engine.
- Inspect the event decision and raw similarity score.
- Review shared and conflicting evidence.
- Export structured analysis results as JSON.

**News Archive & Sources (آرشیو و منابع)**

- Browse stored news articles.
- Filter by messenger, source, and text.
- Inspect complete article contents and metadata.
- Review recorded collection history.

The interface uses locally bundled Vazirmatn fonts and supports responsive layouts without external font requests.

## Technology Stack

| Component | Technologies |
|---|---|
| Language | Python 3.11+ |
| Database | SQLite |
| ORM | SQLAlchemy |
| Data processing | NumPy, scikit-learn |
| Classical NLP | CountVectorizer, TF-IDF |
| Semantic NLP | Sentence Transformers, PyTorch |
| Persian NLP | Custom preprocessing, optional Hazm |
| Telegram integration | Telethon, Telegram Bot API |
| Bale integration | Bale Bot API |
| Web interface | Streamlit |
| Testing | pytest, pytest-asyncio |
| Code quality | Ruff |
| Model persistence | Validated JSON artifacts |

## Installation

### Requirements

- Python 3.11 or newer
- pip
- Windows, Linux, or macOS
- Internet access for initial dependency installation and optional model downloads

### Windows PowerShell

Clone the repository and navigate to its directory:

```powershell
git clone <REPOSITORY_URL>
cd PersianNewsSimilarity
```

Create a virtual environment:

```powershell
py -3.12 -m venv .venv
```

Install the development dependencies:

```powershell
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

Create the local environment configuration:

```powershell
Copy-Item .env.example .env
```

The virtual environment executable can be used directly without activating the environment.

### Optional Dependencies

Install Persian NLP support:

```powershell
.\.venv\Scripts\python.exe -m pip install -e ".[dev,persian]"
```

Install semantic model dependencies:

```powershell
.\.venv\Scripts\python.exe -m pip install -e ".[dev,persian,semantic]"
```

Install the Streamlit interface:

```powershell
.\.venv\Scripts\python.exe -m pip install -e ".[dev,ui]"
```

## Configuration

Configuration is managed through environment variables and a local `.env` file.

| Variable | Description |
|---|---|
| `TELEGRAM_API_ID` | Telegram API application ID |
| `TELEGRAM_API_HASH` | Telegram API application hash |
| `TELEGRAM_SESSION_NAME` | Telethon session name |
| `DATABASE_URL` | SQLite database connection URL |
| `LOG_LEVEL` | Application logging level |

The process environment takes precedence over `.env`.

Never commit `.env`, Telegram session files, bot tokens, or other credentials.

## Usage

### Initialize the Database

```powershell
.\.venv\Scripts\python.exe -m news_similarity.cli init-db
```

### Inspect Stored News

```powershell
.\.venv\Scripts\python.exe -m news_similarity.cli list-news --limit 10
```

Display database statistics:

```powershell
.\.venv\Scripts\python.exe -m news_similarity.cli stats
```

### Persian Text Preprocessing

```powershell
.\.venv\Scripts\python.exe -m news_similarity.cli preprocess --text "خبر آزمایشی فارسی"
```

### Bag of Words Comparison

```powershell
.\.venv\Scripts\python.exe -m news_similarity.cli compare --text-a "خبر اول" --text-b "خبر دوم"
```

### TF-IDF Evaluation

```powershell
.\.venv\Scripts\python.exe -m news_similarity.cli evaluate-tfidf --model both
```

### Semantic Evaluation

```powershell
.\.venv\Scripts\python.exe -m news_similarity.cli evaluate-semantic --freeze-only
```

### Event Evidence Comparison

```powershell
.\.venv\Scripts\python.exe -m news_similarity.cli compare-features --text-a "در تهران ۱۲ نفر ثبت نام کردند." --text-b "در تهران ۱۴ نفر ثبت نام کردند."
```

### Hybrid Evaluation

```powershell
.\.venv\Scripts\python.exe -m news_similarity.cli evaluate-hybrid --freeze-only
```

### Launch the Web Interface

```powershell
.\.venv\Scripts\python.exe -m streamlit run src/news_similarity/ui/app.py
```

Open:

`http://127.0.0.1:8501`

Note: Model inference requires the appropriate previously generated artifacts and locally available model cache. The interface does not automatically train models or download missing resources.

## News Collection

The project supports bounded collection from Telegram and Bale Messenger.

Telegram account-based collection uses Telethon and requires application credentials obtained through [Telegram API Development Tools](https://my.telegram.org).

Example:

```powershell
.\.venv\Scripts\python.exe -m news_similarity.cli collect-telegram --channel CHANNEL_USERNAME --limit 30
```

Bot-based collection is also supported:

```powershell
.\.venv\Scripts\python.exe -m news_similarity.cli collect-telegram-bot --limit 30 --exclusive-test-bot

.\.venv\Scripts\python.exe -m news_similarity.cli collect-bale --limit 30 --exclusive-test-bot
```

Collection is explicitly triggered and bounded. Bot-based collection uses durable checkpoints to support safe recovery.

Only use accounts, bots, and channels that you are authorized to access.

## Evaluation and Reproducibility

The project includes multiple synthetic datasets and evaluation reports.

The evaluation workflow distinguishes development data from held-out data, uses grouped splits to reduce event leakage, and records model configurations and selected thresholds.

Available reports include:

- `docs/DATASET.md`
- `docs/PREPROCESSING.md`
- `docs/PHASE_1_2_REPORT.md`
- `docs/PHASE_1_3A_REPORT.md`
- `docs/PHASE_1_3B_REPORT.md`
- `docs/PHASE_1_4A_REPORT.md`
- `docs/PHASE_1_4B_REPORT.md`
- `docs/PHASE_1_6A_FEASIBILITY.md`
- `docs/PHASE_1_6B_REPORT.md`

**Dataset limitations:** The included evaluation datasets are synthetic. Their labels are not independently human-annotated, and their results should not be interpreted as evidence of production-level accuracy on real-world Persian news.

A new independently annotated real-news benchmark and an untouched evaluation split are necessary for meaningful claims about generalization.

## Testing

Run the complete test suite:

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

Check code quality:

```powershell
.\.venv\Scripts\python.exe -m ruff check .
.\.venv\Scripts\python.exe -m ruff format --check .
.\.venv\Scripts\python.exe -m pip check
```

The tests cover database operations, collection behavior, Persian preprocessing, model persistence, evaluation logic, similarity calculations, event evidence extraction, and CLI functionality.

Tests use temporary databases and mocked messaging interactions. They do not require real Telegram or Bale credentials.

## Project Structure

```text
PersianNewsSimilarity/
├── pyproject.toml
├── README.md
├── .env.example
├── src/
│   └── news_similarity/
│       ├── collectors/
│       ├── database/
│       ├── services/
│       ├── integrations/
│       ├── ui/
│       ├── data/
│       ├── config.py
│       ├── records.py
│       ├── cli.py
│       ├── preprocessing.py
│       ├── bow.py
│       ├── tfidf.py
│       ├── semantic.py
│       ├── event_features.py
│       ├── event_comparison.py
│       ├── hybrid.py
│       └── evaluation.py
├── tests/
├── scripts/
├── docs/
└── data/
```

## Current Limitations and Future Work

The project provides an experimental foundation for cross-platform Persian news comparison. Several areas remain open for further research and development:

- Building a representative, independently annotated Persian news dataset.
- Evaluating event matching on completely unseen real-world events.
- Improving Persian named-entity recognition and event coreference.
- Expanding date, location, and negation understanding.
- Improving hybrid decision coverage without sacrificing reliability.
- Supporting continuous ingestion and controlled background collection.
- Synchronizing edited messages and handling additional media types.
- Improving cross-platform collection reliability and production deployment.

## Academic Context

This project was developed as part of a university Data Mining course.

Its primary objective is to investigate how classical text representations, multilingual semantic embeddings, and structured event evidence can be combined to compare Persian news reports across different messaging platforms.

The project emphasizes reproducible experimentation, transparent evaluation, modular software architecture, and interpretable analysis rather than treating similarity scores as definitive evidence of event identity.

---

**Persian News Similarity Detector**  
*Exploring lexical, semantic, and event-aware similarity in Persian news.*
