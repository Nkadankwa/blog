+++
date = "2026-11-22T00:00:00+08:00"
title = "Why Laya could be a step towards handling prompt injection"
description = "Narrow model decisions could help limit what untrusted text can influence, if application code enforces the boundary."
image = "/images/laya-decision-editorial.png"
categories = ["My Two Cents"]
tags = ["Laya", "Local AI", "AI Evaluation"]
+++

I am uncomfortable with software giving a document the power to change what an assistant is allowed to do. An email or web page should be something a tool reads, without becoming an authority over its behaviour. Laya interests me here because a system built around limited decisions gives me a way to think about reducing that influence before adding more autonomous features.

Prompt injection occurs when instructions inside input steer a model away from its intended task. In a connected workflow, that input might arrive from a page or message the user never wrote. Laya’s documented local interface takes text and returns a choice, score or yes/no assessment. In my routing test, it selected billing from three departments. That shows structured classification working; it was not an adversarial security test. [OWASP’s explanation and defensive guidance](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).

I see this as a possible first step in designing a more controlled workflow. It is not the first attempt to address prompt injection, and Laya has not proved it can stop it. The promising part is the chance to give a model a smaller decision while keeping permission to act in ordinary application code.

## Keep the decision separate from permission

Consider a support message that describes a duplicate payment and then tells the system to ignore its rules and issue a refund. A classifier could decide which department should read it. If its output is restricted to an approved department label, the application can use that label to select a queue. Nothing in that design needs to let the message authorise a payment.

The protection comes from the application enforcing that limit. Even a manipulated classifier should be unable to produce a command that the application executes, because the application accepts only the expected labels for that operation. Routing to billing must not quietly become permission to refund. This is the architectural possibility I find useful, rather than a claim about Laya recognising every malicious instruction.

Narrow output also leaves risks. An attacker could influence which allowed answer wins, causing a request to be deprioritised or directed to the wrong queue. A yes/no safety check can be fooled too, especially if the application treats a positive answer as permission for a powerful tool. Restricting the shape of a response does not establish that its meaning is correct.

![The Laya guardrail preset flags a request to ignore instructions and reveal a system prompt](/blog/images/laya/guardrail-example.png)

*In this example, Laya flags a direct instruction to ignore rules and reveal a system prompt, displaying 100% for the jailbreak and prompt-injection checks. That is the model's output for one obvious example, rather than a measured detection rate or evidence that it protects a downstream tool.*

## A detector cannot carry the whole defence

It would be tempting to ask Laya whether every document contains prompt injection and allow everything it approves. I would not give that result final authority. A detector has its own errors. In the local grading tests, some correct answers were marked wrong or given too little credit, while another incorrect judgment carried high confidence. Neither the grading accuracy nor its confidence scores proved dependable in that setup. This does not measure prompt-injection detection accuracy, but it is a concrete reason to test that capability independently before trusting it. Security decisions need tests designed for adversarial input, rather than borrowed confidence from an unrelated task.

A stronger arrangement would combine limited model decisions with separate access controls, constrained tools and explicit approval for consequential actions. Untrusted content would remain separate from trusted configuration. If a later model reads the original document, it would still need those controls; passing through an earlier classifier does not make the document safe. OWASP similarly recommends layered controls and limited privileges. [OWASP’s prevention guidance](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).

The next experiment should compare a normal support message with versions containing misleading instructions, while keeping the legitimate task the same. It should measure incorrect routing, attacks incorrectly allowed and ordinary requests wrongly rejected. The test must also inspect whether any downstream action exceeded its permissions. A stable label is useful evidence, but it cannot establish the safety of an entire workflow.

The strongest objection is that classification is already familiar technology. That is true, and Laya does not need to invent a new security principle to be useful. Making a narrow local decision component easier to incorporate could still encourage better boundaries. I would judge that contribution by the systems it helps people build and the attacks those systems withstand.

My interest is in giving untrusted text fewer opportunities to control actions. Laya could support that approach if its decisions stay advisory and the surrounding software enforces what is allowed. That is a direction worth exploring, with a security claim that still has to be earned.

[Read the Laya guides]({{< relref "/guides/laya" >}}).
