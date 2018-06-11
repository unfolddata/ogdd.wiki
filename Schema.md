### Table 'Outcomes'

One row for every subject and year with subjects being government agencies, all of government or potentially also sectors of agencies

| Field | Type | Foreign Key | Required | Description | Example |
|--|--|--|--|--|--|
| date | Date (format TBD) | Yes | Yes | date of the survey, possible formats yyyy, yyyymm, yyyymmdd | `20180801` |
| subject_id | text | No | Yes | the government entity or sector | `aog` |
| indicator_fa_1 | number | No | Yes | focus area 1 outcome in percentage | `30` | 
| indicator_fa_2 | number | No | Yes | focus area 2 outcome in percentage | `30` |
| indicator_fa_3 | number | No | Yes | focus area 3 outcome in percentage | `30` |
| indicator_fa_4 | number | No | Yes | focus area 4 outcome in percentage | `30` |
| indicator_fa_5 | number | No | Yes | focus area 5 outcome in percentage | `30` |
| indicator_fa_6 | number | No | Yes | focus area 6 outcome in percentage | `30` |
| indicator_availability_1 | number | No | No | question 3/option 1 outcome in percentage 'open standard API' | `11` |  
| indicator_availability_2 | number | No | No | question 3/option 2 outcome in percentage 'proprietary API' | `11` |
| indicator_availability_3 | number | No | No | question 2/option 2 outcome in percentage 'data.govt API service' | `11` |
| indicator_availability_4 | number | No | No | question 2/option 3 outcome in percentage 'Koordinates API service' | `11` |
| indicator_availability_5 | number | No | No | question 2/option 4 outcome in percentage 'Amazon API service' | `11` |
| indicator_availability_6 | number | No | No | question 2/option 5 outcome in percentage 'Qlik API service' | `11` |
| indicator_availability_7 | number | No | No | question 2/option 6 outcome in percentage 'Tableau API service' | `11` |
| indicator_availability_8 | number | No | No | question 2/option 7 outcome in percentage 'ESRI API service' | `11` |
| indicator_availability_9 | number | No | No | question 2/option 1 outcome in percentage 'Our own API service' | `11` |
| agencies_total | number | No | number of participating government agencies | `22` |
| assets_total | number | No | total number of assets in data.govt.nz at time of survey - all of government only | `12345` |
| assets_nzgoal | number | No | number of assets using NZGOAL at time of survey - all of government only | `1234` |
| assets_api | number | No | number of assets with API at time of survey - all of government only | `1234` |

### Table 'Subjects'

One row for every subject of interest with subjects being government agencies, all of government or potentially also sectors of agencies. Referenced from Outcomes table.

| Field | Type | Required | Description | Example |
|--|--|--|--|--|
| id | string | yes | the subject id | `aog` |
| title | string | yes | the subject title | `All of Government` |

### Table 'Indicators'

One row for every outcome indicator. Implicitly referenced from Outcomes table columns or from Outcomes table row (alternative design)

| Field | Type | Required | Description | Example |
|--|--|--|--|--|
| id | string | yes | the indicator id | `fa1` |
| title | string | yes | the indicator title | `Data Management Processes` |
| description | string | yes | the indicator description | `Identifies the key business processes that underpin data ...` |
| indicator_id | string | no | sub-indicator, e.g the focus area indicator an insight indicator belongs to | `fa1` |

### Table 'Insights'

One row for every year and key insight outcome

| Field | Type | Foreign Key | Required | Description | Example |
|--|--|--|--|--|--|
| date | Date (format TBD) | No | Yes | date of the survey, possible formats yyyy, yyyymm, yyyymmdd | `20180801` |
| indicator_id | string | Yes | Yes | insight reference | `insight1` | 
| value | number | No | Yes | a percentage outcome for specific insight | `90` |
| text | string | No | Yes | the outcome comment/text for value | `of agencies have released data` |