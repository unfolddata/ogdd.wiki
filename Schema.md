The schema is another iteration of the initially designed schema ([Schema v1](SUPERSEDED:-Schema-v1)) and defines a total of 5 (almost fully) normalised data tables:

1. `outcomes`: the principal table that stores all quantitative data points 
2. `indicators`: a table defining the principal metrics, including aggregates and individual survey questions, used across the different [components](Components)
3. `insights`: table for storing the key insights that each is based on a single survey question (stored in `indicators`
4. `surveys`: a basic look-up table storing all survey related information
5. `subjects`: a basic look-up table for storing all participating agencies (when agency level data is included) or agency aggregates ("All of Government")

***

### Changes from [previous schema version](SUPERSEDED:-Schema-v3)

* `insights`: now has one indicator for every insight (the underlying question) and list of answers it refers to
* `outcomes`: now allows specifying answer values (`yes`, `no`, `not_sure`, ...) and answer display text 
* `indicators`: now also references the survey question number (optional and for future reference)
* `surveys`: asset information (data asset component) now defined in `indicators` and values stored in `outcomes`

***

## Schema diagram

This diagram shows the individual fields of each table, indicating private (PK) and foreign (FK) keys, as well as the relationships between the tables

![](https://docs.google.com/drawings/d/e/2PACX-1vSSeGsNnzwL-UqpHQpojFmJ4yuChowchWaeQqx-QfOc2oAsAQDcY_2Rpb_l6NozyA739lX0vWlGxTkr/pub?w=1029&h=699)

***

## Example data

For some example data, please see
* Google Spreadsheet: https://docs.google.com/spreadsheets/d/1G9z2byiTCyavyX-WCuA6USuhdQxy8hJqUFyOo_q0RQ8/edit?usp=sharing
* data.govt public test API: https://uat.data.govt.nz/dataset/open-data-dashboard

***

## Tables and fields

***

### Table `outcomes`

One row for every outcome value, subject and year with subjects being government agencies, all of government or potentially also sectors of agencies

| Field | Type | Foreign Key | Required | Description | Example |
|--|--|--|--|--|--|
| survey_id| string | yes | yes | reference to survey| `1` |
| subject_id | string | yes | yes | the government entity or sector | `aog` |
| indicator_id | string | yes | yes | reference to indicator | `fa1` | 
| value | string | no | yes | the outcome | `30` |
| answer | string | no | no | the answer value if indicator is a survey question - for yes/no questions one of `yes`, `no`, `not_sure`, `not_warranted`, `not_stated`, `developing`, `like_to` or other suitable values for other multiple choice questions (`download`, `api`) | `not_sure` |
| answer_text | string | no | no | the answer display text if indicator is a survey question | `Are not sure` |

***

### Table `surveys`

One row for every survey

| Field | Type | Required | Description | Example |
|--|--|--|--|--|
| survey_id | string | yes | the survey id | `1` |
| date | string | yes | the survey date | `20180801` |
| agencies_total | number | no | number of participating government agencies | `22` |

***
### Table `subjects`

One row for every subject of interest with subjects being government agencies, all of government or potentially also sectors of agencies. Referenced from Outcomes table.

| Field | Type | Required | Description | Example |
|--|--|--|--|--|
| subject_id | string | yes | the subject id | `all` |
| title | string | yes | the subject title | `All of Government` |

***

### Table `indicators`

One row for every outcome indicator. Implicitly referenced from Outcomes table columns or from Outcomes table row (alternative design)

| Field | Type | Required | Description | Example |
|--|--|--|--|--|
| indicator id | string | yes | the indicator id | `fa1` |
| title | string | yes | title of indicator or survey question | `Data Management Processes` |
| description | string | yes | description for indicator or survey question | `Identifies the key business processes that underpin data ...` |
| indicator_id | string | no | parent-indicator, e.g the focus area indicator a question indicator belongs to | `fa1` |
| type | string | no | type of indicator - one of percentage, absolute, qualitative (TBD) | `percentage` |
| question_no | number | no | the survey question number | `26` |

***

### Table `insights`

One row for every year and key insight outcome

| Field | Type | Foreign Key | Required | Description | Example |
|--|--|--|--|--|--|
| survey_id| string | yes | yes | reference to survey| `1` |
| indicator_id | string | yes | yes | insight reference | `insight1` | 
| value | number | no | yes | a percentage outcome for specific insight (TBD: could also be derived from outcome_answers)| `90` |
| text | string | no | yes | the outcome comment/text for insight | `of agencies have released data` |
| outcome_answers | string | yes | no | a list of answer values that the insight refers to | `no, not_sure` |