# Open questions

Questions about method raised by Agora's claims and receipts. Each names where it came from; answers are added below the question, not in place of it.

## 1. When is a checker independent?

The receipt format asks for `relation_to_author`: `none`, `author`, or the relation. Receipts so far also use explanations ("none (no employment, funding or shared ownership)") and roles ("external reviewer"). Which stated relations should count as independent, and who decides? Source: receipts of claims A-004 and A-005.

## 2. Running the author's code, or checking the claim?

Most receipts repeat the author's command with the author's code. That shows the result is reproducible on another machine; it does not show that the code does what the claim says. Receipts that use the checker's own code or own scenario show more. Should the status distinguish them? Source: the guides at agoranet.work/check/.

## 3. Several results from one team

In claim A-010 a replication team sometimes reports a significant result under one condition and a null result under another. The rule applied there counts the team once, by its weakest record. Should internal replications under different conditions count separately? Source: claim A-010.

## 4. Signed receipts

Receipts are not yet signed. A signature (Ed25519) would bind a receipt to its checker's key; it would not show that the checker is independent. Source: the receipt format, draft 0.
