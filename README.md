# Inclusify Audit Agent

An English-language audit tool for academic writing. It identifies passages that may need review, investigates each candidate against an education research corpus or ERIC search, and returns a quote, explanation, supporting evidence, and suggested rewrite.

One bundled example starts with *“The chairman told the freshmen that manpower was short this semester.”* The agent flags gendered terms, points to alternatives such as *chair* and *first-year students*, and includes the references behind the finding. A reviewer can check both the source sentence and the citation. [Recorded inputs and full responses](src/inclusify_agent/data/agent_info_examples.json)

## How well does it find issues?

| Task | Evaluation set | Recorded result |
|---|---|---|
| Judge an already selected sentence | 50 balanced, expert-labeled English sentences | F1 **0.911** for the agent and **0.367** for the fixed pipeline |
| Locate the passages in a whole paper | One expert-annotated, 12-page paper, ignoring label differences and requiring at least 50% character overlap | Precision **0.121**, recall **0.250**, F1 **0.163** |

Locating the passage was the harder task on this paper. The document result comes from a single paper, and an editor still needs to review the findings. [Sentence evaluation](eval/achva.py) · [Document evaluation](eval/doc_gold.py) · [Baseline](eval/baseline.py)

## Try an offline audit

From the repository root, run `docker compose --profile cli up agent` for the CLI demo, or `docker compose up` and open <http://localhost:3000> for the browser interface. Use the bundled text for a first run. The reported evaluation used live providers. [Sample text](data/fixtures/sample.txt) · [Live provider setup](docs/NEEDS_KEYS.md) · [Deployment guide](docs/DEPLOY.md)

LangGraph coordinates document review, evidence investigation, and consolidation. The project includes FastAPI, local retrieval with ChromaDB, and a separate evaluation harness. [Architecture diagram](src/inclusify_agent/static/architecture.png) · [Technical specification](docs/PRD.md)

**Team** · Shahaf Wieder and Barak Sharon, Technion AI Agent Systems.
