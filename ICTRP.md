### Download directory
Files available here, the access to the data has become paid since 2025:
https://worldhealthorg-my.sharepoint.com/:f:/g/personal/karamg_who_int/Eg8Fm2P5H7lCnJjDZaVLXcQBsBgP3tYXdMQITaidjK05uw?id=%2Fpersonal%2Fkaramg%5Fwho%5Fint%2FDocuments%2FICTRP%20weekly%20updates

There are periodic updates and periodic full dumps of the data.

These are the data providers to the ICTRP ([from the WHO website](https://www.who.int/tools/clinical-trials-registry-platform/network/data-providers)):
- Australian New Zealand Clinical Trials Registry (ANZCTR)
- Brazilian Clinical Trials Registry (ReBec)
- Chinese Clinical Trial Register (ChiCTR)
- Clinical Research Information Service (CRiS), Republic of Korea
- ClinicalTrials.gov*
- Clinical Trials Information System (CTIS), European Medicines Agency
- Clinical Trials Registry - India (CTRI)
- Cuban Public Registry of Clinical Trials (RPCEC)
- EU Clinical Trials Register (EU-CTR), European Medicines Agency
- German Clinical Trials Register (DRKS)
- Iranian Registry of Clinical Trials (IRCT)
- ISRCTN
- International Traditional Medicine Clinical Trial Registry (ITMCTR)
- Japan Primary Registries Network (JPRN/jRCT)
- Lebanese Clinical Trials Registry (LBCTR)
- Overview of Medical Research in the Netherlands (OMON)
- Pan African Clinical Trial Registry (PACTR)
- Peruvian Clinical Trials Registry (REPEC)
- Sri Lanka Clinical Trials Registry (SLCTR)
- Thai Clinical Trials Register (TCTR)

*Note: the USA has formally exited WHO as of January 22, 2026 (after a one-year notice period), but the WHO website still lists ClinicalTrials.gov as a data provider. However, they seem to have removed it from the [primary registries page](https://www.who.int/tools/clinical-trials-registry-platform/network/primary-registries). The [ICTRP search page](https://trialsearch.who.int/Default.aspx) does seem to confirm they are still getting data from CTG as of February 2026.

[Other national registries whose data is not in WHO](https://www.who.int/tools/clinical-trials-registry-platform/network/other-registries) (due to not meeting the requirements of the ICMJE)

-----------
### Header file
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
</head>

<body link="#467886" vlink="#96607D">

TrialID | last_update | SecondaryIDs | public_title | Scientific_title | url | Public_Contact_Firstname | Public_Contact_Lastname | Public_Contact_Address | Public_Contact_Email | Public_Contact_Tel | Public_Contact_Affiliation | Scientific_Contact_Firstname | Scientific_Contact_Lastname | Scientific_Contact_Address | Scientific_Contact_Email | Scientific_Contact_Tel | Scientific_Contact_Affiliation | study_type | study_design | phase | Date_registration | Date_enrollement | Target_size | Recruitment_status | Primary_sponsor | Secondary_sponsors | Source_Support | Countries | Conditions | Interventions | Agemin | Agemax | Gender | Inclusion_Criteria | Exclusion_Criteria | Primary_Outcome | Secondary_Outcomes | Bridging_flag | Bridged_type | Childs | type_enrolment | Retrospective_flag | results_actual_enrollment | results_url_link | results_summary | results_date_posted | results_date_first_publication | results_baseline_char | results_participant_flow | results_adverse_events | results_outcome_measures | results_url_protocol | results_IPD_plan | results_IPD_description | results_date_completed | results_yes_no | Ethics_Status | Ethics_Approval_Date | Ethics_Contact_Name | Ethics_Contact_Address | Ethics_Contact_Phone | Ethics_Contact_Email
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --

</body>

</html>

---------------------------------------------------

## List of data fields with description, info on data type/structure, and current parsing status

`TrialID`
- Desc: Main trial ID, from the source registry used
- Format: Most of the time an ID format (e.g. `CTIS2022-500186-27-00`, `EUCTR2004-000007-18`), can be a "null-like" value (e.g. `nil known`, `not available`)? or just NULL, to check, can also be a free text value? to check with `SecondaryIDs`  **TODO: more info on ID prefixing**
- Status: Fully parsed with `SecondaryIDs` to set `Study.primaryIdentifier` (see [Duplicate studies handling](https://github.com/ecrin-github/mdrmine-bio-sources/wiki/Duplicate-studies-handling) and create `StudyIdentifier` items

`Last_update`
- Desc: Date of last update to the trial data
- Format: `3 April 2012`
- Status: Fully parsed to set `Study.lastUpdate`

`SecondaryIDs`
- Desc: List of various secondary IDs
- Format: Semicolon-separated list of IDs (e.g. `001621-H;10001621`) or single value without semicolons, can be an award/project grant number (e.g. `P30CA015704`, `U10CA180821`), the study department/field? (e.g. `SMPHMEDICINEHEM-ONC`, `DSIR 84-CTS`), a protocol code (e.g. `9785-CL-0123`), a free text value (e.g. `Clinical Trials.gov identifier: NCT01227889`), garbage/placeholders (e.g. `NCT00000000`, `BAY80-6946` (molecule)), or a "null-like" value (e.g. `nil known`, `not available`)
- Status: See `TrialID`

`public_title`
- Desc: Lay title or duplicate of `Scientific_title`
- Format: Free text
- Status: Parsed (raw value) to set `Study.title`

`Scientific_title`
- Desc: Full title
- Format: Free text
- Status: Parsed (raw value) to set `Study.scientificTitle` and `Study.title` if `public_title` is empty

`url`
- Desc: URL of trial registry page
- Format: https://clinicaltrials.gov/ct2/show/NCT06032923, https://center6.umin.ac.jp/cgi-open-bin/ctr_e/ctr_view.cgi?recptno=R000058509, etc.
- Status: **Unused**

`Public_Contact_Firstname`
- Desc: List of public contact persons (first names) or organisations
- Format: Semicolon-separated list of first names of people, or organisation names, possibly other values as contact fields are messy, should match number of items (even empty) in `Public_Contact_Lastname` but does not always do
- Status: Partially parsed with `Public_Contact_Lastname` and `Public_Contact_Affiliation` to create `Person` items of `Public contact` `contribType`, not differentiating orgs from persons, no CV link, hard fields to parse properly

`Public_Contact_Lastname`
- Desc: List of public contact persons or organisations
- Format: Semicolon-separated list of last names of people if `Public_Contact_Firstname` was set, otherwise full names of people (sometimes with trailing title), or organisation names, should match number of items (even empty) in `Public_Contact_Firstname` but does not always do
- Status: See `Public_Contact_Firstname`

`Public_Contact_Address`
- Desc: 
- Format: 
- Status: Unused (not in our model)

`Public_Contact_Email`
- Desc: List of public contact persons or organisations emails
- Format: Semicolon-separated list of emails (see fields above)
- Status: Used to set contact person's `Person.email`

`Public_Contact_Tel`
- Desc: 
- Format: 
- Status: Unused (not in our model)

`Public_Contact_Affiliation`
- Desc: List of affiliations (organisations) of public contact people
- Format: Semicolon-separated list of organisation names, does not necessarily match the number of items of the previous public contact fields
- Status: Partially parsed to create `Organisation` items linked to the public contact person, `Organisation.ror` filled when matched with a ROR organisation

`Scientific_Contact_Firstname`
- Desc: List of scientific contact persons (first names) or organisations
- Format: See `Public_Contact_Firstname`
- Status: Partially parsed with `Scientific_Contact_Lastname` and `Scientific_Contact_Affiliation` to create `Person` items of `Scientific contact` `contribType`, not differentiating orgs from persons, no CV link, hard fields to parse properly

`Scientific_Contact_Lastname`
- Desc: List of scientific contact persons or organisations
- Format: See `Public_Contact_Lastname`
- Status: See `Scientific_Contact_Firstname`

`Scientific_Contact_Address`
- Desc: 
- Format: 
- Status: Unused (not in our model)

`Scientific_Contact_Email`
- Desc: 
- Format: 
- Status: Unused (not in our model)

`Scientific_Contact_Tel`
- Desc: 
- Format: 
- Status: Unused (not in our model)

`Scientific_Contact_Affiliation`
- Desc: List of affiliations (organisations) of scientific contact people
- Format: See 'Public_Contact_Affiliation`
- Status: Partially parsed to create `Organisation` items linked to the public contact person, `Organisation.ror` filled when matched with a ROR organisation

`study_type`
- Desc: Study type
- Format: [List of all possible values and their mapping to standardised values](https://ecrineu-my.sharepoint.com/:x:/g/personal/leopold_cudilla_ecrin_org/EbBaUXKA2K1Ktx3lrUP2y60BgKTNoLksMvcagHq_wjIv7Q?e=4cZ8DK)
- Status: Fully parsed to set `Study.type`

`study_design`
- Desc: List of study features
- Format: Whitespace separated feature type + value list, e.g. `Allocation: Randomized. Intervention model: Parallel Assignment. Primary purpose: Treatment. Masking: Double (Participant, Investigator).`. Can also be less structured/free text? To check
- Status: Partially parsed (only for interventional studies) to create `StudyFeature` items, also used to construct `Study.description`

`phase`
- Desc: Study phase(s)
- Format: Text with varying structure
- Status: Almost fully or fully parsed to create a `StudyFeature` item of `Phase` `type`

`Date_registration`
- Desc: Date of creation of database record (might not be true for all registries, is at least the case for EUCTR)
- Format: `28/04/2005`, other possible formats?
- Status: Fully parsed to set `Study.registrationDate`

`Date_enrollement`
- Desc: Start date of the trial (might not be true for all registries), is the "Date of Competent Authority Decision" in EUCTR
- Format: Varying date formats
- Status: Almost fully or fully parsed to set `Study.startDate` and for the current country's `StudyCountry.compAuthorityDecisionDate`

`Target_size`
- Desc: Planned enrolment (for whole trial)
- Format: Number, most of the time (can be separated in phases)
- Status: Almost fully parsed (need to handle non-number cases) to set `Study.plannedEnrolment` and for the current country's `StudyCountry.plannedEnrolment`

`Recruitment_status`
- Desc: Trial status
- Format: Text from a limited list of possible values
- Status: Raw value used (no standardisation) for `Study.status`, need to logically replace values for EUCTR trials

`Primary_sponsor`
- Desc: Trial primary sponsor
- Format: Free text of organisation/person name
- Status: Partially parsed (not differentiating orgs from persons) to create sponsor `Organisation` items, `Organisation.ror` filled when matched with a ROR organisation

`Secondary_sponsors`
- Desc: Trial secondary sponsor(s)
- Format: Free text of organisation/person name, can be a semicolon-separated list (e.g. `Aberdeen Royal Infirmary;Royal Infirmary of Edinburgh;Network for Inherited Cardiac Conditions Scotland;University of Glasgow`)
- Status: Partially parsed (not differentiating orgs from persons + not separating list items) to create sponsor `Organisation` items, `Organisation.ror` filled when matched with a ROR organisation

`Source_Support`
- Desc: Scientific support organisation
- Format: Type/source of funding (e.g. `Self-funded` or `Korea Health Industry Development Institute`), can also be `Please refer to primary and secondary sponsors`
- Status: Partially parsed (creating a `StudyOrganisation` object which is not always appropriate) to create study funder `Organisation` items, `Organisation.ror` filled when matched with a ROR organisation

`Countries`
- Desc: List of study countries
- Format: Semicolon-separated list of country names
- Status: Almost fully parsed to create `StudyCountry` items with link to CV countries, not everything matches to a CV country

`Conditions`
- Desc: List of study conditions
- Format: Semicolon-separated list of condition names
- Status: Partially parsed to create `StudyCondition` items, no CV link/standardisation

`Interventions`
- Desc: Description of study interventions
- Format: Free text
- Status: Parsed (raw value) to set `Study.interventionsDescription` and construct `Study.description`, could be used to create `Intervention` items

`Agemin`
- Desc: Minimum age inclusion criteria
- Format: Mostly `{value} {unit}` (e.g. `18 years`), sometimes with inequality sign
- Status: Almost fully or fully parsed to set `Study.minAge`, `Study.minAgeUnit`, and `Study.ageGroup`

`Agemax`
- Desc: Maximum age inclusion criteria
- Format: Mostly `{value} {unit}` (e.g. `18 years`), sometimes with inequality sign
- Status: Almost fully or fully parsed to set `Study.maxAge`, `Study.maxAgeUnit`, and `Study.ageGroup`

`Gender`
- Desc: Gender inclusion criteria
- Format: Text from a limited list of possible values
- Status: Almost fully or fully parsed to set `Study.genderElig`

`Inclusion_Criteria`
- Desc: Inclusion criteria list/description, can contain age IC for example (even if `Agemin` or `Agemax` are empty)
- Format: Free text
- Status: Rudimentary formatting to construct `Study.iec` with `Exclusion_Criteria`, could extract info from the text

`Exclusion_Criteria`
- Desc: Exclusion criteria list/description
- Format: Free text
- Status: See `Inclusion_Criteria`

`Primary_Outcome`
- Desc: Study primary outcome
- Format: Free text
- Status: Parsed (raw value) to set `Study.primaryOutcome` and construct `Study.description`

`Secondary_Outcomes`
- Desc: Study secondary outcomes
- Format: Free text
- Status: Parsed (raw value) with `results_adverse_events` to set `Study.secondaryOutcomes`

`Bridging_flag`
- Desc: Bridging/bridged study ID?
- Format: Trial ID
- Status: **Unused, should be used for Relationships**

`Bridged_type`
- Desc: Relationship to `Bridging_flag` study
- Format: `parent` or `child`
- Status: **Unused, should be used for Relationships**

`Childs`
- Desc: Unclear what the difference with `Bridging_flag` is, bridging/bridged study IDs?
- Format: Semicolon-separated list of study IDs, can a single value or empty
- Status: **Unused, should be used for Relationships**

`type_enrolment`
- Desc: Enrolment status
- Format: Either `actual` (usually when study status is `recruiting`), `anticipated` (usually when study status is `pending`), or `date trial authorised`
- Status: **Unused**

`Retrospective_flag`
- Desc: Indicates if a study is a retrospective, however retrospective studies seem to be mostly of study type `interventional`
- Format: `1` or `NULL`
- Status: **Unused, could be used to add a `StudyFeature`**

`results_actual_enrollment`
- Desc: Actual enrolment (for whole trial)
- Format: Number, most of the time (can be separated in phases)
- Status: Almost fully parsed (need to handle non-number cases) to set `Study.actualEnrolment`

`results_url_link`
- Desc: Link to registry trial/results page
- Format: URL
- Status: Partially parsed (not filtering out all placeholders/links to trial summary) to create a `RegistryResultsSummary` item and set its `accessUrl`

`results_summary`
- Desc: Study results summary
- Format: Free text
- Status: **Unused, should be used for `RegistryResultsSummary**

`results_date_posted`
- Desc: Date when the results were posted (made available)
- Format: Varying date formats
- Status: Fully parsed to set `RegistryResultsSummary.datePublished` and `RegistryResultsSummary.publicationYear`, and `Protocol.publicationYear`.

`results_date_first_publication`
- Desc: Date of results first publication?
- Format: ISO date (e.g. `2020-09-13`)
- Status: **Unused**

`results_baseline_char`
- Desc: Study baseline characteristics results
- Format: Free text, sometimes only listing the baseline characteristics (no results)
- Status: **Unused, could be used for `RegistryResultsSummary`**

`results_participant_flow`
- Desc: Study participation dropout/follow-up (flow)
- Format: Free text
- Status: **Unused, could be added to `Study.description` or could be used for `RegistryResultsSummary`**

`results_adverse_events`
- Desc: Study adverse events results
- Format: Free text
- Status: See `Secondary_Outcomes`

`results_outcome_measures`
- Desc: Study outcome measures
- Format: Free text
- Status: **Unused, could be added to primary/secondary outcomes or could be used for `RegistryResultsSummary`**

`results_url_protocol`
- Desc: Link to the study protocol
- Format: URL (usually a link to study summary and not results specifically, which is not ideal)
- Status: Partially parsed and used for `Protocol.accessUrl` 

`results_IPD_plan`
- Desc: Plan to share IPD or not
- Format: Free text
- Status: Parsed (raw value, minus `NULL`) to set `Study.planToShareIPD`

`results_IPD_description`
- Desc: Reason to not share if no plan to share, otherwise access details/sharing plan details
- Format: Free text
- Status: Parsed (raw value, minus `NULL`) to set `Study.dataSharingStatement`

`results_date_completed`
- Desc: Date of the end of the trial? - "Date of the global end of the trial" for EUCTR trials
- Format: Varying date formats
- Status: Partially parsed to set `RegistryResultsSummary.dateCreated`, **could also be used to set `Study.endDate` if appropriate**

`results_yes_no`
- Desc: Mandatory field for WHO trials?
- Format: `yes` (9%) or empty value (91%)
- Status: Parsed to set `Study.hasResults` only if value is "yes", it could be considered to treat empty values as "no" (currently `hasResults` is left empty)

`Ethics_Status`
- Desc: List of ethics approval status (for each country)
- Format: Semicolon-separated list of statuses, can also be a free text with various study links (protocol, results, publications, etc.).
- Status: **Unused, could be used for `StudyCountry`?**

`Ethics_Approval_Date`
- Desc: Ethics decision date
- Format: Single date or semicolon-separated list of dates of format `Apr 27 2023 12:00AM`
- Status: **Unused, needs to be parsed to set `StudyCountry.ethicsCommitteeDecisionDate` and/or `EthicsApprovalNotification`**

`Ethics_Contact_Name`
- Desc: Duplicate of `Ethics_Contact_Email`
- Format: 
- Status: Unused

`Ethics_Contact_Address`
- Desc: Name of ethics committee
- Format: Short free text
- Status: Unused (not in our model)

`Ethics_Contact_Phone`
- Desc: 
- Format: 
- Status: Unused (not in our model)

`Ethics_Contact_Email`
- Desc: Email of ethics committee
- Format: Email or semicolon-separated list of emails
- Status: **Unused, could be used for `EthicsApprovalNotification`?**