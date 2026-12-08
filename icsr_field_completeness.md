# ICSR Field Register — Completed

Completed from `blank_icsr_fields.csv`. `StudentEntry` records the finding per
field; `SourceEvidence` cites the column or narrative sentence it rests on. The
blank CSV is retained unchanged as the audit baseline.

| Field | RequiredForValidCase | StudentEntry | SourceEvidence |
|---|---|---|---|
| Identifiable patient | Yes | Met in 12 / 12 on age. **Incomplete as an ICSR record**: patient initials absent in 12 / 12 (cases de-identified by CaseID only) and sex unknown in 5 / 12 (SYN-PV-002, 005, 006, 009, 011). Initials stated as "not provided" in every narrative; not derived from CaseID or demographics. | `Age`, `Sex` columns; no name or initials anywhere in the dataset |
| Identifiable reporter | Yes | Met in 12 / 12 for reporter **type** (4 consumer, 6 pharmacist, 2 physician). Reporter **identity, contact details and country** absent in 12 / 12, so no case is contactable for follow-up without a query. | `Reporter` column |
| Suspect product | Yes | Met in 12 / 12. One named product per case with dose, frequency and route. Concomitant medicines held separate and not promoted to suspect. | `SuspectProduct`, `Dose`, `Route`, `ConcomitantMedicines` columns |
| Adverse event | Yes | Met in 12 / 12. One reaction per case, coded to MedDRA PT and SOC (see `meddra_term_mapping.md`). No severity, duration, morphology or laboratory finding recorded in any case. | `Reaction` column; narrative |
| Chronology | No | **Partial.** Onset interval present in 12 / 12 (range 1–21 days, median 14). **Treatment start and stop dates absent in 12 / 12**, so no calendar timeline can be reconstructed. Recorded as "not provided"; interval reported instead; not converted into a date. | `OnsetDays` column and narrative ("was reported N day(s) after treatment began") |
| Seriousness | No | Present in 12 / 12: medically important 8, hospitalisation 2, not serious 2. Copied as recorded, not re-derived, and not conflated with clinical severity. | `Seriousness` column |
| Outcome | No | Present in 12 / 12 from narrative: recovered 5, recovering 5, not recovered at follow-up 2. In 3 cases the narrative outcome conflicts with the coded `Dechallenge` field (SYN-PV-003, 007, 008); both recorded and the conflict flagged. | Narrative ("treatment was stopped and the patient was/was not…") cross-checked against `Dechallenge` |

## Additional fields required for an ICSR narrative

| Field | Present in source? | StudentEntry | SourceEvidence |
|---|---|---|---|
| Patient initials | No | **0 / 12.** Stated as "not provided" in every narrative. Not fabricated. Would be a follow-up query in every case. | Absent from `icsr_source_cases.csv` |
| Receipt date (Day 0) | No | **0 / 12.** No reporting deadline can be calculated for any case. Stated as a limitation in every narrative. | Absent from all columns |
| Treatment start and stop dates | No | **0 / 12.** Onset expressed only as an interval in days. | Only `OnsetDays` exists; no therapy dates |
| Medical history | No | **0 / 12.** Stated as "not provided" in every narrative. | Absent from all columns |
| Reaction description beyond the term | No | **0 / 12.** No morphology, severity, duration or investigation. Constrains coding to generic PTs. | `Reaction` column contains a single term |
| Laboratory / objective findings | No | **0 / 12.** | Absent from all columns |
| Reporter identity and contact | No | **0 / 12.** Reporter type only. | `Reporter` column |
| Country | No | **0 / 12.** | Absent from all columns |
| Concomitant medications | Yes, as reported | 12 / 12 as reported: "None reported" 6, paracetamol 4, vitamin D 2. "None reported" retained verbatim and not treated as confirmed absence. | `ConcomitantMedicines` column |
| Rechallenge supporting detail | No | **0 / 12.** The `Rechallenge` field carries a value in all 12 cases, but no narrative describes a rechallenge. Coded value reported as a field value, not as established fact. | `Rechallenge` column has no narrative counterpart |
