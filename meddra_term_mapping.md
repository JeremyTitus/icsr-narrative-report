# MedDRA PT / SOC Mapping
## 12 cases — term-level assignments

**Analyst:** Jeremy Samuel Titus
**Date:** 7<sup>th</sup> December 2026
**Disclaimer:** All cases and identifiers are fictional. Educational analysis only.

---

## 1. Important caveat

MedDRA is a **licensed terminology**. The licensed dictionary is not supplied with
this pack. This document assigns **Preferred Term (PT) and System Organ Class
(SOC) names** consistent with the standard MedDRA hierarchy, and asserts **no
8-digit MedDRA codes**. Codes cannot be verified without the licensed dictionary,
and inventing them would be fabrication.

A real submission would code against a named MedDRA version and record the assigned
codes alongside the term names.

---

## 2. The MedDRA hierarchy, briefly

| Level | Name | Example |
|---|---|---|
| 1 | System Organ Class (SOC) | Skin and subcutaneous tissue disorders |
| 2 | High Level Group Term (HLGT) | Epidermal and dermal conditions |
| 3 | High Level Term (HLT) | Rashes, eruptions and exanthems NEC |
| 4 | **Preferred Term (PT)** — coded level | **Rash** |
| 5 | Lowest Level Term (LLT) — verbatim variants | Rash NOS, Skin rash |

Cases are **coded at PT** and **counted at SOC**. Where a PT belongs to more than
one SOC (multiaxial), the **primary SOC** is used for counting and is assigned by
MedDRA, not by the analyst.

---

## 3. Mapping table

| Case | Verbatim term (source) | MedDRA PT | Primary SOC | Secondary SOC |
|---|---|---|---|---|
| SYN-PV-001 | Rash | Rash | Skin and subcutaneous tissue disorders | — |
| SYN-PV-002 | Myalgia | Myalgia | Musculoskeletal and connective tissue disorders | — |
| SYN-PV-003 | Nausea | Nausea | Gastrointestinal disorders | — |
| SYN-PV-004 | Peripheral oedema | Oedema peripheral | General disorders and administration site conditions | Vascular disorders |
| SYN-PV-005 | Tendon pain | Tendon pain | Musculoskeletal and connective tissue disorders | — |
| SYN-PV-006 | Dizziness | Dizziness | Nervous system disorders | Ear and labyrinth disorders |
| SYN-PV-007 | Headache | Headache | Nervous system disorders | — |
| SYN-PV-008 | Fatigue | Fatigue | General disorders and administration site conditions | — |
| SYN-PV-009 | Rash | Rash | Skin and subcutaneous tissue disorders | — |
| SYN-PV-010 | Myalgia | Myalgia | Musculoskeletal and connective tissue disorders | — |
| SYN-PV-011 | Nausea | Nausea | Gastrointestinal disorders | — |
| SYN-PV-012 | Peripheral oedema | Oedema peripheral | General disorders and administration site conditions | Vascular disorders |

---

## 4. Coding rationale — every decision, with the reason

| Verbatim term | Coded PT | Why this PT and not a more specific one |
|---|---|---|
| Rash (001, 009) | Rash | No morphology, distribution, mucosal involvement or severity is described anywhere. A specific PT such as **Rash maculo-papular** or **Rash erythematous** requires the appearance to be stated. Coding to those would manufacture clinical detail. |
| Myalgia (002, 010) | Myalgia | The verbatim term is itself a PT. Not upgraded to **Myositis** or **Rhabdomyolysis**, neither of which is supported: no muscle enzyme levels or weakness are recorded. |
| Nausea (003, 011) | Nausea | The verbatim term is itself a PT. Not coded to **Vomiting** (not reported) or **Nausea and vomiting** (a distinct PT covering both). |
| Peripheral oedema (004, 012) | **Oedema peripheral** | Genuine normalisation: MedDRA PT reverses the word order. Not coded to **Oedema** (a broader, distinct PT) or to **Fluid overload**, which implies a different clinical concept. |
| Tendon pain (005) | Tendon pain | The verbatim term is itself a PT. **Not** coded to **Tendinitis**, which requires inflammation documented clinically or on imaging — neither is recorded. Tendon pain is the symptom; tendinitis is the pathology. |
| Dizziness (006) | Dizziness | The verbatim term is itself a PT. **Not** coded to **Vertigo**, which requires a rotational sensation that is not described. The two are distinct PTs and the distinction is clinically meaningful. |
| Headache (007) | Headache | The verbatim term is itself a PT. Not coded to **Migraine**, which requires additional diagnostic features not recorded. |
| Fatigue (008) | Fatigue | The verbatim term is itself a PT. **Not** coded to **Asthenia**, a distinct PT with different specificity. |

**The governing rule:** code to the most specific PT the data supports, and no more
specific than that. Precision beyond the source is not precision — it is
fabrication in a more professional-looking font.

---

## 5. Aggregations

### 5.1 By primary SOC

| Primary SOC | Cases | Count |
|---|---|---|
| General disorders and administration site conditions | 004, 008, 012 | **3** |
| Musculoskeletal and connective tissue disorders | 002, 005, 010 | **3** |
| Skin and subcutaneous tissue disorders | 001, 009 | **2** |
| Gastrointestinal disorders | 003, 011 | **2** |
| Nervous system disorders | 006, 007 | **2** |
| **Total** | | **12** |

### 5.2 By PT

| PT | Cases | Count |
|---|---|---|
| Rash | 001, 009 | **2** |
| Myalgia | 002, 010 | **2** |
| Nausea | 003, 011 | **2** |
| Oedema peripheral | 004, 012 | **2** |
| Tendon pain | 005 | **1** |
| Dizziness | 006 | **1** |
| Headache | 007 | **1** |
| Fatigue | 008 | **1** |
| **Total** | | **12** |

**8 distinct PTs · 5 distinct primary SOCs · 12 cases.**

### 5.3 By product

| Product | Cases | PT |
|---|---|---|
| Amoxicillin | 001, 009 | Rash |
| Atorvastatin | 002, 010 | Myalgia |
| Metformin | 003, 011 | Nausea |
| Amlodipine | 004, 012 | Oedema peripheral |
| Ciprofloxacin | 005 | Tendon pain |
| Sertraline | 006 | Dizziness |
| Omeprazole | 007 | Headache |
| Losartan | 008 | Fatigue |

Each product appears with exactly one PT in this dataset. That is a property of how
the pack was constructed, **not** evidence that each product causes only one
reaction. It also means no product-level PT variation can be examined here.

---

## 6. Limitations

1. **No MedDRA codes asserted** — licensed dictionary not available.
2. **Coding is limited by source specificity.** Every term is generic; no case
   describes morphology, severity, duration or investigation, so no more specific
   PT is defensible for any case.
3. **No LLT-level coding.** Verbatim terms are recorded, but LLT mapping (which
   would capture synonym variants) is not performed, because the licensed LLT list
   is not available.
4. **No version recorded.** A real submission names the MedDRA version used. None
   is available here.
5. **Primary SOC assignments** follow the standard hierarchy; secondary SOCs are
   noted where the term is multiaxial, but no case-level multiaxial reporting was
   performed.
6. **No denominator.** PT and SOC counts are descriptive of this dataset only and
   cannot be converted into incidence or comparative risk.
7. **Synthetic data.** Nothing generalises to real clinical practice.
