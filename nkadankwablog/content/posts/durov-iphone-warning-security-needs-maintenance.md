+++
date = '2026-11-30T00:00:00+08:00'
title = 'Pavel Durov’s iPhone warning is a reminder that security needs maintenance'
description = 'Telegram’s warning about outdated iPhones deserves attention, alongside clearer evidence and better support for keeping devices protected.'
image = '/images/durov-iphone-warning-editorial.png'
categories = ['My Two Cents']
tags = ['Privacy', 'Cybersecurity', 'iPhone', 'Telegram']
+++

A phone holds enough of a person's life that this is a reasonable expectation, particularly when the manufacturer makes privacy part of its appeal. What worries me is how easily confidence in a product can turn into the assumption that it will remain safe without maintenance.

On November 27, Pavel Durov warned that iPhone users were being hacked and said Telegram was alerting people running older versions of iOS. He described the attacks as happening “on a massive scale” and said opening a website could be enough to compromise a vulnerable phone. His warning did not identify a particular exploit, give an affected-version cutoff or provide a count of compromised devices. The useful action was to update; the scale he described remains an attributed claim. [TechSpot's November 29 account of Durov's warning](https://www.techspot.com/news/114744-outdated-iphones-can-hacked-visiting-compromised-websites-telegram.html).

I think the warning is worth taking seriously, while its limits deserve equal clarity. The underlying type of attack is documented independently of Durov. What should follow is a clearer understanding of why updates matter and who is responsible for getting them onto people's devices. A frightening notification is useful only if it helps someone make a better decision.

## A website can be more than a phishing page

Many familiar warnings focus on what a person is persuaded to do: enter a password, approve a payment or install something suspicious. A browser exploit changes that situation. A page can contain code that abuses a flaw in the software displaying it, and a chain of flaws can let an attacker move beyond the browser's protections. The person need not knowingly install a malicious app for the attempt to begin.

Google's threat researchers documented DarkSword on March 18, describing an iOS exploit chain used by several actors. Their analysis covered attacks against iOS 18.4 through 18.7 and said the vulnerabilities had been patched by iOS 26.3. Those are details of that documented chain, rather than proof that DarkSword is the specific cause of Telegram's November warning. [Google Threat Intelligence Group's analysis](https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain).

More recently, Confiant's November 20 report described MoldyRoost, an operation distributing iPhone exploit kits through malicious advertising. The researchers said loading an ad's landing page on a vulnerable iPhone could trigger an infection attempt without a separate download. They identified more than 480 associated advertising domains between May 12 and November 17, with targeting across more than 47 countries. Those figures describe infrastructure and targeting, not a verified total of infected phones. [Confiant's MoldyRoost research](https://blog.confiant.com/p/moldyroost-a-malvertising-machine).

This is why advice to be careful online needs to be accompanied by maintained software. People can make sensible decisions and still encounter a compromised page or a deceptive advertisement. Security should account for that exposure, rather than assume that every successful attack begins with an obviously reckless choice.

## Reputation cannot install a patch

Apple itself has acknowledged web-based attacks against outdated iOS versions. Its support guidance explains that malicious links or compromised websites can put data at risk and that updates address the reported vulnerabilities. That guidance concerns the attacks it describes; it is not a promise that an updated phone can never be compromised by any future flaw. [Apple's guidance on protection from web attacks](https://support.apple.com/en-au/126776).

The distinction is useful because two reactions can lead people in the wrong direction. One is assuming that an iPhone's reputation removes the need to update. The other is treating the existence of a vulnerability as proof that the platform's protections have no value. Security involves finding defects, fixing them and getting those fixes to users. Its quality depends partly on how effectively that process works over time.

I would judge that process by how clearly a company identifies security updates, how long it supports existing devices and how easily people can stay protected. A phone that still performs everyday tasks should not become a mystery to its owner when security support changes. People need to know whether their device can receive the relevant fix and what their options are if it cannot.

## Warnings should leave people informed

Telegram deserves credit for putting an actionable reminder in front of users who may have postponed an update. A message inside an app can reach someone who will never read a vulnerability report. It also makes sense to warn before every detail of an attack can be published, particularly when delay could leave people exposed.

That is the strongest case for Durov's blunt wording. Still, a warning about an outdated operating system should make clear that it is identifying a risk condition, rather than diagnosing an infection. Receiving the alert does not establish that someone has read the recipient's messages or stolen their accounts. Explaining that difference would help users act without assuming the worst has already happened.

The practical route is to open the phone's own Settings, choose General and Software Update, and check the update offered for that device. Apple's security release list provides the accompanying reference. Using the built-in update process also avoids turning an alarming message into a reason to trust an unfamiliar download. [Apple's security releases](https://support.apple.com/en-us/100100).

Keeping software current is not entirely frictionless. Updates need time, storage and a restart, and users may worry about changes to performance or familiar behaviour. Companies should reduce that burden and explain the security purpose clearly. Responsibility belongs with users who can install available fixes, but it also belongs with the organisations deciding how those fixes are delivered and how long they remain available.

Durov's warning is a useful reminder that a secure device is something maintained over time. I want warnings that help people understand their actual exposure, and manufacturers that make the protective action straightforward. Trust in a phone should rest on that continuing work, rather than on the belief that its brand makes ordinary security maintenance optional.
