To update the data it is recommended to

1. Download the current data as CSV files from data.govt.nz
2. Open CSV files in MS Excel, or similar spreadsheet software 
3. Make any changes to existing rows or add new rows for additional entries (see common use cases below)
4. Save CSV files (ideally ensuring 'UTF-8 encoding' to preserve special characters such as macrons)
5. Replace CSV files on data.govt.nz 

Example data used for application test can be found in the data folder of the repository: [/data](../../blob/master/data/)

***

## Common Use Cases

### Add a new survey

1. Add a new row to the **surveys** table, specifying the following columns (see also [Schema](Schema)): 
  - `survey_id`: a unique identifier (it is recommended to simply use the year of the survey (eg `2019`) or if multiple surveys per year are conducted add the survey month (eg `2019-08`) or count (eg `2019-1`)
  - `date`: the date of the survey, formatted as YYYYMMDD or YYYY-MM-DD (please make sure that MS Excel does not mess with your formatting)
  - `agencies_total`: the number of participating agencies
2. Add a new row to the **subjects** table for every agency for that data is published for the first time, specifying the following columns (see also [Schema](Schema)):
  - `subject_id`: a unique agency identifier (it is recommended to use a sensible abbreviation (eg `dia` for Department of Internal Affairs)
  - `title`: the agency name
3. Add a new row to the **indicators** table for any new survey questions that a new key insight may refer to (only necessary if survey questions are not already included) (see also [Schema](Schema)):
  - `indicator_id`: a unique identifier, eg encoding the survey question number `q22` or q2019-22` if the question numbers have changed and the number had been used in the past
  - `parent_indicator_id`: the indicator id of the focus area the survey question belongs to, eg `fa1`
  - `type`: type of outcome values provided, one of `percentage` or `absolute`
  - `title`: the survey question
  - `description`: _leave blank_
  - `question`: the question number (optional, not currently used)
4. Add new rows to the **outcomes** table for every combination of indicators and subjects, as well as individual answers if the indicator is used for key insights (see also [Schema](Schema)):
 
   


