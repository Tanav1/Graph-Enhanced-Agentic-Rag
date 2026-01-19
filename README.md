# Graph-Enhanced Agentic RAG

This repo contains an experimental **Graph-Enhanced Agentic RAG** workflow: ingest structured/relational data into **Neo4j**, run an agentic retrieval + reasoning loop that can leverage the graph, and analyze results.

## What's in this repo

- **`Agentic_Framework.pdf`** — a high-level write-up / framework description.
- **`Neo4j_SQL_Setup_DB_Ingestion.ipynb`** — sets up the data and ingests it into Neo4j (SQL → graph).
- **`Main_Experiment.ipynb`** — the main end-to-end experiment notebook (agentic GraphRAG run).
- **`Results_Analysis.ipynb`** — evaluates and summarizes experiment outputs.

## Approach (conceptual)

1. **Ingest**: Convert relational tables (or SQL query outputs) into a Neo4j property graph (nodes + relationships).
2. **Retrieve**: For a user question, retrieve context using graph-aware queries (e.g., Cypher) and/or hybrid strategies.
3. **Reason (Agentic loop)**: An LLM "agent" plans steps, decides what to retrieve next, and iterates until it can answer.
4. **Analyze**: Measure answer quality, failure modes, and compare against baselines (if included in your notebooks).

## Requirements

- Python 3.10+ (recommended)
- Jupyter (Notebook / Lab)
- A running Neo4j instance (local Docker or Neo4j Desktop)
- LLM access (OpenAI / other provider depending on your notebook code)

Suggested Python packages (adjust to match your notebooks):

- `neo4j`
- `pandas`
- `numpy`
- `tqdm`
- `python-dotenv`
- (optional) `langchain`, `langgraph`, `openai`, `sentence-transformers`

## Setup

### 1) Clone

```bash
git clone https://github.com/Tanav1/Graph-Enhanced-Agentic-Rag.git
cd Graph-Enhanced-Agentic-Rag
```

### 2) Create environment

```bash
python -m venv .venv
source .venv/bin/activate  # (Windows: .venv\Scripts\activate)
pip install -U pip
pip install jupyter pandas numpy neo4j python-dotenv tqdm
```

If your notebooks use LangChain/LangGraph or embeddings:

```bash
pip install langchain langgraph openai sentence-transformers
```

### 3) Configure secrets

Create a `.env` file (or set env vars in your shell):

```bash
# Neo4j
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your_password

# LLM provider (example)
OPENAI_API_KEY=your_key
```

### 4) Start Neo4j

Use one of these:

- **Neo4j Desktop** (start a local DB)
- **Docker**:

```bash
docker run --rm \
  --name neo4j \
  -p7474:7474 -p7687:7687 \
  -e NEO4J_AUTH=neo4j/your_password \
  neo4j:latest
```

## How to run

Open Jupyter:

```bash
jupyter lab
```

Then run notebooks in this order:

1. **`Neo4j_SQL_Setup_DB_Ingestion.ipynb`**
   - Creates/loads the source data
   - Builds nodes/relationships in Neo4j
   - Verifies graph integrity (counts, sample queries)

2. **`Main_Experiment.ipynb`**
   - Runs the agentic GraphRAG flow
   - Logs outputs (predictions, traces, retrieved subgraphs, etc.)

3. **`Results_Analysis.ipynb`**
   - Computes metrics (accuracy, faithfulness proxies, latency/cost if logged)
   - Breaks down failure cases and retrieval behavior

## Expected outputs

Depending on how you implemented logging, you'll typically produce:

- A run log of agent traces (tool calls, Cypher queries, intermediate thoughts or summaries)
- A table of questions → answers (+ references)
- Aggregated metrics and plots in the analysis notebook

## Notes / troubleshooting

- **Bolt connection issues**: confirm Neo4j is running and `NEO4J_URI` uses `bolt://...:7687`.
- **Auth issues**: make sure the password matches `NEO4J_AUTH` (Docker) or the Desktop DB credentials.
- **Model/provider mismatch**: if you swap providers, update the notebook client code + env var names accordingly.
