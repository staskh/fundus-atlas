---
name: document-cvd
description: Record a study, dataset, model or project that links colour-fundus photographs to cardiovascular disease — as a row in docs/CVD.md. Use when adding, updating, or reviewing cardiovascular (stroke, coronary, heart failure, atrial fibrillation, hypertension) evidence in Fundus Atlas.
---

# Documenting cardiovascular evidence

`docs/CVD.md` is one page of tables: what has been published linking a fundus photograph to
cardiovascular disease, and which data, models and code a reader can get. It records other people's
work. This atlas trains no predictor and gives no clinical advice.

## 1. What you produce

**One row in the matching table**, and nothing else by default.

- A study gets a page in `docs/papers/` as well only when it passes `document-paper`'s own test: it
  changes how a number in this atlas should be read. Then the row links to that page.
- A dataset, model or project already catalogued is **linked, not described again**. The row says only
  what is cardiovascular about it. If the detail page omits that fact, correct the page in the same
  commit.
- One not catalogued links to its source. A row here is not a substitute for its detail page.

## 2. What belongs

- **Photograph:** colour fundus. OCT, OCT angiography and flicker studies are out.
- **Outcome:** a cardiovascular event or death; a measured marker of cardiovascular disease (coronary
  calcium, carotid thickness, arterial stiffness); blood pressure or hypertension.
- **Retinal vein or artery occlusion** as a predictor is out: it is an eye diagnosis, not a measurement.
- **Not every epidemiology paper.** Prefer pooled analyses, then the largest or longest cohort for each
  measurement and outcome, then any study that disagrees with them. Null results are kept.

## 3. The study tables

| Column | Rule |
| --- | --- |
| Study | Surname and year, linked by DOI |
| People | Cohort and number analysed |
| Read from the photograph | The measurement, by its name in `docs/BIOMARKER-NAMES.md` where it has one, or "whole image" for a network |
| Outcome | The event, and the follow-up in years. Say **score** when the target was a risk score rather than events |
| Result | The authors' figure with its 95% interval, and its unit — per standard deviation, per 20 µm, per year |
| Beyond known risk factors? | What it was adjusted for or compared with, and the gain. `Not reported` if the text read does not say |

- Order by year, oldest first, within a table. **Never by size of effect.**
- Say on the page how much was read. A figure taken from an abstract is labelled so.
- An association is not a prediction. A hazard ratio goes with associations; a C-index or AUROC on
  people the model had not seen goes with predictions.
- Say when a study's authors sell the product tested, where the source shows it.

## 4. Traps to check before writing a row

- **A hypertension label may be read off the photograph.** A model that "detects" it has found visible
  retinal damage, not blood pressure. State where the label came from.
- **UK Biobank recurs.** Several studies there are not independent confirmation of each other, and a
  model pre-trained on it has no external result there.
- **Agreement with a risk score is not prediction of events.** Such scores are mostly age and sex, which a
  photograph also reveals.

## 5. Finishing

Give every table a `Last checked` date, record what was left out and why, and run
`uv run pytest tests/docs`.
