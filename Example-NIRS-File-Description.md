# preprocessing pipeline output
the test folder contains example files from two sets which come from the output of a current preprocessing pipeline

# file description
`<set>_<interaction condition>_<partner>_<subject id>_<task>_Result.mat`

file type: mat

content-type: struct

content: Data.< see table >


| Source | Example |  relevance | Comment |
| ------ | ------ |------ |------ |
|data.Raw.< raw >| Data.Raw.wave1 | x | contains raw measures for wavelength x_1 |
|data.Raw.< default preprocessing >| Data.Raw.Hbo | x | contains default preprocessed HbO signal should be used for comparison |
|data.< preprocessing >.< signal type > | Data.SplineDetrending.HbR | x | contains default preprocessed HbO signal should be used for comparison |

***Note***: labels can vary across sets e.g.  `Data.SplineDetrending.Hbo` in set 1 in another set it is labeled as `Data.SplineDetrending.Hbo`

#### subsequent content of struct
matrix [double]: columns = channels, rows = sampleshe cookiecutter_for_scientific_baking wiki!
