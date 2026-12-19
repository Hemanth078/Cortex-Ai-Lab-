
# Cortex-Ai-Lab-

CortexAI – Multi-Agent AI Research & Reporting System

CortexAI is a multi-agent AI system designed to automate research, information retrieval, analysis, evidence validation, and report generation. It uses five specialized agents working together to produce structured and evidence-grounded reports.

Built using Python, FastAPI, and the Gemini API, the project explores practical approaches to multi-agent orchestration, Retrieval-Augmented Generation (RAG), and reliable LLM-based applications.

Key Features

- Multi-Agent Architecture: Five specialized agents for research, retrieval, analysis, validation, and reporting.
- Hybrid Retrieval: Combines retrieval approaches to find relevant supporting information.
- Evidence-Grounded Findings: Links generated findings to supporting evidence.
- Citation Validation: Checks whether generated claims are supported by retrieved information.
- Missing-Evidence Detection: Identifies claims that lack sufficient supporting evidence.
- LLM Integration: Uses the Gemini API for AI-powered analysis and generation.
- Deterministic Fallback: Provides an alternative execution path when model responses are unreliable or unavailable.
- Regression Testing: Tests retrieval, topic discovery, evidence validation, and report quality.

System Architecture

The system follows a five-agent workflow:

             User Research Query
                     |
                     v
              Research Agent
                     |
                     v
              Retrieval Agent
                     |
                     v
               Analysis Agent
                     |
                     v
             Validation Agent
                     |
                     v
              Reporting Agent
                     |
                     v
              Final AI Report

Each agent performs a specific task and passes its intermediate findings to the next stage.

Tech Stack

Technology| Purpose
Python| Core development
FastAPI| Backend API
Gemini API| LLM integration
RAG| Evidence-grounded generation
Hybrid Retrieval| Information retrieval
pytest| Regression testing
React| Frontend integration

Workflow

1. The user submits a research query.
2. The research agent identifies the information required.
3. The retrieval agent searches for relevant supporting information.
4. The analysis agent processes the retrieved evidence.
5. The validation agent checks claims and citations.
6. The reporting agent generates the final structured report.
7. If sufficient evidence is unavailable, the system identifies missing evidence rather than blindly generating conclusions.

Reliability and Evaluation

Reliability is an important part of CortexAI.

The project includes regression tests covering:

- Retrieval quality and relevance.
- Topic discovery.
- Evidence and citation validation.
- Unsupported-claim detection.
- Overall report quality.

A deterministic fallback mechanism is also included to reduce dependence on unreliable LLM responses.

Project Structure

CortexAI/
│
├── backend/
│   ├── agents/
│   ├── retrieval/
│   ├── validation/
│   ├── reporting/
│   └── main.py
│
├── frontend/
│
├── tests/
│
├── requirements.txt
├── .env.example
└── README.md

Note: This is a suggested organizational structure. Adjust it to match the actual repository.

Getting Started

1. Clone the repository

git clone https://github.com/Hemanth078/CortexAI.git
cd CortexAI

2. Create a virtual environment

python -m venv venv

Activate it:

Windows

venv\Scripts\activate

Linux/macOS

source venv/bin/activate

3. Install dependencies

pip install -r requirements.txt

4. Configure environment variables

Create a ".env" file and add your Gemini API key:

GEMINI_API_KEY=your_api_key_here

Never commit API keys or other secrets to GitHub.

5. Run the application

uvicorn main:app --reload

Update the command if your FastAPI entry point is located elsewhere.

Testing

Run the regression tests using:

pytest

Future Improvements

- Persistent memory for long-running agent workflows.
- Improved agent coordination and task planning.
- More comprehensive evaluation metrics.
- Better failure recovery and execution monitoring.
- Deployment and scalability improvements.

Learning Outcomes

Through this project, I explored:

- Multi-agent AI orchestration.
- LLM integration and prompt engineering.
- Retrieval-Augmented Generation.
- Evidence-based response validation.
- AI workflow testing and reliability.
- Backend development using FastAPI.

Author

Hemanth Grandhisila

- GitHub: https://github.com/Hemanth078
- LinkedIn: https://linkedin.com/in/hemanth-vishnu-g

---

Built as part of my AI Engineering Lab project to explore reliable, evidence-grounded multi-agent AI systems.