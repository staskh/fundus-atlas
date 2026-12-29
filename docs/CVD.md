# Cardiovascular disease

What has been published linking a colour photograph of the back of the eye to disease of the heart and
blood vessels, and which data, models and code a reader can actually get.

The idea is old and reasonable: the retina is the one place where small blood vessels can be seen
without surgery. The question this page helps with is narrower — **does the photograph tell you anything
that age, sex, blood pressure and a standard risk score do not?** The last column of the study tables is
there for that.

This page records other people's work. Nothing here was measured by this atlas, it trains no predictor,
and **none of it is medical advice**.

## 1. What the studies below add up to

- **Associations are consistent but modest.** Pooled cohorts link narrower arterioles and wider venules
  with new hypertension, wider venules with stroke, and both with coronary disease **in women but not
  in men**.
- **Arteriolar narrowing and stroke is not settled.** The Rotterdam Study and the pooled analysis found no
  link; ARIC at 16 years and the Canadian study did.
- **Gains over a risk score are small where they were measured** — typically 0.00 to 0.03 on a scale
  where 0.5 is a coin toss and 1.0 is perfect. Two studies found no gain at all. One set a retinal score beside
  a CT calcium scan, and the scan added three times as much.
- **The practical claim is different, and better supported:** a photograph can come close to a risk
  score *without* a blood test or a blood-pressure reading.
- **Most of the evidence shares one cohort.** UK Biobank appears in more than half the prediction
  studies, and its volunteers are healthier than average. Agreement between those studies is not
  independent confirmation.

## 2. Studies

*Read for this page: abstracts, in Europe PMC, 2026-12-29; for RetiAF, parts of the full text too.* Figures are the authors' own, with
95% intervals in brackets. Within each table the oldest comes first; **the order is not a ranking**, and
rows cannot be compared with each other, because people, outcomes and follow-up differ.

**HR** (hazard ratio), relative risk and odds ratio: 1.0 means no difference. **Per SD** means per typical
spread of that measurement. **AUROC**, **C-index**, **C-statistic** and concordance: the chance that the
person with the disease was scored above the one without; 0.5 is a coin toss. **AVR** is the
artery-to-vein width ratio. The measurements are explained in [BIOMARKERS.md](BIOMARKERS.md);
[calibre](biomarkers/calibre.md), [tortuosity](biomarkers/tortuosity.md) and
[density and fractal dimension](biomarkers/density.md) have their own pages. **Retinal age gap** is the age
a network guesses from the photograph minus the person's real age.

### 2.1 Associations — a measurement linked to later disease or to blood pressure

| Study | People | Read from the photograph | Outcome | Result | Beyond known risk factors? |
| --- | --- | --- | --- | --- | --- |
| [Wong 2001](https://doi.org/10.1016/s0140-6736(01)06253-5) | ARIC, United States, 10,358 | Retinopathy signs; AVR | Stroke, 3.5 years, 110 events | Any retinopathy: relative risk 2.58 (1.59–4.20). Risk rose as AVR fell | Adjusted, including six-year blood pressure |
| [Wong 2002](https://doi.org/10.1001/jama.287.9.1153) | ARIC, 9,648 | AVR | Coronary disease, 3.5 years, 271 events | Women: relative risk 1.37 (1.08–1.72) per SD lower. **Men: 1.00 (0.84–1.18)** | Adjusted for blood pressure, diabetes, smoking, lipids |
| [Ikram 2006](https://doi.org/10.1212/01.wnl.0000210533.24338.ea) | Rotterdam Study, 5,540 | Arteriole and venule calibre | Stroke, 8.5 years, 411 events | Wider venules: HR 1.12 (1.02–1.24) per SD. **Arterioles: no association** | Unchanged after further adjustment |
| [Wang 2007](https://doi.org/10.1093/eurheartj/ehm221) | Beaver Dam and Blue Mountains, 7,494 | Arteriole and venule calibre | Coronary death, 10–12 years, 653 deaths | Narrowest fifth of arterioles: HR 1.34 (1.11–1.62). **No association per SD** | Adjusted |
| [McGeechan 2009a](https://doi.org/10.7326/0003-4819-151-6-200909150-00005) | Six cohorts pooled, 22,159 | Arteriole and venule calibre | Coronary disease, 5–14 years, 2,219 events | Women: HR 1.17 (1.07–1.28) per 20 µm narrower arterioles, 1.16 (1.06–1.26) per 20 µm wider venules. **Men: no association** | Adjusted for the traditional factors |
| [McGeechan 2009b](https://doi.org/10.1093/aje/kwp306) | Six cohorts pooled, 20,798 | Arteriole and venule calibre | Stroke, 5–12 years, 945 events | Wider venules: HR 1.15 (1.05–1.25) per 20 µm. **Arterioles: 1.00 (0.92–1.08)** | Venules moved 10.1% of intermediate-risk people to another category, mostly a lower one |
| [Liew 2011](https://doi.org/10.1093/eurheartj/ehq431) | Blue Mountains, 3,303 | Fractal dimension | Coronary death, 14 years, 468 deaths | Lowest **and** highest quarters: about 50% higher mortality than the middle | Adjusted |
| [Ong 2013](https://doi.org/10.1161/hypertensionaha.113.01414) | ARIC, 2,907 with hypertension, no diabetes | Hypertensive retinopathy grade | Stroke, 13 years, 165 events | Moderate against none: HR 2.37 (1.39–4.02) | Adjusted, including blood pressure |
| [Ding 2014](https://doi.org/10.1097/hjh.0b013e32836586f4) | Six cohorts pooled, 10,229 | Arteriole and venule calibre | New hypertension, 2.9–10 years, 2,599 cases | Odds ratio 1.29 (1.20–1.39) per 20 µm narrower arterioles, 1.14 (1.06–1.23) per 20 µm wider venules | Adjusted |
| [Seidelmann 2016](https://doi.org/10.1161/circulationaha.116.023425) | ARIC, 10,470 | Arteriole and venule calibre | Stroke, coronary disease, heart failure, death; 16 years | Stroke: HR 1.18 (1.07–1.31) per SD wider venules, 1.14 (1.03–1.26) per SD narrower arterioles. Coronary: women only | Adjusted for the Pooled Cohort Equations' variables. **Heart failure lost significance after blood pressure** |
| [Tapp 2019](https://doi.org/10.1161/hypertensionaha.119.13752) | UK Biobank, 68,550 | Calibre and tortuosity, by QUARTZ | Blood pressure and arterial stiffness, same day | Per 10 mmHg systolic: arterioles 0.9 µm narrower and 1.2% more tortuous | Adjusted. Cross-sectional |
| [Liew 2021](https://doi.org/10.1161/strokeaha.120.031886) | Blue Mountains, 3,143 | Fractal dimension | Stroke death, 12 years, 132 deaths | Lowest against highest quarter: HR 2.42 (1.15–5.07) | Adjusted, including blood pressure |
| [Sandoval-Garcia 2021](https://doi.org/10.1007/s00125-021-05499-z) | Edinburgh, 1,028 with type 2 diabetes | Tortuosity, fractal dimension, calibre | Stroke or TIA, 8 years, 61 events; coronary, 139 | Stroke or TIA: HR 1.26 (1.01–1.58) arteriolar tortuosity, 0.73 (0.56–0.94) fractal dimension. **Coronary: none** | Adjusted for established factors |
| [Zhu 2022a](https://doi.org/10.1161/strokeaha.122.038809) | UK Biobank, 35,917 | Retinal age gap | Cardiovascular disease, 5.8 years, 675 events | HR 1.03 (1.01–1.06) per year of gap | Adjusted |
| [Zhu 2022b](https://doi.org/10.1186/s12916-022-02620-w) | UK Biobank, 35,304 | Retinal age gap | Stroke, 5.8 years, 282 events | HR 1.04 (1.00–1.08) per year of gap | Retinal age alone AUROC 0.676, risk-factor model 0.661 (p = 0.51) |
| [Liew 2023](https://doi.org/10.1016/j.ijcrp.2023.200180) | Six cohorts pooled, 11,013 with hypertension | Hypertensive retinopathy grade | Cardiovascular disease, 5–13 years, 1,317 events | Mild: rate ratio 1.13 (1.00–1.27); moderate: 1.25 (1.02–1.53). **Stroke alone: none** | Adjusted, including systolic pressure |
| [Lian 2025](https://doi.org/10.1186/s12886-025-04492-z) | 14 studies pooled | Fractal dimension | Cardiovascular disease | Lower dimension: relative risk 1.14 (1.05–1.24) | Varies by study |
| [O'Neil 2026](https://doi.org/10.1016/j.xops.2026.101299) | Canada (CLSA), cohort of 30,097 | Calibre, area, tortuosity, by QUARTZ | Self-reported stroke, 6 years | Wider arterioles: odds ratio 0.84 (0.74–0.95). Larger venular area: 1.71 (1.11–2.63) | Adjusted |

### 2.2 Prediction — scoring who goes on to have, or has, an event

| Study | People | Read from the photograph | Outcome | Result | Beyond known risk factors? |
| --- | --- | --- | --- | --- | --- |
| [Poplin 2018](https://doi.org/10.1038/s41551-018-0195-0) | Trained on 284,335 people; tested on 12,026 and 999 | Whole image | Major cardiac events | AUROC 0.70 | Not reported in the abstract |
| [Chang 2020](https://doi.org/10.1016/j.ajo.2020.03.027) | Seoul, 32,227 | Whole image, trained on carotid atherosclerosis | Cardiovascular death, 7.6 years, **78 deaths** | Highest against lowest score: HR 8.33 (3.16–24.7) | Added 0.027 (0.004–0.049) to Framingham's concordance |
| [Rim 2021](https://doi.org/10.1016/s2589-7500(21)00043-1) (RetiCAC) | South Korea; tested in Singapore, 8,551, and UK Biobank, 47,679 | Whole image, trained on coronary calcium | Fatal events, 10 years | Singapore: HR trend 1.33 (1.04–1.71) | Reclassification index 0.261 (0.124–0.364) over the Pooled Cohort Equations |
| [Rudnicka 2022](https://doi.org/10.1136/bjo-2022-321842) | UK Biobank, 65,144; tested in EPIC-Norfolk, 5,862 | Calibre, tortuosity, area, by QUARTZ | Stroke, heart attack, circulatory death; 8–9 years | Circulatory death: C-statistic 0.75–0.77 | **No gain over Framingham** for stroke or heart attack. A simpler model with age, smoking and history did as well or better without a blood test |
| [Tseng 2023](https://doi.org/10.1186/s12916-022-02684-8) (Reti-CVD) | UK Biobank, 48,260 | Whole image | Cardiovascular events, 11 years, 6.3% | HR 1.41 (1.30–1.52) | Added 0.014 (0.010–0.017) to QRISK3's C-statistic in borderline-risk people not on statins |
| [Lee CJ 2023](https://doi.org/10.1093/jamia/ocad199) (Reti-CVD) | South Korea, 1,106 at high risk | Whole image | Cardiovascular events, 5 years, **33 events** | HR trend 2.02 (1.26–3.24) | Stayed associated beside coronary calcium and carotid thickness. Basis of its Korean authorisation |
| [Mellor 2023](https://doi.org/10.1016/j.ijmedinf.2023.105072) | Scottish diabetes screening; 2,072 and 38,730 events (type 1, type 2) | Whole image | Cardiovascular events | Rate ratio 1.14 and 1.16 per SD | **C-statistic 0.820 to 0.822, and 0.709 to 0.711.** The authors call the gain small |
| [Lee YC 2023](https://doi.org/10.1038/s41746-023-00748-4) | Samsung Medical Center; tested in UK Biobank | Whole image **with** clinical risk factors | Having cardiovascular disease | AUROC 0.781 (0.766–0.798); UK Biobank 0.872 (0.857–0.886) | The photograph's own share is not in the abstract |
| [Squirrell 2024](https://doi.org/10.1016/j.jacadv.2024.101410) | UK Biobank, 51,778 | Whole image, trained on systolic pressure | Atherosclerotic events, 3.4% | Correlation 0.067, against 0.049 for pressure measured once | Compared with measured pressure only; **both correlations are very weak** |
| [Syed 2025](https://doi.org/10.1186/s12933-024-02564-w) | Type 2 diabetes, 1,241 tested, 288 events | Whole image | Death, heart attack or stroke, 10 years | AUROC 0.697 | **Equal to the Pooled Cohort Equations, 0.697.** With them and a genetic score, 0.728 |
| [Yusufu 2025](https://doi.org/10.1136/heartjnl-2024-324705) | UK Biobank, 45,161 | 29 vessel measurements, by RMHAS | Stroke, 12.5 years, 749 events | 9.8% to 19.5% higher risk per SD | AUROC 0.739 to 0.752 (p < 0.001) |
| [Lu 2025](https://doi.org/10.1038/s41746-025-01850-5) | UK Biobank, 25,840; later visits, 4,558 | Whole image with age and sex | Heart attack, stroke, kidney disease; 10 years | Figures not in the abstract | "Superiority over traditional risk models"; both tests are within UK Biobank |
| [Xu 2026](https://doi.org/10.1038/s41746-026-02969-9) (RetiAF) | UK Biobank, 69,639 tested; Shanghai, 10,629 | Whole image | Atrial fibrillation; no horizon found in the text read | AUROC 0.802; Shanghai 0.780 | CHARGE-AF 0.755 and C2HEST 0.725, UK Biobank |
| [Nusinovici 2026](https://doi.org/10.1016/j.xops.2026.101386) (Dr Noon CVD) | AREDS, United States, 3,096 | Whole image with age and sex | Atherosclerotic events, 10 years, 202 events | High against low: HR 2.54 (1.64–3.93) | C-index 0.665 against 0.647 for the Pooled Cohort Equations (p = 0.74), in 1,013 people |
| [Nam 2026](https://doi.org/10.1093/eurjpc/zwag558) | UK Biobank, 40,672 not on statins | Whole image | Atherosclerotic events, 10 years, 914 events | Very high against low: HR 2.32 | **No C-index or net-benefit gain over SCORE2**; modest reclassification |
| [Cheng 2027](https://doi.org/10.1016/j.ajpc.2026.102573) (RetiCAC) | MESA, United States, 4,890 | Whole image | Atherosclerotic events, 9 years, 9.7% | High against low: HR 4.17 (2.24–7.76), in 3,469 not at high risk | Added 0.015 (0.008–0.024) to the Pooled Cohort Equations; **a CT calcium scan added 0.046** |

Foundation models tested on cardiovascular events — RETFound, RETFound Plus, RFM and EyeCLIP — are in
[MODELS.md](MODELS.md) §1.6 rather than repeated here.

### 2.3 Risk factors and markers — read from the photograph, not events

| Study | People | Read from the photograph | Outcome | Result | Beyond known risk factors? |
| --- | --- | --- | --- | --- | --- |
| [Poplin 2018](https://doi.org/10.1038/s41551-018-0195-0) | As above | Whole image | Systolic pressure; age; sex | Error 11.23 mmHg; 3.26 years; AUROC 0.97 | — |
| [Dai 2020](https://doi.org/10.1371/journal.pone.0230111) | China, 2,012 photographs | Vessels only, by network | Diagnosed hypertension | AUROC 0.651 | Not reported in the abstract |
| [Rim 2021](https://doi.org/10.1016/s2589-7500(21)00043-1) | South Korea | Whole image | Coronary calcium present | AUROC 0.742 (0.732–0.753) | Better than any single clinical measure |
| [Yi 2023](https://doi.org/10.1093/ehjdh/ztad023) (Reti-CVD) | UK Biobank, 48,260; Singapore, 6,810 | Whole image | Intermediate or high risk by a **score** | Sensitivity 82.7%, specificity 87.6% (Pooled Cohort Equations) | Not applicable: the target is the score |
| [Vaghefi 2024](https://doi.org/10.1016/j.cvdhj.2023.12.004) | UK Biobank, 44,176; EyePACS 10K, 8,969 | Whole image with age, sex, ethnicity | High risk by a **score** | AUROC 0.89 (UK Biobank) | Not applicable: the target is the score, and three of its inputs were supplied |
| [White 2024](https://doi.org/10.1111/dom.15587) | Kenya, 301; trained on UK Biobank | Whole image | Hypertension | AUROC 0.765; UK Biobank 0.738 | Not reported in the abstract |
| [Baharoon 2024](https://doi.org/10.3390/bioengineering11111080) (HyMNet) | Saudi Arabia, 1,243 | Whole image with age and sex | Hypertension | F1 score 0.771 | **Age and sex alone 0.752**; image alone 0.745 |
| [Guo 2025](https://doi.org/10.1038/s41597-025-04930-z) | China, 2,903 | Whole image, with and without age and sex | Carotid wall thickness | Age and sex raised test AUROC by 7.83% | Reported only as what age and sex add to the image, not the reverse |
| [Trofimova 2026](https://doi.org/10.1038/s41467-026-77102-1) | UK Biobank, 71,343 | Whole image | Age; the gap then linked to events | Error 2.85 years | Gap associated with new cardiovascular disease; figure not in the abstract |

### 2.4 Reviews

| Review | Covers | What it concluded |
| --- | --- | --- |
| [Hu 2023](https://doi.org/10.1167/tvst.12.7.14) | 26 deep-learning studies, to June 2022 | Three predicted future events, at AUROC 0.68 to 0.81; study designs varied widely |
| [Li 2024](https://doi.org/10.1093/ehjdh/ztae068) | 24 deep-learning articles, to November 2023 | Four compared against a clinical risk score prospectively, and three of those reported better discrimination. **External validation in 21%** |

## 3. Datasets — photographs with cardiovascular information

Large cohorts hold the event data, and none of them is a download. What is public carries a label at one
moment, not what happened to the person later.

**Ask where a hypertension label came from.** Where a reader assigned it from the photograph, a model that
finds it has found visible retinal damage, not high blood pressure.

| Dataset | Photographs | Cardiovascular information | Where the label came from | Access | Licence | Last checked |
| --- | --- | --- | --- | --- | --- | --- |
| [China-Fundus-CIMT](https://doi.org/10.6084/m9.figshare.27907056) | Both eyes of 2,903 patients, 512×512 | **Carotid wall thickness**, age, sex | Ultrasound | Direct download, 1.6 GB | CC0 on Figshare; the paper is CC BY-NC-ND | 2026-12-29 |
| [AI-READI](https://docs.aireadi.org/) | Version 4.0.0, 4,048 participants, with and without type 2 diabetes | Heart tracing (ECG) and clinical measurements | Measured | On request; **type 2 diabetes research only** | Custom | 2026-12-29 |
| [mBRSET](datasets/mbrset.md) | 5,164, handheld, 1,291 patients with diabetes | Hypertension 914; heart attack 98; vascular disease 217; smoking; obesity | **Self-reported** | Credentialed | PhysioNet Credentialed 1.5.0 | 2026-12-29 |
| [BRSET](datasets/brset.md) | 16,266, 8,524 patients | Other illnesses as free text; hypertensive retinopathy | Self-reported; the retinopathy by a reader | Credentialed | PhysioNet Credentialed 1.5.0 | 2026-12-29 |
| [ODIR-5K](https://odir2019.grand-challenge.org/dataset/) | Both eyes of 5,000 patients | A "hypertension" class | **Read from the photographs**, with age | Registration | Not established | 2026-12-29 |
| [AVRDB](datasets/avrdb.md) | 100 | Hypertensive retinopathy; AVR per image | Read from the photographs | Direct download | CC BY 4.0 | 2026-09-17 |
| [DR HAGIS](datasets/dr-hagis.md) | 40, all with diabetes | Hypertension group of 10 | Systemic diagnosis | Direct download | **Conflicting**; see its page | 2026-10-12 |
| [LES-AV](datasets/les-av.md) | 22 | Blood pressure, heart rate | Measured | Direct download | Research only, no commercial use | 2026-09-11 |

**Cohorts with follow-up, by application to their owners:** [UK Biobank](https://www.ukbiobank.ac.uk/),
ARIC, MESA, the Rotterdam Study, the Blue Mountains Eye Study, EPIC-Norfolk, the Canadian Longitudinal
Study on Aging and MEH-AlzEye. Whether each releases photographs, or only measurements made from them, was
not established.

## 4. Models — trained weights for a cardiovascular question

| Model | Predicts | Built on | Weights | Licence | Tested on people it had not seen | Last commit | Last checked |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [RetiAF](https://github.com/YigePeng/CFP-RetiAF) | Atrial fibrillation; a second version adds a clinical score | [RETFound](models/retfound.md) | Yes, 1.1 GB each, in the repository's release | CC BY-NC 4.0 | Yes, Shanghai | 2026-12 | 2026-12-29 |
| [HyMNet](https://github.com/MohammedSB/HyMNet) | Hypertension, from image, age and sex | [RETFound](models/retfound.md) | Yes, `HyMNet.pth` in the repository | **None stated** | No external cohort in the abstract | 2024-11 | 2026-12-29 |
| [RetinaVasc](https://github.com/Anurag-YadavIIH/retinal-cardiovascular-risk) | Hypertensive **retinopathy**, not blood pressure | EfficientNet-B0 | Yes, in the repository and on [Hugging Face](https://huggingface.co/anurag325/retinavasc-efficientnet-b0) | MIT, for the code | 15 positive images only, by its own account | 2026-12 | 2026-12-29 |

**General-purpose encoders to adapt:** [MODELS.md](MODELS.md) §1.6 lists sixteen, with the cardiovascular
results of the five whose authors tested any. [PRETI](models/preti.md) was trained on UK Biobank, so it has
no external result there.

**Not available to run:** RetiCAC, Reti-CVD and Dr Noon CVD, the most heavily tested scores above. No public
weights or code were found.

## 5. Projects — code for the analysis, without weights

| Project | What it does | Needs | Licence | Last commit | Last checked |
| --- | --- | --- | --- | --- | --- |
| [retinal-age](https://github.com/ot710/retinal-age) | Retinal age gap by sex, with disease and survival analysis (Trofimova 2026) | UK Biobank and Rotterdam access | **None stated** | 2026-08 | 2026-12-29 |
| [Retinal_VascularEvents](https://github.com/MenglinLu/Retinal_VascularEvents) | 10-year heart attack, stroke and kidney disease (Lu 2025) | UK Biobank access | MIT | 2025-10 | 2026-12-29 |
| [Fundus_CIMT_2903](https://github.com/gongajuan/Fundus_CIMT_2903) | Carotid wall thickness, with and without age and sex (Guo 2025) | China-Fundus-CIMT, public | **None stated** | 2024-12 | 2026-12-29 |
| [RLDL](https://github.com/Zakiyi/RLDL) | Retinal age across UK and Chinese cohorts ([Yu 2025](https://doi.org/10.1038/s41746-025-01751-7)) | Cohort access | **None stated** | 2025-06 | 2026-12-29 |
| [Global_retinal_age_code](https://github.com/rmaphoh/Global_retinal_age_code) | Trains and tests a retinal-age model at a new site | Your own photographs, with ages | Non-standard; read its file | 2025-08 | 2026-12-29 |
| [fundus-lipidomics-oculomics](https://github.com/Inamullah-Colab/fundus-lipidomics-oculomics) | Vessel measurements against blood lipids, adjusted for age and sex | Human Phenotype Project access | **None stated** | 2026-07 | 2026-12-29 |

To produce the vessel measurements in section 2.1 yourself, use a pipeline from [PROJECTS.md](PROJECTS.md).
QUARTZ, behind the largest studies here, has no public code.

## 6. Considered and not included

- **Retinal vein and artery occlusion** as warning signs of stroke: a large literature, but about an eye
  diagnosis rather than something measured from a photograph.
- **OCT and OCT-angiography studies** — a different kind of image.
- **[RetiCardNet](https://github.com/Karthikeyancse-coder/Retinal-Cardiovascular-Risk-Prediction)** — reports
  92.79% accuracy for three risk classes, but does not say where its photographs or labels came from.
- **MMCL-Tabular-Fundus**, a stroke-prediction repository named by its paper
  ([arXiv:2411.05597](https://arxiv.org/abs/2411.05597)): GitHub has blocked access to it.
- **Single-cohort calibre studies** already inside the pooled analyses in section 2.1, except where they
  disagree with them or are the longest follow-up.

The studies are a selection, not a systematic review: Hu 2023 and Li 2024 are the places to look for one.

## 7. Adding an entry

Load the `document-cvd` skill, which defines these tables and what belongs in them.
