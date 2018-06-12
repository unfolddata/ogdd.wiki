Schema based on June 11 meeting. Data for components 1-4 is stored in Outcomes table with one row for each subject (e.g. all of government or specific agency) and survey date where each row contains multiple data points (crosstab table). Data for component 5 is stored in Insights table. In order to allow naming each insight we suggest to regard store insights together with focus area and other variables in the Indicators table. While the Insights table explicitly references the indicator, the Outcomes table has distinct columns implicitly referring to indicators.

![](https://docs.google.com/drawings/d/e/2PACX-1vRDeBDgndWik9blXcnZV8XfYZ31p9gFrOW8jlHrU18GHr59uuKm81Ol1_PaZSItzxhnPstdsq0NewEp/pub?w=1101&h=883)


For example tables and content see https://docs.google.com/spreadsheets/d/1IoUEMMHAtzLwTBp6px-Dk1Op_4MjxaeDFaiWiWCd09g/edit?usp=sharing

### Table 'Outcomes'

One row for every subject and year with subjects being government agencies, all of government or potentially also sectors of agencies. indicator_fa_1 to indicator_fa_6 used for components 1 and 2, indicator_availability_1 to indicator_availability_9 for components 3 and assets_total, assets_nzgoal and assets_api used for component 4. 

| Field | Type | Foreign Key | Required | Description | Example |
|--|--|--|--|--|--|
| date | Date (format TBD) | no | yes | date of the survey, possible formats yyyy, yyyymm, yyyymmdd | `20180801` |
| subject_id | text | yes | yes | the government entity or sector | `aog` |
| indicator_fa_1 | number | no | yes | focus area 1 outcome in percentage | `30` | 
| indicator_fa_2 | number | no | yes | focus area 2 outcome in percentage | `30` |
| indicator_fa_3 | number | no | yes | focus area 3 outcome in percentage | `30` |
| indicator_fa_4 | number | no | yes | focus area 4 outcome in percentage | `30` |
| indicator_fa_5 | number | no | yes | focus area 5 outcome in percentage | `30` |
| indicator_fa_6 | number | no | yes | focus area 6 outcome in percentage | `30` |
| indicator_availability_1 | number | no | no | question 3/option 1 outcome in percentage 'open standard API' | `11` |  
| indicator_availability_2 | number | no | no | question 3/option 2 outcome in percentage 'proprietary API' | `11` |
| indicator_availability_3 | number | no | no | question 2/option 2 outcome in percentage 'data.govt API service' | `11` |
| indicator_availability_4 | number | no | no | question 2/option 3 outcome in percentage 'Koordinates API service' | `11` |
| indicator_availability_5 | number | no | no | question 2/option 4 outcome in percentage 'Amazon API service' | `11` |
| indicator_availability_6 | number | no | no | question 2/option 5 outcome in percentage 'Qlik API service' | `11` |
| indicator_availability_7 | number | no | no | question 2/option 6 outcome in percentage 'Tableau API service' | `11` |
| indicator_availability_8 | number | no | no | question 2/option 7 outcome in percentage 'ESRI API service' | `11` |
| indicator_availability_9 | number | no | no | question 2/option 1 outcome in percentage 'Our own API service' | `11` |
| agencies_total | number | no | no | number of participating government agencies | `22` |
| assets_total | number | no | no | total number of assets in data.govt.nz at time of survey - all of government only | `12345` |
| assets_nzgoal | number | no | no | number (or percentage) of assets using NZGOAL at time of survey - all of government only | `1234` |
| assets_api | number | no | no | number (or percentage) of assets with API at time of survey - all of government only | `1234` |

***

### Table 'Subjects'

One row for every subject of interest with subjects being government agencies, all of government or potentially also sectors of agencies. Referenced from Outcomes table.

| Field | Type | Required | Description | Example |
|--|--|--|--|--|
| id | string | yes | the subject id | `aog` |
| title | string | yes | the subject title | `All of Government` |

***

### Table 'Indicators'

One row for every outcome indicator. Implicitly referenced from Outcomes table columns or from Outcomes table row (alternative design)

| Field | Type | Required | Description | Example |
|--|--|--|--|--|
| id | string | yes | the indicator id | `fa1` |
| title | string | yes | the indicator title | `Data Management Processes` |
| description | string | yes | the indicator description | `Identifies the key business processes that underpin data ...` |
| indicator_id | string | no | sub-indicator, e.g the focus area indicator an insight indicator belongs to | `fa1` |
| type | string | no | type of indicator - one of percentage, absolute, qualitative (TBD) | `percentage` |

***

### Table 'Insights'

One row for every year and key insight outcome

| Field | Type | Foreign Key | Required | Description | Example |
|--|--|--|--|--|--|
| id | number | no | yes | row id | `1` | 
| date | Date (format TBD) | no | yes | date of the survey, possible formats yyyy, yyyymm, yyyymmdd | `20180801` |
| indicator_id | string | yes | yes | insight reference | `insight1` | 
| value | number | no | yes | a percentage outcome for specific insight | `90` |
| text | string | no | yes | the outcome comment/text for value | `of agencies have released data` |