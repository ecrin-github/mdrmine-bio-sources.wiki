This is the EMA database

It is being replaced by [CTIS](CTIS) for new registrations (all trials expected to continue after 30/01/2025).

Data available at [https://www.clinicaltrialsregister.eu/ctr-search](https://www.clinicaltrialsregister.eu/ctr-search)

You can search without conditions and obtain summaries for all the trials (44233 at 02/12/2024), but you can download only one or selected trials, not the whole set.

Each trial is reachable via its eudraCT identifier: 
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

Some of the fields are explained here: https://www.clinicaltrialsregister.eu/doc/How_to_Search_EU_CTR.pdf

`main`
- Desc: Main study data
- Format: Contains the trial main info fields
- Status: Parsed most of the fields

`main.trial_id`
- Desc: EUCTR Trial ID
- Format: `2004-000612-54-SE`, first 4 digits is year of submission, the next 6 digits are sequential? (= incremented id common for all trials), the last two letters correspond to the ISO country code, multiple trials may have the same ID with different country suffixes
- Status: Partially parsed, one study per "base" trial ID (without country suffix) but not currently handling (skipping) `Outside-EU/EEA` suffix and not creating a `StudyIdentifier` item per ID with suffix

`main.utrn`
- Desc: WHO universal trial number
- Format: `U1111-1162-7884`
- Status: **Unused as this currently causes duplicate ID errors, should be used for `StudyIdentifier`**

`main.reg_name`
- Desc: Name of registry
- Format: Always `EUCTR`. **Note: in the `20251208` data dump, some trials have `Clinical Trials Information System` value for this field, and the structure for their other fields can be different.**
- Status: Unused

`main.date_registration`
- Desc: Date on which this record was first entered in the EudraCT database
- Format: `13/12/2004`
- Status: Fully parsed to set registry entry's `StudyObject.dateCreated` and also used as date to update info for trials with same ID but different suffixes

`main.primary_sponsor`
- Desc: Primary trial sponsor
- Format: Sponsor name
- Status: Partially parsed to create an `Organisation` item of `Sponsor` `contribType`, no link to CV (ROR)

`main.public_title`
- Desc: Lay trial title
- Format: Free text
- Status: Parsed (raw value) to set `Study.displayTitle` and create a `Title` item of `Public` `type` 

`main.acronym`
- Desc: /
- Format: Always empty
- Status: /

`main.scientific_title`
- Desc: Full trial title
- Format: Free text
- Status: Parsed (raw value) to set `Study.displayTitle` if `main.public_title` is empty and create a `Title` item of `Scientific` `type` 

`main.scientific_acronym`
- Desc: Trial acronym (or short text)
- Format: Short text or acronym
- Status: Parsed (raw value) to set `Study.displayTitle` if `main.public_title` and `main.scientific_title` are empty and create a `Title` item of `Acronym` `type` 

`main.date_enrolment`
- Desc: Trial start date, seems to be equal to `ethics_reviews.ethics_review.approval_date`
- Format: `13/12/2004`
- Status: Fully parsed to set `Study.startDate`

`main.type_enrolment`
- Desc: `date_enrolment` type?
- Format: Always `Date trial authorised`
- Status: Unused

`main.target_size`
- Desc: Global trial planned enrolment
- Format: Number (most of the time?)
- Status: Almost fully parsed (need to handle non-number cases if they exist) to set `Study.plannedEnrolment`

`main.recruitment_status`
- Desc: Trial recruitment status
- Format: `Not Recruiting`, `Authorised-recruitment may be ongoing or finished`, or `NA`
- Status: Parsed (raw value) to set `Study.status`

`main.url`
- Desc: EUCTR website search page result using Trial ID to search
- Format: URL (e.g. `https://www.clinicaltrialsregister.eu/ctr-search/search?query=eudract_number:2004-000798-71`)
- Status: Parsed (raw value) for the registry entry's `StudyObject.accessUrl` and for the EUCTR ID's `StudyIdentifier.identifierLink`

`main.study_type`
- Desc: Study type
- Format: Always `Interventional clinical trial of medicinal product`, the EUCTR website says that the registry does not provide information on non-interventional clinical trials of medicines (observational studies on authorised medicines) and does not provide information on clinical trials for surgical procedures, medical devices or psychotherapeutic procedures
- Status: Unused

`main.study_design`
- Desc: List of study features
- Format: Newline-separated tuples of format `{Feature}:{Yes/No/Free text}`
- Status: Partially parsed to create `StudyFeature` items, not everything handled

`main.phase`
- Desc: Trial phase
- Format: Structured text `Human pharmacology (Phase I): {yes/no}
Therapeutic exploratory (Phase II): {yes/no}
Therapeutic confirmatory - (Phase III): {yes/no}
Therapeutic use (Phase IV): {yes/no}`
- Status: Almost fully or fully parsed to create a `StudyFeature` item of `Phase` `featureType`

`main.hc_freetext`
- Desc: Trial health condition
- Format: Name of health condition (Free text)
- Status: Partially parsed to create a `StudyCondition` item without any CV link (raw value used), no matching with conditions in `health_condition_keyword`

`main.i_freetext`
- Desc: Trial product(s)
- Format: Newline-separated (<- most of the time) tuples of format `{field}: {value}`, products are separated by an empty line (=2 newlines), `{value}` can rarely have newlines
- Status: Partially parsed to set `Study.interventionsDescription` (raw value) and to create `Intervention` items of `Drug` `type`, no matching with CV

`main.results_actual_enrolment`
- Desc: Global trial actual enrolment
- Format: Number (most of the time?)
- Status: Almost fully or fully parsed (need to handle non-number cases if they exist) to set `StudyObject.actualEnrolment`

`main.results_date_completed`
- Desc: Trial global completion date
- Format: `18/04/2012`
- Status: Fully parsed to set `Study.endDate` and for the results summary's `StudyObject.dateCreated`

`main.results_url_link`
- Desc: Link to EUCTR trial results page
- Format: `https://www.clinicaltrialsregister.eu/ctr-search/trial/2004-001677-26/results`
- Status: Fully parsed (raw value) to set results summary's `StudyObject.accessUrl`

`main.results_summary`
- Desc: More of a trial summary than results summary
- Format: Free text
- Status: Almost fully parsed (raw value) to set `Study.briefDescription`

`main.results_date_posted`
- Desc: Trial results publication date
- Format: `18/04/2012`
- Status: Fully parsed to set results summary's `StudyObject.datePublished`

`main.results_date_first_publication`
- Desc: /
- Format: Always empty
- Status: /

`main.results_baseline_char`
- Desc: Link to baseline characteristics section of trial results page
- Format: `https://www.clinicaltrialsregister.eu/ctr-search/trial/2004-001253-29/results#baselineCharacteristicsSection`
- Status: Unused, `main.results_url_link` used for results summary's `StudyObject.accessUrl`

`main.results_participant_flow`
- Desc: Link to participant flow section of trial results page
- Format: `https://www.clinicaltrialsregister.eu/ctr-search/trial/2004-001253-29/results#subjectDispositionSection`
- Status: Unused, `main.results_url_link` used for results summary's `StudyObject.accessUrl`

`main.results_adverse_events`
- Desc: Link to adverse events section of trial results page
- Format: `https://www.clinicaltrialsregister.eu/ctr-search/trial/2004-001253-29/results#adverseEventsSection`
- Status: Unused, `main.results_url_link` used for results summary's `StudyObject.accessUrl`

`main.results_outcome_measures`
- Desc: Link to outcome measures section of trial results page
- Format: `https://www.clinicaltrialsregister.eu/ctr-search/trial/2004-001253-29/results#endPointsSection`
- Status: Unused, `main.results_url_link` used for results summary's `StudyObject.accessUrl`

`main.results_url_protocol`
- Desc: /
- Format: Always empty
- Status: /

`main.results_IPD_plan`
- Desc: /
- Format: Always empty
- Status: /

`main.results_IPD_description`
- Desc: /
- Format: Always empty
- Status: /

`contacts`
- Desc: List of 2 trial contacts (public and scientific contact)
- Format: List of trial contacts
- Status: See `contacts.contact`

`contacts.contact`
- Desc: Trial public or scientific contact person or organisation
- Format: List of unique fields
- Status: Rudimentary parsing to create `Person` items, no differentiation between people and organisations, no link to organisations CV

`contacts.contact.type`
- Desc: Trial contact type
- Format: `Public` or `Scientific`
- Status: Fully parsed to set `Person.contribType`

`contacts.contact.firstname`
- Desc: Contact full name
- Format: Free text, can be either person or organisation name
- Status: Partially parsed (raw value) to set `Person.fullName`, still no differentiation between person and organisation

`contacts.contact.middlename`
- Desc: /
- Format: Always empty
- Status: /

`contacts.contact.lastname`
- Desc: /
- Format: Always empty
- Status: /

`contacts.contact.address`
- Desc: Contact address - street name and number
- Format: Free text
- Status: Unused (not in our model)

`contacts.contact.city`
- Desc: Contact address - city
- Format: City name
- Status: Unused (not in our model)

`contacts.contact.country1`
- Desc: Contact address - country
- Format: Country name
- Status: Unused (not in our model)

`contacts.contact.zip`
- Desc: Contact adress - ZIP code
- Format: Varying zip code formats
- Status: Unused (not in our model)

`contacts.contact.telephone`
- Desc: Contact (person or organisation) telephone number
- Format: Free text, usually international phone number format
- Status: Unused (not in our model)

`contacts.contact.email`
- Desc: Contact email
- Format: Email address
- Status: Unused (not in our model)

`contacts.contact.affiliation`
- Desc: Contact organisation
- Format: Organisation name
- Status: Partially parsed to set `Person.affiliation`, no normalisation/CV link

`countries`
- Desc: Study countries
- Format: List of `countries.country2` fields
- Status: See `countries.country2`

`countries.country2`
- Desc: Study country
- Format: Country/region name (e.g. `European Union`)
- Status: Almost fully parsed to create `StudyCountry` items with link to CV countries, not everything matches to a CV country

`health_condition_code`
- Desc: List of MeSH Tree codes and terms for the health condition of `main.hc_freetext`
- Format: List of `health_condition_code.hc_code` fields
- Status: See `health_condition_code.hc_code`

`health_condition_code.hc_code`
- Desc: Health condition MeSH Tree code and term
- Format: `Therapeutic area: Diseases [C] - Cancer [C04]`
- Status: Partially parsed to create `StudyCondition` items, no MeSH tree CV version, and not sure if using the therapeutic area is relevant?

`health_condition_keyword`
- Desc: List of MedDRA codes and terms for the health condition of `main.hc_freetext`
- Format: List of `health_condition_keyword.hc_keyword` fields
- Status: See `health_condition_keyword.hc_keyword`

`health_condition_keyword.hc_keyword`
- Desc: Health condition MedDRA info (code, term, etc.)
- Format: Semi-structured multiline text with a field/value pair on each line
- Status: Partially parsed to create `StudyCondition` items, not using all the fields in the data (MedDRA version, level, and system organ class)

`intervention_code`
- Desc: /
- Format: List of `intervention_code.i_code` fields
- Status: Unused

`intervention_code.i_code`
- Desc: /
- Format: Always empty
- Status: /

`intervention_keyword`
- Desc: /
- Format: List of `intervention_keyword.i_keyword` fields
- Status: Unused

`intervention_keyword.i_keyword`
- Desc: /
- Format: Always empty
- Status: /

`criteria`
- Desc: Trial inclusion/exclusion criteria fields
- Format: List of unique fields
- Status: Mostly parsed (see fields below)

`criteria.inclusion_criteria`
- Desc: Trial inclusion criteria
- Format: Semi-structured text, first part listing general IC (varying structures), and a second part with age IC of fixed structure
- Status: Parsed (raw value) with `criteria.exclusion_criteria` to construct `Study.iec` and partially parsing of the second part to set `Study`'s `minAge`, `maxAge`, `minAgeUnit`, `maxAgeUnit` and `ageGroup`, not using the number of subjects per age range

`criteria.agemin`
- Desc: /
- Format: Always empty, age IEC is described in `criteria.inclusion_criteria`
- Status: /

`criteria.agemax`
- Desc: /
- Format: Always empty, age IEC is described in `criteria.inclusion_criteria`
- Status: /

`criteria.gender`
- Desc: Gender inclusion criteria
- Format: `Female: {yes/no}\nMale: {yes/no}`
- Status: Almost fully or fully parsed to set `Study.genderElig`

`criteria.exclusion_criteria`
- Desc: Trial exclusion criteria
- Format: Free text
- Status: Parsed (raw value) with `criteria.inclusion_criteria` to construct `Study.iec`

`primary_outcome`
- Desc: Trial primary outcomes
- Format: List of `primary_outcome.prim_outcome`
- Status: See `primary_outcome.prim_outcome`

`primary_outcome.prim_outcome`
- Desc: Trial primary outcome
- Format: Free text of objectives or primary endpoints or timepoints of evaluation
- Status: Almost fully or fully parsed to construct `Study.primaryOutcome`

`secondary_outcome`
- Desc: Trial secondary outcomes
- Format: List of `secondary_outcome.sec_outcome`
- Status: See `secondary_outcome.sec_outcome`

`secondary_outcome.sec_outcome`
- Desc: Trial secondary outcome
- Format: Free text of secondary endpoints or timepoints of evaluation
- Status: Almost fully or fully parsed to construct `Study.secondaryOutcomes`

`secondary_sponsor`
- Desc: Trial secondary sponsors
- Format: List of `secondary_sponsor.sponsor_name`
- Status: See `secondary_sponsor.sponsor_name`

`secondary_sponsor.sponsor_name`
- Desc: Trial secondary sponsor
- Format: Secondary sponsor name
- Status: Partially parsed to create `Organisation` items of `Sponsor` `contribType`, no link to CV

`secondary_ids`
- Desc: Trial secondary IDs
- Format: List of `secondary_ids.secondary_id`
- Status: See `secondary_ids.secondary_id`

`secondary_ids.secondary_id`
- Desc: Trial secondary ID number and issuing authority
- Format: Contains one `secondary_ids.secondary_id.sec_id` and one `secondary_ids.secondary_id.issuing_authority` field
- Status: Partially parsed to set `Study.nctID`, create `StudyIdentifier` items, and used when issuing authority is `Sponsor Protocol Code` to create a protocol `StudyObject` with an `objectId`, not parsing depending on ID type otherwise

`secondary_ids.secondary_id.sec_id`
- Desc: Trial secondary ID number
- Format: Free text, valid IDs should not contain whitespaces, can be a project code, see `secondary_ids.secondary_id.issuing_authority` for possible ID types
- Status: Partially parsed (see `secondary_ids.secondary_id`), some filtering of N/A and placeholder values

`secondary_ids.secondary_id.issuing_authority`
- Desc: Secondary ID issuing authority (type/registry)
- Format: Free text (as of 2026-04-01, there are 837 unique values), most common are `Sponsor Protocol Code`, which seems to appear for every trial, `EUCTR Parent ID` which is there for almost half of the trials, `US NCT Number`, `ISRCTN Number`, and `IND` or `IND number`
- Status: Partially parsed and used (see `secondary_ids.secondary_id`), no normalisation/link to CV, some filtering of N/A and placeholder values

`source_support`
- Desc: Sources of monetary or material support for the clinical trial (organisations)
- Format: List of `source_support.source_name`
- Status: See `source_support.source_name`

`source_support.source_name`
- Desc: Source of monetary or material support for the clinical trial (organisation)
- Format: Name of the organisation
- Status: Partially parsed to create `Organisation` items of `Study Funder` `contribType`, no normalisation/link to CV

`ethics_reviews`
- Desc: Trial ethics review (single) for the current trial country (from country code in ID)
- Format: Contains a single `ethics_reviews.ethics_review`
- Status: See `ethics_reviews.ethics_review`

`ethics_reviews.ethics_review`
- Desc: Trial ethics review for the current trial country
- Format: List of unique fields
- Status: Almost fully or fully parsed (see fields below)

`ethics_reviews.ethics_review.status`
- Desc: Trial ethics committee review status for the current trial country
- Format: `Approved` or `Not Approved`
- Status: Almost fully or fully parsed to set current country's `StudyCountry.status`

`ethics_reviews.ethics_review.approval_date`
- Desc: Ethics committee decision date for the current trial country, seems to be equal to `main.date_enrolment`
- Format: `23/05/2018`
- Status: Almost fully or fully parsed to set current country's `StudyCountry.ethicsCommitteeDecisionDate`

`ethics_reviews.ethics_review.contact_name`
- Desc: /
- Format: Always empty
- Status: /

`ethics_reviews.ethics_review.contact_address`
- Desc: /
- Format: Always empty
- Status: /

`ethics_reviews.ethics_review.contact_phone`
- Desc: /
- Format: Always empty
- Status: /

`ethics_reviews.ethics_review.contact_email`
- Desc: /
- Format: Always empty
- Status: /