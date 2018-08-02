Alternative schema where each row of the Outcomes table only has one value (vertical table) where the different indicators are explicitly referenced. While it would be somewhat harder to maintain (multiple rows for each subject and survey), this schema is more flexible as new indicators (including individual survey questions) can be introduced in the future without having to change the schema.

![](https://docs.google.com/drawings/d/e/2PACX-1vQOKgIMwJ6sw9N4BTnQ3baF2norgqNptnjfk1macHbLiAGQP6fjoo9ec7JK3b9Ol-nPfdkm3Hcr3o5f/pub?w=1126&h=615)

For example tables and content see https://docs.google.com/spreadsheets/d/1IoUEMMHAtzLwTBp6px-Dk1Op_4MjxaeDFaiWiWCd09g/edit?usp=sharing

### Table 'Outcomes'

One row for every outcome value, subject and year with subjects being government agencies, all of government or potentially also sectors of agencies

| Field | Type | Foreign Key | Required | Description | Example |
|--|--|--|--|--|--|
| date | Date (format TBD) | no | yes | date of the survey, possible formats yyyy, yyyymm, yyyymmdd | `20180801` |
| subject_id | text | yes | yes | the government entity or sector | `aog` |
| indicator_id | string | yes | yes | reference to indicator | `fa1` | 
| value | string | no | yes | the outcome | `30` |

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