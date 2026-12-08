# Completed ICSR Narrative Report
## 12 cases (SYN-PV-001 to SYN-PV-012)

**Repository:** icsr-narrative-report
**Analyst:** Jeremy Samuel Titus
**Date:** 7<sup>th</sup> December 2026
**Standard:** ICH E2B(R3) data-element structure; ICH E2D validity criteria;
MedDRA term hierarchy for coding
**Disclaimer:** All cases and identifiers are fictional. This is educational
analysis, not clinical care and not a regulatory submission. No causality
assessment has been performed.

---

## 0. Glossary

| Term | Meaning as used here |
|---|---|
| ICSR | Individual Case Safety Report — one report about one patient. |
| ICSR narrative | The chronological clinical story accompanying the structured data. |
| Audit-ready | Every statement traceable to source; every gap stated, not glossed. |
| MedDRA | Medical Dictionary for Regulatory Activities — the standard adverse-event vocabulary. |
| PT (Preferred Term) | The level at which cases are coded; one specific clinical concept. |
| SOC (System Organ Class) | The broad body-system grouping; 27 exist. Used for counting. |
| Verbatim term | Exactly what the reporter wrote, unedited. |
| Coded term | The MedDRA PT that the verbatim term maps to. |
| Multiaxial | A PT may belong to more than one SOC; one primary SOC is used for counting. |
| Primary SOC | The single SOC assigned for counting purposes, to avoid double counting. |
| ICH E2B(R3) | International standard for electronic ICSR transmission. |
| ICH E2D | Guideline defining what a valid ICSR requires. |
| ICH E2A | Guideline defining seriousness criteria and expedited reporting. |
| Valid ICSR | Meets four minimum criteria: identifiable patient, identifiable reporter, suspect product, adverse event. |
| Day 0 | Date of receipt of the four minimum criteria; the reporting clock starts here. |
| Seriousness | Regulatory category (death, life-threatening, hospitalisation, disability, congenital anomaly, medically important). Not severity. |
| Expectedness | Whether the reaction is listed in the Reference Safety Information. |
| Causality-neutral language | Prose that reports events without asserting the drug caused them. |

---

## 1. Objective

Extract key clinical narrative events from each case, map the adverse-event
description to MedDRA Preferred Term and System Organ Class, compile the Patient,
Reaction, Drug and Reporter sections, and finalise an audit-ready ICSR narrative.

## 2. Data source and a discrepancy to note

`icsr_source_cases.csv` contains **12 case records**, SYN-PV-001 to SYN-PV-012.
`synthetic_coding_reference.csv` provides the Reference Safety Information
(seven products with their reaction listed as Known; Losartan/fatigue listed as
Unexpected, all against Synthetic Core Data Sheet v1.0). `blank_icsr_fields.csv`
supplies the seven-field validity template.

The task brief refers to "case summary" in the singular. **The dataset contains 12
cases.** This report covers all 12. Selecting one would discard 11 valid ICSRs;
the brief does not state a selection rule, so classifying all 12 is the defensible
response and the discrepancy is recorded rather than resolved silently.

## 3. MedDRA coding method — and its limits

**What was done:**
1. Took the verbatim reaction term from the `Reaction` column, unedited.
2. Assigned the MedDRA Preferred Term that the verbatim term maps to.
3. Assigned the primary SOC for that PT, and noted secondary SOCs where the term
   is multiaxial.
4. Coded to the **most specific PT the data supports, and no more specific**.
   Where the reporter gave only a generic term, a generic PT was used.
5. Recorded the coding rationale for every term in
   [`meddra_term_mapping.md`](./meddra_term_mapping.md).

**What was not done, and why:**

MedDRA is a **licensed terminology**. The licensed dictionary is not part of the
supplied pack. This report therefore assigns **PT and SOC names** — which are
stable, publicly documented terms in the standard hierarchy — and asserts **no
8-digit MedDRA codes**. Codes cannot be verified without the licensed dictionary,
and writing plausible-looking codes would be fabrication of exactly the kind the
pack warns against.

A real submission would code against a licensed MedDRA version, record the version
number, and use the assigned codes in the electronic message. This report records
the term-level assignments and states that limitation explicitly.

**Term normalisation example.** The source uses "Peripheral oedema". The MedDRA PT
is **Oedema peripheral** — word order reversed. This is a genuine normalisation,
not a synonym swap, and is noted per case.

## 4. MedDRA PT and SOC mapping

| Case | Verbatim term (source) | MedDRA PT | Primary SOC | Secondary SOC | Coding rationale |
|---|---|---|---|---|---|
| SYN-PV-001 | Rash | Rash | Skin and subcutaneous tissue disorders | — | Generic term only; no morphology described, so a specific PT (e.g. Rash maculo-papular) would not be supported. |
| SYN-PV-002 | Myalgia | Myalgia | Musculoskeletal and connective tissue disorders | — | Direct match; verbatim term is itself a PT. |
| SYN-PV-003 | Nausea | Nausea | Gastrointestinal disorders | — | Direct match; verbatim term is itself a PT. |
| SYN-PV-004 | Peripheral oedema | **Oedema peripheral** | General disorders and administration site conditions | Vascular disorders | Normalised word order. Multiaxial; primary SOC assigned by MedDRA, not by the analyst. |
| SYN-PV-005 | Tendon pain | Tendon pain | Musculoskeletal and connective tissue disorders | — | Direct match; verbatim term is itself a PT. Not upgraded to Tendinitis, which would require inflammation documented clinically. |
| SYN-PV-006 | Dizziness | Dizziness | Nervous system disorders | Ear and labyrinth disorders | Direct match. Not coded as Vertigo, which requires a rotational component that is not described. |
| SYN-PV-007 | Headache | Headache | Nervous system disorders | — | Direct match; verbatim term is itself a PT. |
| SYN-PV-008 | Fatigue | Fatigue | General disorders and administration site conditions | — | Direct match; verbatim term is itself a PT. Not coded as Asthenia, which is a distinct PT. |
| SYN-PV-009 | Rash | Rash | Skin and subcutaneous tissue disorders | — | As SYN-PV-001. |
| SYN-PV-010 | Myalgia | Myalgia | Musculoskeletal and connective tissue disorders | — | As SYN-PV-002. |
| SYN-PV-011 | Nausea | Nausea | Gastrointestinal disorders | — | As SYN-PV-003. |
| SYN-PV-012 | Peripheral oedema | **Oedema peripheral** | General disorders and administration site conditions | Vascular disorders | As SYN-PV-004. |

**Distinct PTs: 8** (Rash, Myalgia, Nausea, Oedema peripheral, Tendon pain,
Dizziness, Headache, Fatigue).
**Distinct primary SOCs: 5** (Skin and subcutaneous tissue disorders;
Musculoskeletal and connective tissue disorders; Gastrointestinal disorders;
General disorders and administration site conditions; Nervous system disorders).

**Three coding decisions worth defending:**
- **Rash, not a specific rash PT.** No morphology is described anywhere. Coding to
  "Rash maculo-papular" or "Rash erythematous" would manufacture clinical detail.
- **Tendon pain, not Tendinitis.** Tendon pain is a symptom. Tendinitis is
  inflammation, which requires a clinical or imaging finding that is not recorded.
- **Dizziness, not Vertigo.** Vertigo is a specific rotational sensation. The
  source says only "dizziness".

## 5. Narrative writing rules applied

| Rule | Application in this report |
|---|---|
| Third person, past tense | "The patient received…", "Rash was reported…" |
| Chronological | Drug and indication → onset → action taken → outcome → gaps |
| Causality-neutral | "was reported after", never "was caused by"; no "suggests", "consistent with", "likely" |
| Abbreviations expanded at first use | GORD, T2DM, OCD spelled out |
| Unknowns stated explicitly | "Medical history: not provided" in every narrative |
| No identifiers | No names, initials, dates of birth or locations |
| Source attribution for coded fields | "Dechallenge was recorded as negative" — distinguishing the field from the narrative |
| No interpretation | No severity grading, no causality opinion, no clinical inference |

## 6. The four ICSR sections — what each contains

| Section | Contents in this report | Deliberately absent |
|---|---|---|
| **Patient** | Age, sex (or "unknown"), initials status, medical history status | Any identifier |
| **Reaction** | Verbatim term, coded PT and SOC, onset interval, course, outcome, seriousness, expectedness | Causality opinion, severity grade |
| **Drug** | Suspect product, dose, frequency, route, indication, therapy dates, concomitant medicines, dechallenge, rechallenge | Causality opinion, comparative commentary |
| **Reporter** | Reporter type, receipt date status | Reporter name and contact |

## 7. Completed ICSR narratives

Each narrative is self-contained and audit-ready. Where a field is absent, the
narrative says so.

---

### SYN-PV-001 — Amoxicillin / Rash

**Patient.** A 30-year-old male patient. Patient initials not provided; the case is
de-identified by CaseID only. Medical history not provided.

**Reaction.** Rash, reported 17 days after treatment began. Coded to MedDRA PT
**Rash**, primary SOC **Skin and subcutaneous tissue disorders**. No morphology,
distribution, severity, duration or laboratory investigation was recorded. The
reaction was classified as serious — medically important (ICH E2A criterion 6) —
and as expected (Known) against Synthetic Core Data Sheet v1.0.

**Drug.** Amoxicillin 250 mg three times daily, oral, for respiratory tract
infection. Therapy start and stop dates not provided. Treatment was stopped.
Dechallenge was recorded as negative. Rechallenge was recorded as positive,
although no rechallenge is described in the source narrative. Concomitant
medicines: none reported.

**Reporter.** Consumer. Reporter identity, contact details and country not
provided. Case receipt date (Day 0) not provided, so the reporting clock cannot be
calculated.

**Outcome.** Not recovered at follow-up.

**Data flags.** The coded rechallenge value (positive) has no narrative support.
The coded dechallenge (negative) is consistent with the narrative outcome (not
recovered).

---

### SYN-PV-002 — Atorvastatin / Myalgia

**Patient.** A 36-year-old patient. Sex not recorded. Patient initials not
provided. Medical history not provided.

**Reaction.** Myalgia, reported 1 day after treatment began. Coded to MedDRA PT
**Myalgia**, primary SOC **Musculoskeletal and connective tissue disorders**. No
muscle enzyme levels, anatomical location, severity or functional impact recorded.
Classified as non-serious and as expected (Known) against the reference safety
information.

**Drug.** Atorvastatin 10 mg once daily, oral, for cardiovascular risk reduction.
Therapy start and stop dates not provided. Treatment was stopped. Dechallenge was
recorded as unknown. Rechallenge was recorded as negative, although no rechallenge
is described in the source narrative. Concomitant medicines: none reported.

**Reporter.** Pharmacist. Identity, contact details and country not provided.
Receipt date not provided.

**Outcome.** Recovered.

**Data flags.** The dechallenge field is "unknown" while the narrative states
recovery — the field and the narrative do not contradict, but the field omits
information the narrative contains. The coded rechallenge (negative) has no
narrative support.

---

### SYN-PV-003 — Metformin / Nausea

**Patient.** A 34-year-old female patient. Patient initials not provided. Medical
history not provided.

**Reaction.** Nausea, reported 13 days after treatment began. Coded to MedDRA PT
**Nausea**, primary SOC **Gastrointestinal disorders**. No frequency, duration,
severity or evidence of dehydration recorded. Classified as serious —
hospitalisation (ICH E2A criterion 3) — and as expected (Known).

**Drug.** Metformin 500 mg twice daily, oral, for type 2 diabetes mellitus (T2DM).
Therapy dates not provided. Treatment was stopped. Dechallenge was recorded as
negative. Rechallenge was recorded as negative, although no rechallenge is
described in the source narrative. Concomitant medicines: vitamin D.

**Reporter.** Consumer. Identity, contact details and country not provided.
Receipt date not provided.

**Outcome.** Recovered.

**Data flags.** **Conflict:** dechallenge is recorded as negative, but the narrative
states the patient recovered after treatment was stopped. Both are reported; the
conflict is not resolved by assumption.

---

### SYN-PV-004 — Amlodipine / Peripheral oedema

**Patient.** A 61-year-old male patient. Patient initials not provided. Medical
history not provided.

**Reaction.** Peripheral oedema, reported 21 days after treatment began. Coded to
MedDRA PT **Oedema peripheral** (word order normalised from the verbatim term),
primary SOC **General disorders and administration site conditions**, secondary SOC
**Vascular disorders**. No anatomical distribution, severity, or evidence of
cardiac, renal or hepatic contribution recorded. Classified as serious — medically
important (criterion 6) — and as expected (Known).

**Drug.** Amlodipine 5 mg once daily, oral, for stable angina. Therapy dates not
provided. Treatment was stopped. Dechallenge was recorded as positive. Rechallenge
was recorded as negative, although no rechallenge is described in the source
narrative. Concomitant medicines: none reported.

**Reporter.** Pharmacist. Identity, contact details and country not provided.
Receipt date not provided.

**Outcome.** Recovered.

**Data flags.** Dechallenge (positive) and narrative outcome (recovered) are
consistent. The coded rechallenge (negative) has no narrative support.

---

### SYN-PV-005 — Ciprofloxacin / Tendon pain

**Patient.** A 33-year-old patient. Sex not recorded. Patient initials not
provided. Medical history not provided.

**Reaction.** Tendon pain, reported 15 days after treatment began. Coded to MedDRA
PT **Tendon pain**, primary SOC **Musculoskeletal and connective tissue disorders**.
No tendon site, imaging, or evidence of rupture recorded; not coded to Tendinitis
because inflammation is not documented. Classified as serious — medically
important (criterion 6) — and as expected (Known).

**Drug.** Ciprofloxacin 500 mg twice daily, oral, for infectious diarrhoea.
Therapy dates not provided. Treatment was stopped. Dechallenge was recorded as
unknown. Rechallenge was recorded as not done. Concomitant medicines: none
reported.

**Reporter.** Pharmacist. Identity, contact details and country not provided.
Receipt date not provided.

**Outcome.** Not recovered at follow-up.

**Data flags.** No rechallenge was performed, which is consistent with the
narrative. The dechallenge field is "unknown" while the narrative states the
patient had not recovered.

---

### SYN-PV-006 — Sertraline / Dizziness

**Patient.** A 31-year-old patient. Sex not recorded. Patient initials not
provided. Medical history not provided.

**Reaction.** Dizziness, reported 3 days after treatment began. Coded to MedDRA PT
**Dizziness**, primary SOC **Nervous system disorders**, secondary SOC **Ear and
labyrinth disorders**. Not coded to Vertigo because no rotational component is
described. Classified as serious — medically important (criterion 6) — and as
expected (Known).

**Drug.** Sertraline 100 mg once daily, oral, for depression. Therapy dates not
provided. Treatment was stopped. Dechallenge was recorded as positive. Rechallenge
was recorded as not done. Concomitant medicines: paracetamol.

**Reporter.** Physician. Identity, contact details and country not provided.
Receipt date not provided.

**Outcome.** Recovering.

**Data flags.** Dechallenge (positive) and narrative outcome (recovering) are
consistent. No rechallenge performed.

---

### SYN-PV-007 — Omeprazole / Headache

**Patient.** A 63-year-old male patient. Patient initials not provided. Medical
history not provided.

**Reaction.** Headache, reported 16 days after treatment began. Coded to MedDRA PT
**Headache**, primary SOC **Nervous system disorders**. No severity, frequency,
duration or analgesic requirement recorded. Classified as serious — medically
important (criterion 6) — and as expected (Known).

**Drug.** Omeprazole 20 mg once daily, oral, for gastro-oesophageal reflux disease
(GORD). Therapy dates not provided. Treatment was stopped. Dechallenge was recorded
as negative. Rechallenge was recorded as negative, although no rechallenge is
described in the source narrative. Concomitant medicines: paracetamol.

**Reporter.** Consumer. Identity, contact details and country not provided.
Receipt date not provided.

**Outcome.** Recovered.

**Data flags.** **Conflict:** dechallenge is recorded as negative, but the narrative
states the patient recovered after treatment was stopped. The coded rechallenge
(negative) has no narrative support.

---

### SYN-PV-008 — Losartan / Fatigue

**Patient.** A 36-year-old male patient. Patient initials not provided. Medical
history not provided.

**Reaction.** Fatigue, reported 2 days after treatment began. Coded to MedDRA PT
**Fatigue**, primary SOC **General disorders and administration site conditions**.
Not coded to Asthenia, which is a distinct PT with different specificity. No
functional impact, severity or laboratory investigation recorded. Classified as
**non-serious** and as **unexpected** against the reference safety information,
which lists fatigue as Unexpected for losartan.

**Drug.** Losartan 50 mg once daily, oral, for diabetic nephropathy. Therapy dates
not provided. Treatment was stopped. Dechallenge was recorded as negative.
Rechallenge was recorded as not done. Concomitant medicines: paracetamol.

**Reporter.** Pharmacist. Identity, contact details and country not provided.
Receipt date not provided.

**Outcome.** Recovering.

**Data flags.** **Conflict:** dechallenge is recorded as negative, but the narrative
states the patient was recovering after treatment was stopped. No rechallenge
performed. This is the dataset's only unexpected case; it is non-serious.

---

### SYN-PV-009 — Amoxicillin / Rash

**Patient.** A 78-year-old patient. Sex not recorded. Patient initials not
provided. Medical history not provided.

**Reaction.** Rash, reported 7 days after treatment began. Coded to MedDRA PT
**Rash**, primary SOC **Skin and subcutaneous tissue disorders**. No morphology,
distribution, mucosal involvement or severity recorded. Classified as serious —
medically important (criterion 6) — and as expected (Known).

**Drug.** Amoxicillin 500 mg three times daily, oral, for respiratory tract
infection. Therapy dates not provided. Treatment was stopped. Dechallenge was
recorded as positive. Rechallenge was recorded as not done. Concomitant medicines:
vitamin D.

**Reporter.** Physician. Identity, contact details and country not provided.
Receipt date not provided.

**Outcome.** Recovering.

**Data flags.** Dechallenge (positive) and narrative outcome (recovering) are
consistent. No rechallenge performed.

---

### SYN-PV-010 — Atorvastatin / Myalgia

**Patient.** A 57-year-old female patient. Patient initials not provided. Medical
history not provided.

**Reaction.** Myalgia, reported 21 days after treatment began. Coded to MedDRA PT
**Myalgia**, primary SOC **Musculoskeletal and connective tissue disorders**. No
creatine kinase or other muscle enzyme level, anatomical location or functional
impact recorded. Classified as serious — hospitalisation (criterion 3) — and as
expected (Known).

**Drug.** Atorvastatin 10 mg once daily, oral, for cardiovascular risk reduction.
Therapy dates not provided. Treatment was stopped. Dechallenge was recorded as
unknown. Rechallenge was recorded as negative, although no rechallenge is described
in the source narrative. Concomitant medicines: paracetamol.

**Reporter.** Pharmacist. Identity, contact details and country not provided.
Receipt date not provided.

**Outcome.** Recovered.

**Data flags.** The dechallenge field is "unknown" while the narrative states
recovery. The coded rechallenge (negative) has no narrative support.

---

### SYN-PV-011 — Metformin / Nausea

**Patient.** A 23-year-old patient. Sex not recorded. Patient initials not
provided. Medical history not provided.

**Reaction.** Nausea, reported 19 days after treatment began. Coded to MedDRA PT
**Nausea**, primary SOC **Gastrointestinal disorders**. No frequency, duration,
severity or evidence of dehydration recorded. Classified as serious — medically
important (criterion 6) — and as expected (Known).

**Drug.** Metformin 500 mg twice daily, oral, for type 2 diabetes mellitus (T2DM).
Therapy dates not provided. Treatment was stopped. Dechallenge was recorded as
unknown. Rechallenge was recorded as positive, although no rechallenge is described
in the source narrative. Concomitant medicines: none reported.

**Reporter.** Consumer. Identity, contact details and country not provided.
Receipt date not provided.

**Outcome.** Recovering.

**Data flags.** The dechallenge field is "unknown" while the narrative states
recovery was in progress. The coded rechallenge (positive) has no narrative
support — a material gap, since a positive rechallenge is strong evidence and
should be described if it occurred.

---

### SYN-PV-012 — Amlodipine / Peripheral oedema

**Patient.** A 24-year-old female patient. Patient initials not provided. Medical
history not provided.

**Reaction.** Peripheral oedema, reported 4 days after treatment began. Coded to
MedDRA PT **Oedema peripheral** (word order normalised), primary SOC **General
disorders and administration site conditions**, secondary SOC **Vascular
disorders**. No anatomical distribution, severity or evidence of cardiac, renal or
hepatic contribution recorded. Classified as serious — medically important
(criterion 6) — and as expected (Known).

**Drug.** Amlodipine 5 mg once daily, oral, for hypertension. Therapy dates not
provided. Treatment was stopped. Dechallenge was recorded as unknown. Rechallenge
was recorded as positive, although no rechallenge is described in the source
narrative. Concomitant medicines: none reported.

**Reporter.** Pharmacist. Identity, contact details and country not provided.
Receipt date not provided.

**Outcome.** Not recovered at follow-up.

**Data flags.** The coded rechallenge (positive) has no narrative support.

---

## 8. Completeness audit

| Element | Complete | Notes |
|---|---|---|
| Valid ICSR on minimum criteria | **12 / 12** | Patient, reporter, suspect product and adverse event present in every case |
| Patient initials | **0 / 12** | Not in source; de-identified by CaseID only. Stated in every narrative. |
| Age | 12 / 12 | Range 23–78 years; median 35 years |
| Sex | 7 / 12 | Unknown in 5 cases (002, 005, 006, 009, 011) |
| Suspect product with dose, route, frequency | 12 / 12 | |
| Indication | 12 / 12 | |
| Reaction verbatim term | 12 / 12 | |
| Reaction coded to PT and SOC | 12 / 12 | Term-level assignments; no MedDRA codes asserted (Section 3) |
| Onset interval | 12 / 12 | Range 1–21 days; median 14 days |
| Treatment start and stop dates | **0 / 12** | Absent from source |
| Outcome | 12 / 12 | From narrative: recovered 5, recovering 5, not recovered 2 |
| Concomitant medicines | 12 / 12 as reported | "None reported" in 6 cases — retained verbatim, not treated as confirmed absence |
| Medical history | **0 / 12** | Absent from source; stated in every narrative |
| Seriousness | 12 / 12 | 8 medically important, 2 hospitalisation, 2 not serious |
| Expectedness | 12 / 12 | 11 known, 1 unexpected |
| Dechallenge | 12 / 12 | 3 conflicts with narrative (003, 007, 008); 5 silent where narrative states an outcome (002, 005, 010, 011, 012) |
| Rechallenge | 12 / 12 | **No narrative support in any case** — see Section 9 |
| Reporter type | 12 / 12 | 4 consumer, 6 pharmacist, 2 physician |
| Reporter identity and contact | **0 / 12** | Absent from source |
| Receipt date (Day 0) | **0 / 12** | Absent from source; reporting clock cannot be calculated |
| Country | **0 / 12** | Absent from source |

## 9. Data-quality flags

**9.1 Rechallenge is coded but never described.**
The `Rechallenge` field records Positive in 3 cases (001, 011, 012), Negative in 5
(002, 003, 004, 007, 010) and Not done in 4 (005, 006, 008, 009). **No narrative
in the dataset describes a rechallenge.** A positive rechallenge is among the
strongest pieces of single-case evidence available; reporting it as a coded value
with no supporting narrative is a material documentation gap. The narratives above
report the field value and state that no rechallenge is described — they do not
present the coded value as established fact.

**9.2 Dechallenge conflicts with narrative outcome in 3 cases.**
SYN-PV-003 (negative / recovered), SYN-PV-007 (negative / recovered), SYN-PV-008
(negative / recovering). Both values are reported in each narrative; the conflict
is flagged rather than resolved by assumption.

**9.3 Dechallenge is silent in 5 further cases.**
SYN-PV-002, 005, 010, 011 and 012 record dechallenge as "unknown" while the
narrative states an outcome. The narrative information is not reflected in the
coded field.

**9.4 No serious-and-unexpected case exists in this dataset.**
Ten cases are serious and 11 are expected. The single unexpected case (SYN-PV-008)
is non-serious. **No case therefore requires expedited reporting**, and no case
requires 7-day reporting. This is a property of the dataset's construction — 11 of
12 product/reaction pairs are labelled Known — not a judgement about the cases.

**9.5 Day 0 cannot be established.**
No receipt date is recorded for any case. No reporting deadline can be calculated.
This is stated in every narrative rather than worked around.

**9.6 Reaction descriptions are single terms.**
No case records morphology, severity, duration, clinical course or laboratory
finding. This constrains coding (Section 4) and prevents any severity grading.

**9.7 Seriousness recording is not fully consistent.**
SYN-PV-003 (metformin/nausea) is recorded as hospitalisation while SYN-PV-011
(metformin/nausea) is recorded as medically important and SYN-PV-019 in the wider
pack as not serious — with no distinguishing information in any of them. The
classifications above follow the source per case; the inconsistency is recorded as
an observation.

## 10. Descriptive summary (non-causal)

- Cases: 12.
- Age: range 23–78 years, median 35 years.
- Sex: male 4, female 3, unknown 5.
- Onset: range 1–21 days, median 14 days.
- Seriousness: medically important 8, hospitalisation 2, not serious 2.
- Expectedness: known 11, unexpected 1 (SYN-PV-008).
- Outcome: recovered 5, recovering 5, not recovered at follow-up 2.
- Reporter: consumer 4, pharmacist 6, physician 2.
- Distinct MedDRA PTs: 8. Distinct primary SOCs: 5.
- Most frequent primary SOC: General disorders and administration site conditions
  (3 cases: 004, 008, 012) and Musculoskeletal and connective tissue disorders
  (3 cases: 002, 005, 010).

These are counts of how the dataset was constructed. **They carry no signal
meaning** and cannot be converted into incidence, because no denominator (number
exposed) is provided. Reporting frequency is not evidence of causation.

**Seriousness is not severity.** Eight cases are medically important and two are
hospitalisations, which describes their regulatory category — not how ill the
patients were. A "not serious" case is not a trivial one.

## 11. Limitations

1. **No MedDRA codes asserted.** MedDRA is licensed and the dictionary is not in
   the pack. PT and SOC names are assigned; 8-digit codes are not. A real
   submission would record the licensed version and the assigned codes.
2. **No receipt date (Day 0).** Reporting deadlines cannot be calculated for any
   case. Stated in every narrative.
3. **No treatment start or stop dates.** Onset is expressed only as an interval
   in days. No calendar timeline can be reconstructed.
4. **No medical history.** Alternative aetiologies and comorbidities cannot be
   assessed; stated as a gap in every narrative.
5. **No reaction detail beyond the term.** Coding is therefore limited to generic
   PTs, and severity cannot be graded.
6. **Rechallenge coded but never described** (all 12 cases). Dechallenge conflicts
   with narrative outcome in 3 cases and is silent in 5 more.
7. **No patient initials, reporter identity, contact details or country.**
8. **Sex unknown in 5 of 12 cases.**
9. **No causality assessment.** The narratives are deliberately causality-neutral;
   a temporal association is reported, not a causal one.
10. **No signal detection, no benefit-risk assessment.**
11. **Synthetic data.** Nothing here generalises to real clinical practice.
12. **Brief/data discrepancy.** Brief refers to a "case summary" in the singular;
    the dataset contains 12 cases. All 12 are reported.

## 12. Conclusion

All 12 cases (SYN-PV-001 to SYN-PV-012) support a completed, audit-ready ICSR
narrative on minimum validity criteria: patient, reporter, suspect product and
adverse event are present in every case, with age, dose, route, indication, onset
interval, seriousness, expectedness and outcome recorded.

**Eight reaction terms map to 8 distinct MedDRA Preferred Terms across 5 primary
System Organ Classes.** Coding was performed at the specificity the source
supports and no further: "Rash" was not coded to a morphological rash PT, "Tendon
pain" was not coded to Tendinitis, and "Dizziness" was not coded to Vertigo. No
MedDRA codes are asserted, because the licensed dictionary is not available and
codes cannot be verified.

**Ten of 12 cases are serious; only one case is unexpected and it is non-serious.**
There is consequently **no serious-and-unexpected case and no case requiring
expedited reporting** in this dataset — a property of how the data was constructed,
not a judgement about the cases.

The narratives state their own gaps: **patient initials, receipt dates, treatment
dates, medical history, reporter identity and country are absent for all 12 cases**,
and coded rechallenge values have no narrative support anywhere. These are recorded
inside each narrative rather than filled in, and the three cases where coded
dechallenge contradicts the narrative outcome are flagged rather than resolved.
No causality assessment has been performed and no causality is implied by the
order in which events are described.

---

## Appendix A — What a real submission would additionally require

| Requirement | Status here |
|---|---|
| Licensed MedDRA version and assigned PT/SOC codes | Not available; term names assigned only |
| Date of receipt (Day 0) and calculated reporting deadline | Absent; cannot be calculated |
| Named, contactable reporter with consent status | Absent; type only |
| Country of occurrence and regulatory authority | Absent |
| Treatment start and stop dates | Absent |
| Relevant medical history and concurrent conditions | Absent |
| Reaction description with severity, course and investigations | Absent; single term only |
| Case narrative in the E2B(R3) message structure | Narrative supplied; message structure out of scope |
| Causality assessment by a qualified assessor | Out of scope for this task |
| Dechallenge and rechallenge details supporting the coded values | Absent for rechallenge in all cases |

## Appendix B — Severity vs seriousness, reminder

| Scenario | Severity | Seriousness | Why |
|---|---|---|---|
| Rash reported, no treatment change | Mild | Non-serious | No ICH E2A criterion met |
| Nausea requiring admission | Moderate | **Serious** | Criterion 3, hospitalisation |
| Myalgia with hospitalisation | Moderate | **Serious** | Criterion 3, hospitalisation |
| Fatigue, managed at home | Mild | Non-serious | No criterion met — as in SYN-PV-008 |

Seriousness is a regulatory category with six named criteria. Severity is a
clinical description. **Naranjo, seriousness classification and the ICSR narrative
all keep them separate, and so does this report.**
