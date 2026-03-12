# Job Matching Agent with LangGraph

A LangGraph-based Job Matching Agent that:
- parses job descriptions,
- analyzes resumes,
- generates interview questions,
- evaluates candidate answers,
- and (when answers are weak) produces a personalized learning plan.

This project wires four LLM-powered agents in a LangGraph workflow and includes a Streamlit UI for interactive use.

## Features

- Agent 1: JD parsing + resume parsing + match scoring & gap identification  
- Agent 2: Generate interview questions + rubrics from JD + gaps  
- Agent 3: Evaluate candidate answers against rubrics; produce per-question feedback, scores, recommendation  
- Agent 4: When evaluation is weak, generate a targeted learning plan for the candidate  
- Streamlit UI for uploading/pasting JDs & resumes, running the analysis, collecting answers, and downloading full results (text + JSON)  
- Pydantic-based typed `JobMatchState` for safe state passing across nodes

## Architecture

High-level flow (LangGraph):

parse_job_description
↓
parse_resumes
↓
analyze_matches ← Agent 1 (ranking + gaps)
↓
finalize_results
↓
generate_questions ← Agent 2 (questions + rubrics)
↓ (if candidate_answers provided)
evaluate_answers ← Agent 3 (per-question scoring + recommendation)
↓ (if evaluation poor)
generate_learning_plan ← Agent 4 (personalized remediation plan)
↓
END

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd <repository-name>
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Set up environment variables:
Create a `.env` file in the root directory:
```
OPENAI_API_KEY=your_openai_api_key_here
```

## Usage

### Streamlit Web Interface (Recommended)

Launch the interactive web interface:

```bash
streamlit run streamlit_app.py
```

5. Or run sample demo

python example_job_matching.py
Project layout
.
├── example_job_matching.py        # small demo script
├── main.py                        # demo / CLI runner
├── streamlit_app.py               # Streamlit UI
├── requirements.txt
└── src
    ├── config
    │   └── config.py              # LLM configuration
    ├── graph_builder
    │   └── job_match_graph.py     # builds LangGraph and routing
    ├── node
    │   └── job_match_nodes.py     # node implementations (agents 1-4)
    ├── state
    │   └── job_match_state.py     # Pydantic models (JobMatchState etc)
    ├── utils
    │   └── document_parser.py     # helpers for doc / pdf parsing
    └── ...                        # other utilities

---------------------------------------------------------

### Basic Command Line Usage

Run the main script with example data:

```bash
python main.py
```

This will run a demonstration with sample job descriptions and resumes.

### Programmatic Usage

```python
from src.config.config import Config
from src.graph_builder.job_match_graph import JobMatchGraphBuilder

# Initialize LLM
llm = Config.get_llm()

# Create graph builder
graph_builder = JobMatchGraphBuilder(llm)
graph_builder.build()

# Define job description
job_description = """
Senior Software Engineer position requiring:
- 5+ years Python experience
- Machine learning expertise
- Cloud platform experience (AWS/GCP/Azure)
"""

# Define resumes
resumes = [
    {
        "name": "Jane Doe",
        "content": "Jane Doe - 7 years Python, TensorFlow, AWS..."
    },
    {
        "name": "John Smith", 
        "content": "John Smith - 3 years Python, React..."
    }
]

# Run analysis
result = graph_builder.run(job_description, resumes)

# Access results
for match in result.candidate_matches:
    print(f"{match.resume_name}: {match.match_score}/100")
    print(f"Matched Skills: {match.matched_skills}")
    print(f"Missing Skills: {match.missing_skills}")
    print(f"Gaps: {match.gaps}")
    print(f"Strengths: {match.strengths}")
```

### Custom Integration

You can integrate the job matching agent into your own application:

```python
from src.state.job_match_state import JobMatchState
from src.graph_builder.job_match_graph import JobMatchGraphBuilder

# Your custom job description and resumes
job_desc = load_job_description_from_database()
resumes = load_resumes_from_storage()

# Run analysis
result = graph_builder.run(job_desc, resumes)

# Get best candidate
best_fit = result.best_candidate
print(f"Best candidate: {best_fit.resume_name}")
print(f"Match score: {best_fit.match_score}")
```

## Project Structure

```
Project layout
.
├── example_job_matching.py        # small demo script
├── main.py                        # demo / CLI runner
├── streamlit_app.py               # Streamlit UI
├── requirements.txt
└── src
    ├── config
    │   └── config.py              # LLM configuration
    ├── graph_builder
    │   └── job_match_graph.py     # builds LangGraph and routing
    ├── node
    │   └── job_match_nodes.py     # node implementations (agents 1-4)
    ├── state
    │   └── job_match_state.py     # Pydantic models (JobMatchState etc)
    ├── utils
    │   └── document_parser.py     # helpers for doc / pdf parsing
    └── ...                        # other utilities
```

# Agents (detailed)
Agent 1 — Parsing & Matching

parse_job_description: extracts title, required skills, preferred skills, and other requirements.

parse_resumes: extracts skills, experience, education from resume text.

analyze_matches: compares JD vs resume to produce CandidateMatch objects containing match_score, matched_skills, missing_skills, gaps, strengths, summary.

finalize_results: ranks candidates and sets best_candidate.

Agent 2 — Question Generator

generate_interview_questions builds interview questions based on JD and candidate gaps.

Produces InterviewQuestion objects with id, category, skill_tag, difficulty, question, rubric.

Agent 3 — Answer Evaluator

evaluate_candidate_answers scores each answer (0–5), gives verdicts and feedback, and computes InterviewEvaluation with overall_score and recommendation.

Agent 4 — Learning Plan Generator

generate_learning_plan runs only if evaluation is poor (configurable threshold).

Produces a LearningPlan with modules (skill-focused), timelines, practice tasks, and milestones.


How the graph runs

Use this entry point:

from src.config.config import Config
from src.graph_builder.job_match_graph import JobMatchGraphBuilder

llm = Config.get_llm()
graph_builder = JobMatchGraphBuilder(llm)
result = graph_builder.run(job_description, resumes)  # Agents 1 & 2

# For evaluation:
result = graph_builder.run(job_description, resumes, target_resume_id="resume_1", candidate_answers=answers)

candidate_answers empty → Agents 1 & 2 run (questions generated).

candidate_answers present → Agent 3 runs (and Agent 4 conditionally).

Streamlit UI

File: streamlit_app.py

## Flow:

Paste/upload JD.

Paste/upload resumes.

Click Analyze Candidates → Agents 1 & 2 run (questions auto-generated).

In Interview panel, select candidate, type answers and click Evaluate Answers → Agent 3 runs (Agent 4 runs if needed).

Download results (text) for audit/tracking.

## Implementation notes:

Answers persist in st.session_state.candidate_answers so widgets survive reruns.

st.session_state.analysis_result holds the current JobMatchState.

## Download / Export

Text export: Combined human-readable summary containing results from all agents (ranking, questions, answers, evaluation, learning plan).


## Testing

Unit tests are recommended for nodes by mocking LLM responses (see tests/test_nodes.py example).
Example: test parse_job_description by mocking llm.invoke to return a JSON string.

## Sample outputs & screenshots

Tip: Insert real screenshots into /docs/screenshots/ and reference them here. Use the markdown image tags below with the correct file names.

Sample Agent 1 output (candidate match)
{
  "resume_id": "resume_1",
  "resume_name": "Alex Johnson",
  "match_score": 82.5,
  "matched_skills": ["Python", "Pandas", "SQL"],
  "missing_skills": ["PyTorch", "Kubernetes"],
  "gaps": ["No deep learning project experience", "Limited cloud deployment experience"],
  "strengths": ["Strong data engineering background", "Good SQL skills"],
  "summary": "Good fit for data-focused roles; needs ML and deployment experience for senior ML role."
}
Sample Agent 2 output (interview questions)
[
  {
    "id": "q1",
    "category": "technical",
    "skill_tag": "Python",
    "difficulty": "medium",
    "question": "Explain how you would optimize a Python data pipeline handling 10M+ records.",
    "rubric": ["Use of efficient libraries (Pandas/Polars)", "Streaming/chunk processing", "Memory profiling techniques"]
  },
  {
    "id": "q7",
    "category": "system_design",
    "skill_tag": "ML Deployment",
    "difficulty": "hard",
    "question": "Design an online feature store and describe how you'd keep it consistent across training and serving.",
    "rubric": ["Schema design", "Ingestion pipeline", "Consistency & latency handling", "Monitoring"]
  }
]
Sample Agent 3 output (evaluation)
{
  "overall_score": 62.0,
  "recommendation": "no_hire",
  "strengths": ["Clear explanation of data pipeline chunking"],
  "concerns": ["Could not articulate model deployment strategy"],
  "per_question": [
    {
      "question_id": "q1",
      "score": 4.0,
      "verdict": "strong",
      "feedback": "Good explanation; included memory profiling and chunking.",
      "expected_points_hit": ["chunk processing", "memory profiling"],
      "missing_points": []
    },
    {
      "question_id": "q7",
      "score": 1.5,
      "verdict": "weak",
      "feedback": "Missed consistency strategies and monitoring details.",
      "expected_points_hit": [],
      "missing_points": ["Consistency between training and serving", "Monitoring"]
    }
  ]
}
Sample Agent 4 output (learning plan)
{
  "candidate_id": "resume_1",
  "candidate_name": "Alex Johnson",
  "role_title": "Senior ML Engineer",
  "overall_duration_weeks": 12,
  "summary": "Focused plan to cover model training, deployment, and observability to reach job-ready for ML deployments.",
  "modules": [
    {
      "skill": "Deep Learning Basics (PyTorch)",
      "level_target": "job-ready",
      "duration_weeks": 4,
      "weekly_hours": 8,
      "learning_steps": ["PyTorch fundamentals", "Build a CNN on a small dataset", "Train & evaluate pipelines"],
      "practice_tasks": ["Implement image classifier; write training loop, logging"],
      "milestone": "Able to train and tune a PyTorch model end-to-end"
    },
    {
      "skill": "ML Deployment & Observability",
      "level_target": "intermediate",
      "duration_weeks": 4,
      "weekly_hours": 6,
      "learning_steps": ["Containerize model", "Serve via FastAPI/TorchServe", "Add health checks & metrics"],
      "practice_tasks": ["Deploy a model to a cloud VM and add Prometheus metrics"],
      "milestone": "Deploy and monitor an ML model in production"
    }
  ]
}

## Screenshots (add your own)

Place images in docs/screenshots/ and reference them here:

![Streamlit - Upload JD and Resumes](docs/screenshots/01_upload.png)
![Streamlit - Candidate Ranking](docs/screenshots/02_ranking.png)
![Streamlit - Questions and Evaluation](docs/screenshots/03_questions_eval.png)
![Streamlit - Learning Plan](docs/screenshots/04_learning_plan.png)
Troubleshooting & Notes

AttributeError: 'JobMatchState' object has no attribute 'target_resume_id'
Ensure job_match_state.py contains target_resume_id, candidate_answers, interview_questions, interview_evaluation, and learning_plan. Restart Streamlit after changes.

Interview questions disappear after rerun
Use st.session_state.candidate_answers for persistence and re-run with graph_builder.run(..., candidate_answers=st.session_state.candidate_answers).

Agent 4 never runs
Confirm the graph routing in job_match_graph.py routes from evaluate_answers to generate_learning_plan on low score (default < 70) or no_hire recommendation.

## Future enhancements

- Parallelize resume parsing to speed up processing of many resumes
- DB persistence for analyses and history
- Add REST API for programmatic usage
- Configurable scoring weights and thresholds via UI
- Add CI for unit tests and LLM mocking


## How the graph runs

Use this entry point:

from src.config.config import Config
from src.graph_builder.job_match_graph import JobMatchGraphBuilder

llm = Config.get_llm()
graph_builder = JobMatchGraphBuilder(llm)
result = graph_builder.run(job_description, resumes)  # Agents 1 & 2

# For evaluation:
result = graph_builder.run(job_description, resumes, target_resume_id="resume_1", candidate_answers=answers)

candidate_answers empty → Agents 1 & 2 run (questions generated).

candidate_answers present → Agent 3 runs (and Agent 4 conditionally).

Streamlit UI

File: streamlit_app.py

## Flow:

data/upload JD.

data/upload resumes.

Click Analyze Candidates → Agents 1 & 2 run (questions auto-generated).

In Interview panel, select candidate, type answers and click Evaluate Answers → Agent 3 runs (Agent 4 runs if needed).

Download results (text & JSON) for audit/tracking.

## Implementation notes:

Answers persist in st.session_state.candidate_answers so widgets survive reruns.

st.session_state.analysis_result holds the current JobMatchState.

## Download / Export

Text export: Combined human-readable summary containing results from all agents (ranking, questions, answers, evaluation, learning plan).


## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues.

## License

This project is provided as-is for educational and commercial use.
