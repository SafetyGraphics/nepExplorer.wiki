## Required Data Domains
The Nephrotoxicity Explorer requires a subject-level demographics dataset, a one-row-per-measure laboratary dataset, and a one-row-per-measure vital signs dataset. For example, this would correspond to providing ADSL, ADLB, and ADVS datasets under the CDISC ADaM data standard. Example datasets for each of these in the appropriate format is provided [as part of this package](https://github.com/SafetyGraphics/nepExplorer/tree/master/data). Column-level requirements are provided below for each domain.

## Subject-level Dataset (e.g. ADSL or DM)
When a subject is selected within the creatinine scatterplot, the subject-level dataset is used to provide demographic information for the selected subject. Column-level specifications can be found in the table below:

 Setting | ADAM Standard | Data Type | Description | Required? |
|:--------|:--------|:----------|:------------|:---------:|
|`id_col`|_USUBJID_|**character**|Participant ID|**Yes**|
|`treatment_col`|_TRT01P_|**string**|Planned Study Treatment Group|No|
|`sex_col`|_SEX_|**number**|Participant Sex|No|
|`race_col`|_RACE_|**number**|Participant Race|No|
|`age_col`|_AGE_|**character**|Participant Age|No|

## Lab Dataset (e.g. ADLB or LB)

Default Measures:


Custom Fold Change Measures

| Setting | Default | Data Type | Description | Required? |
|:--------|:--------|:----------|:------------|:---------:|
|`id_col`|_USUBJID_|**character**|a variable that contains IDs for each participant||
|`visit_col`|_VISIT_|**string**|visit name||
|`visitn_col`|_VISITNUM_|**number**|sort order of visit||
|`studyday_col`|_DY_|**number**|study day of visit|**Yes**|
|`measure_col`|_TEST_|**character**|a variable that contains the names of each medical sign|**Yes**|
|`value_col`|_STRESN_|**numeric**|a variable that contains the results for each medical sign; non-numeric results are removed with a notification thrown to the log|**Yes**|
|`unit_col`|_STRESU_|**character**|a variable that contains the units of each medical sign||
|`normal_col_low`|_STNRLO_|**numeric**|a variable that contains the lower limit of normal of the medical sign||
|`normal_col_high`|_STNRHI_|**numeric**|a variable that contains the upper limit of normal of the medical sign||
|`filters[]`||**either**|an array of variables and metadata that will appear in the controls as data filters||
