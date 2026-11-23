+++
title = "The local Laya playground and grading project"
date = "2026-11-23T00:00:00+08:00"
weight = 3
technical = true
description = "Launchers, API requests, the combined playground and exam grading."
+++

[← Laya documentation]({{< relref "/guides/laya" >}})

This workspace contains a local Laya installation, an expanded request playground, an exam-grading demonstration, and a separate application tracker. The installed checkout declares Laya version 0.4.30. These commands describe that checkout and its custom additions, rather than every upstream release.

## Documentation map

- [General installation and usage]({{< relref "installation.md" >}}) covers using Laya in other applications.
- [Explaining Laya]({{< relref "how-it-works.md" >}}) describes the model, decisions, probabilities, and limits.
- This guide covers the custom local application and its files.

## Services and entry points

| Component | Address | Start command or launcher |
|---|---|---|
| Laya playground and prediction API | http://127.0.0.1:8000/ | `Start Laya.bat` in the workspace root |
| Combined example | http://127.0.0.1:8000/playground/all | Same Laya service |
| Exam grading | http://127.0.0.1:8000/exam | Same Laya service |
| Application Desk | http://127.0.0.1:8765/ | `application-desk/Start Application Desk.bat` |
| LM Studio inference | http://127.0.0.1:1234/v1 | Start the local server in LM Studio |

The playground and exam use Laya directly. Application Desk also uses the LM Studio model `google/gemma-4-e4b`. Model availability depends on what LM Studio has loaded. The loopback address keeps these listeners on this machine; it does not provide application authentication.

```mermaid
flowchart LR
    P[Playground and exam browser] --> S[FastAPI at port 8000]
    S --> R[Laya Router]
    R --> C[Cached encoder checkpoint]
    T[Application Desk browser] --> D[FastAPI at port 8765]
    D --> Q[(Local SQLite)]
    D --> W[Public university pages]
    D --> S
    D --> G[LM Studio Gemma at port 1234]
```

## Workspace structure

```text
Laya test/
  Start Laya.bat
  assets/
    A level.pdf
    A level marking scheme.pdf
  laya-main/                       # Checkout used by the launcher
    .venv/                        # Installed Python environment
    laya/                         # Encoder, router and API implementation
    examples/server.py            # FastAPI playground and routes
    examples/example_runner.html  # Individual workflow comparison page
    examples/exam.html            # Exam editor and grading interface
    examples/exam_answer_tools.js  # Answer randomization and reference fill
    examples/alevel_exam.json      # Selected questions and marking points
    tests/test_playground_extensions.py
  application-desk/
    server.py                     # Local persistence, import and research jobs
    researcher.py                 # HTML fetching and local-model extraction
    static/index.html             # Tracker interface
    data/desk.sqlite3             # Local tracker data
  docs/                           # These three guides
```

The workspace root also contains another copy of upstream Laya files. The provided launcher uses `laya-main/examples/server.py`. Make playground changes in that active checkout.

## Starting and checking Laya

From PowerShell in the workspace root, run the launcher or use the equivalent command below. The launcher pins the checkpoint revision that was downloaded during setup.

```powershell
& '.\Start Laya.bat'

# Alternative to the launcher above, run from the workspace root
Set-Location '.\laya-main'
$env:LAYA_REVISION = '85cc74ddae6109077ebe2853a9b3077fb6606a78'
.\.venv\Scripts\python.exe examples/server.py --host 127.0.0.1 --port 8000 --no-preload
```

`--no-preload` defers checkpoint loading until the first prediction. The original model is approximately 843 MB. Cached model revisions are under `%USERPROFILE%\.cache\huggingface\hub`. Changing revisions or choosing an uncached checkpoint can trigger downloads.

```powershell
Invoke-RestMethod 'http://127.0.0.1:8000/health'
Invoke-RestMethod 'http://127.0.0.1:8000/models'
```

## Combined example in the playground

Choose **All examples · one combined request** in the preset selector, or open `/playground/all`. The same state and question editors hold the entire request. **Run request** sends one HTTP request and displays all answers in the normal response view. **Run all examples** loads that combined preset and runs it.

The combined example contains 28 questions from billing, support triage, inbound email, input guardrails, moderation and model routing. A name such as `billing__department` identifies the originating workflow. Each workflow has a separate state section, and question instructions identify the section to read. This differs from executing six independent requests, so probabilities can differ. Check returned truncation indicators.

The combined request returns model predictions rather than independently verified labels.

Download the combined request from `/playground/all.json` and reuse it through the API.

```powershell
$request = Invoke-RestMethod 'http://127.0.0.1:8000/playground/all.json'
$body = $request | ConvertTo-Json -Depth 20
$result = Invoke-RestMethod 'http://127.0.0.1:8000/predict' `
  -Method Post -ContentType 'application/json' -Body $body -TimeoutSec 180
$result.answers.billing__department
$result.usage
```

`GET /presets` includes the combined entry as `all`. `/examples` remains available for running independent examples. `/predict/batch` accepts multiple states sharing a question schema. The combined playground preset uses `/predict` with a single state and a single question map.

## Exam editor and grading

The exam page keeps its draft in browser local storage under `laya-exam-v1`. Download exam JSON to preserve a copy outside the browser. Results can be exported separately. The exam is not stored in the tracker's SQLite database.

The summary at the top shows awarded marks and counts of correct (full-credit), wrong (zero-credit), partial-credit, and ungraded/error answers. Counts update after each assessment and clear when answers change. These categories describe the student's awarded marks. Evaluating the model's own marking accuracy requires comparison against independent human marks.

Laya can assign incorrect marks even to reference-filled test answers. The summary records what the model awarded.

Objective marks use trimmed, case-insensitive comparison with the exact key. Laya also judges the answer, and the interface flags disagreements. Written responses become `choice` questions with `grade_0` through `grade_N` labels, one description per score level. The selected label determines the suggested mark. Its probability is shown alongside the full distribution. Every written mark requires review.

```json
{
  "title": "Example assessment",
  "questions": [{
    "type": "written",
    "question": "State two properties of sets.",
    "reference": "Sets are unordered and contain no duplicate values.",
    "answer": "A set contains unique values.",
    "max": 2,
    "rubric": ["Neither property", "One property", "Both properties"]
  }]
}
```

**Start answer randomizer** changes answers every two seconds using synthetic reference, partial and incorrect examples. **Stop randomizer** retains the current selection. **Fill correct answers** stops the timer and copies each reference field into its student-answer field. Starting assessment or manual editing stops randomization. Answer changes invalidate old results.

The AQA dataset contains 15 text questions worth 22 marks from June 2025 Paper 1, 7517/1. Original IDs, maxima, marking points and PDF page links are retained. The score-level rubrics are adaptations for this demonstration. The complete 100-mark paper includes diagrams, trace tables and programming tasks beyond this selected dataset. Blank answers are skipped with a visible message.

Live testing found that some correct answers were marked wrong or given too little credit. The reference-filled run received 15/22 despite using the reference answers throughout. A separate incorrect objective judgment also carried high reported confidence. The current grading and confidence scores are therefore not dependable enough to use without independent checking. Selected-grade probability is uncalibrated for this assessment. The successful routing test shows potential, while reliable accuracy still needs task-specific evaluation.

## Inspecting the additional captures

The [detailed combined-workflow screenshot](/blog/images/laya/combined-workflow-detail.png) shows how workflow-specific questions and responses appear together. Its output belongs to that combined request and should not be substituted for the standalone routing result below.

![Guardrail questions and model responses for a direct instruction-override example](/blog/images/laya/guardrail-example.png)

The guardrail preset flags the displayed instruction-override text. Its 100% values are reported predictions for this input, not a validated security success rate.

The full grading captures open separately so the answer fields, rubrics and probability distributions can be inspected at their original resolution:

- [Mixed-answer run](/blog/images/laya/grading-mixed-answers.png): the interface awards 16/22. Some fields contain reference text while others contain an explicit non-answer.
- [Reference-filled run](/blog/images/laya/grading-reference-answers.png): all answer fields contain their reference answers, yet the interface awards 15/22. Several matching written answers receive reduced marks.
- [Randomized-answer run](/blog/images/laya/grading-randomized-answers.png): the stopped randomizer leaves a mixture of answers, with 11/22 awarded and a visible disagreement between the model and the exact answer key.

These are individual demonstrations with different inputs. The totals describe marks awarded to those answers, not the model's accuracy, and they do not establish a performance trend.

## Prediction API example

```python
import json
from urllib.request import Request, urlopen

payload = {
    "model": "english",
    "state": "We were billed twice. Please refund the extra payment.",
    "questions": {
        "team": {
            "type": "choice",
            "instructions": "Which team should handle this?",
            "criteria": {"billing": "payments and refunds", "technical": "software faults"},
        }
    },
}
request = Request("http://127.0.0.1:8000/predict", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with urlopen(request, timeout=120) as response:
    result = json.load(response)
print(result["answers"]["team"])
```

## A separate application tracker

The tracker is a custom application, not a standard Laya feature. It combines HTML retrieval, Laya relevance classification, a separate local language model and SQLite persistence. Extracted findings need source review. Its export and restore paths do not yet cover the same record types, so export alone should not be treated as a verified full recovery procedure.

## Validation and maintenance

Run checks from `laya-main` using its environment.

```powershell
.\.venv\Scripts\python.exe -m pytest tests/test_serve.py tests/test_playground_extensions.py -q
.\.venv\Scripts\python.exe -m ruff check laya/ --select=E9,F63,F7,F82,F401,F811 --line-length=120
.\.venv\Scripts\python.exe -m compileall -q laya/ tests/
node --check examples/exam_answer_tools.js
```

The regression tests cover combined-preset inclusion, page theme integration, A-level mark limits and source-document routes. Browser checks exercise real controls and predictions. Successful execution establishes the integration works. Measuring task accuracy requires a labelled evaluation set and comparison against human judgments.



## First verified routing result

The local Windows setup uses `Start Laya.bat` and serves the browser interface at `http://127.0.0.1:8000`. Model files are cached locally.

Input:

```text
I was charged twice. Please refund the duplicate payment.
```

Question: **Which department should handle this request?** The choices were billing, technical and sales.

| Department | Returned probability |
|---|---:|
| Billing | 96.35% |
| Technical | 1.99% |
| Sales | 1.65% |

Laya selected billing through the local API. The displayed percentages total 99.99% because of rounding. This establishes successful model loading and classification for this example; it is not a measurement of accuracy across customer requests.

[← Laya documentation]({{< relref "/guides/laya" >}})

