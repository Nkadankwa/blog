+++
date = "2026-11-21T00:00:00+08:00"
title = "What Laya taught me about trusting a confidence score"
description = "Local routing worked, but confident grading mistakes showed why a probability cannot replace evaluation."
image = "/images/laya-decision-editorial.png"
categories = ["My Two Cents"]
tags = ["Laya", "Local AI", "AI Evaluation"]
+++

I find a precise percentage reassuring until I have a reason to question what it measures. A result such as 96.35% looks more settled than a plain label, especially when the software returns it neatly beside the answer. Working with Laya has made me more interested in the evidence behind that number and less willing to let the presentation settle the question.

The support-routing test selected billing for a duplicate-payment request, returning 96.35% for that department. The exam experiment was less encouraging: the local English model gave an incorrect objective answer at approximately 92% reported confidence. These were different tasks. Together, they show successful local execution alongside a concrete failure, without providing an overall accuracy rate. The [technical explanation]({{< relref "/guides/laya/how-it-works" >}}) describes the fields involved.

Some correct answers were marked wrong or received reduced credit, including answers copied directly from the references. That makes the current grading unreliable, and the confident mistakes mean I cannot rely on its confidence scores to identify which results are safe to accept. There is still potential in a local tool that returns structured decisions, but it needs independent evaluation before those decisions can carry more responsibility.

## A distribution answers a limited question

For a choice request, the documented implementation returns probabilities across the options supplied. That tells the application which candidate the model favours. If the options omit a sensible answer, the model still has a competition to resolve. A strong preference among those choices does not prove that the choices describe the situation well.

The distinction becomes especially important when a result is turned into an action. A support queue can preserve the original message so a person can correct the classification. A grading interface can make suggested marks look final unless it explicitly keeps review in the process. Both use structured decisions, but the consequences of accepting a mistake differ.

The grading interface also has an exact-answer comparison for objective questions. That gives it a separate check capable of flagging disagreements with the model. Keeping a straightforward rule where the answer can be compared directly is sensible. Adding a model should improve a workflow where interpretation is needed, without displacing a more dependable check simply because the model returns richer output.

The [full reference-answer grading capture](/blog/images/laya/grading-reference-answers.png) shows the reference text copied into the answer fields, yet the interface awards 15 of the available 22 marks. That is a concrete example of a grading failure, not an estimate of accuracy on independent student answers.

## Test the confidence as well as the answer

Calibration asks whether reported probabilities match observed outcomes across comparable examples. If results reported near 90% are correct substantially less often, treating that number as a reliable chance of correctness will mislead the application. A single correct prediction cannot establish calibration, just as one confident mistake cannot describe the model’s full performance.

For the support task, I would build a held-out collection of messages with independently assigned departments. It should contain ambiguous cases and messages unlike the demonstration. Then I would inspect accuracy by department, the mistakes in high-confidence groups and how many cases need manual review. A system that performs well on easy billing requests may still struggle with technical complaints that mention payments.

There is a practical case for confidence thresholds. Reviewing lower-confidence results first can make a limited team’s work more manageable. The problem is treating the threshold as a guarantee: the incorrect exam answer would survive a rule that accepted everything above 90%. The threshold needs evaluation, and some high-confidence results should remain in the review sample.

This is also why the exam dashboard needs careful reading. Counts of correct, partial and wrong answers describe the marks the interface awarded to student responses. They do not measure how often the model itself marked correctly. That requires a separate comparison against reliable human judgments. Filling an answer field with a reference answer does not remove the need to check what the model awards.

I still see value in the numbers. They expose more of the model’s preferences than a label alone and can help identify cases worth investigating. What I want to avoid is giving them authority they have not earned. Laya becomes more useful when I can measure where it works, preserve evidence when it fails and keep the decision open to correction.

[Read the Laya guides]({{< relref "/guides/laya" >}}).
