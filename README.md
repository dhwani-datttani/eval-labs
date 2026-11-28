# Eval Labs

Eval Labs is a collection of Jupyter notebooks for learning and experimenting with generative AI APIs and prompt evaluation workflows. The repository demonstrates Gemini API chat patterns and reusable evaluation pipelines for grading model-generated solutions.

## Repository contents

| File | Purpose |
| --- | --- |
| `GeminiAI.ipynb` | Gemini API basics, including multi-turn chat, interactive chat, and streaming responses. |
| `eval.ipynb` | Basic AWS-focused evaluation pipeline for Python, JSON, and regex responses. |
| `evalExercise.ipynb` | Evaluation pipeline with explicit per-task solution criteria. |
| `PromptEvaluation.ipynb` | Reusable `PromptEvaluator` class for generating datasets, running prompts, grading answers, and producing reports. |
| `dataset.json` | Evaluation data generated for the study-plan demo. |
| `results.json` | Results from the AWS-style evaluation workflow. |
| `results_study_plan.json` | Detailed scores and reasoning for the one-day study-plan evaluation. |
| `report.html` | HTML report for prompt evaluation results. |
| `report_study_plan.html` | HTML report for the study-plan evaluation demo. |
| `requirements.txt` | Python dependencies. |
| `.env.example` | Example environment variables for API authentication. |
| `.gitignore` | Excludes environment files, virtual environments, notebook checkpoints, and editor metadata. |

## Evaluation approach

The notebooks compare generated responses with a task-specific grading process:

1. Generate test scenarios and expected solution criteria.
2. Run a prompt against each test case.
3. Check deterministic properties such as JSON validity, Python syntax, or regex compilation.
4. Use a Gemini model to evaluate quality against the task and criteria.
5. Save structured JSON results and, in `PromptEvaluation.ipynb`, generate an HTML report.

The basic AWS notebooks combine a model score from 1–10 with a syntax score of 0 or 10, then calculate the average. The reusable `PromptEvaluator` class adds configurable concurrency, JSON datasets, strengths and weaknesses, pass-rate reporting, and HTML output.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/dhwani-datttani/eval-labs.git
cd eval-labs
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on macOS or Linux:

```bash
source .venv/bin/activate
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The repository uses:

- `google-genai` for Gemini API calls
- `python-dotenv` for loading environment variables
- `jupyter` for running notebooks
- `anthropic` only if you add a Claude API notebook or Claude API usage

### 4. Configure API keys

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

Then add the key required by the notebook you want to run:

```dotenv
GEMINI_API_KEY=your-gemini-api-key
ANTHROPIC_API_KEY=your-anthropic-api-key
```

`.env` is ignored by Git. Never commit real API keys.

## Running the notebooks

Start Jupyter:

```bash
jupyter notebook
```

Open the notebook you want to run:

- Start with `GeminiAI.ipynb` for basic Gemini chat examples.
- Run `eval.ipynb` for a simple AWS prompt evaluation pipeline.
- Run `evalExercise.ipynb` to test grading with explicit solution criteria.
- Run `PromptEvaluation.ipynb` for a reusable evaluation and reporting workflow.

Model names are defined at the top of each notebook. Update the `MODEL_NAME` value if a configured model is unavailable to your API key.

## Example outputs

The repository includes saved output from the evaluation experiments:

- `dataset.json` contains generated test cases.
- `results.json` contains individual AWS task results and reasoning.
- `results_study_plan.json` contains the study-plan evaluation run.
- `report.html` and `report_study_plan.html` are standalone reports that can be opened in a browser.

The existing outputs are samples and may reflect runs from different datasets or model versions. Re-running a notebook can overwrite `dataset.json`, `results.json`, or the generated HTML report.

## Notes

- The `PromptEvaluation.ipynb` demo uses a one-day software engineering study plan as the evaluated prompt.
- The AWS evaluation notebooks generate tasks for Python functions, JSON objects, and regular expressions.
- LLM scores are subjective and can vary with the model and prompt configuration.
- Combine model-based grading with deterministic checks when evaluating code or structured output.
