# ICSR Narrative Report

Audit-ready Individual Case Safety Report (ICSR) narratives for 12 fictional,
de-identified cases (SYN-PV-001 to SYN-PV-012), with MedDRA PT/SOC term mapping,
compiled Patient / Reaction / Drug / Reporter sections, and an explicit
completeness register.

## Deliverables
- [`icsr_narrative_report.md`](./icsr_narrative_report.md) — the main report: coding method, MedDRA mapping, narrative writing rules, 12 completed ICSR narratives, completeness audit, data-quality flags, limitations.
- [`meddra_term_mapping.md`](./meddra_term_mapping.md) — standalone PT/SOC mapping table with coding rationale per term.
- [`icsr_field_completeness.md`](./icsr_field_completeness.md) — the supplied field template completed for this dataset.

## Headline findings
- **12 cases, all valid ICSRs on minimum criteria** (identifiable patient,
  identifiable reporter, suspect product, adverse event).
- **8 reaction terms map to 8 distinct MedDRA PTs across 5 SOCs.** No coding
  beyond the specificity of the source was performed.
- **10 of 12 cases are serious** (8 medically important, 2 hospitalisation);
  2 are non-serious.
- **Only 1 case is unexpected** (SYN-PV-008, losartan/fatigue) **and it is
  non-serious.** There is therefore **no serious-and-unexpected case in this
  dataset and no case requiring expedited reporting.**
- **Patient initials are absent in 12 of 12 cases and no receipt date (Day 0)
  exists for any case.** Both are stated as gaps inside each narrative, not
  filled in.
- **Coded rechallenge values have no narrative support in any of the 12 cases** —
  no narrative describes a rechallenge. This is flagged rather than silently
  reported as fact.
- **3 cases show a coded dechallenge that contradicts the narrative outcome**
  (SYN-PV-003, 007, 008).

## Scope
ICSR assembly, MedDRA-style term mapping and narrative compilation only. No
causality assessment, no signal detection, no benefit-risk judgement. Seriousness
is not severity.

## MedDRA caveat
MedDRA is a licensed terminology and the licensed dictionary is not part of the
supplied pack. This report assigns **PT and SOC names** consistent with the
standard hierarchy. It asserts **no 8-digit MedDRA codes**, because those cannot
be verified without the licensed dictionary.

## Limitations
No receipt dates, no treatment dates, no medical history, no reaction description
beyond the term, no laboratory data, no reporter identity, no country, and 5 of 12
cases have unknown sex.

All cases and identifiers are fictional. Not clinical care, not a regulatory submission.
