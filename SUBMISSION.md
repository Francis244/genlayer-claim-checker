# GenLayer Portal Builder Submission — copy/paste fields

Contribution type: Builder → Projects (20–4,000 pts, 2 spots left this week at check time)

## Title
ClaimCheck — AI claim verifier Intelligent Contract

## Short description
ClaimCheck lets anyone submit a claim and a source link. GenLayer validators fetch the source, judge it with an LLM, and store one agreed verdict on-chain: SUPPORTED, REFUTED, or UNCLEAR.

## Long description
ClaimCheck is a simple, reusable GenLayer Intelligent Contract for fact-checking. A user submits a short claim and a public source URL. The contract fetches the source page, asks an LLM whether the source supports or refutes the claim, and validators independently repeat the check before one label is stored on-chain: SUPPORTED, REFUTED, or UNCLEAR.

This shows why GenLayer is different: a normal smart contract cannot read web pages or understand language, but an Intelligent Contract can — with validator consensus. Returning one small label instead of free text makes consensus practical. Safety guards include claim/URL validation, page truncation, prompt-injection instructions, and rejection of off-list LLM labels.

The repo includes the full contract, deploy steps for GenLayer Studio, method list, and an example check. It is educational and reusable for news checking, research claims, school work, and community moderation.

## Links
- GitHub repo: https://github.com/Francis244/genlayer-claim-checker
- Contract file: https://github.com/Francis244/genlayer-claim-checker/blob/main/contracts/claim_check.py
- GenLayer Studio: https://studio.genlayer.com/contracts

## Category / tags (if asked)
Intelligent Contracts, AI, fact-checking, web access, LLM, education

## What was built
- Python Intelligent Contract (`gl.Contract`) with web fetch + LLM judgement
- Leader/validator non-deterministic consensus pattern
- On-chain storage of last claim, source, verdict, and total checks
- README with Studio deploy steps and example

## Notes for reviewer
Not yet deployed on-chain at submission-prep time. Deploy in Studio (no constructor args), then add contract address to README/submission if the form asks for it.
Example: claim "GenLayer Intelligent Contracts are written in Python", source https://docs.genlayer.com/FAQ → expected SUPPORTED.
