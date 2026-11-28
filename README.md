# GenAI Project: Prompt Evaluation with the Gemini API

A learning project. I worked through Anthropic's course on building with the
Claude API and re-implemented its core ideas using Google's **Gemini API**, to
understand how they work rather than just follow along.

The main idea: **how do you know if a prompt is actually good?** The notebooks
build a small pipeline that generates test cases, runs a prompt on them, grades
the outputs, and reports the scores.

## What's in here

| File | What it does |
| --- | --- |
| `GeminiAI.ipynb` | Gemini API basics: multi-turn chat helpers, an interactive chat loop, and streaming responses. |
| `ClaudeAI.ipynb` | A minimal "hello world" call to the Claude API (the starting point from the course). |
| `eval.ipynb` | Evaluation pipeline v1. Gemini generates AWS-related coding tasks (Python / JSON / regex), a prompt solves them, and each answer is graded. |
| `evalExercise.ipynb` | Pipeline v2. Same as above, but each task also has its own `solution_criteria` that the grader must use. |
| `PromptEvaluation.ipynb` | A reusable `PromptEvaluator` class: generates test ideas and inputs, runs a prompt over the dataset, grades it, and writes an HTML report. Demonstrated on a "one-day study plan" prompt. |
| `dataset.json`, `results.json`, `report.html` | Sample output from `PromptEvaluation.ipynb` (see the note below). |

## How the grading works

Each answer gets two scores from 0 to 10, and the final score is their average:

1. **Syntax check (code-based grader):** does the answer actually parse?
   `json.loads` for JSON, `ast.parse` for Python, `re.compile` for regex.
2. **Model grader (LLM-based):** Gemini acts as a reviewer and returns strengths,
   weaknesses, reasoning and a score.

Combining a deterministic check with an LLM judge means a response can't score
well just because it *sounds* right.

## Observation

| Notebook | Average score |
| --- | --- |
| `eval.ipynb` (grader has only the task) | 7.83 |
| `evalExercise.ipynb` (grader also gets `solution_criteria`) | 4.83 |

With explicit criteria the grader was much stricter. A vague grader can make a
prompt look better than it is.

**Caveat:** the dataset was regenerated between these two runs, so this is an
observation and not a controlled comparison. A fair test would run both graders
on the same `dataset.json`.

## Run it yourself

```bash
git clone https://github.com/dhwani-datttani/GenAIProject.git
cd GenAIProject
pip install -r requirements.txt

cp .env.example .env        # then add your own API keys to .env
jupyter notebook
```

- Gemini notebooks need `GEMINI_API_KEY`; `ClaudeAI.ipynb` needs `ANTHROPIC_API_KEY`.
- Model names are set at the top of each notebook. Use one your key can access.
- `eval.ipynb` and `evalExercise.ipynb` write to `dataset.json`, so running them
  overwrites the sample dataset.

> **Note on sample files:** `dataset.json`, `results.json` and `report.html` are a
> small sample (a single test case) from the study-plan demo, not a full run.

## Credits

Concepts follow Anthropic's course on building with the Claude API. The code is
my own re-implementation using the Gemini API.
