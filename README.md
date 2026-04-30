# CVE Intelligence Dashboard

An NLP-powered Flask application for exploring, summarizing, and semantically searching Common Vulnerabilities and Exposures (CVEs).

## Overview

This project combines a CVE data pipeline with a web interface for cybersecurity analysis. It ingests vulnerability records from NVD-style sources, preprocesses and stores them in MongoDB, generates embeddings for semantic retrieval, and exposes the results through a Flask dashboard.

The application is designed for students, researchers, and security practitioners who want a lightweight interface for:

- browsing CVE records and basic metrics
- retrieving detailed information for a specific CVE ID
- generating LLM-based narrative summaries from stored CVE metadata
- finding semantically similar CVEs from natural-language queries

## Features

- Interactive dashboard with key CVE KPIs such as average CVSS score, total records, and critical vulnerability count
- Searchable and paginated CVE table backed by MongoDB
- CVE detail page with metadata, references, impact fields, and an LLM-generated explanation
- Natural-language similarity search using transformer embeddings and Pinecone vector retrieval
- Notebook-based preprocessing workflow for extraction, cleaning, and embedding generation
- Utility scripts to push cleaned records into MongoDB and vectors into Pinecone
- Custom 404 and 500 pages for a more complete web application flow

## Tech Stack

### Backend

- Python
- Flask
- Flask-CORS
- Pandas
- python-dotenv
- PyMongo

### Frontend

- HTML with Jinja templates
- Tailwind CSS via CDN
- Vanilla JavaScript

### Databases

- MongoDB Atlas for structured CVE storage
- Pinecone for vector similarity search

### AI/ML

- Groq via `langchain-groq`
- `llama-3.1-8b-instant` for CVE summarization
- Hugging Face Transformers
- `sentence-transformers/all-MiniLM-L6-v2` for semantic embeddings
- PyTorch for embedding loading and inference
- `markdown2` for rendering LLM output in HTML

### Tools

- Jupyter Notebooks for extraction, preprocessing, and vector database preparation
- JSON datasets for intermediate and final data artifacts

## Architecture

The project follows a data-to-application workflow:

1. Raw CVE data is collected in notebooks, including NVD API-based extraction logic in `DataExtraction.ipynb`.
2. The preprocessing notebooks normalize records, extract English descriptions, CVSS fields, impact values, references, and publication dates, then write cleaned output to `final_data.json`.
3. `mongo_push.py` loads `final_data.json` into the MongoDB `nlp.cve_collection` collection.
4. A separate similarity-search dataset is prepared in `data_for_vectordb.json`, containing compact `{id, description}` records for embedding/vector workflows.
5. Embeddings are generated in notebooks and stored in `embeddings.pt`.
6. `emeddings_push.py` uploads those vectors to the Pinecone index `cveindex` under namespace `ns1`.
7. `main.py` serves the Flask application:
   - `/dashboard` reads MongoDB data, computes KPI values, and renders paginated CVE records
   - `/cve` loads a CVE by ID and asks Groq to generate a detailed summary
   - `/api/search` embeds a user query, searches Pinecone, and returns the top similar CVEs
8. HTML templates in `templates/` provide the landing page, dashboard, CVE detail page, similarity search UI, and error pages.

## Project Structure

```text
cve_data_analysis-main/
├── main.py                           # Primary Flask application
├── app.py                            # Earlier lightweight API prototype for CVE summarization
├── similarity.py                     # Query embedding + Pinecone similarity search
├── mongo_push.py                     # Push cleaned CVE data into MongoDB
├── vector_push.py                    # Push vector-search metadata into MongoDB
├── emeddings_push.py                 # Upload embeddings to Pinecone
├── try.py                            # MongoDB connection/debug utility
├── templates/
│   ├── index.html                    # Landing page
│   ├── dashboard.html                # KPI dashboard + paginated CVE table
│   ├── cve.html                      # CVE lookup and LLM summary view
│   ├── search.html                   # Natural-language similarity search UI
│   ├── 404.html                      # Not found page
│   └── 500.html                      # Server error page
├── DataExtraction.ipynb              # CVE extraction workflow
├── data_preprocessing.ipynb          # Cleaning and field normalization
├── data_for_similaritysearch.ipynb   # Similarity-search dataset preparation
├── Embeddings_of_Descriptions.ipynb  # Embedding generation
├── Creation_Of_Vector_DB.ipynb       # Pinecone/vector database workflow
├── initial_data.json                 # Raw or semi-raw CVE data
├── final_data.json                   # Cleaned dataset for MongoDB
├── data_for_vectordb.json            # Compact records for vector workflows
├── embeddings.pt                     # Serialized embedding tensor
└── .env                              # Local environment variables
```

## Setup Instructions

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd cve_data_analysis-main
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
```

On Windows:

```bash
venv\Scripts\activate
```

On macOS/Linux:

```bash
source venv/bin/activate
```

### 3. Install dependencies

This repository does not currently include a `requirements.txt`, so install the libraries used by the codebase manually:

```bash
pip install flask flask-cors pymongo python-dotenv pandas langchain-groq markdown2 transformers torch pinecone
```

If you plan to work with the notebooks as well, install Jupyter:

```bash
pip install notebook
```

### 4. Configure environment variables

Create a `.env` file in the project root with:

```env
MONGODB_URI=your_mongodb_connection_string
PINECONE_API_KEY=your_pinecone_api_key
GROQ_API_KEY=your_groq_api_key
```

### 5. Prepare MongoDB data

Load the cleaned CVE records:

```bash
python mongo_push.py
```

If you also want the vector-search metadata stored in MongoDB:

```bash
python vector_push.py
```

### 6. Prepare Pinecone vectors

Before uploading vectors, make sure:

- `embeddings.pt` exists
- `data_for_vectordb.json` matches the embedding order
- a Pinecone index named `cveindex` already exists

Then run:

```bash
python emeddings_push.py
```

### 7. Run the Flask app

```bash
python main.py
```

The application starts on:

```text
http://127.0.0.1:5000
```

## Usage

### View the dashboard

Open `/dashboard` to inspect:

- KPI cards derived from MongoDB-backed CVE data
- a searchable, paginated table of CVE records

You can also search records by CVE ID using the dashboard search bar.

### Look up a CVE

Open `/cve`, submit a CVE ID such as `CVE-2021-44228`, and the app will:

- fetch the matching record from MongoDB
- normalize its references
- render the raw metadata
- generate an LLM summary using Groq

### Run similarity search

Open `/similar-search` and enter a natural-language vulnerability description. The backend will:

- encode the query with `all-MiniLM-L6-v2`
- search Pinecone for nearest vectors
- fetch matching CVE metadata from MongoDB
- return the top results with similarity scores

## Example Screens / Output

Suggested screenshots for the repository:

- Home page
- Dashboard KPI section and CVE table
- CVE detail page with LLM response
- Similarity search results page

## Challenges & Learnings

- Converting heterogeneous CVE records into a consistent schema suitable for dashboarding and retrieval
- Handling missing or inconsistent CVSS and impact fields during preprocessing and KPI calculation
- Keeping MongoDB documents and Pinecone vectors aligned by CVE ID and embedding order
- Integrating LLM summarization into a web flow while preserving references and structured vulnerability context
- Building a semantic search pipeline with transformer embeddings, vector indexing, and metadata lookup

## Future Improvements

- Add a pinned `requirements.txt` or `pyproject.toml` for reproducible setup
- Move from notebook-heavy experimentation to a scripted, repeatable ETL pipeline
- Improve similarity score presentation and UI formatting on the search page
- Add richer dashboard visualizations and filtering beyond CVE ID search
- Cache or persist KPI calculations more consistently in MongoDB
- Add automated tests for Flask routes, Mongo integration, and vector search behavior
- Support scheduled or real-time CVE refresh from upstream data sources

## License

MIT License

If you intend to publish this repository, replace this placeholder with the full MIT license text in a dedicated `LICENSE` file.
