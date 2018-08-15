The Open Government Data Dashboard consists of five principal dashboard components, each with a different set of chart types suitable for the data presented:

### 1. Focus Areas

Component shows progress over time for a specific agency or All of Government aggregated by focus area. Progress is shown for all focus areas at once to facilitate comparison.

- **Subjects**: Single agency or All of Government
- **Data**: Survey questions aggregated by focus area over time, in percentage
- **Time**: All surveys
- **Charts**: Multiple time series charts (one for each focus area). All of Government shown as area chart, single agencies as line chart with All of Government as area in the background.
- **Indicators**:
  - FA 1: Data management processes (database identifier `fa1`)
  - FA 2: Knowledge & skills (id `fa2`) 
  - FA 3: Stakeholder engagement & support (id `fa3`)
  - FA 4: Licensing (id `fa4`)
  - FA 5: Investment and financial performance (id `fa5`)
  - FA 6: Strategic oversight (id `fa6`)

_Note: at time of publication, single agency data will not (yet) be provided but may be included once participating agencies agree to make their answers public._

***

### 2. Single Focus Area

Component shows aggregated progress over time for all agencies and All of Government for a single focus area at a time. The user can select and highlight any subject to get individual values

- **Subjects**: All agencies and All of Government 
- **Data**: Survey questions aggregated for one focus area over time, in percentage
- **Time**: All surveys
- **Chart**: A single large time series charts for the selected focus area with one line for every subject.
- **Indicators**: see 1.

_Note: this component will only be available once individual agency data will be included._

***

### 3. Data Services

Component shows progress over time for all of government aggregated for all agencies and by API type and product based on selected survey questions

2. Is your API based on open standards? Answers: Proprietary/Open standards
3. What services do you use to publish your open data assets? Answers: 6 options

- **Subject**: All of Government
- **Data**: Selected survey questions, in percentage
- **Time**: All surveys
- **Charts**: 2 larger line charts for the first 2 questions with 2 answers and 1 small multiples chart for the 3rd question with one area chart for every possible answer 
- **Indicators**:
  - 1. How do you publish your open data assets? (database identifier `q03`, answers: Download/API)
  - 2. Is your API based on open standards? (id `q05`, answers: Proprietary/Open standards)
  - 3. What services do you use to publish your open data assets? (id `q04`, answers: 6 options)

***

### 4. Data assets

Component shows progress over time for all of government for percentage of data assets available on data.govt.nz that are published using the NZGOAL license and that are published in machine readable formats, also in comparison with the total number of assets available. 

- **Subject**: All of Government
- **Data**: Assets by type available on data.govt.nz, in absolute numbers at time of the surveys
- **Time**: All surveys
- **Charts**: 2 larger area time series charts for the 2 asset indicators, each with the total number of assets in the background for comparison 
- **Indicators**:
  - 1. Total number of assets available on data.govt.nz? (database identifier `assets`)
  - 2. Data assets published using NZGOAL? (id `assets_nzgoal`)
  - 3. Data assets published in machine readable format? (id `assets_machinereadable`)

_Note: the data for this component is not based on the survey but on the actual data made available on data.govt.nz_

***

### 5. Key Insights

Component show key insights for all of government for a single survey aggregated for all agencies. Opposed to components 1-3 where (aggregated) percentages of 'yes' answers are shown, insights can highlight one or more answers for a question, including any additional answers such as 'no', 'under development', 'would like to', 'not warranted'. The user can select previous surveys for previous key insights.

- **Subject**: All of Government
- **Data**: Selected answers for selected survey questions, in percentage
- **Time**: Single survey
- **Charts**: In addition to the actual insight, the full range of answers for underlying survey question is shown as a simple stacked bar chart. 
- **Indicators**: depending on key insight, any multiple choice survey question with answer options `yes`, `developing`, `like_to`, `not_sure`, `not_warranted`, `no`, `not_stated`