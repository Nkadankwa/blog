+++
date = '2026-11-28T00:00:00+08:00'
title = 'The rumour that AI has cracked encryption deserves scrutiny'
description = 'Claims of an AI cryptographic breakthrough deserve investigation, careful disclosure and preparation, while the practical threat remains unverified.'
image = '/images/ai-encryption-rumour-editorial.png'
categories = ['My Two Cents']
tags = ['AI', 'Encryption', 'Cybersecurity', 'Privacy']
+++

The suggestion that an AI laboratory may have found a way around encryption's mathematical foundations is unsettling. If such a discovery exists, its consequences would reach far beyond another impressive model release.

The current speculation concerns possible advances in cryptanalysis, the study of defeating cryptographic systems. On November 27, computer scientist Scott Aaronson wrote that he had specific information about an expected theoretical breakthrough, while explicitly separating it from rumours of results that could put deployed systems in immediate danger. His account gives a reason to pay attention, but it does not establish that an AI company can now decrypt ordinary people's protected communications. [Aaronson's November 27 post](https://scottaaronson.blog/?p=10387).

My concern is therefore twofold. A genuine discovery needs a serious response, and a claim this consequential needs more than repetition to become an accepted fact. I would rather see institutions prepare for a change they can explain than watch the public choose between panic and reassurance based on who sounds most certain.

## Update — December 5, 2026 joint statement

Anthropic and OpenAI have now jointly stated that researchers testing their unreleased models independently found mathematical weaknesses in some cryptography used on the internet. The companies say the findings pose no immediate threat to the public, do not affect NIST’s post-quantum standards and are separate from Anthropic’s recent lattice-cryptography papers. They reported the discoveries to the US government and are withholding their methods and exact discovery timelines. Both companies say they are accelerating their own migration to post-quantum cryptography into the first half of 2027, with critical systems moving earlier. [Read the December 5 joint statement](https://www.anthropic.com/news/joint-statement-cryptography).

For me, this changes the discussion: the companies have acknowledged findings, so the story has moved beyond an unnamed rumour. Their statement still does not demonstrate that all encryption has been cracked or that ordinary users’ protected communications can now be decrypted. The argument for preparation is stronger, while the need for independent scrutiny remains. The original November 28 account below explains why those distinctions are important.

## What encryption means

Encryption uses mathematics and a digital key to turn readable information, such as a message or a file, into scrambled data called ciphertext. The right key lets an authorised recipient turn it back into readable information through decryption. Think of it as locking the contents of a digital envelope: someone may intercept the envelope without being able to read what is inside. Strong encryption is designed to make recovering the contents without the key impractical. It cannot protect the message if someone steals the key or controls the device while the message is open. [NIST’s explanation of encryption](https://csrc.nist.gov/glossary/term/encryption).

## What would have to be broken?

The phrase “cracked encryption” bundles several different claims together. A flaw in a particular program, a stolen private key and a new mathematical attack can all expose information, but they tell us different things about whether a cryptographic method remains secure. An attacker who reads data after gaining control of a computer has not necessarily defeated the encryption that protected it in transit or storage.

RSA is one of the systems named in the rumour. An efficient method for factoring the large numbers used in properly generated RSA keys would be a serious threat to RSA. It would not, by itself, demonstrate the same attack against AES, elliptic-curve systems or every other cryptographic construction. Cryptography uses different mathematical assumptions, and even an important theoretical advance needs a practical resource estimate before we know what it makes feasible. [NIST's overview of cryptographic methods and the post-quantum transition](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards).

That is the level of detail I would expect from a credible assessment: which construction is affected, under what conditions, at which key sizes, and with how much computation? A result against a deliberately weakened example could help researchers understand a problem without making a production service vulnerable. Conversely, a result that makes attacks practical against deployed keys would require a very different response. Those distinctions determine who needs to act and what they need to change.

## Secrecy can protect people and still concentrate power

There is a reasonable case for keeping dangerous technical details private while affected organisations prepare. Publishing an immediately usable attack before anyone can respond could increase harm. Independent cryptographers should help assess the finding and coordinate with those affected, so that the discovering company does not become the sole authority on what the public should believe.

The harder question is how to prevent necessary secrecy from becoming indefinite private control. If a small group could defeat protections that everyone else still trusted, the imbalance would be substantial. Ordinary users would continue making decisions based on assurances that the privileged group knew were incomplete. That is a possible consequence of a practical break, rather than an allegation that any laboratory currently has that capability.

I would expect an affected company to involve independent specialists and communicate enough verified information for defenders to make decisions. Exact attack instructions may need to wait. The affected systems, the scope of the risk and the available protective steps should become clear as soon as responsible disclosure permits. A company's reputation for powerful AI should not substitute for external verification of a cryptographic claim.

## Preparation should already be possible

The strongest argument against waiting for proof is that replacing cryptography takes time. Organisations cannot always change a library and consider the work finished; their certificates, protocols, devices and outside providers may all be involved. If a practical attack were confirmed tomorrow, discovering those dependencies for the first time would be a poor starting point.

That is a persuasive reason to prepare. NIST finalised its first three post-quantum standards in August 2024 and urged organisations to begin transitioning. That work predates this rumour. It provides an established basis for migration planning, although resistance to known quantum attacks does not guarantee resistance to every possible new classical mathematical attack. A future finding would still need to be assessed against the actual algorithms involved. [NIST's August 2024 standards announcement](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards).

For service operators, the useful response is to understand where cryptography is used and how it can be replaced when guidance changes. For users, providers should explain what a verified finding means for the products they supply. Vague claims that everything is compromised give people little basis for making a sensible decision, while unsupported promises of complete safety create a different kind of confusion.

I can take the possibility seriously without pretending the rumour has been proved. AI may help uncover important weaknesses, and independent review may reveal that this particular story has a much narrower significance than its headlines suggest. Either outcome deserves an accurate explanation. What I want from the companies building these systems is evidence that can be examined, disclosure that helps people protect themselves, and a clear account of what remains secure. Privacy is too important to leave hanging on an unnamed breakthrough.
