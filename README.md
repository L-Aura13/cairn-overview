# cairn-overview
# CAIRN — Case Analysis and Intelligent Resolution Network

**A transparent record-matching engine for missing and unidentified person identification.**

CAIRN cross-references missing-person and unidentified-remains records across
fragmented public databases (NamUs, the Doe Network, and archived public
records) to surface candidate matches as ranked, explained leads for human
review. It is built to tolerate the human error that defeats exact-match
systems — a name misspelled by one letter, a placeholder date, a miscoded
demographic field — the kinds of errors that leave people unidentified for
years or decades.

## Approach

- Seven weighted, error-tolerant matching signals (fuzzy name, distinguishing
  marks, dates, geography, age, build, race), each scored softly rather than
  vetoed on a single field.
- Every match score decomposes into plain-language reasoning — no black box,
  as required for forensic use.
- A confidence tier flags when a score rests only on circumstantial data.
- Every output is a lead for human verification and official submission.
  The system contacts no families and asserts no conclusions.

## Validation

CAIRN has been validated retrospectively against **48 confirmed-solved cases**,
spanning four to forty-two years to their real-world resolution. In blind
ranking tests the true match is ranked first; each case scores consistently
with its available evidence. The work has documented two hard-filter failure
modes and several systematic data-quality patterns, and has recovered official
records deleted from public databases after case resolution.

A complete working preprint is available for review on request.

## Focus

A priority extension targets the highest-stakes subset: unidentified victims
of homicide, where delayed identification is also delayed investigation.

## Status

Independent computational forensic science research. The matching engine itself
is maintained in a private repository; methodology and results are documented
in the working paper and available for review on request.

---

*Principal researcher: Laura Innis Yaldo — MS Biology; doctoral coursework in
Microbiology & Molecular Cell Sciences (forensic concentration), University of
Memphis; former Research Assistant, Center for AIDS Research (CFAR).*
