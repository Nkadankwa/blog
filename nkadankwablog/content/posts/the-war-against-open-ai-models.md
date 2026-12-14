+++
date = '2026-12-14T00:00:00+08:00'
title = 'The pressure on open AI models puts ordinary users’ control at risk'
description = 'Safety rules should address demonstrated risks without making independent access to AI a privilege reserved for large providers.'
image = '/images/open-models-local-control.png'
categories = ['My Two Cents']
tags = ['Open Models', 'Local AI', 'Privacy', 'Technology Policy']
+++

The debate over open AI models is also a debate over who gets to control a useful piece of software after it reaches the public. Downloadable models allow people to run and adapt AI on their own machines, within the limits of the licence and their hardware. Restrictions on that access therefore reach beyond the companies developing the models: they affect researchers, small developers and ordinary users who want an alternative to a hosted service. Any safety benefit needs to justify what those people would lose.

The pressure is becoming concrete. On December 9, US lawmakers introduced the TRACE Act, H.R. 11301, proposing registration for uploads and downloads of certain models linked to foreign entities of concern, including derivatives. Its scope depends on definitions, thresholds and designations; it is not a blanket rule for every open model. Downloaders would provide identifying contact information, while individual uploaders would provide government identification. The introduced text is a proposal, rather than evidence that these requirements are already in force. [Introduced bill text](https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/html/BILLS-119hr11301ih.htm).

My objection is to allowing access restrictions to become the default answer to AI risk. Calling the dispute a war against open models captures how consequential it feels, but it should not imply that every researcher or policymaker raising safety concerns shares the same motive. The question is whether a restriction meaningfully reduces a demonstrated danger, and whether its cost falls mainly on people trying to use the technology legitimately.

## Access is part of the product

There is an important distinction between open weights and open source. Weights are the learned parameters that let a trained model make predictions. Making them downloadable allows local execution, subject to hardware and licence limits. The Open Source Initiative’s definition goes further, covering freedoms to use, study, modify and share, supported by code and information about training data. A model can be downloadable while imposing restrictions that do not meet that definition. [OSI’s Open Source AI Definition](https://opensource.org/ai/open-source-ai-definition).

That distinction should make us more precise without making downloadable weights seem unimportant. A hosted model can disappear, change behaviour or become too expensive for a particular user. A locally runnable copy offers continuity that an account on someone else’s server cannot guarantee. The practical freedom may be incomplete, but it is still valuable.

It also creates room for independent work. Researchers can investigate behaviour, developers can adapt a model to a narrow task, and users can experiment without sending each request to a remote provider. These benefits do not mean every model is trustworthy or every licence is generous. They mean the ability to inspect and operate a tool should count when policy weighs its costs and benefits.

## The safety argument deserves a serious answer

The strongest argument for restricting powerful model releases is that published weights cannot easily be recalled. A developer may patch its own download, while older copies remain available elsewhere. The International AI Safety Report 2026 identifies this limited ability to control downstream use as a genuine trade-off of open releases. That concern deserves more than a claim that openness automatically fixes every problem. [International AI Safety Report 2026](https://internationalaisafetyreport.org/publication/international-ai-safety-report-2026).

There are also differences among the companies often grouped together in this debate. Anthropic’s July 27 statement explicitly opposed a blanket ban on open-weight models, while supporting safety testing for sufficiently capable models, whether open or closed. I can question the effect of a proposed policy without pretending that this published position says something it does not. [Anthropic’s position](https://www.anthropic.com/news/position-open-weights-models).

What I would expect is a policy that explains the specific capability being controlled, how the control addresses it and what independent evidence supports the threshold. A small model used to organise notes should not inherit the same treatment as a system demonstrated to enable a serious attack simply because both have downloadable files. Larger parameter counts alone also tell users little about the actual risk of a particular deployment.

## Registration creates responsibilities of its own

The TRACE proposal includes limits on use and sale of registration data, security requirements and deletion provisions. Those protections deserve acknowledgement. It also includes upload and download records with times, IP addresses and model identities. Even with limits on their use, gathering those records would create a sensitive account of which tools people obtain. [TRACE Act text, sections 2(b) and 2(f)](https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/html/BILLS-119hr11301ih.htm).

My concern is that institutions could treat collecting this information as a substitute for showing that the collection prevents harm. It may also make compliance easier for a large platform than for a small distributor. That is a policy risk, rather than a measured outcome of legislation that has not yet taken effect. It should be examined before the costs become an accepted condition of participation.

The same scrutiny belongs with commercial licensing. Publishing weights while making independent hosting or modification impractical can preserve dependence under an open label. Users need understandable terms and workable alternatives, rather than a choice between several providers that all retain final control over access.

## Keep local use a meaningful option

Running a model locally will not give everyone the capability of the largest hosted systems. Hardware, power, storage and maintenance still cost money. The benefit is having an option that can be useful on its own terms. My [guide to running AI locally]({{< relref "/guides/running-ai-locally" >}}) starts with that modest goal: download a manageable model, verify that it runs on the computer and check its answers against known examples.

I would support proportionate safeguards tied to credible risks. I also want those safeguards assessed for their effect on competition, privacy and independent research. The ability to run a useful model should remain an ordinary form of computing, with clear responsibilities, rather than become a privilege available only through a small group of approved providers.
