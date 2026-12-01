# Agentic DevOps Automation Platform

An AI-assisted platform for code analysis, DevOps recommendations, testing support, and CI/CD workflows.

This repository is a **fork** of the original project by [Harsh Shankhwar](https://github.com/harshshankhwar/Agentic-DevOps-Automation-Platform), maintained and personalized by **Nishant Goswami**. Original fork attribution/history is retained.

## Overview
The platform includes code-analysis services, an AI agent, GitHub integration, a web interface, and CI workflow configuration.

## Technology Stack
- Python / FastAPI
- HTML, CSS, JavaScript
- Docker
- GitHub Actions
- Configurable LLM integration

## Project Structure
```
.github/workflows/  CI configuration
backend/app/        Application, agents, API, services, static frontend
backend/requirements.txt
Dockerfile
main.py
tests/
```

## Setup
```bash
git clone https://github.com/nishantgoswami2021-ops/Agentic-DevOps-Automation-Platform.git
cd Agentic-DevOps-Automation-Platform
python -m venv .venv
```
Activate the virtual environment, then install dependencies:
```bash
pip install -r backend/requirements.txt
```

Review configuration in `backend/app/core/config.py`. For a typical FastAPI development setup:
```bash
uvicorn backend.app.main:app --reload
```

Run tests:
```bash
pytest
```

## Maintainer
**Nishant Goswami**  
GitHub: [@nishantgoswami2021-ops](https://github.com/nishantgoswami2021-ops)

## Attribution
Original project: [harshshankhwar/Agentic-DevOps-Automation-Platform](https://github.com/harshshankhwar/Agentic-DevOps-Automation-Platform). This is a fork with personalization/documentation updates; it does not claim sole original authorship. Check upstream licensing and terms before reuse or redistribution.
