# -- Step 1: First ICU Stay per Patient from Yash
```bash
DROP MATERIALIZED VIEW IF EXISTS mv_first_icu CASCADE;
CREATE MATERIALIZED VIEW mv_first_icu AS
SELECT
    i.subject_id,
    i.hadm_id,
    i.icustay_id,
    i.intime,
    i.outtime,
    i.los AS icu_los_days,
    ROW_NUMBER() OVER (PARTITION BY i.subject_id ORDER BY i.intime) AS rn
FROM icustays i;
```

# -- Step 2: Adult First ICU Cohort with Admission and Patient info (Also Yash)
```bash
DROP MATERIALIZED VIEW IF EXISTS mv_adult_first_icu CASCADE;
CREATE MATERIALIZED VIEW mv_adult_first_icu AS
WITH base AS (
  SELECT
    f.subject_id,
    f.hadm_id,
    f.icustay_id,
    f.intime,
    f.outtime,
    f.icu_los_days,
    a.admittime,
    a.dischtime,
    a.admission_type,
    a.hospital_expire_flag,
    p.gender,
    EXTRACT(YEAR FROM a.admittime) - EXTRACT(YEAR FROM p.dob) AS age_years
  FROM mv_first_icu f
  JOIN admissions a ON f.hadm_id = a.hadm_id
  JOIN patients p ON f.subject_id = p.subject_id
  WHERE f.rn = 1
)
SELECT
  *,
  (EXTRACT(EPOCH FROM (dischtime - admittime)) / 86400.0) AS hosp_los_days,
  CASE
    WHEN UPPER(admission_type) = 'ELECTIVE' THEN 'elective'
    ELSE 'non-elective'
  END AS admission_type_grp
FROM base
WHERE age_years BETWEEN 16 AND 90;
```

#-- Step 3: Detailed ICD-9 Diagnoses with Titles (Yash)
```bash
DROP MATERIALIZED VIEW IF EXISTS mv_dx_detailed CASCADE;
CREATE MATERIALIZED VIEW mv_dx_detailed AS
SELECT
  d.hadm_id,
  d.icd9_code,
  COALESCE(dd.long_title, 'Unknown ICD9 code') AS icd9_long_title
FROM diagnoses_icd d
LEFT JOIN d_icd_diagnoses dd ON dd.icd9_code = d.icd9_code;
```

# -- Step 4: Per Admission ICD-9 Code Aggregation (Yash)
```bash
DROP MATERIALIZED VIEW IF EXISTS mv_dx_by_hadm CASCADE;
CREATE MATERIALIZED VIEW mv_dx_by_hadm AS
WITH distinct_dx AS (
  SELECT DISTINCT hadm_id, icd9_code, icd9_long_title FROM mv_dx_detailed
),
ordered_dx AS (
  SELECT hadm_id, icd9_code, icd9_long_title FROM distinct_dx ORDER BY hadm_id, icd9_code
)
SELECT
  hadm_id,
  COUNT(*) AS n_distinct_icd9,
  ARRAY_AGG(icd9_code) AS icd9_codes,
  ARRAY_AGG(icd9_code || ' — ' || icd9_long_title) AS icd9_code_titles,
  JSONB_AGG(JSONB_BUILD_OBJECT('code', icd9_code, 'title', icd9_long_title)) AS icd9_json
FROM ordered_dx
GROUP BY hadm_id;
```

# -- Step 5: Elixhauser Comorbidity One-Hot Encoding (NEW)
Took the reference code from the github to convert the ICD9 coes. This query converts the Elixhauser comorbidity data in mimiciv_derived.elixhauser from a long format (one row per comorbidity per hospital admission) into a wide one-hot encoded format (one row per admission with binary 0/1 flags). Using a CASE WHEN structure for each comorbidity, the query checks whether a given admission had that comorbidity and assigns a value of 1 if present or 0 if not. The MAX() aggregation is used to collapse multiple rows into a single row per hadm_id, ensuring each comorbidity flag is correctly represented. The result is a machine-learning-ready matrix of Elixhauser comorbidities, with one column per condition and one row per hospital admission.

ISSUE *** We need to update with the ICD10 codes as well
```bash
\copy (
  WITH eliflg AS (
    SELECT
      hadm_id,
      icd9_code,

      CASE
        WHEN icd9_code IN ('39891','40201','40211','40291','40401','40403','40411','40413','40491','40493')
          OR SUBSTR(icd9_code, 1, 4) IN ('4254','4255','4257','4258','4259')
          OR SUBSTR(icd9_code, 1, 3) = '428'
        THEN 1 ELSE 0
      END AS congestive_heart_failure,

      CASE
        WHEN icd9_code IN ('42613','42610','42612','99601','99604')
          OR SUBSTR(icd9_code, 1, 4) IN ('4260','4267','4269','4270','4271','4272','4273','4274','4276','4278','4279','7850','V450','V533')
        THEN 1 ELSE 0
      END AS cardiac_arrhythmias,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('0932','7463','7464','7465','7466','V422','V433')
          OR SUBSTR(icd9_code, 1, 3) IN ('394','395','396','397','424')
        THEN 1 ELSE 0
      END AS valvular_disease,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('4150','4151','4170','4178','4179')
          OR SUBSTR(icd9_code, 1, 3) = '416'
        THEN 1 ELSE 0
      END AS pulmonary_circulation_disorder,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('0930','4373','4431','4432','4438','4439','4471','5571','5579','V434')
          OR SUBSTR(icd9_code, 1, 3) IN ('440','441')
        THEN 1 ELSE 0
      END AS peripheral_vascular_disorder,

      CASE
        WHEN SUBSTR(icd9_code, 1, 3) = '401'
        THEN 1 ELSE 0
      END AS hypertension_uncomplicated,

      CASE
        WHEN SUBSTR(icd9_code, 1, 3) IN ('402','403','404','405')
        THEN 1 ELSE 0
      END AS hypertension_complicated,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('3341','3440','3441','3442','3443','3444','3445','3446','3449')
          OR SUBSTR(icd9_code, 1, 3) IN ('342','343')
        THEN 1 ELSE 0
      END AS paralysis,

      CASE
        WHEN icd9_code = '33392'
          OR SUBSTR(icd9_code, 1, 4) IN ('3319','3320','3321','3334','3335','3362','3481','3483','7803','7843')
          OR SUBSTR(icd9_code, 1, 3) IN ('334','335','340','341','345')
        THEN 1 ELSE 0
      END AS other_neurological_disorders,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('4168','4169','5064','5081','5088')
          OR SUBSTR(icd9_code, 1, 3) IN ('490','491','492','493','494','495','496','500','501','502','503','504','505')
        THEN 1 ELSE 0
      END AS chronic_pulmonary_disease,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('2500','2501','2502','2503')
        THEN 1 ELSE 0
      END AS diabetes_uncomplicated,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('2504','2505','2506','2507','2508','2509')
        THEN 1 ELSE 0
      END AS diabetes_complicated,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('2409','2461','2468')
          OR SUBSTR(icd9_code, 1, 3) IN ('243','244')
        THEN 1 ELSE 0
      END AS hypothyroidism,

      CASE
        WHEN icd9_code IN ('40301','40311','40391','40402','40403','40412','40413','40492','40493')
          OR SUBSTR(icd9_code, 1, 4) IN ('5880','V420','V451')
          OR SUBSTR(icd9_code, 1, 3) IN ('585','586','V56')
        THEN 1 ELSE 0
      END AS renal_failure,

      CASE
        WHEN icd9_code IN ('07022','07023','07032','07033','07044','07054')
          OR SUBSTR(icd9_code, 1, 4) IN ('0706','0709','4560','4561','4562','5722','5723','5724','5728','5733','5734','5738','5739','V427')
          OR SUBSTR(icd9_code, 1, 3) IN ('570','571')
        THEN 1 ELSE 0
      END AS liver_disease,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('5317','5319','5327','5329','5337','5339','5347','5349')
        THEN 1 ELSE 0
      END AS peptic_ulcer,

      CASE
        WHEN SUBSTR(icd9_code, 1, 3) IN ('042','043','044')
        THEN 1 ELSE 0
      END AS aids_hiv,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('2030','2386')
          OR SUBSTR(icd9_code, 1, 3) IN ('200','201','202')
        THEN 1 ELSE 0
      END AS lymphoma,

      CASE
        WHEN SUBSTR(icd9_code, 1, 3) IN ('196','197','198','199')
        THEN 1 ELSE 0
      END AS metastatic_cancer,

      CASE
        WHEN SUBSTR(icd9_code, 1, 3) IN (
          '140','141','142','143','144','145','146','147','148','149','150','151','152',
          '153','154','155','156','157','158','159','160','161','162','163','164','165',
          '166','167','168','169','170','171','172','174','175','176','177','178','179',
          '180','181','182','183','184','185','186','187','188','189','190','191','192',
          '193','194','195'
        )
        THEN 1 ELSE 0
      END AS solid_tumor_without_metastasis,

      CASE
        WHEN icd9_code IN ('72889','72930')
          OR SUBSTR(icd9_code, 1, 4) IN ('7010','7100','7101','7102','7103','7104','7108','7109','7112','7193','7285')
          OR SUBSTR(icd9_code, 1, 3) IN ('446','714','720','725')
        THEN 1 ELSE 0
      END AS rheumatoid_arthritis_and_collagen_vascular_diseases,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('2871','2873','2874','2875')
          OR SUBSTR(icd9_code, 1, 3) = '286'
        THEN 1 ELSE 0
      END AS coagulopathy,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) = '2780'
        THEN 1 ELSE 0
      END AS obesity,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('7832','7994')
          OR SUBSTR(icd9_code, 1, 3) IN ('260','261','262','263')
        THEN 1 ELSE 0
      END AS weight_loss,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) = '2536'
          OR SUBSTR(icd9_code, 1, 3) = '276'
        THEN 1 ELSE 0
      END AS fluid_and_electrolyte_disorders,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) = '2800'
        THEN 1 ELSE 0
      END AS blood_loss_anemia,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('2801','2808','2809')
          OR SUBSTR(icd9_code, 1, 3) = '281'
        THEN 1 ELSE 0
      END AS deficiency_anemias,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('2652','2911','2912','2913','2915','2918','2919','3030','3039','3050','3575','4255','5353','5710','5711','5712','5713','V113')
          OR SUBSTR(icd9_code, 1, 3) = '980'
        THEN 1 ELSE 0
      END AS alcohol_abuse,

      CASE
        WHEN icd9_code IN ('V6542')
          OR SUBSTR(icd9_code, 1, 4) IN ('3052','3053','3054','3055','3056','3057','3058','3059')
          OR SUBSTR(icd9_code, 1, 3) IN ('292','304')
        THEN 1 ELSE 0
      END AS drug_abuse,

      CASE
        WHEN icd9_code IN ('29604','29614','29644','29654')
          OR SUBSTR(icd9_code, 1, 4) = '2938'
          OR SUBSTR(icd9_code, 1, 3) IN ('295','297','298')
        THEN 1 ELSE 0
      END AS psychoses,

      CASE
        WHEN SUBSTR(icd9_code, 1, 4) IN ('2962','2963','2965','3004')
          OR SUBSTR(icd9_code, 1, 3) IN ('309','311')
        THEN 1 ELSE 0
      END AS depression

    FROM mv_dx_detailed
  ),

  eligrp AS (
    SELECT
      hadm_id,
      MAX(congestive_heart_failure) AS chf,
      MAX(cardiac_arrhythmias) AS arrhy,
      MAX(valvular_disease) AS valve,
      MAX(pulmonary_circulation_disorder) AS pulmcirc,
      MAX(peripheral_vascular_disorder) AS perivasc,
      MAX(hypertension_uncomplicated) AS htn,
      MAX(hypertension_complicated) AS htncx,
      MAX(paralysis) AS para,
      MAX(other_neurological_disorders) AS neuro,
      MAX(chronic_pulmonary_disease) AS chrnlung,
      MAX(diabetes_uncomplicated) AS dm,
      MAX(diabetes_complicated) AS dmcx,
      MAX(hypothyroidism) AS hypothy,
      MAX(renal_failure) AS renlfail,
      MAX(liver_disease) AS liver,
      MAX(peptic_ulcer) AS ulcer,
      MAX(aids_hiv) AS aids,
      MAX(lymphoma) AS lymph,
      MAX(metastatic_cancer) AS mets,
      MAX(solid_tumor_without_metastasis) AS tumor,
      MAX(rheumatoid_arthritis_and_collagen_vascular_diseases) AS arth,
      MAX(coagulopathy) AS coag,
      MAX(obesity) AS obese,
      MAX(weight_loss) AS wghtloss,
      MAX(fluid_and_electrolyte_disorders) AS lytes,
      MAX(blood_loss_anemia) AS bldloss,
      MAX(deficiency_anemias) AS anemdef,
      MAX(alcohol_abuse) AS alcohol,
      MAX(drug_abuse) AS drug,
      MAX(psychoses) AS psych,
      MAX(depression) AS depress
    FROM eliflg
    GROUP BY hadm_id
  )

  SELECT
    c.subject_id,
    c.hadm_id,
    c.icustay_id,
    c.gender,
    c.age_years,
    c.admission_type,
    c.admission_type_grp,
    c.intime,
    c.outtime,
    c.icu_los_days,
    c.hosp_los_days,
    c.hospital_expire_flag AS hosp_mortality,
    dx.n_distinct_icd9,
    dx.icd9_codes,
    dx.icd9_code_titles,
    dx.icd9_json,
    eli.chf,
    eli.arrhy,
    eli.valve,
    eli.pulmcirc,
    eli.perivasc,
    eli.htn,
    eli.htncx,
    eli.para,
    eli.neuro,
    eli.chrnlung,
    eli.dm,
    eli.dmcx,
    eli.hypothy,
    eli.renlfail,
    eli.liver,
    eli.ulcer,
    eli.aids,
    eli.lymph,
    eli.mets,
    eli.tumor,
    eli.arth,
    eli.coag,
    eli.obese,
    eli.wghtloss,
    eli.lytes,
    eli.bldloss,
    eli.anemdef,
    eli.alcohol,
    eli.drug,
    eli.psych,
    eli.depress
  FROM mv_adult_first_icu c
  LEFT JOIN mv_dx_by_hadm dx ON dx.hadm_id = c.hadm_id
  LEFT JOIN eligrp eli ON eli.hadm_id = c.hadm_id
) TO 'elixhauser_onehot.csv' CSV HEADER;
```
