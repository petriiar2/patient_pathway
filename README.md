# Agent-Based Simulation of the Patient Pathway for Non-Urgent Symptoms: the Case of Abdominal Bloating

**Iaroslav Petrishchev** · December 2026 · AnyLogic (Java) 

In Swedish primary care, non-urgent symptoms are treated step by step: the physician tries the simplest explanation first and avoids expensive examinations and referrals. For the majority of patients this is a reasonable strategy. Nevertheless, for the few who have a serious disease behind a harmless symptom, it costs time, and sometimes a life.

This project models the pathway of patients whose only symptom is abdominal bloating and asks one question: **can we, at a reasonable price, find the patients with serious diseases earlier?**

**In short:**

- **The best realistic option is an extended test package at the first visit** (FIT, faecal calprotectin, and CA-125 for women aged 50 and over). It reduces the number of patients who reach a life-threatening stage by 16% and cancer deaths by 7%. It costs 332 SEK more per patient (+1%) and does not add load on specialists.
- **A nurse call to patients who stopped coming strengthens this effect** (−23% and −11% respectively, even if only a quarter of them return), but the cost per patient grows by 17% and the number of patients seen by a specialist by 27%.
- **Earlier referral to a specialist also helps**, but it sends 47–132% more patients to specialists, which is hardly feasible in practice.

## Model

Each patient is an agent with a sex, an age, one true disease out of 14 and a stage of that disease. The doctor does not see the disease. He only has a *belief vector*, that is, a probability for each of the 14 diagnoses, which is updated by Bayes' rule after every test result, treatment outcome and alarm symptom:

$$\text{BELIEF}[d] \leftarrow \frac{\text{BELIEF}[d]\cdot P(\text{observation}\mid d)}{\sum_k \text{BELIEF}[k]\cdot P(\text{observation}\mid k)}$$

![Structure of the patient pathway model](model_scheme.png)

*Baseline scenario. Orange blocks are waiting times, blue blocks are appointments, diamonds are decision points; q is the probability that a patient stops coming after an unsuccessful treatment.*

| Group | Diseases | Share of patients |
|:--|:--|--:|
| Mild | lactose intolerance, functional dyspepsia, functional diarrhoea, functional bloating, functional constipation, IBS | ≈ 84% |
| Moderate | SIBO, coeliac disease, exocrine pancreatic insufficiency, IBD, *H. pylori* | ≈ 15% |
| Serious | colorectal, ovarian and other gastrointestinal cancers | ≈ 0.7% |

**Primary care.** At the first visit everyone gets the basic tests (Hb, CRP, tTG-IgA). After that the doctor treats the most likely disease, and if it does not help, the patient comes back for up to two new tests and the next treatment. For most functional diseases there are no specific tests, so the treatment itself is the test.

**Referral.** The patient is referred to a specialist if cancer or IBD becomes the leading hypothesis (fast-track), if CA-125 is positive in a woman aged 50 or over, if 12 months have passed without a result, or if the available tests are exhausted while the suspicion remains high. The specialist also has CT and transvaginal ultrasound, can repeat examinations and treats more effectively.

**Disease progression.** The disease develops in parallel with the pathway: green stage → yellow (an alarm symptom may appear) → red (life-threatening, straight to emergency care). It does not stop while the patient waits in a queue or stays at home.

**Dropout.** After each unsuccessful treatment in primary care the patient may stop coming. For a functional disease this means living with the symptoms; for a serious one it means lost time.

**Treatment and placebo.** The efficacy *e* reported in clinical trials already includes the placebo response *p*. Therefore, where *e* is a symptomatic response (functional diseases and IBD), a correct treatment cures with probability *e − p*, brings a temporary improvement followed by a relapse with probability *p*, and fails with probability *1 − e*. A wrong treatment can only bring a temporary improvement.

**Outputs.** For every patient the model counts costs (visits, tests, treatment, emergency care), time to cure and QALY over a common 10-year horizon with 3% discounting.

<details>
<summary>Implementation in AnyLogic (statechart of the patient agent)</summary>

![Statechart in AnyLogic](anylogic_model.png)

The left part is the disease, the right part is the pathway. The `callBranch` loop is the nurse call used in scenarios S6–S10.

</details>

## Data

The model relies only on public sources, about 150 in total: large cohort studies (first of all, a UK study of 1.9 million primary care patients with abdominal symptoms [1]), meta-analyses of tests and treatments, Swedish clinical guidelines and standardised care pathways (SVF), waiting-time statistics, regional price lists and quality-of-life studies.

It should be said directly that these data are very heterogeneous. They come from different countries, years and patient groups, and almost none of them describe exactly our case, a patient with bloating as the only symptom. Swedish data were preferred; where they do not exist, other sources, group averages or explicit assumptions were used. So individual values may well be inaccurate. Nevertheless, together they give a general picture with the right order of magnitude: which diseases are common and which are rare, what takes days and what takes months, what costs hundreds and what costs hundreds of thousands of kronor. For comparing scenarios with each other this matters more than the exact value of each parameter.

## Calibration and validation

The model was verified by distribution control, step-by-step tracing of individual patients and extreme conditions (perfect tests, perfect treatment, no progression, no queues). This was done before the placebo correction described above, which changed only the treatment outcome and the corresponding belief update.

The dropout probability *q* has no direct source. It was calibrated so that the share of IBS patients seen by a specialist falls within the published range of 4–23% [2]; in the calibrated baseline it is 21%. This indicator is therefore a calibration target and not a validation result.

| Indicator | Model | Published |
|:--|--:|:--|
| Cancers found in emergency care | 28.9% | 24.7% (Denmark) – 35.5% (Norway) [3] |
| Time to diagnosis, IBD | ≈ 6.1 months | median 6.2 (Crohn's disease) and 3.2 (ulcerative colitis) [4] |
| Time to diagnosis, coeliac disease | ≈ 1.6 months | 4 months, physician-dependent delay [5] |

The first two indicators agree with the literature, while coeliac disease is found faster than in reality. In general, external validation remains weak, since there are very few data on such a specific group of patients.

## Experiments

| Scenario | Change compared with the baseline |
|:--|:--|
| **S1** | FIT and faecal calprotectin for everyone at the first visit |
| **S2** | S1 + CA-125 for women aged 50 and over |
| **S3** | Referral to a specialist after 6 months instead of 12 |
| **S4**, **S5** | Referral after 4 or 8 failed treatment courses |
| **S6**, **S7**, **S8** | Nurse call 14 days after dropout (235 SEK per call); 25, 50 or 75% of patients return |
| **S9**, **S10** | S2 + nurse call with 25 or 50% return |

Each scenario was run 10 times with 50 000 patients per run. The scenario and the baseline share the same seeds, that is, exactly the same patients with the same diseases go through both versions of the system.

### Results

The main indicators, difference from the baseline and relative change (means of 10 paired runs, counts per 50 000 patients):

| Scenario | Cost per patient, SEK | QALY per 1000 patients | Red stage, n | Cancer deaths†, n | Seen by specialist, % | Endoscopies per 1000 | ICER, SEK/QALY |
|:--|--:|--:|--:|--:|--:|--:|--:|
| **S0**<br>baseline | 32 867 | 7 000.8 | 114.2 | 161.8 | 23.5 | 379.0 | – |
| **S1**<br>FIT + calprotectin | −65<br>−0.2% | +1.0<br>+0.0% | −6.5\*<br>−5.7% | −10.3\*<br>−6.4% | −0.6\*<br>−2.4% | −15.7\*<br>−4.1% | dominant |
| **S2**<br>S1 + CA-125 | +332\*<br>+1.0% | +4.1\*<br>+0.1% | −18.7\*<br>−16.4% | −11.4\*<br>−7.0% | +0.1<br>+0.5% | −9.1\*<br>−2.4% | 81 512 |
| **S3**<br>referral at 6 mo | +3 114\*<br>+9.5% | +38.2\*<br>+0.5% | −5.7<br>−5.0% | −7.4<br>−4.6% | +16.4\*<br>+69.7% | +210.6\*<br>+55.6% | 81 500 |
| **S4**<br>4 failed courses | +5 935\*<br>+18.1% | +73.5\*<br>+1.1% | −14.5\*<br>−12.7% | −12.5\*<br>−7.7% | +30.9\*<br>+131.6% | +401.3\*<br>+105.9% | 80 700 |
| **S5**<br>8 failed courses | +1 960\*<br>+6.0% | +24.6\*<br>+0.4% | −5.0<br>−4.4% | −8.5\*<br>−5.3% | +11.0\*<br>+46.7% | +140.2\*<br>+37.0% | 79 565 |
| **S6**<br>call, 25% return | +5 257\*<br>+16.0% | +49.3\*<br>+0.7% | −5.7<br>−5.0% | −9.1\*<br>−5.6% | +6.3\*<br>+26.8% | +81.1\*<br>+21.4% | 106 547 |
| **S7**<br>call, 50% return | +11 812\*<br>+35.9% | +109.7\*<br>+1.6% | −15.1\*<br>−13.2% | −9.1\*<br>−5.6% | +14.8\*<br>+63.2% | +188.9\*<br>+49.8% | 107 709 |
| **S8**<br>call, 75% return | +19 904\*<br>+60.6% | +187.0\*<br>+2.7% | −27.9\*<br>−24.4% | −21.1\*<br>−13.0% | +26.1\*<br>+111.0% | +327.2\*<br>+86.3% | 106 421 |
| **S9**<br>S2 + call 25% | +5 549\*<br>+16.9% | +52.5\*<br>+0.7% | −26.8\*<br>−23.5% | −18.5\*<br>−11.4% | +6.4\*<br>+27.2% | +71.8\*<br>+18.9% | 105 758 |
| **S10**<br>S2 + call 50% | +11 955\*<br>+36.4% | +112.7\*<br>+1.6% | −32.5\*<br>−28.5% | −20.0\*<br>−12.4% | +14.8\*<br>+62.8% | +176.2\*<br>+46.5% | 106 053 |

\* The 95% confidence interval of the difference excludes zero (t-distribution, 10 paired runs). QALY over 10 years, discounted 3%.<br>
† In emergency care and after cancer treatment. *Dominant* means cheaper and with more QALY on average; for S1 neither of these differences is significant.

<details>
<summary><b>Full comparison table with all metrics</b></summary>

| Metric | S0<br>baseline | S1<br>+FIT, Calpro | S2<br>S1 + CA-125 | S3<br>T<sub>max</sub> 6 mo | S4<br>K<sub>ref</sub> 4 | S5<br>K<sub>ref</sub> 8 | S6<br>Call 25% | S7<br>Call 50% | S8<br>Call 75% | S9<br>S2 + call 25% | S10<br>S2 + call 50% |
|:--|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| **Money and quality of life** | | | | | | | | | | | |
| Cost per patient, SEK | 32 867<br>± 141 | −65<br>−0.2% | +332\*<br>+1.0% | +3 114\*<br>+9.5% | +5 935\*<br>+18.1% | +1 960\*<br>+6.0% | +5 257\*<br>+16.0% | +11 812\*<br>+35.9% | +19 904\*<br>+60.6% | +5 549\*<br>+16.9% | +11 955\*<br>+36.4% |
| QALY per 1000 patients | 7 000.8<br>± 1.9 | +1.04<br>+0.0% | +4.07\*<br>+0.1% | +38.21\*<br>+0.5% | +73.54\*<br>+1.1% | +24.64\*<br>+0.4% | +49.34\*<br>+0.7% | +109.66\*<br>+1.6% | +187.03\*<br>+2.7% | +52.47\*<br>+0.7% | +112.73\*<br>+1.6% |
| **Critical outcomes (per 50 000 patients)** | | | | | | | | | | | |
| Red stage (emergency), n | 114.2<br>± 7.5 | −6.5\*<br>−5.7% | −18.7\*<br>−16.4% | −5.7<br>−5.0% | −14.5\*<br>−12.7% | −5.0<br>−4.4% | −5.7<br>−5.0% | −15.1\*<br>−13.2% | −27.9\*<br>−24.4% | −26.8\*<br>−23.5% | −32.5\*<br>−28.5% |
| of them cancer, n | 107.8<br>± 7.7 | −6.1\*<br>−5.7% | −18.4\*<br>−17.1% | −5.8\*<br>−5.4% | −13.4\*<br>−12.4% | −5.5<br>−5.1% | −5.4<br>−5.0% | −13.8\*<br>−12.8% | −25.3\*<br>−23.5% | −25.0\*<br>−23.2% | −31.3\*<br>−29.0% |
| Died in emergency, n | 89.5<br>± 6.8 | −3.8\*<br>−4.2% | −15.4\*<br>−17.2% | −5.0<br>−5.6% | −10.1\*<br>−11.3% | −5.3<br>−5.9% | −5.8<br>−6.5% | −11.8\*<br>−13.2% | −22.4\*<br>−25.0% | −19.8\*<br>−22.1% | −25.4\*<br>−28.4% |
| Cancer cured, n | 171.5<br>± 9.5 | +11.7\*<br>+6.8% | +20.0\*<br>+11.7% | +10.0\*<br>+5.8% | +20.3\*<br>+11.8% | +11.1\*<br>+6.5% | +9.7\*<br>+5.7% | +16.9\*<br>+9.9% | +35.4\*<br>+20.6% | +29.2\*<br>+17.0% | +32.1\*<br>+18.7% |
| Cancer deaths†, n | 161.8<br>± 6.3 | −10.3\*<br>−6.4% | −11.4\*<br>−7.0% | −7.4<br>−4.6% | −12.5\*<br>−7.7% | −8.5\*<br>−5.3% | −9.1\*<br>−5.6% | −9.1\*<br>−5.6% | −21.1\*<br>−13.0% | −18.5\*<br>−11.4% | −20.0\*<br>−12.4% |
| Cancer treated at stage I–II, n | 136.9<br>± 5.5 | +2.6<br>+1.9% | +14.2\*<br>+10.4% | +7.2\*<br>+5.3% | +14.2\*<br>+10.4% | +6.3\*<br>+4.6% | +6.9\*<br>+5.0% | +15.9\*<br>+11.6% | +29.8\*<br>+21.8% | +17.8\*<br>+13.0% | +23.0\*<br>+16.8% |
| **Time and serious group** | | | | | | | | | | | |
| Time to cure, serious, days | 153<br>± 8 | −9\*<br>−5.9% | −23\*<br>−14.9% | +2<br>+1.6% | −4<br>−2.4% | −1<br>−0.8% | +4<br>+2.6% | +2<br>+1.0% | +5<br>+3.6% | −20\*<br>−12.9% | −9<br>−6.2% |
| Time to cure, IBD, days | 243<br>± 7 | −31\*<br>−12.7% | −31\*<br>−12.8% | −1<br>−0.3% | −11\*<br>−4.6% | −5<br>−1.9% | +1<br>+0.5% | +9\*<br>+3.8% | +8<br>+3.1% | −29\*<br>−11.8% | −26\*<br>−10.6% |
| Time to cure, all, days | 244.5<br>± 0.5 | +0.9<br>+0.4% | −1.1\*<br>−0.5% | −31.9\*<br>−13.1% | −66.1\*<br>−27.1% | −25.9\*<br>−10.6% | +18.5\*<br>+7.6% | +39.1\*<br>+16.0% | +58.4\*<br>+23.9% | +18.6\*<br>+7.6% | +38.6\*<br>+15.8% |
| Cost per serious patient, SEK | 259 954<br>± 6 766 | −10 947\*<br>−4.2% | −10 312\*<br>−4.0% | +2 078<br>+0.8% | +2 829<br>+1.1% | +1 811<br>+0.7% | −3 638\*<br>−1.4% | +517<br>+0.2% | −5 053<br>−1.9% | −15 444\*<br>−5.9% | −16 369\*<br>−6.3% |
| QALY per serious patient | 4.395<br>± 0.097 | +0.167\*<br>+3.8% | +0.187\*<br>+4.3% | +0.114<br>+2.6% | +0.184\*<br>+4.2% | +0.134\*<br>+3.0% | +0.141\*<br>+3.2% | +0.149\*<br>+3.4% | +0.323\*<br>+7.3% | +0.325\*<br>+7.4% | +0.336\*<br>+7.6% |
| **Load on the system** | | | | | | | | | | | |
| Seen by specialist, % | 23.49<br>± 0.11 | −0.57\*<br>−2.4% | +0.12<br>+0.5% | +16.38\*<br>+69.7% | +30.92\*<br>+131.6% | +10.97\*<br>+46.7% | +6.29\*<br>+26.8% | +14.84\*<br>+63.2% | +26.08\*<br>+111.0% | +6.38\*<br>+27.2% | +14.75\*<br>+62.8% |
| Endoscopies per 1000 patients | 379.0<br>± 2.2 | −15.7\*<br>−4.1% | −9.1\*<br>−2.4% | +210.6\*<br>+55.6% | +401.3\*<br>+105.9% | +140.2\*<br>+37.0% | +81.1\*<br>+21.4% | +188.9\*<br>+49.8% | +327.2\*<br>+86.3% | +71.8\*<br>+18.9% | +176.2\*<br>+46.5% |
| GP visits per patient | 5.74<br>± 0.02 | +0.04\*<br>+0.6% | +0.00<br>+0.0% | −1.12\*<br>−19.5% | −2.09\*<br>−36.4% | −0.75\*<br>−13.1% | +0.68\*<br>+11.9% | +1.52\*<br>+26.5% | +2.50\*<br>+43.6% | +0.70\*<br>+12.2% | +1.54\*<br>+26.8% |
| Tests per patient | 8.97<br>± 0.01 | +0.71\*<br>+7.9% | +0.86\*<br>+9.6% | +1.15\*<br>+12.8% | +2.19\*<br>+24.4% | +0.77\*<br>+8.6% | +0.66\*<br>+7.3% | +1.48\*<br>+16.5% | +2.49\*<br>+27.8% | +1.40\*<br>+15.6% | +2.08\*<br>+23.2% |
| Self-managed, % | 60.97<br>± 0.15 | +0.01<br>+0.0% | −0.36\*<br>−0.6% | −4.33\*<br>−7.1% | −8.16\*<br>−13.4% | −2.65\*<br>−4.3% | −6.29\*<br>−10.3% | −14.16\*<br>−23.2% | −24.19\*<br>−39.7% | −6.50\*<br>−10.7% | −14.37\*<br>−23.6% |
| **ICER, SEK/QALY** | – | dominant | 81 512 | 81 500 | 80 700 | 79 565 | 106 547 | 107 709 | 106 421 | 105 758 | 106 053 |

S0 is given as mean ± half-width of the 95% confidence interval, the scenarios as difference from S0 and relative change. *Self-managed* are patients who left the system and live with the symptoms; IBD – inflammatory bowel disease; T<sub>max</sub> – time limit before referral; K<sub>ref</sub> – number of failed courses before referral.

</details>

**Baseline.** Almost 29% of cancer patients are found only in emergency care, that is, the main system simply misses them. At the same time, 61% of all patients eventually leave without being cured. Most of them have functional diseases, for which the real effect of treatment beyond placebo is small.

**S1–S2, extended first visit.** S1 changes neither the average cost nor QALY significantly, but it already reduces cancer deaths by 6% and the time to cure for IBD by a month. S2 goes further: 16% fewer patients at the red stage, 12% more cured cancers and 7% fewer cancer deaths. The cost grows by 332 SEK per patient, while a serious patient becomes about 10 000 SEK cheaper. The load on specialists does not change significantly, and the number of endoscopies even falls by 2%. It is worth noting that CA-125 mainly prevents late emergency cases; the additional reduction in deaths compared with S1 is not significant.

**S3–S5, earlier referral.** Patients are cured 11–27% faster and visit the GP 13–36% less often. However, there are 47–132% more patients at the specialist and 37–106% more endoscopies, while only S4 significantly reduces the number of patients at the red stage. Taking into account that it is already difficult to get to a specialist, changes of this scale are hardly feasible.

**S6–S8, nurse call.** These scenarios give the largest gain in QALY, 49–187 per 1000 patients, and significantly reduce cancer deaths (by 6–13%). Nevertheless, almost the entire QALY gain comes from patients with mild and moderate diseases, simply because they are the majority. The price is noticeable: +16–61% in cost per patient and +27–111% in patients seen by a specialist. The ICER is almost the same for all return rates, about 107 000 SEK/QALY, so the effect scales practically linearly.

**S9–S10, combination.** The two ideas work well together: the red stage is reduced by 23–28% and cancer deaths by 11–12%, and there are 17–19% more cured cancers. Compared with the nurse call alone (S6), adding the extended tests (S9) costs only about 290 SEK more per patient and prevents another 21 red-stage cases per 50 000 patients.

**Cost-effectiveness.** The ICER of all scenarios (at most about 108 000 SEK/QALY) is well below the Swedish willingness-to-pay level of 500 000–1 000 000 SEK/QALY [6]. For S2–S5 it is practically the same, about 80 000 SEK/QALY. So it is not the price that separates the scenarios, but the load on specialists and feasibility.

## Conclusion

A system oriented towards pronounced symptoms copes poorly with patients who do not have them. Among the tested changes, the extended test package at the first visit (S2) is the most realistic one: it finds serious diseases earlier, costs little and does not require additional specialists. If a contact service can bring back at least a quarter of the patients who stopped coming, the combination (S9) improves the outcomes further, but such a service needs staff, additional specialist capacity and a separate study.

## Limitations

- **No capacity limit.** Waiting times do not grow with the load, so the results of S3–S10, which increase the load on specialists, are an optimistic estimate.
- **Calibrated dropout.** The effect of the nurse call depends directly on *q*, and the share of patients who leave the system could not be checked against published data.
- **Few cancer patients.** There are about 370 of them per run, so the conclusions about them are sensitive to randomness. With 10 scenarios and about 20 metrics, some significant differences may also be accidental.
- **Heterogeneous data.** The absolute values should be treated as approximate; the comparison between scenarios is more reliable.

This is a course project and not a basis for clinical decisions.

## Full text

This page is a short summary. The full report contains the complete data tables with all the sources, the decision rules of the model, verification and a detailed discussion. **For the full text, please contact the author:** Iaroslav Petrishchev, [iarpet@kth.se](mailto:iarpet@kth.se).

*Use of AI tools: Claude was used for searching for information, for consultation on modelling and code writing*

## Key references

1. Herbert A. et al. *PLoS Med* 2021;18:e1003708. [doi:10.1371/journal.pmed.1003708](https://doi.org/10.1371/journal.pmed.1003708)
2. Hungin A. P. S. et al. *Aliment Pharmacol Ther* 2014;40:1133–1145. [doi:10.1111/apt.12957](https://doi.org/10.1111/apt.12957)
3. McPhail S. et al. *Lancet Oncol* 2022;23:587–600. [doi:10.1016/S1470-2045(22)00127-9](https://doi.org/10.1016/S1470-2045%2822%2900127-9)
4. Jayasooriya N. et al. *Aliment Pharmacol Ther* 2023;57:635–652. [doi:10.1111/apt.17370](https://doi.org/10.1111/apt.17370)
5. Lenti M. V. et al. *Dig Liver Dis* 2023;55:743–750. [doi:10.1016/j.dld.2022.11.021](https://doi.org/10.1016/j.dld.2022.11.021)
6. Persson U., Olofsson S. *Läkartidningen*, 20 August 2018. [Link](https://lakartidningen.se/opinion/debatt/ett-qaly-ar-vart-mer-an-tva-miljoner-kronor/)
