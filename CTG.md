ClinicalTrials.gov (US) dataset

https://clinicaltrials.gov/data-api/how-download-study-records

Dataset metadata schema, containing links to field definitions: https://clinicaltrials.gov/api/v2/studies/metadata

More explanation of the various fields:
- https://clinicaltrials.gov/ (info icon next to field labels)
- https://clinicaltrials.gov/study-basics/how-to-read-study-record
- https://clinicaltrials.gov/study-basics/how-to-read-study-results

Note: wiki has been written for CSV data and is outdated, will be updated when source data used is the JSON data

---------------------------------------------------

## List of data fields with description, info on data type/structure, and current parsing status

<br>

`NCT Number`
 - Desc: Trial NCT ID
 - Format: NCT + 8-digit number (e.g. `NCT04961996`)
 - Status: Fully parsed and used as `primaryIdentifier` (raw value)

`Study Title`
 - Desc: Study public title
 - Format: Free text
 - Status: Fully parsed and used (raw value)

`Study URL`
 - Desc: Link to study on CTG website
 - Format: `https://clinicaltrials.gov/study/NCT04961996`
 - Status: Fully parsed and used (raw value) for registry entry DO instance

`Acronym`
 - Desc: Study acronym
 - Format: Very short text, usually all caps, can have whitespaces
 - Status: Almost fully or fully parsed and used

`Study Status`
 - Desc: Trial status
 - Format: Value from a limited list of possible values
 - Status: Partially parsed and used, raw value to `Study.status`, no normalisation

`Brief Summary`
 - Desc: Study brief description
 - Format: Free text
 - Status: Fully parsed and used (raw value to `Study.briefDescription`)

`Study Results`
 - Desc: Indicates if the record includes summary results or not
 - Format: `YES` or `NO`
 - Status: Fully parsed and used to create or not the results summary DO

`Conditions`
 - Desc: Study health conditions
 - Format: Pipe-separated list of health condition names (free text)
 - Status: Partially parsed and used (raw value for `StudyCondition` items), no normalisation/link to CV

`Interventions`
 - Desc: Trial interventions
 - Format: Pipe-separated list of `{INTERVENTION_TYPE}: {intervention}` tuples
 - Status: Partially parsed and used, raw value to `Study.interventions` and separated tuples for `Topic` items, not all tuples properly parsed

`Primary Outcome Measures`
 - Desc: Trial primary outcomes
 - Format: Free text
 - Status: Almost fully of fully parsed, raw value to `Study.primaryOutcome`

`Secondary Outcome Measures`
 - Desc: Trial secondary outcomes
 - Format: Free text
 - Status: Almost fully of fully parsed, raw value with `Other Outcome Measures` to `Study.secondaryOutcomes`

`Other Outcome Measures`
 - Desc: Trial other outcomes
 - Format: Free text
 - Status: Almost fully of fully parsed, raw value with `Secondary Outcome Measures` to `Study.secondaryOutcomes`

`Sponsor`
 - Desc: Trial (primary?) sponsor
 - Format: Free text name of sponsor, one case where sponsor is 2 people whose names are separated by `; `, otherwise should not be a list
 - Status: Partially parsed and used (raw value) for `Organisation`, no differentiation people/org and no link to CV

`Collaborators`
 - Desc: Trial collaborators (orgs different than sponsor who provide support for the trial), can also be a sponsor?
 - Format: Pipe-separated list of organisation names (free text)
 - Status: Partially parsed and used (raw value) for `Organisation` items, no differentiation people/org and no link to CV

`Sex`
 - Desc: Gender inclusion criteria
 - Format: `FEMALE`, `MALE`, or `ALL`
 - Status: Fully parsed and used for `Study.genderElig`

`Age`
 - Desc: Age inclusion criteria
 - Format: `CHILD` (0-17), `ADULT` (18-64), `OLDER_ADULT` (65+), or any `, `-separated combination of these values
 - Status: Fully parsed and used for `Study` age fields

`Phases`
 - Desc: Study phase(s)
 - Format: `NA`, `PHASE1`, `PHASE2`, `PHASE3`, `PHASE4`, `PHASE1|PHASE2`, `PHASE2|PHASE3`, or `EARLY_PHASE1`
 - Status: Fully parsed and used for phase `StudyFeature`

`Enrollment`
 - Desc: Study planned or actual enrolment depending on study status, actual if status is `Complete`, `Active, not recruiting`, or `Suspended` (can also be planned for this one, info is on CTG website but seemingly not in data). Otherwise it should be planned enrolment
 - Format: Number
 - Status: Almost fully or fully parsed and used, missing data on whether enrolment is planned or actual in some cases

`Funder Type`
 - Desc: Trial funders organisation type (sponsors and collaborators are considered study funders)
 - Format: `OTHER`, `INDUSTRY`, `OTHER_GOV`, `NIH`, `FED`, `NETWORK`, `INDIV`, `UNKNOWN`, or `AMBIG`
 - Status: **Unused, seems to apply only to `Sponsor` even though according to CTG website it should apply to `Collaborators` as well? Value should be used for `Organisation.type`**

`Study Type`
 - Desc: Study type
 - Format: `INTERVENTIONAL`, `OBSERVATIONAL`, or `EXPANDED_ACCESS`
 - Status: Fully parsed and used for `Study.type`

`Study Design`
 - Desc: List of of study features
 - Format: `Allocation: {VALUE}|Intervention Model: {VALUE}|Masking: {VALUE}|Primary Purpose: {VALUE}` for `INTERVENTIONAL` studies (value can be empty), and always `Observational Model: |Time Perspective: p` for `OBSERVATIONAL` studies
 - Status: Almost fully or fully parsed for `StudyFeature` items, perhaps some normalisation to be done?

`Other IDs`
 - Desc: Other IDs linked to the trial (other registries, NIH grant number, protocol number, etc.)
 - Format: Pipe-separated list of IDs, eventually with whitespaces/id label (e.g. `Protocol Number: N3300A`)
 - Status: Partially parsed and used, EUCTR ID to `Study.euctr_id` and CTIS ID to `Study.ctis_id`, other IDs used to create `StudyIdentifier` items (not parsing depending on the type of ID (protocol, etc.))

`Start Date`
 - Desc: Actual or estimated study start date
 - Format: `2022-12` or `2022-12-15`
 - Status: Parsed and used for `Study.startDate`, day set to 1st of the month if date is only comprised of year and month

`Primary Completion Date`
 - Desc: Actual or estimated date on which the last participant was examined or received an intervention to collect final data for the primary outcome measure
 - Format: `2022-12` or `2022-12-15`
 - Status: Parsed and used for `Study.endDate` and for the results summary DO if `Completion Date` is empty, day set to 1st of the month if date is only comprised of year and month

`Completion Date`
 - Desc: Actual or estimated date on which the last participant was examined or received an intervention to collect final data for the primary outcome measure, secondary outcome measures, and adverse events (=the last participant's last visit)
 - Format: `2022-12` or `2022-12-15`
 - Status: Parsed and used for `Study.endDate` and for the results summary DO (with `Completion Date`), day set to 1st of the month if date is only comprised of year and month

`First Posted`
 - Desc: Date on which the trial record was first made available on the CTG website
 - Format: `2022-12-15`
 - Status: Fully parsed and used for the registry entry DO

`Results First Posted`
 - Desc: Trial results made available date
 - Format: `2022-12-15`
 - Status: Fully parsed and used for the results summary DO

`Last Update Posted`
 - Desc: Study record last update date
 - Format: `2022-12-15`
 - Status: Fully parsed and used for the registry entry DO and the results summary DO

`Locations`
 - Desc: Locations where the study is taking place
 - Format: Pipe-separated list consisting mostly of `{place (hospital/university) **may contain a comma**}, [{street name and number - optional}, ]{city}, [{state/region/province - optional}, ][{postal code - optional}, ]{country **may contain a comma**}` values (e.g. `Southwest Regional Wound Care Center, Lubbock, Texas, 79410, United States`), can also be `{City/state/province/region}, {Country}`, {place} and {city} can also be `Many locations` or similar values
 - Status: Partially parsed and used for `Location` items, no link to CV, limited normalisation/handling of the various formats and values, **postal code, street, and state missing from our model if we want to make a map of study locations**

`Study Documents`
 - Desc: Direct links to study documents (study protocols, SAPs, ICFs), there may be multiple documents of the same "type" (e.g. 2 SAPs documents), or documents with multiple types (e.g. study protocol + SAP in the same document)
 - Format: Pipe-separated list of values of `{name/type of document}, {url to CTG CDN}` format
 - Status: Almost fully or fully parsed and used to create `DataObject` + `ObjectInstance` items
