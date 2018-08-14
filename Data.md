The principal application data is hosted on data.govt.nz's CKAN data management system and split into 5 data tables:

1. **outcomes**: the principal table that stores all quantitative data points 
2. **indicators**: a table defining the principal metrics, including aggregates and individual survey questions, used across the different [chart components](Charts)
3. **insights**: table for storing the key insights that each is based on a single survey question (stored in **indicators**)
4. **surveys**: a basic look-up table storing all survey related information
5. **subjects**: a basic look-up table for storing all participating agencies (when agency level data is included) or agency aggregates ("All of Government")

_Please note: as initially agency-level data will not be made available, the data will not include all survey questions and answers - therefore the application cannot compute focus area or All of Government aggregates that instead must be provided as part of the data._

For details about the individual tables please refer to the **[>> data model/schema](Schema)**.

For more information about how to update the data and include information from future surveys please see **[>> How to update data](How-to-update-data)**.
