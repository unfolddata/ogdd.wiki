Alternative schema to allow providing full range of answers for each insight (that may be based of a combination of answers). The **Insights** table has now for every insight only one indicator (the underlying question) and list of answers it refers to. **Outcomes** continue to be stored as one value per row, but now allow specifying answer values (`yes`, `no`, `not_sure`, ...) and answer display text. **Indicators** now also reference the survey question number (optional and for future reference). Asset information removed from **Survey** table as it can be stored in **Outcomes**.

![](https://docs.google.com/drawings/d/e/2PACX-1vSSeGsNnzwL-UqpHQpojFmJ4yuChowchWaeQqx-QfOc2oAsAQDcY_2Rpb_l6NozyA739lX0vWlGxTkr/pub?w=1071&h=736)

For example tables and content see https://docs.google.com/spreadsheets/d/1IoUEMMHAtzLwTBp6px-Dk1Op_4MjxaeDFaiWiWCd09g/edit?usp=sharing

### Table 'Outcomes'

One row for every outcome value, subject and year with subjects being government agencies, all of government or potentially also sectors of agencies

| Field | Type | Foreign Key | Required | Description | Example |
|--|--|--|--|--|--|
| survey_id| string | yes | yes | reference to survey| `1` |
| subject_id | string | yes | yes | the government entity or sector | `aog` |
| indicator_id | string | yes | yes | reference to indicator | `fa1` | 
| value | string | no | yes | the outcome | `30` |
| answer | string | no | no | the answer value if indicator is a survey question | `not_sure` |
| answer_text | string | no | no | the answer display text value if indicator is a survey question | `Are not sure` |

***

### Table 'Surveys'

One row for every survey

| Field | Type | Required | Description | Example |
|--|--|--|--|--|
| id | string | yes | the survey id | `1` |
| date | string | yes | the survey date | `20180801` |
| agencies_total | number | no | number of participating government agencies | `22` |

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
| title | string | yes | title of indicator or survey question | `Data Management Processes` |
| description | string | yes | description for indicator or survey question | `Identifies the key business processes that underpin data ...` |
| indicator_id | string | no | parent-indicator, e.g the focus area indicator a question indicator belongs to | `fa1` |
| type | string | no | type of indicator - one of percentage, absolute, qualitative (TBD) | `percentage` |
| question_no | number | no | the survey question number | `26` |

***

### Table 'Insights'

One row for every year and key insight outcome

| Field | Type | Foreign Key | Required | Description | Example |
|--|--|--|--|--|--|
| survey_id| string | yes | yes | reference to survey| `1` |
| indicator_id | string | yes | yes | insight reference | `insight1` | 
| value | number | no | yes | a percentage outcome for specific insight (TBD: could also be derived from outcome_answers)| `90` |
| text | string | no | yes | the outcome comment/text for insight | `of agencies have released data` |
| outcome_answers | string | yes | no | a list of answer values that the insight refers to | `no, not_sure` |