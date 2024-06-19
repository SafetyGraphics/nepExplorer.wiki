# Data
## Required Data Domains
The Nephrotoxicity Explorer requires a:
* subject-level demographics dataset (e.g. ADSL or DM)
* one-row-per-measure laboratary dataset (e.g. ADLB or LB) 
* one-row-per-measure vital signs dataset. (e.g. ADVS or VS)

Example datasets for each of these in the required format is provided [as part of this package](https://github.com/SafetyGraphics/nepExplorer/tree/master/data) under their ADaM CDISC Standard names ADSL, ADLB, and ADVS. 

Column-level requirements are provided below for each domain along with the respective metadata setting used to tell nepExplorer how to map the data to chart aesthetics. 

## Subject-level Dataset (e.g. ADSL or DM)
When a subject is selected within the creatinine scatterplot, the subject-level dataset is used to provide demographic information for the selected subject. Column-level specifications can be found in the table below:

 Setting | ADAM Standard | Data Type | Description | Required? |
|:--------|:--------|:----------|:------------|:---------:|
|`id_col`|_USUBJID_|**character**|Participant ID|**Yes**|
|`treatment_col`|_TRT01P_|**string**|Planned Study Treatment Group|No|
|`sex_col`|_SEX_|**string**|Participant Sex|No|
|`race_col`|_RACE_|**string**|Participant Race|No|
|`age_col`|_AGE_|**string or number**|Participant Age or Age Group|No|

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

# Settings