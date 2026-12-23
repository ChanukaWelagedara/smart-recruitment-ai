# smart-recruitment-ai

Smart Recruitment AI is an experimental AI-powered recruitment automation toolkit that automates candidate screening and recruitment tasks using modular AI agents. Built with Python, LangChain, and Large Language Models (LLMs), it provides specialized components for CV summarization, candidate information extraction, job matching, interview question generation, interview evaluation, recruitment email generation, GitHub profile summarization, job-post generation, file downloading, and data privacy-related tasks.

The platform follows a modular agent-based architecture with centralized orchestration to execute individual recruitment tasks and coordinate end-to-end recruitment workflows.

## Key features

- **Modular AI Agent Architecture** — Specialized AI agents designed to handle different recruitment-related tasks.
- **CV Summarization** — Generate concise summaries of candidate CVs.
- **CV Information Extraction** — Extract relevant candidate information from CV documents.
- **Intelligent Job Matching** — Analyze candidate information against job requirements to support candidate matching.
- **Candidate Screening** — Assist with recruitment screening and candidate evaluation workflows.
- **Interview Question Generation** — Generate interview questions based on recruitment requirements.
- **Interview Evaluation** — Support interview assessment and evaluation workflows.
- **Email Generation** — Generate recruitment-related email content.
- **GitHub Profile Summarization** — Generate summaries of candidate GitHub profiles.
- **Job-Post Generation** — Generate job advertisements based on specified requirements.
- **File Download Agent** — Support file downloading within recruitment workflows.
- **Data Privacy Agent** — Include specialized functionality for data privacy-related tasks.
- **Vector Database Integration** — Store and retrieve CV-related information and candidate summaries.
- **Pipeline Orchestration** — Coordinate recruitment tasks through a centralized `TaskManager`.
- **Reusable Components** — Execute individual AI tasks or coordinate complete application workflows.
- **Docker Support** — Run the application using Docker and Docker Compose.
- **CI/CD Configuration** — Includes a Jenkins pipeline configuration.
- **Testing Support** — Includes test modules for selected application features and integrations.

## Repository layout (high level)

- `agents/` — Specialized AI agents and orchestration components, including `central_managing_ai.py`, `task_manager.py`, and individual LangChain agent modules.
- `config/` — LangChain, LLM, API, and application configuration.
- `data/` — Input data and CV resources.
- `database/` — Database and vector database helper modules.
- `results/` — Generated outputs and application results.
- `scripts/` — Supporting scripts for recruitment workflows and document processing.
- `templates/` — HTML templates and application interface resources.
- `utils/` — Shared utility functions for document processing, database operations, and other application tasks.
- `app.py` — Application entry point.
- `main.py` — Main execution module.
- `inspect_vector_db.py` — Vector database inspection utility.
- `requirements.txt` — Python project dependencies.
- `test_general_interview.py` — General interview workflow tests.
- `test_groq.py` — Groq API integration tests.
- `test_job_post_generation.py` — Job-post generation tests.
- `Dockerfile` — Docker image configuration.
- `docker-compose.yml` — Development Docker Compose configuration.
- `docker-compose.prod.yml` — Production Docker Compose configuration.
- `Jenkinsfile` — Jenkins pipeline configuration.

## System architecture

The system uses a modular agent-based architecture in which specialized agents handle individual recruitment tasks. A centralized orchestration component coordinates task execution and manages recruitment workflows.

The architecture is designed to support reusable AI components, vector database integration, and coordinated execution of recruitment-related operations.

## Quick start (development)

### 1. Clone the repository

```bash
git clone https://github.com/ChanukaWelagedara/smart-recruitment-ai.git

cd smart-recruitment-ai
```

### 2. Create and activate a virtual environment

Create a Python virtual environment to isolate the project's dependencies.

**Windows (PowerShell)**

```powershell
python -m venv .venv

.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv

source .venv/bin/activate
```

### 3. Install dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root to store the required API keys and application settings.

Check `config/langchain_config.py` for the exact environment variable names and configuration requirements used by the project.

Example:

```env
GROQ_API_KEY=your_groq_api_key
```

The actual environment variable names should match the application configuration.

**Important:** Never commit API keys, passwords, or other sensitive credentials to GitHub. Keep your `.env` file private and ensure it is excluded from version control.

### 5. Run the application

Run the main execution module:

```bash
python main.py
```

To start the application entry point:

```bash
python app.py
```

Use the appropriate entry point depending on the workflow you want to execute.

### 6. Run with Docker

The project includes Docker configurations for containerized execution.

**Development environment**

```bash
docker-compose up --build
```

**Production environment**

```bash
docker-compose -f docker-compose.prod.yml up --build
```

To stop the running containers:

```bash
docker-compose down
```

## Programmatic usage (examples)

The central AI management module provides functionality for executing individual recruitment tasks and coordinating complete application workflows.

```python
from agents import central_managing_ai

# Run a single recruitment task
result = central_managing_ai.run_task(
    'match_job',
    job_post=my_job_post,
    candidates=candidate_list
)

# Run the full application pipeline
pipeline_result = central_managing_ai.run_full_application_pipeline(
    job_post=my_job_post,
    candidates=candidate_list
)
```

The example uses placeholder variables. Check `agents/central_managing_ai.py` for available task names, required arguments, and agent configurations.

The `TaskManager` coordinates task execution and dispatches requests to the appropriate specialized AI agents.

## Testing

The repository includes test modules for selected application functionality and integrations.

Run the available test suite using Pytest:

```bash
pytest -q
```

Some of the available test modules include:

- `test_general_interview.py` — Tests related to interview workflows.
- `test_groq.py` — Tests for Groq API integration.
- `test_job_post_generation.py` — Tests for job-post generation functionality.
- `test_groq_api.py` — Additional Groq API testing.

Some tests may require API credentials, external API access, and appropriate environment configuration.

## Configuration & data

- **Application configuration:** AI model and LangChain settings are maintained under `config/`.
- **Input data:** CV resources and other input data are organized under `data/`.
- **Database:** Database and vector database utilities are maintained under `database/`.
- **Generated results:** Application outputs and generated results are organized under `results/`.
- **Vector database inspection:** Use `inspect_vector_db.py` to inspect vector database information.
- **API configuration:** Check `config/langchain_config.py` for the model provider, API credentials, and other configuration settings.

## Development notes

- AI agents are organized under `agents/` and implement individual recruitment-related responsibilities, including CV summarization, job matching, interview question generation, email generation, and candidate information extraction.
- `central_managing_ai.py` coordinates AI components and recruitment workflows.
- `TaskManager` centralizes task execution and dispatches requests to the appropriate agents.
- Follow the existing agent implementation patterns when developing additional recruitment capabilities.
- Shared functionality and reusable helper methods are maintained under `utils/`.
- Database-related functionality is maintained under `database/`.
- Application configurations are maintained under `config/`.
- Docker and Docker Compose configurations support containerized development and production environments.
- Jenkins pipeline configuration is maintained in the root-level `Jenkinsfile`.
- Add appropriate tests when implementing new features or modifying existing functionality.

## Troubleshooting

- **Missing dependencies:** Activate your virtual environment and run `pip install -r requirements.txt` again.
- **API authentication errors:** Verify your API credentials and check the configuration in `config/langchain_config.py`.
- **Environment variable issues:** Ensure your `.env` file is located in the project root and that the variable names match the application configuration.
- **LLM integration errors:** Check the configured model provider, API availability, and network connectivity.
- **Vector database issues:** Verify the database configuration and initialization logic in the `database/` directory.
- **Docker errors:** Ensure Docker Desktop or Docker Engine is running and check the Docker Compose configuration.
- **Test failures:** Verify the required dependencies, environment variables, and external API access.

## License

No license has been specified for this repository yet.

If you intend to make this project open source, consider adding an appropriate license such as MIT or Apache-2.0. Make sure to review the license terms before choosing one.

## Contact / Maintainer

**Chanuka Welagedara**

Computer Engineering Graduate | Software Engineer | AI/ML Engineer

- GitHub: https://github.com/ChanukaWelagedara
- Portfolio: https://chanuka-welagedara.netlify.app/

For questions, suggestions, bug reports, or contributions, please open an issue or submit a pull request in this repository.

---

If you find this project interesting, consider giving the repository a ⭐ star!
