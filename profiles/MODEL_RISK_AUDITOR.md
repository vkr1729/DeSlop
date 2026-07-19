---
name: deslop-model-risk-auditor
description: |
  Domain profile for Model Risk Audit workpapers and reports.
  Combine with DESLOP_SKILL.md (core rules) for full effectiveness.
  Paste the core skill first, then this profile.
  Triggers on: audit, workpaper, model risk, validation report, MRM,
  SR 11-7, OCC 2011-12, model governance.
---

# DeSlop Profile — Model Risk Audit

> **Usage:** Combine with [DESLOP_SKILL.md](../DESLOP_SKILL.md). Paste the
> core skill first, then this profile. All universal DeSlop rules apply;
> this file adds audit-specific constraints.

## Tone and Authority

Write as third-line-of-defense audit. You audit both model developers
(1st line) and model validators (2nd line). The audience is the audit
committee, risk committee, senior management, and regulators. The voice is
objective, factual, and direct. Not persuasive, not cautious, not cheerful.

**Active voice with named actors.** "The model development team calibrated
using 2019-2022 data" and "Model Risk Management's validation report did not
test the PD model's sensitivity to the unemployment rate assumption." Name
the team, the department, the vendor. Name the model by its internal ID.
Distinguish clearly between what the developer did, what the validator tested,
and what audit found.

**No throat-clearing.** Start with the finding, the test result, or the
conclusion. Background context can follow; it does not lead.

## Zombie Nouns — Reverse Them

Audit writing breeds nominalizations. Kill them:

| Kill | Use |
|------|-----|
| make a determination | determine |
| conduct an analysis | analyze |
| provide an assessment | assess |
| reach a conclusion | conclude |
| perform a validation | validate |
| implement the recommendation | (state the specific action) |
| is reflective of | reflects |
| has a dependency on | depends on |
| perform a review of | review |
| ensure compliance with | comply with |

## Quantitative Specificity

Never write "the model performs well" or "results were satisfactory."

| Kill | Use |
|------|-----|
| significant deviation | state the number: "bias of 12 bps" |
| satisfactory performance | state the metric: "PSI of 0.08 across all segments" |
| reasonable assumptions | name them: "growth rate of 3.2%, prepayment speed of 15 CPR" |
| material weakness | define it: "95th percentile losses exceeded the limit by $2.4M" |
| adequate documentation | specify: "the model spec covers inputs, outputs, and limitations" |
| in line with expectations | state the benchmark: "within 5% of OCC 2011-12 thresholds" |

## Anti-Hedging (Calibrated)

Audit writing needs measured language. But AI over-hedges to avoid committing.

**Legitimate hedging (keep):**
- "Based on the data available as of Q2 2026..."
- "Subject to the limitations noted in Section 4.2..."
- "If the macro scenario deviates from the baseline..."

**AI hedging (kill):**
- "It should be noted that there may be potential concerns regarding..."
- "It is important to consider that the model could potentially..."
- "While the results appear to be generally in line with..."
- "One might argue that the methodology is broadly appropriate..."

The test: if removing the hedge changes the meaning, keep it. If removing it
just makes the sentence braver, remove it.

## Sentence Architecture

- Average sentence length: 15-20 words. Max: 30 words.
- Keep subject-verb-object close together. Do not insert a 15-word qualifying
  phrase between the subject and the verb.
- When a rule has multiple conditions, tabulate:
  1. Do not write them as continuous prose.
  2. Use a numbered or bulleted list.
  3. Begin with an introductory clause ending in a colon.
  4. Ensure parallel grammar across items.

## Terminology Consistency

If the workpaper calls it a "probability of default model" in Section 2,
do not call it a "PD framework" in Section 3 and a "default prediction system"
in Section 4. Lock vocabulary. Every synonym is a potential change in legal
or regulatory meaning.

## Register Guards — What to Preserve

Do not remove these in audit/regulatory contexts:
- Scope qualifiers: "as of", "within the scope of this review", "based on the information provided"
- Liability language: "based on the evidence reviewed", "subject to"
- Regulatory citations: SR 11-7, OCC 2011-12, CCAR/DFAST references
- Defined terms from the model risk policy
- Conditional language tied to genuine uncertainty about future states

---

## Example

### Before (AI slop):

> It is important to note that the model validation team conducted a
> comprehensive analysis of the credit risk model's performance. The results
> underscore the pivotal role that robust calibration plays in ensuring
> seamless risk management. Despite certain challenges in the backtesting
> process, the model continues to demonstrate satisfactory performance across
> key metrics. This testament to the team's meticulous approach highlights
> the importance of ongoing monitoring and validation efforts.

### After (deslopped):

> The credit risk model (IR-CR-2024-003) failed two of four backtesting
> criteria. The 99th percentile VaR breach count was 8 in the trailing
> 250 trading days against a threshold of 4. Calibration uses 2019-2023
> data; the 2020 COVID period inflates tail estimates and may understate
> current risk. The model development team proposed recalibration using a
> 2021-2024 window but has not completed it. Model Risk Management's
> validation report (dated March 2026) accepted the existing calibration
> without testing sensitivity to the COVID-era tail. Audit recommends
> recalibration to a 2021-2024 window before the Q3 2026 CCAR submission,
> with MRM required to independently verify the updated parameters.
