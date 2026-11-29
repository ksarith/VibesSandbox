# Evidence Extraction & Claim Ledger

## When to use
Use when a document, audit, proposal, or agent report contains multiple claims that must be checked, compared, or dispositioned.

## Required inputs
- Source document or report
- Target corpus or authoritative source against which claims may be checked
- Required citation or evidence format, if specified

## Procedure
1. Preserve the source document's identity and provenance.
2. Split compound statements into atomic claims without changing their meaning.
3. Assign stable local identifiers to claims for the duration of the task.
4. For each claim, identify the exact supporting passage, source location, and relevant version or commit.
5. Classify evidence state as Verified, Refuted, Partially Supported, Unverified, or Not Testable.
6. Distinguish direct textual support from interpretation, implication, and external corroboration.
7. Record missing, inaccessible, or ambiguous evidence explicitly.
8. Do not upgrade a claim to Verified solely because it is repeated by multiple agents or documents that share a source.
9. Preserve the original claim alongside any normalized wording.

## Output
A claim ledger with ID, original claim, normalized claim, source, evidence excerpt/location, verification state, rationale, and unresolved dependency.
