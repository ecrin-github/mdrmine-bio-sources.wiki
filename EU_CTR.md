this is the EMA database

it is being replaced by [CTIS](CTIS) for new registrations (all trials expected to continue after 30/01/2025).

data available at [https://www.clinicaltrialsregister.eu/ctr-search](https://www.clinicaltrialsregister.eu/ctr-search)

you can search without conditions and obtain summaries for all the trials (44233 at 02/12/2024), but you can download only one or selected trials, not the whole set.

each trial is reachable via it eudraCT identifier: 
* as pdf https://www.clinicaltrialsregister.eu/ctr-search/rest/download/result/zip/pdf/2008-006649-18/1

* as html https://www.clinicaltrialsregister.eu/ctr-search/trial/2008-006649-18/results

or downloadable as text

`https://www.clinicaltrialsregister.eu/ctr-search/rest/download/trial/2008-006649-18/GB`

[try me :)](https://www.clinicaltrialsregister.eu/ctr-search/rest/download/trial/2008-006649-18/GB)

--> example [full text file format](./EU_CTR-full-entry)


-------------

ge the list of ids and then do wget script

problem: this id 
`2006-000428-15-FI`
is failing 

`https://www.clinicaltrialsregister.eu/ctr-search/rest/download/trial/2006-000428-15-FI/GB`

---------------------------------------------------

## List of data fields with description, info on data type/structure, and current parsing status

`main`
- Desc: Main study data
- Format: Contains the trial main info fields
- Status: Parsed most of the fields

`main.trial_id`
- Desc: EUCTR Trial ID
- Format: `2004-000612-54-SE`, the last two letter correspond to the ISO country code, multiple trials may have the same ID with different country suffixes
- Status: Fully parsed and used, with one study per "base" trial ID (without country suffix)

`main.utrn`
- Desc: WHO universal trial number
- Format: `U1111-1162-7884`
- Status: **Unused as this currently causes duplicate ID errors**

`main.reg_name`
- Desc: Name of registry
- Format: Always `EUCTR`
- Status: Unused

`main.date_registration`
- Desc: Date on which this record was first entered in the EudraCT database
- Format: `13/12/2004`
- Status: Fully parsed and used for registry entry DO creation date and as date to update info for trials with same ID but different suffixes

`main.primary_sponsor`
- Desc: Primary trial sponsor
- Format: Sponsor name
- Status: Partially parsed and used, no link to CV (ROR)

`main.public_title`
- Desc: Lay trial title
- Format: Free text
- Status: Fully parsed (raw value) and used

`acronym`
- Desc: ?
- Format: Always empty
- Status: Unused

`scientific_title`
- Desc: Full trial title
- Format: Free text
- Status: Fully parsed (raw value) and used

`scientific_acronym`
- Desc: Trial acronym (or short text)
- Format: Short text or acronym
- Status: Fully parsed (raw value) and used to set `Study.displayTitle` if `public_title` and `scientific_title` are empty

`date_enrolment`
- Desc: Trial start date
- Format: `13/12/2004`
- Status: Fully parsed and used

`type_enrolment`
- Desc: `date_enrolment` type?
- Format: Always `Date trial authorised`
- Status: Unused

`target_size`
- Desc: Global trial planned enrolment
- Format: Number (most of the time?)
- Status: Almost fully parsed and used (need to handle non-number cases if they exist)

`recruitment_status`
- Desc: Trial recruitment status
- Format: `Not Recruiting`, `Authorised-recruitment may be ongoing or finished`, or `NA`
- Status: Parsed (raw value) and used for `Study.status`

`url`
- Desc: EUCTR website search page result using Trial ID to search
- Format: URL (e.g. `https://www.clinicaltrialsregister.eu/ctr-search/search?query=eudract_number:2004-000798-71`)
- Status: Parsed (raw value) and used for study ID link

`study_type`
- Desc: Study type
- Format: Always `Interventional clinical trial of medicinal product`, the EUCTR website says that the registry does not provide information on non-interventional clinical trials of medicines (observational studies on authorised medicines) and does not provide information on clinical trials for surgical procedures, medical devices or psychotherapeutic procedures
- Status: Fully parsed and used

`study_design`
- Desc: List of study features
- Format: Newline-separated tuples of format `{Feature}:{Yes/No/Free text}`
- Status: Partially parsed and used, parsing some of the features that exist in the current MDR CV

`phase`
- Desc: Trial phase
- Format: 
- Status:

`hc_freetext`
- Desc: 
- Format: 
- Status: 

`i_freetext`
- Desc: 
- Format: 
- Status: 

`results_actual_enrolment`
- Desc: 
- Format: 
- Status: 

`results_date_completed`
- Desc: 
- Format: 
- Status: 

`results_url_link`
- Desc: 
- Format: 
- Status: 

`results_summary`
- Desc: 
- Format: 
- Status: 

`results_date_posted`
- Desc: 
- Format: 
- Status: 

`results_date_first_publication`
- Desc: 
- Format: 
- Status: 

`results_baseline_char`
- Desc: 
- Format: 
- Status: 

`results_participant_flow`
- Desc: 
- Format: 
- Status: 

`results_adverse_events`
- Desc: 
- Format: 
- Status: 

`results_outcome_measures`
- Desc: 
- Format: 
- Status: 

`results_url_protocol`
- Desc: 
- Format: 
- Status: 

`results_IPD_plan`
- Desc: 
- Format: 
- Status: 

`results_IPD_description`
- Desc: 
- Format: 
- Status: 
