# Cardiovascular Health: Exploratory Data Mining and Association Rule Analysis

**Authors:** Khadiza Tul Kobra and Md Sharuf Hossain
**Dataset:** National Health and Nutrition Examination Survey (NHANES), 2017–2018
**Methods:** Exploratory data analysis (EDA), frequent itemset mining, Apriori association rules

## Abstract

Cardiovascular disease (CVD) is associated with a complex combination of demographic, metabolic, socioeconomic, and behavioral characteristics. This project explores these relationships using publicly available NHANES 2017–2018 data. Twelve survey components were integrated by participant identifier, producing a dataset of 9,235 records and 37 columns before feature engineering. The original notebook identified 527 records with at least one reported cardiovascular condition (5.71% of the merged records). Exploratory comparisons showed a higher median body mass index (29.7 vs. 25.5 kg/m²), systolic blood pressure (130.7 vs. 117.3 mmHg), and triglyceride concentration (109.5 vs. 84.0 mg/dL) among records flagged for CVD. A randomly selected subset of 2,000 imputed records was transformed into categorical transactions and mined with Apriori. One prominent association linked reported angina and coronary heart disease with reported heart attack (support 0.55%, confidence 68.75%, lift 24.12). These results illustrate the potential of data mining to uncover co-occurring health characteristics, but they do not establish causal risk factors, prospective predictive accuracy, or nationally representative disease prevalence. Missingness, cohort eligibility, survey design, and small rule support require particular attention in future analysis.

## 1. Research objectives

The project investigates three exploratory questions:

1. How does the frequency of reported CVD vary across demographic groups in the available records?
2. How do clinical measurements, sleep duration, and socioeconomic characteristics differ between records with and without a positive CVD flag?
3. Which combinations of categorical health characteristics co-occur with specific reported cardiovascular conditions?

The intended scope also included hypertension. A blood-pressure-based hypertension flag was engineered, but the implemented association-rule target filter does not actually select hypertension as a consequent. Accordingly, hypertension-specific outcome rules are not reported as completed results.

## 2. Data sources

The source is the [CDC/NCHS NHANES 2017–2018 data release](https://wwwn.cdc.gov/nchs/nhanes/search/DataPage.aspx?Cycle=2017-2018). The notebook reads SAS transport (`.xpt`) files through pandas.

| NHANES component | File | Variables used in the notebook |
|---|---|---|
| Demographics | `DEMO_J.xpt` | Age, gender, race/ethnicity, education, marital status, poverty-income ratio |
| Alcohol use | `ALQ_J.xpt` | Lifetime alcohol use, past-year drinking frequency |
| Body measures | `BMX_J.xpt` | BMI, waist circumference |
| Blood pressure | `BPX_J.xpt` | Three systolic and diastolic measurements |
| Cardiovascular health | `CDQ_J.xpt` | Chest pain, shortness of breath |
| Diabetes | `DIQ_J.xpt` | Diabetes diagnosis, insulin use, reported diabetes-related risk item |
| Drug use | `DUQ_J.xpt` | Lifetime marijuana use |
| Medical conditions | `MCQ_J.xpt` | Congestive heart failure, coronary heart disease, angina, heart attack |
| Occupation | `OCQ_J.xpt` | Employment status, hours worked |
| Sleep disorders | `SLQ_J.xpt` | Weekday/workday sleep hours, reported trouble sleeping, snoring frequency |
| Total cholesterol | `TCHOL_J.xpt` | Total cholesterol |
| Triglycerides | `TRIGLY_J.xpt` | Triglyceride concentration |

The downloaded folder also contained `BPQ_J.xpt` and `HDL_J.xpt`, but neither was merged or analyzed in the supplied workflow.

### 2.1 Dataset overview

| Processing stage | Records | Columns |
|---|---:|---:|
| Outer-joined data | 9,235 | 37 |
| After EDA-derived features and imputation | 9,235 | 40 |
| Randomly sampled for pattern mining | 2,000 | 40 |
| Transaction-encoded Apriori input | 2,000 | 27 binary items |

No duplicate participant identifiers were detected after the merge. The row counts are not counts of eligible adults with complete observed responses: the outer join retains participants from other modules even when their demographics or CVD history are missing.

## 3. Methodology

### 3.1 Integration and preprocessing

The notebook follows this sequence:

1. Load selected questionnaire, examination, and laboratory files.
2. Select relevant variables, rename fields, and recode many yes/no responses into readable categories.
3. Filter the demographics module to participants aged 18 or older, then combine all selected modules using sequential **outer joins** on `SEQN`.
4. Calculate participant-level blood pressure means using available readings, and apply range checks to selected sleep and lipid measurements.
5. Examine missingness, descriptive statistics, and CVD-related visualizations **before** imputing missing values.
6. Fill missing numeric-dtype fields with their column medians and object/category fields with their modes.
7. Sample 2,000 rows using `random_state=42`, recompute blood pressure means, construct categorical features, and encode transactions.
8. Mine frequent itemsets and association rules, then filter and rank rules by lift and confidence.

The imputed table is exported as `Health_latest_cleaned.csv` before sampling. Despite a notebook message describing the sampled rows as complete cases, these are **imputed records**, not an original complete-case cohort.

### 3.2 Outcome and feature definitions

**CVD flag.** A record is marked positive if at least one of the following self-reported conditions is coded Yes:

- Congestive heart failure (`MCQ160B`)
- Coronary heart disease (`MCQ160C`)
- Angina (`MCQ160D`)
- Heart attack (`MCQ160E`)

This is a four-condition composite rather than a comprehensive CVD diagnosis. Stroke, for example, is not included. The notebook treats records without a positive response as negative, even when disease-history responses are missing; such records should not be interpreted as confirmed disease-free.

**Hypertension flag.** The code sets `hypertension=1` when reconstructed mean systolic pressure is at least 130 mmHg or mean diastolic pressure is at least 80 mmHg. Otherwise, it assigns 0. This is an operational threshold in the notebook rather than a diagnosis, and it does not incorporate medication or clinical history.

**BMI categories.** BMI is discretized using cut points 0, 18.5, 25, 30, and 100 into Underweight, Normal, Overweight, and Obese, with pandas' default right-closed intervals. This is the implemented categorization, not a validated classification for all ages. Values falling exactly on the cut points are included in the lower category.

### 3.3 Missing data

Missingness varied considerably across modules prior to imputation.

| Variable | Missing records | Missing (%) |
|---|---:|---:|
| Triglycerides | 6,402 | 69.32 |
| Lifetime marijuana use | 6,036 | 65.36 |
| Past-year drinking frequency | 5,739 | 62.14 |
| Poverty-income ratio | 4,214 | 45.63 |
| Lifetime alcohol use | 4,105 | 44.45 |
| Angina | 3,696 | 40.02 |
| Heart attack | 3,676 | 39.81 |
| Age | 3,379 | 36.59 |
| Sleep duration | 3,122 | 33.81 |
| Mean systolic blood pressure | 2,521 | 27.30 |
| BMI | 1,230 | 13.32 |
| Diabetes diagnosis | 342 | 3.70 |

The table reflects missing values after outer joins and initial recoding, including potentially ineligible participants, questionnaire skips, laboratory subsampling, and nonresponse. Global median/mode imputation was the approach used in the original notebook, but it cannot distinguish those mechanisms.

### 3.4 Apriori and association rules

Eleven categorical variables were used for mining: BMI category, diabetes diagnosis, hypertension flag, four individual cardiovascular conditions, lifetime alcohol use, lifetime marijuana use, trouble sleeping, and snoring frequency. Each row was converted into a transaction of the form `Variable=Value` using `mlxtend.preprocessing.TransactionEncoder`.

For an association rule **A → B**, where A is an antecedent itemset and B is a consequent:

| Metric | Definition | Interpretation |
|---|---|---|
| Support | P(A ∩ B) | Fraction of transactions containing both A and B |
| Confidence | P(B given A) | Fraction of transactions containing A that also contain B |
| Lift | P(B given A) / P(B) | Co-occurrence relative to B's overall sample frequency |

The effective code parameters were:

| Parameter | Value |
|---|---|
| Minimum itemset support | 0.005 (0.5%; at least 10 of 2,000 transactions) |
| Minimum rule lift | 1.2 |
| Minimum final rule confidence | 0.20 (20%) |
| Maximum final antecedent length | 3 items |
| Consequent length | 1 item |
| Ranking | Descending lift, then confidence |

The heading in the notebook says 5% support, but the executable value is 0.005, equivalent to **0.5%**. The mining results use 0.5%.

## 4. Exploratory results

### 4.1 Reported cardiovascular conditions

Among the 9,235 merged records, 527 were flagged positive for at least one of the four conditions, or **5.71%**. Individual positive-response counts are shown below. Participants may report multiple conditions, so the counts are not additive.

| Condition | Records reporting Yes |
|---|---:|
| Heart attack | 270 |
| Coronary heart disease | 265 |
| Congestive heart failure | 201 |
| Angina | 161 |

![Original notebook chart: counts of reported cardiovascular conditions](figures/cvd-condition-counts.png)

*Figure 1. Positive responses for individual conditions before imputation. These are unweighted counts, not population prevalence estimates.*

### 4.2 Age-related patterns

The notebook's age-group chart shows increasing observed CVD-positive fractions across available age groups.

| Actual age interval used in code | CVD-positive fraction |
|---|---:|
| 18–30 | 0.6% |
| 31–45 | 1.7% |
| 46–60 | 7.0% |
| 61–75 | 16.6% |
| 76–80 | 27.7% |

![Original notebook chart: CVD-positive fraction across age groups](figures/cvd-by-age.png)

*Figure 2. The original chart's labels do not match the right-closed intervals implemented by pandas. The table reports the actual integer age intervals observed in the notebook, given the saved age range of 18–80.*

The increase across older groups is a descriptive pattern in the records with observed ages. It does not establish age-adjusted risk or a causal relationship. The gender, alcohol, marijuana, and education count plots are not used for numerical subgroup comparisons because some percentage labels use incorrect denominators.

### 4.3 Clinical, sleep, and socioeconomic measurements

The following median values were transcribed from the notebook's saved, pre-imputation box plots. Each comparison uses the available observations for that measurement; exact subgroup denominators are not printed in the notebook.

| Measurement | No positive CVD response | CVD-positive | Difference (positive − other) |
|---|---:|---:|---:|
| BMI (kg/m²) | 25.5 | 29.7 | +4.2 |
| Mean systolic BP (mmHg) | 117.3 | 130.7 | +13.4 |
| Mean diastolic BP (mmHg) | 69.3 | 69.3 | 0.0 |
| Total cholesterol (mg/dL) | 176.0 | 165.0 | −11.0 |
| Triglycerides (mg/dL) | 84.0 | 109.5 | +25.5 |
| Weekday/workday sleep (hours) | 8.0 | 8.0 | 0.0 |
| Poverty-income ratio | 2.13 | 1.81 | −0.32 |

![Original notebook chart: BMI by CVD flag](figures/bmi-by-cvd.png)

*Figure 3. The CVD-positive group has a higher median BMI in the unadjusted comparison.*

![Original notebook chart: mean systolic blood pressure by CVD flag](figures/systolic-bp-by-cvd.png)

*Figure 4. The CVD-positive group has a higher median systolic pressure.*

![Original notebook chart: triglycerides by CVD flag](figures/triglycerides-by-cvd.png)

*Figure 5. The CVD-positive group has a higher median triglyceride concentration among participants with observed values. Triglycerides have substantial missingness.*

![Original notebook chart: poverty-income ratio by CVD flag](figures/poverty-income-ratio-by-cvd.png)

*Figure 6. The median poverty-income ratio is lower for CVD-positive records.*

Higher median BMI, systolic blood pressure, and triglycerides stand out in the descriptive comparisons. The lower median total cholesterol in the CVD-positive group should not be interpreted as a protective effect of higher cholesterol; treatment, age, sample composition, and other unmeasured factors could contribute. Similar median sleep duration does not rule out differences in sleep quality or the distribution of sleep hours. None of these comparisons includes adjustment for confounders or formal statistical significance testing.

## 5. Frequent patterns and association rules

### 5.1 Frequent itemsets

The 2,000 sampled records contained 124 positive composite CVD flags before recomputation (6.2%). The most frequent individual items were negative cardiovascular-condition responses, reflecting both the relative rarity of positive outcomes and the imputation strategy.

| Frequent itemset | Support |
|---|---:|
| Angina = No | 98.00% |
| Congestive heart failure = No | 97.55% |
| Heart attack = No | 97.15% |
| Coronary heart disease = No | 96.65% |
| Angina = No AND congestive heart failure = No | 96.10% |

From the displayed singleton supports, the sample contained 40 positive angina items, 49 positive heart failure items, 57 positive heart attack items, and 67 positive coronary heart disease items after imputation/encoding.

![Original notebook chart: top ten frequent itemsets containing a recognized cardiovascular target](figures/frequent-cvd-itemsets.png)

*Figure 7. Displayed frequent itemsets containing at least one of the recognized individual disease targets. Alcohol and marijuana items occur in several patterns, but their inclusion is not evidence of independent effects.*

### 5.2 Selected association rules

Only rules with completely visible antecedents in the saved tabular output are reproduced below; ellipses in the notebook prevent reliable reconstruction of some other entries. These examples are selected from the final ranked results, not necessarily the top three rows.

| Antecedent (A) | Consequent (B) | Support | Joint count | Confidence | Lift |
|---|---|---:|---:|---:|---:|
| Angina = Yes AND coronary heart disease = Yes | Heart attack = Yes | 0.55% | 11 | 68.75% | 24.12 |
| Heart attack = Yes AND BMI category = Overweight | Angina = Yes | 0.55% | 11 | 45.83% | 22.92 |

For the first rule, 11 of the 16 records reporting both angina and coronary heart disease also report a heart attack. The baseline heart attack item frequency is 57/2,000 (2.85%); dividing 68.75% by 2.85% gives a lift of approximately 24.12. The large lift reflects strong co-occurrence in this sample relative to a rare consequent. Because only 11 transactions contain the full pattern, its stability remains uncertain.

The second rule identifies co-occurrence of angina, reported heart attack, and overweight BMI. It does not establish that being overweight caused angina or that the rule can predict future diagnoses.

The notebook's highest displayed final lift is approximately 25.73 (confidence 73.33%, support 0.55%), but the full antecedent is truncated in the saved table; it is therefore not reported as a named rule.

### 5.3 What the patterns reveal—and what they do not

The strongest reported rules frequently involve already-reported cardiovascular conditions. This is useful for describing disease co-occurrence but is not equivalent to identifying independent, modifiable risk factors. The overlap between individual disease items would also make these rules unsuitable as evidence of a validated prospective risk prediction system.

No train/test split, classifier, external validation, ROC-AUC, or diagnostic performance assessment was executed. The project is an unsupervised association-mining study rather than a clinical prediction model.

## 6. Discussion and limitations

| Issue | Consequence |
|---|---|
| **Cohort eligibility** | Filtering only the demographics module and using outer joins reintroduces records without observed adult ages. An adult-only analysis was not enforced on the final table. |
| **Missing CVD status** | Approximately 40% of individual disease-history responses are missing. The composite flags classify nonpositive responses as negative, potentially misclassifying unknown outcomes. |
| **Imputation** | Global modes/medians may suppress variation and manufacture common combinations, especially for marijuana, alcohol, and triglycerides. Numeric-valued sleep and lipid columns are object dtype in the saved output and follow the categorical/mode branch rather than the numeric/median branch. |
| **Survey design** | NHANES weights, strata, and primary sampling units were not used. Different eligibility and subsample weights may be required for different components. Results are sample descriptions, not U.S. population estimates. |
| **Unadjusted comparisons** | Age, medication use, comorbidities, and socioeconomic variables may confound the reported group differences. |
| **Rare itemsets and multiple comparisons** | The minimum support permits patterns involving only ten transactions. Ranking many rules by lift can highlight unstable patterns and does not provide statistical significance. |
| **Target encoding** | `has_cvd=1` is absent from the transaction columns, and the filter requests `hypertension=Yes` while the encoder generates `hypertension=1`. The final target rules therefore concern individual cardiovascular conditions only. |
| **Category and visualization checks** | The age/BMI cut-point boundaries, group percentage annotations, alcohol-frequency coding, and anomalous near-zero SAS values need review. |
| **Cross-sectional design** | Exposures and reported conditions are observed without a prospective temporal sequence. Association rules cannot establish causality or future clinical risk. |

The official [alcohol questionnaire/codebook](https://wwwn.cdc.gov/nchs/data/nhanes/public/2017/datafiles/ALQ_J.htm) defines ALQ111 as lifetime consumption of at least one drink (not twelve, as a notebook comment states). ALQ121's valid zero category is excluded by the current recoding, while nonresponse codes 77 and 99 are retained initially. These should be corrected before a revised analysis. The [sleep codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/SLQ_J.htm) should similarly guide validation of snoring and sleep-duration values.

## 7. Reproducibility

### Software

- Python 3
- pandas and NumPy
- Matplotlib and Seaborn
- mlxtend (Apriori, association rules, transaction encoding)
- Jupyter Notebook or Google Colab

### Running the original workflow

1. Download the twelve source `.xpt` files listed in Section 2 from the official NHANES 2017–2018 release.
2. Place them in a local `health_data/` directory.
3. Install the necessary packages and open the original notebook:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn mlxtend jupyter
   jupyter notebook
   ```

4. Open `cardiovascular_health.ipynb`. The notebook is configured to load the NHANES files directly from the local `health_data/` directory.
5. Execute cells in order. The notebook creates an imputed CSV and generates plots and association-rule tables.

The reported sampling operation uses `random_state=42`. Package versions were not pinned in the supplied notebook, so exact reproduction across environments is not guaranteed. The figures included in this report are original saved notebook outputs, not newly rerun analyses. All values in this report were checked against saved notebook code, tables, or plot annotations; raw XPT files were not provided and the full analysis was not rerun.

## 8. Future work

1. Define an eligible adult analysis cohort **after** joins; distinguish observed positive, observed negative, and unknown CVD outcomes.
2. Validate survey codes, variable eligibility, skip patterns, and imported numeric data types against the official codebooks.
3. Implement an appropriate missing-data strategy with sensitivity analyses, preserving outcome missingness and accounting for structural missingness.
4. Incorporate NHANES survey weights, strata, and primary sampling units, selecting component-appropriate weights.
5. Correct subgroup percentage calculations, BMI boundaries, and target encoding. Include an explicitly defined aggregate CVD or hypertension item when answering those outcome-specific questions.
6. Evaluate rules with stronger minimum joint counts, resampling stability, and independent validation; distinguish disease co-occurrence rules from exposure-only antecedents.
7. Investigate sleep complaints, diabetes, hypertension, and socioeconomic disadvantage using survey-adjusted multivariable models with uncertainty estimates and prespecified interaction analyses.

## 9. Conclusion

This project demonstrates an end-to-end approach to integrating heterogeneous public health data, visualizing cardiovascular health characteristics, and extracting interpretable association rules. The saved analyses highlight age-related differences, higher median BMI and systolic blood pressure among records reporting CVD, and strong co-occurrence among particular reported cardiovascular conditions. The observed patterns are exploratory and hypothesis-generating. A revised cohort definition, validated preprocessing, appropriate survey analysis, and rule stability assessment are essential before interpreting these associations as evidence about population health or clinical risk.

## Data and documentation

- Centers for Disease Control and Prevention, National Center for Health Statistics. [NHANES 2017–2018: Data, Documentation, Codebooks](https://wwwn.cdc.gov/nchs/nhanes/search/DataPage.aspx?Cycle=2017-2018).
- CDC/NCHS. [NHANES Tutorial: Weighting](https://wwwn.cdc.gov/nchs/nhanes/tutorials/weighting.aspx).
- CDC/NCHS. [Alcohol Use (ALQ_J) documentation and codebook](https://wwwn.cdc.gov/nchs/data/nhanes/public/2017/datafiles/ALQ_J.htm).
- CDC/NCHS. [Sleep Disorders (SLQ_J) documentation and codebook](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/SLQ_J.htm).

**Source analysis:** Original cardiovascular health data mining notebook by Khadiza Tul Kobra and Md Sharuf Hossain.
