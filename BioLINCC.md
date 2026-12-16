BioLINCC (Biologic Specimen and Data Repository Information Coordinating Center) dataset

Direct link to export data from BioLINCC search results: https://biolincc.nhlbi.nih.gov/studies/?d=accession_number&d=acronym&d=available_resources&d=background&d=biolincc_url&d=covid_study&d=clinical_trial_urls&d=cohort_type&d=period&d=conclusions&d=conditions&d=data_restrictions_commuse&d=specimen_restrictions_commuse&d=data_restrictions_area_of_research&d=specimen_restrictions_genetic&d=specimen_genetic_allowed&d=specimen_restrictions_nongenetic&d=specific_consent_restrictions&d=design&d=extra_study_details_headers&d=hiv_study&d=has_specimens&d=has_data&d=restrictions_irb_approval&d=is_public_use_dataset&d=mat_types&d=nhlbi_division&d=network&d=objectives&d=study_contact_email&d=study_contact_name&d=participants&d=publication_urls&d=publications&d=related_studies&d=name&d=date_open_data&d=date_open_specimens&d=website&d=study_year_ranges_text&d=study_period&d=study_type&is_not_initial=Yes&page_size=15&s=rank&so=name&so=acronym&so=available_resources&so=period&so=accession_number&so=background&so=biolincc_url&so=covid_study&so=clinical_trial_urls&so=cohort_type&so=data_restrictions_commuse&so=specimen_restrictions_commuse&so=conclusions&so=conditions&so=data_restrictions_area_of_research&so=specimen_restrictions_genetic&so=specimen_genetic_allowed&_export=

Export process:
- Go on the study search page: https://biolincc.nhlbi.nih.gov/studies/
- Click on `Table Display Options` and select all columns
- Click on `Update columns`
- Click on `Export these results` 

Note: exported data is missing `Dataset(s) Last Updated` field

Some limited explanation/context on the data [here](https://biolincc.nhlbi.nih.gov/media/guidelines/handbook.pdf), but no real explanation of the various fields anywhere. Some fields explanations inferred from CTG data.

---------------------------------------------------

## List of data fields with description, info on data type/structure, and current parsing status

`Study Name`
 - Desc: Study title, assuming it's the public title comparing to CTG data
 - Format: Free text, contains the title acronym in parentheses, usually at the end
 - Status: Parsed (raw value) to set `Study.title`

`Acronym`
 - Desc: Study acronym
 - Format: Very short text, usually all caps, can have whitespaces
 - Status: Parsed (raw value) to set `Study.title` if `Study Name` is empty, and to set `Study.acronym`

`Available resources`
 - Desc: Same field as `Has Specimens` and `Has Study Datasets` but text instead of boolean
 - Format: `Study Datasets`, `Specimens and Study Datasets`, or `Specimens`
 - Status: Unused, see `Has Specimens` and `Has Study Datasets`

`Collection Type`
 - Desc: Indicates if a study is a BioLINCC study or external one
 - Format: `Open BioLINCC Study` or `Non-BioLINCC Resource`
 - Status: **Unused, not in our model?**

`Accession Number`
 - Desc: BioLINCC ID (for BioLINCC studies)
 - Format: `HLB00010000a`, empty for non-BioLINCC studies
 - Status: Parsed to create a `StudyIdentifier` item

`Background`
 - Desc: Study context
 - Format: Free text
 - Status: Parsed (raw value) to construct `Study.description` with `Objectives`

`BioLINCC URL`
 - Desc: Link to study page on BioLINCC website
 - Format: `https://biolincc.nhlbi.nih.gov/studies/acip/`, the last past is constructed from `Acronym`
 - Status: **Unused**

`COVID study classification`
 - Desc: Indicates if the study is COVID-related or not
 - Format: `non-COVID`, `COVID`, `COVID-related`, or empty
 - Status: **Unused, not in our model, covered by other fields? (title, description, health condition, etc.)**

`Clinical trial urls`
 - Desc: Links to ClinicalTrials.gov registry entries
 - Format: Comma-separated list of CTG URLs (most of the time only 1 URL), e.g. `https://clinicaltrials.gov/study/NCT01471522, https://clinicaltrials.gov/study/NCT01985360`, a few links incorrectly have the `/study` part of the URL twice. Some URLs have (useless?) query parameters, e.g. `https://clinicaltrials.gov/study/NCT00000544?term=Dietary+Approaches+to+Stop+Hypertension&rank=3`
 - Status: Fully parsed to set `Study.primaryIdentifier` (see [Duplicate studies handling](https://github.com/ecrin-github/mdrmine-bio-sources/wiki/Duplicate-studies-handling) and create a `StudyIdentifier` item (note: there are duplicate between studies)

`Cohort type`
 - Desc: Age inclusion criteria
 - Format: `Adult`, `Pediatric`, `Both`, or empty for non-BioLINCC studies
 - Status: Parsed to set `Study.minAge`, `Study.minAgeUnit`, `Study.maxAge`, `Study.maxAgeUnit`, and `Study.ageGroup`

`Commercial use data restrictions`
 - Desc: Indicates if there are restrictions for commercial use of the data or not
 - Format: `No`, `Yes`, or `Not Applicable`
 - Status: Parsed to set `IndividualParticipantData.restrictCommercial`

`Commercial use specimen restrictions`
 - Desc: Indicates if there are restrictions for commercial use of the specimen or not?
 - Format: `No`, `Yes`, or `Not Applicable`
 - Status: Parsed to set `Biosample.restrictCommercial`

`Conclusions`
 - Desc: Study conclusions (outcomes?)
 - Format: Free text or `n/a`
 - Status: Parsed to set `Study.primaryOutcome`

`Conditions`
 - Desc: Study health conditions
 - Format: Comma-separated list of condition names (**CV?**), can have commas in values, e.g. `Diabetes Mellitus, Diabetes Mellitus, Type 2`
 - Status: Partially parsed to create `StudyCondition` items, no link to any CV, no handling of commas in values

`Data restrictions based on area of research`
 - Desc: Indicates if there are restrictions for data access based on the area of research?
 - Format: `No`, `Yes`, or `Not Applicable`
 - Status: Parsed to set `IndividualParticipantData.restrictResearchType`

`Design`
 - Desc: Study features and general trial description, can contain IEC and primary/secondary outcomes
 - Format: Free text
 - Status: **TODO, unused**

`Extra Study Details`
 - Desc: Indicates existing additional fields on the web entry regarding study (e.g. "Available Data", or "Additional Study Information"), the field value does not seem to be in the data though
 - Format: Comma-separated list with values from a limited list of possible values
 - Status: Unused

`Genetic use area of research restrictions`
 - Desc: Indicates if there are restrictions regarding area of research for genetic use
 - Format: `Not Applicable`, `Yes`, or `No`
 - Status: Parsed and used for `Biosample.restrictResearchTypeGenetic`

`Genetic use of specimens allowed?`
 - Desc: ?
 - Format: `Not Applicable`, `Yes`, `Yes, For Some Specimens`, or `No`
 - Status: Parsed and used for `Biosample.geneticUseAllowed`

`HIV study classification`
 - Desc: Indicates if the study is about HIV, is related to HIV, or neither
 - Format: `non-HIV`, `HIV`, or `HIV-related`
 - Status: **TODO, could be used for StudyCondition?**

`Has Specimens`
 - Desc: Indicates if study has biospecimens data available (subject to request approval)
 - Format: `True` or `False`
 - Status: Parsed and used to create or not a `Biosample` item

`Has Study Datasets`
 - Desc: Indicates if study has clinical data available (subject to request approval)
 - Format: `True` or `False`
 - Status: Parsed and used to create or not an `IndividualParticipantData` item

`IRB approval required for data`
 - Desc: Indicates if an Institutional Review Board (IRB) from the applicant's institution must review and approve data access requests or not, in case the IRB only needs to state the project is exempt from review (see Table 3.1 in the [BioLINCC user guide](https://biolincc.nhlbi.nih.gov/media/BioLINCC_User_Guide_05Jan2026.pdf))
 - Format: `True` or `False`
 - Status: Parsed to construct `IndividualParticipantData.consentDetails`

`Ingestion Status`
 - Desc: ?
 - Format: `Released` (or no value)
 - Status: Unused

`Is public use dataset`
 - Desc: ? (not if dataset is public or not)
 - Format: `No` or `Yes`
 - Status: Unused

`Material Types`
 - Desc: Types of biospecimens collected?
 - Format: Comma-separated list of "controlled" values (e.g. `Plasma, Serum, Urine`)
 - Status: Parsed (raw value) to set `Biosample.materialTypes`

`NHLBI Division`
 - Desc: Relevant NHLBI Division for the area of research of the study
 - Format: `DCVS`, `DLD`, `DBDR`, `CTRIS`, or `All` 
 - Status: **TODO: unused, could be used for `Organisation`?**

`Network`
 - Desc: Clinical trial network/research program
 - Format: Value among "controlled" values (e.g. `Asthma Clinical Research Network (ACRN)`)
 - Status: Partially parsed to create `Organisation` items, `Organisation.ror` filled when matched with a ROR organisations, no specific relationship to Study defined

`Non-genetic use specimen restrictions based on area of use`
 - Desc: Likely indicates if there are restrictions for non-genetic specimen use based on research area
 - Format: `Not Applicable`, `No`, or `Yes`
 - Status: Parsed and used for `IndividualParticipantData.restrictResearchTypeNonGenetic`

`Objectives`
 - Desc: Study objectives
 - Format: Free text
 - Status: Parsed (raw value) to construct `Study.description` with `Objectives`

`Parent Study Contact Email`
 - Desc: Study contact email
 - Format: Email
 - Status: Parsed (non-valid emails are filtered out) to set contact person's `Person.email`

`Parent Study Contact Name`
 - Desc: Study contact person name?
 - Format: Free text, name sometimes with title and affiliation, e.g. `Dr. Eser Tolunay, NHLBI`
 - Status: Parsed to create a `Person` item and set its `fullName`

`Participants`
 - Desc: Info about participants: number of participants in total, in each group, inclusion/exclusion criteria, etc.
 - Format: Free text
 - Status: Partially used, raw value used to set `Study.iec`

`Publication urls`
 - Desc: PubMed study publications links (mostly), can also be PubMed Central links or even other publications websites
 - Format: Comma-separated list of URLs
 - Status: Partially parsed and used to create `Publication` items for PubMed links, **other links are unused**

`Publications`
 - Desc: Study publications info in various formats
 - Format: Free text, can be a link, citation(s), HTML links to publications or documents with lists of publications related to the study
 - Status: **Unused**

`Related studies`
 - Desc: List of related studies
 - Format: Comma-separated list of studies (free text) - note: studies can also contain commas
 - Status: **TODO: should be used for `Relationship` items**

`Specific Consent Restrictions`
 - Desc: Indicates specific restrictions for data use
 - Format: Free text (sometimes `None` or `None.`)
 - Status: Parsed to construct `IndividualParticipantData.consentDetails` and `Biosample.consentDetails`

`Study Open Date (Data)`
 - Desc: Date at which clinical data was made available for request?
 - Format: `MM/DD/YYYY 00:00:00`
 - Status: Parsed for `IndividualParticipantData.datePublished` and `IndividualParticipantData.publicationYear`

`Study Open Date (Specimens)`
 - Desc: Date at which biospecimen data was made available for request?
 - Format: `MM/DD/YYYY 00:00:00`
 - Status: Parsed for `Biosample.datePublished` and `Biosample.publicationYear`

`Study Website`
 - Desc: Link to study or clinical trial network website
 - Format: URL
 - Status: **Unused**

`Study Years`
 - Desc: Studies start and end years
 - Format: Mostly `YYYY-YYYY` (if only 1 study), but can also be a comma-separated list of those values with protocol number/study in parentheses (e.g. `2010-2011 (Protocol 2), 2010-2014 (Protocol 1), 2011-2014 (Protocol 3 and Protocol 4)`), last `YYYY` can also be replaced by `Ongoing`
 - Status: Parsed to set `Study.startDate` and `Study.endDate`, however these are just years so we have to add an arbitrary month and day to make these dates (01-01 for startDate and 12-31 for endDate)

`Study period`
 - Desc: Same as `Study Years` but sometimes with more granularity
 - Format: Free text, no standard format
 - Status: **TODO, could be used to set `Study.startDate` and `Study.endDate`**

`Study type`
 - Desc: Study type (not clinical study type)
 - Format: `Clinical Trial`, `Epidemiology Study`, `Clinical Trial/Epidemiology Study`, `Program Evaluation`
 - Status: Parsed to set `Study.type`