# smart-recruitment-ai

smart-recruitment-ai is an experimental toolkit that automates candidate screening and recruitment tasks using modular AI agents. It provides components for CV summarization, job matching, interview question generation, email generation, CV info extraction, GitHub summary, job-post generation, file download and data privacy agents, and an orchestrator to run end-to-end pipelines.

## Key features

- Modular agent-based architecture for recruitment-related tasks
- Vector DB integration for CVs and summaries
- Pipeline orchestration via `TaskManager`
- Reusable functions for running single tasks or a full application pipeline
- Test suite and Docker-compose setup for reproducible runs

## Repository layout (high level)

- `agents/` — AI agents and `TaskManager` orchestration (e.g., `central_managing_ai.py`, `task_manager.py`, `langchain_*_agent.py`)
- `config/` — LangChain / other configuration
- `database/` — vector DB helper (e.g., `langchain_vector_db.py`)
- `utils/` — helpers (PDF, chroma, scraping, tts, etc.)
- `templates/` — HTML templates for any web UI
- `tests/` or test files at repo root — unit/integration tests (e.g., `test_groq.py`, `test_job_post_generation.py`)
- `requirements.txt` — Python dependencies
- `Dockerfile`, `docker-compose.yml`, `docker-compose.prod.yml`

## Quick start (development)

1. Clone the repo

2. Create and activate a virtual environment, then install dependencies:

Windows (PowerShell)

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

3. Configure environment variables

Create a `.env` file in the project root to store required API keys and settings (for example: `OPENAI_API_KEY`). See `config/langchain_config.py` for the exact names used by the project.

4. Run the application

- Run the core pipeline or CLI-style scripts:

```bash
python main.py
```

- If there's a small web app front-end:

```bash
python app.py
```

5. Run with Docker

```bash
docker-compose up --build
# or for production
docker-compose -f docker-compose.prod.yml up --build
```

## Programmatic usage (examples)

```python
from agents import central_managing_ai

# Run a single task (example)
result = central_managing_ai.run_task('match_job', job_post=my_job_post, candidates=candidate_list)

# Run the full application pipeline
pipeline_result = central_managing_ai.run_full_application_pipeline(job_post=my_job_post, candidates=candidate_list)
```

Check `agents/central_managing_ai.py` for available task names and agent wiring. The `TaskManager` dispatches tasks to the proper agents.

## Testing

Run the test suite with pytest:

```bash
pytest -q
```

Review repository test files (e.g., `test_groq.py`, `test_job_post_generation.py`) to see expected behaviors and example inputs.

## Configuration & data

- Vector DB and local DB files are located under `cv_chroma_db/` and `database/` (e.g., `chroma.sqlite3`).
- CVs and ground-truth data are stored under `data/`, `downloaded_cvs/`, and `cv_pdfs/`.
- Check `config/langchain_config.py` to tune LangChain and model settings.

## Development notes

- Agents live under `agents/` and implement single responsibilities (summarize CVs, match jobs, generate interview questions, etc.). Follow existing `langchain_*_agent.py` patterns when adding new agents.
- `TaskManager` centralizes orchestration and exposes `run_task` and `orchestrate_application` for higher-level flows.

## Contributing

- Fork the repo, create a branch per feature/bugfix, and open a PR with a clear description.
- Add tests for new functionality and keep changes minimal and focused.
- For major changes, open an issue first describing the design intent and migration impact.

## Troubleshooting

- If you encounter missing packages, re-run `pip install -r requirements.txt`.
- If a LangChain or API key error occurs, verify environment variables and `config/langchain_config.py`.
- For vector DB issues, ensure `cv_chroma_db/chroma.sqlite3` is present or re-initialize per the DB helper scripts.

## License

Add your project license here (e.g., MIT). If you don’t have one yet, consider `MIT` or `Apache-2.0`.

## Contact / Maintainers

Add maintainer name, email, or a link to open issues/PRs for questions.

---

If you want this README tailored with exact environment variable names from `config/langchain_config.py` or to include a short usage snippet for specific task names, tell me and I will update the file.