+++
title = "How Laya makes decisions"
date = "2026-11-23T00:00:00+08:00"
weight = 2
technical = true
description = "Question types, probabilities, calibration and the limits of the encoder."
+++

[← Laya documentation]({{< relref "/guides/laya" >}})

Based on the locally installed Laya 0.4.30 encoder implementation. This explains the model used by our playground; additional checkpoints and Vega need their own setup and evaluation.

## A plain-language explanation

Laya reads some information and chooses between answers you define. It is useful when a system needs a fast decision: which department gets a message, how urgent something is, or whether a refund was requested.

You give it the situation, a question, and criteria describing possible answers. It returns a choice or numerical assessment with probabilities. It does not generate an essay or a visible chain of reasoning. Its scores come from a trained neural network, not a sequence of written deductions.

A useful pitch is: **“Laya turns text into structured decisions that software can act on.”** The surrounding software still needs to perform the action and check whether it succeeded.

## What happens inside

1. **Prepare the input.** Laya turns a text or structured state into model input and combines it with the question instructions and criteria.
2. **Encode and score.** A transformer encoder reads the constructed sequences. Trained decision heads assign scores to the candidate answers.
3. **Normalize.** Temperature scaling and softmax turn answer scores into a probability distribution. Optional fitted calibration can further adjust reported confidence.
4. **Return a typed answer.** Laya chooses the largest probability, computes an ordinal expected score, or reports the probability of yes, depending on the question type.

This is non-autoregressive inference: it does not write an answer token by token. However, “one forward pass” does not mean every arbitrary request is always just one sequence or one GPU call. Multiple questions and candidate options produce multiple sequences. Batching can combine work; request size, chunking, and model routing affect actual execution.

## The three basic question types

The editor holds the state and question definitions. The response contains structured decisions. The customized local playground can combine several workflows for demonstration.

| Type | What it returns | How to interpret it |
|---|---|---|
| `choice` | Candidate key with highest probability, plus a probability per candidate | A categorical decision, such as `billing` |
| `score` | Probability-weighted mean of the zero-based level indices | An ordinal assessment; three levels span 0 to 2 and may produce 1.35 |
| `noul` | Probability of true/yes | A value such as 0.91 means the model assigns 91% to yes |

For a score question, the source computes `sum(index * probability)` for indices `0..k-1`. Even if the level descriptions contain numbers, the returned score uses their indices. A score is not necessarily the most probable level.

In a multiple-choice exam, the selected answer is determined by `choice` or the largest candidate probability. An expected ordinal `score` is a different quantity and should not be used as an exam answer index.

## A runnable Python example

Run this with the Python environment where Laya is installed. The first call may download model files if they are not cached.

```python
import json
import laya

agent = laya.Agent("convaiinnovations/laya")
result = agent.predict(
    state="I was charged twice. Refund the duplicate payment today.",
    questions={
        "department": {
            "type": "choice",
            "instructions": "Which department should handle this request?",
            "criteria": {
                "billing": "invoices, payments, refunds",
                "technical": "bugs, outages, system errors",
                "sales": "pricing, new contracts",
            },
        },
        "urgency": {
            "type": "score",
            "instructions": "How urgent is the request?",
            "criteria": ["can wait", "soon", "requires attention today"],
        },
        "refund_requested": {
            "type": "noul",
            "instructions": "Does the customer explicitly request a refund?",
        },
    },
)
print(json.dumps(result, indent=2))
```

Illustrative excerpt only; these numbers are not a promised or measured result:

```json
{
  "answers": {
    "department": {
      "type": "choice",
      "choice": "billing",
      "probabilities": {"billing": 0.90, "technical": 0.06, "sales": 0.04},
      "answer_confidence": 0.90
    },
    "urgency": {"type": "score", "score": 1.6},
    "refund_requested": {"type": "noul", "noul": 0.95}
  }
}
```

## Confidence needs careful interpretation

For choice and score answers, `answer_confidence` starts from the largest answer probability. A fitted binning calibration can adjust it, so it need not always equal the largest probability shown. It describes confidence in the top candidate, not a guarantee that an expected ordinal score is correct.

The separate `confidence` field for choice and score is **normalized entropy confidence**, `1 - H(p)/log(k)`. It measures how concentrated the distribution is. It is not the same number or scale as answer probability.

For yes/no answers, `noul` is the probability of yes. Its `confidence` is `max(P(yes), P(no))`. Thus a confident no can have a low `noul` value and high confidence.

The grading results and confidence scores are not reliable enough to use without independent checking in this setup. Some correct answers were marked wrong or given reduced credit; the reference-filled run received 15/22 despite using the reference answers throughout. This leaves potential for useful local decisions, but does not establish dependable task accuracy.

Probabilities can be wrong and overconfident. During our local English-model exam testing, a UDP question was answered incorrectly at approximately **92% reported confidence**. This is an observed example, not an overall accuracy estimate. A threshold alone would not catch that mistake.

Temperature scaling only supports trustworthy probability interpretation when fitted and validated on representative held-out data for the relevant task and option count. The source explicitly warns that shipped calibration can be unreliable. The local English checkpoint also emitted a warning about an invalid out-of-range temperature for `choice:11+`; clamping that value does not establish calibration.

## Routing and checkpoint differences

The encoder router can choose among English, multilingual, and typed-decision checkpoints. Language/script evidence helps select English versus multilingual. The typed-decision checkpoint is an explicit option or an opt-in task-detection route, rather than a universal automatic replacement.

The bundled model repository stores English at its root, multilingual under `multilingual/`, and typed decisions under `typed-decisions/`. Separate repositories are also supported. Selecting another model may trigger a download. Installation does not mean every checkpoint is already resident or evaluated.

The broader package also offers a **Vega integration** for capabilities such as multimodal input, longer context, and fitted decision heads. Those capabilities belong to that additional engine and its configuration. They should not be attributed to the cached English encoder simply because the package includes the integration.

## Input length and speed

Finite token budgets matter. Input beyond the configured budget can be truncated, and decisive evidence near the end may be lost. Inspect `usage.truncated`, token counts, and related truncation fields. For large documents, use an appropriate long-document path and evaluate it; a whole-document confidence interpretation does not automatically follow from a window's score.

Batching can improve throughput by grouping compatible inputs and using model hardware efficiently. The first request can still be slow because of downloads, initialization, or loading weights. Compare warm inference separately from those setup costs. Running presets sequentially in the UI is useful for inspection but is not itself a model-level throughput benchmark.

## Where it fits in a real application

Good uses include support routing, document relevance filtering, urgency scoring, yes/no checks, and choosing a next workflow step from a defined set.

For the university tracker, Laya can classify whether a page concerns relevant programmes or funding. A local language model can extract detailed facts with evidence, and application code can fetch pages, save records, and queue follow-up work. Laya alone does not browse websites, verify official deadlines, write reliable long documents, or complete arbitrary computer tasks.

Evaluate decisions against labeled examples from the actual workflow. Keep human review for consequential or uncertain results, and preserve source evidence rather than treating confidence as proof.

## Primary implementation references

- [Agent input handling and typed answer construction](https://github.com/NandhaKishorM/laya/blob/main/laya/agent.py)
- [Encoder architecture, confidence functions, and temperature checks](https://github.com/NandhaKishorM/laya/blob/main/laya/common.py)
- [Checkpoint sources and routing behavior](https://github.com/NandhaKishorM/laya/blob/main/laya/router.py)
- [Confidence gating](https://github.com/NandhaKishorM/laya/blob/main/laya/confidence.py)
- [Project README and Vega examples](https://github.com/NandhaKishorM/laya/blob/main/README.md)

These links track upstream `main`, which can change. The explanation above was checked against the local 0.4.30 files rather than assuming future upstream behavior.

[← Laya documentation]({{< relref "/guides/laya" >}})

