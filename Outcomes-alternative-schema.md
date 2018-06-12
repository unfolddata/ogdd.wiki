### Alternative table 'Outcomes'

One row for every outcome value, subject and year with subjects being government agencies, all of government or potentially also sectors of agencies

| Field | Type | Foreign Key | Required | Description | Example |
|--|--|--|--|--|--|
| date | Date (format TBD) | no | yes | date of the survey, possible formats yyyy, yyyymm, yyyymmdd | `20180801` |
| subject_id | text | yes | yes | the government entity or sector | `aog` |
| indicator_id | string | yes | yes | reference to indicator | `fa1` | 
| value | string | no | yes | the outcome | `30` |