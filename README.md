# Eval Labs

A collection of Jupyter Notebook experiments for working with Gemini and evaluating AI-generated responses.

Eval Labs includes basic Gemini chat examples, multi-turn and streaming conversations, reusable prompt-evaluation tooling, deterministic output checks, model-based grading, JSON results, and browser-ready HTML reports.

## Highlights

- Build and maintain multi-turn Gemini conversations
- Stream model responses
- Generate diverse prompt-evaluation test cases
- Run prompts at configurable concurrency
- Grade responses with Gemini on a 1–10 scale
- Combine LLM-based evaluation with deterministic syntax and format checks
- Export structured JSON results and HTML reports

## Repository structure

| File | Purpose |
| --- | --- |
| `GeminiAI.ipynb` | Gemini API examples: chat, multi-turn conversation, interactive chat, and streaming |
| `PromptEvaluation.ipynb` | Reusable `PromptEvaluator` workflow for dataset generation, grading, JSON results, and HTML reports |
| `eval.ipynb` | AWS-focused prompt-evaluation examples |
| `evalExercise.ipynb` | Evaluation exercises with explicit solution criteria |
| `dataset.json` | Generated test cases used by the evaluation demos |
| `results_study_plan.json` | Results from the study-plan evaluation demo |
| `report_study_plan.html` | Standalone HTML report for the study-plan demo |
| `requirements.txt` | Python dependencies |
| `.env.example` | Example Gemini API key configuration |

## Evaluation approach

The reusable evaluation workflow follows these steps:

1. Generate distinct test scenarios for a prompt.
2. Create realistic prompt inputs and measurable solution criteria.
3. Execute the prompt for every test case.
4. Check deterministic properties where applicable, such as valid JSON or Python syntax.
5. Grade each response against the task and criteria using Gemini.
6. Save scores and reasoning as JSON and generate an HTML report.

The notebooks separate generated content, test criteria, model scores, and evaluation reasoning so experiment results remain structured and reviewable.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/dhwani-datttani/eval-labs.git
cd eval-labs
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

macOS or Linux:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Dependencies include:

- `google-genai` for Gemini API access
- `python-dotenv` for environment variable loading
- `jupyter` for running notebooks

### 4. Configure a Gemini API key

Copy the example environment file:

```bash
cp .env.example .env
```

On Windows, use:

```powershell
Copy-Item .env.example .env
```

Add your key to `.env`:

```dotenv
GEMINI_API_KEY=your-gemini-api-key-here
```

Keep `.env` private. It is excluded by `.gitignore` and should never be committed.

## Run the notebooks

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Recommended starting points:

1. Open `GeminiAI.ipynb` for the Gemini API basics.
2. Open `PromptEvaluation.ipynb` for the reusable prompt-evaluation and reporting workflow.
3. Open `eval.ipynb` or `evalExercise.ipynb` for AWS-style evaluation exercises.

Check the `MODEL_NAME` values in each notebook and replace them with a Gemini model available to your API key.

## Example outputs

- `dataset.json` contains generated evaluation cases.
- `results_study_plan.json` contains scores and reasoning from the study-plan run.
- `report_study_plan.html` can be opened directly in a browser.

Saved outputs are experiment snapshots. Model names, prompts, and API behavior can change over time, so rerunning a notebook may produce different results.

## Notes

- Model-based evaluation is useful but subjective; scores should be reviewed alongside deterministic checks and qualitative reasoning.
- The result files demonstrate the output format and are not guarantees of current model behavior.
- API keys are loaded through environment variables and are not stored in the notebooks.
