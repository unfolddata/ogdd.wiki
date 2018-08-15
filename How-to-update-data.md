To update the data:

1. Download the current data as CSV files from data.govt.nz (recommended)
2. Open CSV files in MS Excel, or similar spreadsheet software 
3. Make any changes to existing rows or add new rows for additional entries (see common use cases below)
4. Save CSV files (ideally ensuring 'UTF-8 encoding' to preserve special characters such as macrons)
5. Replace CSV files on data.govt.nz 

Example data used for application test can be found in the data folder of the repository: `[data/](../../ogdd/blob/master/data/)`

***

# Common Use Cases

## Update focus area description

To update the description of a focus area:

1. Open **indicators** table
2. Find focus area row (one of `fa1`, `fa2`, `fa3`, `fa4`, `fa5`)
3. Update text in `description` column

## Add a new survey

### 1. Update **surveys** table

Add a new row to the **surveys** table, specifying the following columns (see also [Schema](Schema)): 

- `survey_id`: a unique identifier (it is recommended to simply use the year of the survey (eg `2019`) or if multiple surveys per year are conducted add the survey month (eg `2019-08`) or count (eg `2019-1`)
- `date`: the date of the survey, formatted as YYYYMMDD or YYYY-MM-DD (please make sure that MS Excel does not mess with your formatting)
- `agencies_total`: the number of participating agencies

### 2. Update **subjects** table (if single agencies introduced)

Add a new row to the **subjects** table for every agency for that data is published for the first time, specifying the following columns (see also [Schema](Schema)):

- `subject_id`: a unique agency identifier (it is recommended to use a sensible abbreviation (eg `dia` for Department of Internal Affairs)
- `title`: the agency name

### 3. Update **indicators** table

Add a new row to the **indicators** table for any new survey questions that a new key insight may refer to (only necessary if survey questions are not already included) (see also [Schema](Schema)):

- `indicator_id`: a unique identifier, eg encoding the survey question number `q22` or q2019-22` if the question numbers have changed and the number had been used in the past
- `parent_indicator_id`: the indicator id of the focus area the survey question belongs to, eg `fa1`
- `type`: type of outcome values provided, one of `percentage` or `absolute`
- `title`: the survey question
- `description`: _leave blank_
- `question`: the question number (optional, not currently used)

### 4. Update **outcomes** table

(See also [Schema](Schema) for table columns)

4.1. **Focus area** data ([chart components 1 and 2](Charts-&-indicators)): add one row for each focus area and subject (agency and/or All of Government):

- `survey_id`: the identifier for the survey the value refers to
- `subject_id`: the identifier for the subject the value refers to
- `indicator_id`: the identifier for the focus area indicator the value refers to (one of `fa1`, `fa2`, `fa3`, `fa4`, `fa5`)
- `value`: the percentage score for the subject and focus area
- `answer`: _leave blank_
- `answer_text`: _leave blank_

4.2. **Data services** data([chart component3](Charts-&-indicators)): add one row for each data services indicator **and answer**:

- `survey_id`: the identifier for the survey the value refers to
- `subject_id`: `all` (All of Government)
- `indicator_id`: the identifier for the data services indicator the value refers to (`q03` for question 'How do you publish...?', `q05` for question 'Is your API based on open standards?', `q04` for question 'What services do you use...?')
- `value`: the percentage score for the indicator and each answer
- `answer`: for `q03` use `download` and `api`, for `q05` use `proprietary` and `open`, for `q04` use `data_govt`, `koordinates`, `amazon`, `qlik`, `tableau`, and `esri`
- `answer_text`: the corresponding answer label, for `q03` use `Files for download on agency website` and `We use API`, for `q05` use `Proprietary API` and `Open standard API`, for `q04` use `data.govt`, `Koordinates`, `Amazon`, `Qlik`, 
`Tableau`, and `Esri` or whatever label you wish to display 

4.3. **Data assets** data ([chart component 4](Charts-&-indicators)): add one row for each data asset indicator (see also [Schema](Schema)):

- `survey_id`: the identifier for the survey the value refers to
- `subject_id`: `all` (All of Government)
- `indicator_id`: the identifier for the data asset indicator the value refers to (one of `assets`, `assets_machinereadable`, `assets_nzgoal`)
- `value`: the absolute number of assets available
- `answer`: _leave blank_
- `answer_text`: _leave blank_ 

4.4. **Key insights** data: add one row for each question related to a key-insight **and answer** (see also [Schema](Schema)):

- `survey_id`: the identifier for the survey the value refers to
- `subject_id`: `all` (All of Government)
- `indicator_id`: the identifier for the question indicator the value refers to
- `value`: the percentage score for the indicator and each answer
- `answer`: one of `yes`, `developing`, `like_to`, `not_sure`, `not_warranted`, `no`, `not_stated`
- `answer_text`: the corresponding answer display label

### 5. Update **insights** table

Add a new row to the **insights** table for every key insight, specifying the following columns (see also [Schema](Schema)) - please remember that each key insight can refer to one or more answers of the related underlying question:

- `insight_id`: a unique identifier for each insight, eg `ki2019-05`
- `survey_id`: the identifier for the survey the value refers to
- `indicator_id`: the indicator identifier for the survey question the insight relates to
- `value`: the insight value
- `text`: the insight text
- `outcome_answers`: a comma-separated list of answer values that the insight refers to, eg `no`, `not sure` (can also only be a single value `yes`

     


