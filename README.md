# Cold Email Generator

1. **What it is:** A Generative AI outreach application built with Python, LangChain, Groq (`llama-3.3-70b-versatile`), ChromaDB, and Streamlit that automates B2B cold email generation from live job posting URLs.
2. **Why and what it achieves:** Eliminates manual job research and generic outreach templates by automatically extracting structured hiring requirements from target career pages and grounding each pitch in semantically matched portfolio case studies.
3. **How it works:** Ingests and normalizes webpage text via `WebBaseLoader` and regex preprocessing, extracts structured job attributes (`role`, `experience`, `skills`, `description`) as JSON through a LangChain-Groq inference chain, queries a persistent ChromaDB vector collection to retrieve relevant portfolio URLs for the extracted skills, and synthesizes a tailored cold email via a second prompt chain.

## Architecture

![System Architecture](images/architecture.png)

### End-to-End Pipeline

1. **Web Ingestion and Cleaning (`app/app.py`, `app/utils.py`):** Accepts a job posting URL in Streamlit, fetches page content using `langchain_community.document_loaders.WebBaseLoader` with a configured `USER_AGENT`, and normalizes raw text via `clean_text()` (stripping HTML tags, embedded URLs, non-alphanumeric characters, and redundant whitespace).
2. **Structured Job Extraction (`app/chains.py`):** Passes cleaned text to `Chain.extract_jobs()`, which invokes `ChatGroq` (`llama-3.3-70b-versatile`, `temperature=0`) through a `PromptTemplate` and parses the response with `JsonOutputParser` into job dictionaries containing `role`, `experience`, `skills`, and `description`.
3. **Semantic Portfolio Retrieval (`app/portfolio.py`):** Loads `my_portfolio.csv` (20 technology-stack entries mapped to portfolio URLs) into a persistent ChromaDB collection (`portfolio`) stored in `vectorstore/`. For each extracted job, `Portfolio.query_links()` queries the vector store with the extracted `skills` list (`n_results=2`) to return the closest matching portfolio links.
4. **Cold Email Synthesis (`app/chains.py`, `app/app.py`):** Passes the structured job object and retrieved portfolio links to `Chain.write_mail()`, generating a personalized outreach email formatted in Markdown inside the Streamlit interface.

## Tech Stack

- **User Interface:** Streamlit
- **LLM Inference:** Groq API via `langchain-groq` (`llama-3.3-70b-versatile`)
- **Orchestration and Parsing:** LangChain (`langchain`, `langchain-community`, `PromptTemplate`, `JsonOutputParser`)
- **Web Scraping and Preprocessing:** `WebBaseLoader`, `beautifulsoup4`, `unstructured`, `selenium`, Python `re`
- **Vector Store:** ChromaDB (`chromadb.PersistentClient`)
- **Data Handling and Configuration:** `pandas`, `python-dotenv`

## Project Structure

```text
Gen-Ai-project-Cold-Email-Generator/
├── app/
│   ├── app.py                   # Streamlit UI and pipeline orchestration
│   ├── chains.py                # Groq LLM chains for job extraction and email generation
│   ├── portfolio.py             # ChromaDB persistence and semantic skill-to-portfolio lookup
│   ├── utils.py                 # Regex-based HTML, URL, and whitespace text cleaner
│   ├── my_portfolio.csv         # Portfolio tech stacks and reference URLs (20 entries)
│   └── vectorstore/             # Persisted ChromaDB SQLite and HNSW index files
├── images/
│   └── architecture.png         # Architecture diagram
├── email_generator.ipynb        # End-to-end prototyping notebook
├── tutorial_chromadb.ipynb      # ChromaDB usage and query experimentation notebook
├── tutorial_groq.py             # Minimal Groq chat inference test script
├── my_portfolio.csv             # Root copy of portfolio dataset
├── requirements.txt             # Python package dependencies
├── sample_env.env               # Environment variable template
└── README.md                    # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.10 or higher
- A valid Groq Cloud API key

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/RaunakSachdeva2004/Gen-Ai-project-Cold-Email-Generator.git
   cd Gen-Ai-project-Cold-Email-Generator
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv

   # Windows
   venv\Scripts\activate

   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   Copy `sample_env.env` to `.env` (in the project root or `app/` depending on your working directory) and set your API key:
   ```env
   GROQ_API_KEY="your_groq_api_key_here"
   ```

## Usage

1. **Customize the portfolio dataset (optional):**
   Edit `app/my_portfolio.csv` (or root `my_portfolio.csv`) with your own `Techstack` and `Links` rows. If modifying an already-indexed dataset, clear the corresponding `vectorstore/` directory so `Portfolio.load_portfolio()` re-indexes the updated entries on startup.

2. **Launch the Streamlit application:**
   Run from the `app/` directory so `Portfolio` resolves `app/my_portfolio.csv` and `app/vectorstore/` consistently:
   ```bash
   cd app
   streamlit run app.py
   ```
   *(Alternatively, running `streamlit run app/app.py` from the repository root reads the root `my_portfolio.csv` and initializes a `vectorstore/` directory at the root.)*

3. **Generate a cold email:**
   - Open the local Streamlit URL printed in the terminal (default `http://localhost:8501`).
   - Enter a target job posting URL (pre-populated with a sample URL in the input field).
   - Click **Submit** to scrape the posting, match relevant portfolio links, and render the generated cold email.

## License

This project is open-source.
