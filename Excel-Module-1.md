
# Description of the Data

The data used in this exercise are from the Framingham Heart Study (https://www.framinghamheartstudy.org/).  These data are a subset of that database (selected variables for men and women aged 60-62 years old at study initiation in 1948).  The variable names (bolded), codes, and definitions are listed below.

|ID|Case identification number.|
|---|---|
|**EntrDate**|**Date entered the study.**|
|**ExitDate**|**Date died or date of the 18 year follow-up examination if living.**|
|**CHD**|**Coronary heart disease diagnosis**|
|0|No evidence of CHD|
|1|Pre-existing CHD at study entry.|
|**SBP**|**Systolic blood pressure in mm Hg at study entry**|
|**DBP**|**Diastolic blood pressure in mm Hg at study entry**|
|**CHOL**|**Serum cholesterol in mg/100 ml at study entry**|
|**FRW**|**Ratio of the patient’s weight to the median weight for their sex-height group**|
|**CIG**|**Number of cigarettes smoked per day (to the nearest five)**|
|**Death**||	
|0|	Alive at follow up.|
|1|	Dead at follow up.|
|**Cause**|**Cause of death.**|
|alive|living at follow up|
|chd|coronary heart disease|
|othercvd|other cardiovascular disease|
|stroke|Stroke|
|cancer|cancer|
|other|other cause of death |

# Data

## As Text File
[Text file](https://github.com/bcfgothenburg/HT18/blob/master/Module1Dataset.tab?raw=true)

## As HTML Table
|ID|Entrdate|Exitdate|CHD|SBP|DBP|Dead|Cause|
|---|---|---|---|---|---|---|---|
|628|10/22/1948|03/24/1961|0|142|66|1|othercvd|
|629|05/25/1948|08/26/1960|0|148|86|1|
|630|11/04/1948|02/02/1967|0|150|90|0|alive|
|631|01/15/1948|11/24/1966|0|150|86|1|cancer|
|630|11/04/1948|02/02/1967|0|150|90|0|alive|
|658|04/08/1948|09/12/1964|1|148|80|1|chd|
|659|05/03/1948|11/01/1956|1|150|95|1|chd|
|660|07/23/1948|02/27/1960|1|164|96|1|chd|
|661|09/17/1948|05/21/1962|1|166|110|1|chd|
|1368|03/01/1948|07/24/1966|0|148|90|0|alive|
|1369|10/04/1948|03/05/1959|0|148|90|1|other|
|1370|06/15/1948|10/09/1966|0|150|84|0|alive|
|1371|12/24/1948|04/17/1967|0|150|180|0|alive|
|1398|08/03/1948|09/06/1960|1|152|88|1|stroke|
|1399|01/15/1948|06/23/1966|1|170|100|1|chd|
|1400|04/29/1948|12/15/1958|1|155|90|1|chd|
|1401|09/02/1948|03/15/1967|1|195|95|0|alive|

Developed by Luciano Fernandez 2018