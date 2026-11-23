+++
date = "2026-11-23T00:00:00+08:00"
title = "Laya has the kind of potential I want to see but it is not there yet"
description = "A successful local classification is encouraging; dependable decisions need much more testing."
image = "/images/laya-decision-editorial.png"
categories = ["My Two Cents"]
tags = ["Laya", "Local AI", "AI Evaluation"]
+++

I like the idea of local AI that has a clear job. A system that reads a request and returns a useful decision could fit into the small workflows I want to build without turning every step into a conversation. What interests me about Laya is that practical ambition, although my early results give me reasons to be cautious about how much responsibility to give it.

My Windows setup runs a local decision engine with a browser interface. Given text, a question and possible answers, it returns structured choices or scores. In a support-routing test, the request “I was charged twice. Please refund the duplicate payment” went to billing, with a returned probability of 96.35%. Technical received 1.99% and sales 1.65%. That was a real classification through the local API, rather than a screen that merely showed the server had started. The [project guide]({{< relref "/guides/laya/project-guide" >}}) includes the result and the setup.

That is a promising beginning. It shows that the installed model can do something useful with an ordinary request. It does not tell me how consistently it will handle mixed requests, unclear wording or information that falls outside the choices. My position is that Laya deserves further experimentation, while the current evidence supports a much smaller role than its potential suggests.

## Useful work can be quite narrow

A support system often needs to decide which queue receives a message before anyone writes a reply. A document workflow may need to decide whether a page is relevant before passing it to another tool. Those decisions have clear outputs and can be checked against examples. Laya’s choice, score and yes/no interfaces make that kind of separation possible in the documented setup.

That appeals to me because the surrounding application can remain understandable. It receives a label, checks whether that label is allowed, and decides what happens next. The model need not write the whole workflow. Developers still have to design the categories carefully: forcing every message into billing, technical or sales will produce an answer even when none of those departments fits well.

Local execution is another attraction. The tested inference runs on the computer with cached model files. Initial downloads still need connectivity, and a workflow that fetches websites or calls other services has its own data paths. The useful question is which information actually leaves the machine, rather than whether the interface happens to open at a local address.

![Laya's combined playground with workflow inputs, typed questions and returned decisions](/blog/images/laya/combined-workflow-detail.png)

*The combined request returns decisions for several workflows in the same interface. This is a different request from the single billing test above; its percentages and round-trip time describe that displayed run.*

## The difficult part comes after the demonstration

The exam-grading experiment exposed the gap. Some correct answers were marked wrong or given too little credit, even when the answer fields contained the reference text. In the reference-filled run, the interface awarded only 15 of the available 22 marks. A separate incorrect objective judgment came with roughly 92% reported confidence. For this setup, neither the grading decisions nor the confidence scores are dependable enough to accept without independent checking. The routing result still shows potential, but that potential should not be confused with reliable accuracy.

Before relying on it for routing, I would want a labelled set of realistic requests, including messages about several problems at once and cases that should go to a person. Testing should show which errors occur and what they cost. Sending a refund request to the wrong team is inconvenient; automatically refusing a legitimate refund would carry a different consequence. The acceptable level of automation should follow that difference.

There is a fair objection here: an early local experiment cannot establish the limits of a whole project. Better criteria, a different checkpoint or task-specific evaluation may improve results. That is a reason to continue testing, though it does not make the present output dependable by assumption. The [model explanation]({{< relref "/guides/laya/how-it-works" >}}) keeps those distinctions clear.

I want Laya to succeed as a practical component that earns a place through measured results. For now, I would use it where mistakes remain visible and reversible, keeping consequential decisions under review. Its potential is worth taking seriously enough to test properly.

[Read the Laya guides]({{< relref "/guides/laya" >}}).
