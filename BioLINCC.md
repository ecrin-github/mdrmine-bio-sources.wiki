BioLINCC (Biologic Specimen and Data Repository Information Coordinating Center) dataset

TODO: context behind dataset

Direct link to export data from BioLINCC search results: https://biolincc.nhlbi.nih.gov/studies/?d=accession_number&d=acronym&d=available_resources&d=background&d=biolincc_url&d=covid_study&d=clinical_trial_urls&d=cohort_type&d=period&d=conclusions&d=conditions&d=data_restrictions_commuse&d=specimen_restrictions_commuse&d=data_restrictions_area_of_research&d=specimen_restrictions_genetic&d=specimen_genetic_allowed&d=specimen_restrictions_nongenetic&d=specific_consent_restrictions&d=design&d=extra_study_details_headers&d=hiv_study&d=has_specimens&d=has_data&d=restrictions_irb_approval&d=ingestion_status&d=is_public_use_dataset&d=mat_types&d=nhlbi_division&d=network&d=objectives&d=study_contact_email&d=study_contact_name&d=participants&d=publication_urls&d=publications&d=related_studies&d=name&d=date_open_data&d=date_open_specimens&d=website&d=study_year_ranges_text&d=study_period&d=study_type&is_not_initial=Yes&page_size=500&s=rank&so=name&so=acronym&so=available_resources&so=period&_export

Export process:
- Go on the study search page: https://biolincc.nhlbi.nih.gov/studies/
- Click on `Table Display Options` and select all columns
- Click on `Update columns`
- Click on `Export these results` 

---------------------------------------------------

## List of data fields with description, info on data type/structure, and current parsing status

Some limited explanation/context on the data [here](https://biolincc.nhlbi.nih.gov/media/guidelines/handbook.pdf), but no real explanation of the various fields anywhere. Some fields inferred from CTG data

`Study Name`
 - Desc: Study title, assuming it's the public title comparing to CTG data
 - Format: Free text, contains the title acronym in parentheses, usually at the end
 - Status: Fully parsed and used (raw value) for `Study.displayTitle` and to create a `Title` item

`Acronym`
 - Desc: Study acronym
 - Format: Very short text, usually all caps, can have whitespaces
 - Status: Fully parsed and used (raw value) for `Study.displayTitle` if `Study Name` is empty, and to create a `Title` item

`Available resources`
 - Desc: **TODO check with other fields?**
 - Format: `Study Datasets`, `Specimens and Study Datasets`, or `Specimens`
 - Status: **TODO**

`Collection Type`
 - Desc: Indicates if a study is a BioLINCC study or external one
 - Format: `Open BioLINCC Study` or `Non-BioLINCC Resource`
 - Status: **Unused, not in our model?**

`Accession Number`
 - Desc: BioLINCC ID (for BioLINCC studies)
 - Format: `HLB00010000a`, empty for non-BioLINCC studies
 - Status: Fully parsed and used as `Study.primaryIdentifier`

`Background`
 - Desc: Study context
 - Format: Free text
 - Status: Fully parsed and used (raw value) to construct `Study.briefDescription` with `Objectives`

`BioLINCC URL`
 - Desc: Link to study page on BioLINCC website
 - Format: `https://biolincc.nhlbi.nih.gov/studies/acip/`, the last past is constructed from `Acronym`
 - Status: Fully parsed and used to create a registry entry DO instance

`COVID study classification`
 - Desc: Indicates if the study is COVID-related or not
 - Format: `non-COVID`, `COVID`, `COVID-related`, or empty
 - Status: **Unused, not in our model, covered by other fields? (title, description, health condition, etc.)**

`Clinical trial urls`
 - Desc: Links to ClinicalTrials.gov registry entries
 - Format: Comma-separated list of CTG URLs (most of the time only 1 URL), e.g. `https://clinicaltrials.gov/study/NCT01471522, https://clinicaltrials.gov/study/NCT01985360`, a few links incorrectly have the `/study` part of the URL twice. Some URLs have (useless?) query parameters, e.g. `https://clinicaltrials.gov/study/NCT00000544?term=Dietary+Approaches+to+Stop+Hypertension&rank=3`
 - Status: Parsed and used to create registry DO instances, could possibly be used to merge trials with CTG, but multiple BioLINCC studies point to the same NCT IDs

`Cohort type`
 - Desc: Age inclusion criteria
 - Format: `Adult`, `Pediatric`, `Both`, or empty for non-BioLINCC studies
 - Status: Fully parsed and used for `Study.minAge`, `Study.minAgeUnit`, `Study.maxAge`, `Study.maxAgeUnit`

`Commercial use data restrictions`
 - Desc: Indicates if there are restrictions for commercial use of the data or not
 - Format: `No`, `Yes`, or `Not Applicable`
 - Status: **TODO, `ObjDataset.consentNonCommercial`**

`Commercial use specimen restrictions`
 - Desc: Indicates if there are restrictions for commercial use of the specimen or not?
 - Format: `No`, `Yes`, or `Not Applicable`
 - Status: **TODO, ?**

`Conclusions`
 - Desc: Study conclusions (outcomes?)
 - Format: Free text or `n/a`
 - Status: Parsed and used for `Study.primaryOutcome`

`Conditions`
 - Desc: Study health conditions
 - Format: Comma-separated list of condition names (**CV?**), can have commas in values, e.g. `Diabetes Mellitus, Diabetes Mellitus, Type 2`
 - Status: Partially parsed and used to create `StudyCondition` items, no link to any CV, no handling of commas in values

`Data restrictions based on area of research`
 - Desc: Indicates if there are restrictions for data access based on the area of research?
 - Format: `No`, `Yes`, or `Not Applicable`
 - Status: **TODO, `ObjDataset.consentResearchType?`**

`Design`
 - Desc: Study features and general trial description, can contain IEC and primary/secondary outcomes
 - Format: Free text
 - Status: TODO, usage?

`Extra Study Details`
 - Desc: Indicates existing additional fields on the web entry regarding study (e.g. "Available Data", or "Additional Study Information"), the field value does not seem to be in the data though
 - Format: Comma-separated list with values from a limited list of possible values
 - Status: Unused

`Genetic use area of research restrictions`
 - Desc: Indicates if there are restrictions regarding area of research for genetic use
 - Format: `Not Applicable`, `Yes`, or `No`
 - Status: **TODO, should be used for ObjDataset.consentGeneticOnly?**

`Genetic use of specimens allowed?`
 - Desc: ?
 - Format: `Not Applicable`, `Yes`, `Yes, For Some Specimens`, or `No`
 - Status: **TODO, could be used for **ObjDataset.consentDetails?**

`HIV study classification`
 - Desc: Indicates if the study is about HIV, is related to HIV, or neither
 - Format: `non-HIV`, `HIV`, or `HIV-related`
 - Status: **TODO, could be used for StudyCondition?**

`Has Specimens`
 - Desc: Indicates if study has biospecimens data available (subject to request approval)
 - Format: `True` or `False`
 - Status: 

`Has Study Datasets`
 - Desc: Indicates if study has clinical data available (subject to request approval)
 - Format: `True` or `False`
 - Status: 

`IRB approval required for data`
 - Desc: Likely indicates if an Institutional Review Board (IRB) must approve data access requests
 - Format: `True` or `False`
 - Status: 

`Ingestion Status`
 - Desc: ?
 - Format: `Released` (or no value)
 - Status: Unused

`Is public use dataset`
 - Desc: 
 - Format: `No` or `Yes`
 - Status: 

`Material Types`
 - Desc: 
 - Format: Comma-separated list of "controlled" values
 - Status: 

`NHLBI Division`
 - Desc: 
 - Format: `DCVS`, `DLD`, `DBDR`, `CTRIS`, or `All` 
 - Status: 

`Network`
 - Desc: 
 - Format: 
 - Status: 

`Non-genetic use specimen restrictions based on area of use`
 - Desc: 
 - Format: 
 - Status: 

`Objectives`
 - Desc: Study objectives
 - Format: Free text
 - Status: Fully parsed and used (raw value) to construct `Study.briefDescription` with `Objectives`

`Parent Study Contact Email`
 - Desc: 
 - Format: 
 - Status: 

`Parent Study Contact Name`
 - Desc: 
 - Format: 
 - Status: 

`Participants`
 - Desc: 
 - Format: 
 - Status: 

`Publication urls`
 - Desc: 
 - Format: 
 - Status: 

`Publications`
 - Desc: 
 - Format: 
 - Status: 

`Related studies`
 - Desc: 
 - Format: 
 - Status: 

`Specific Consent Restrictions`
 - Desc: 
 - Format: 
 - Status: 

`Study Open Date (Data)`
 - Desc: 
 - Format: 
 - Status: 

`Study Open Date (Specimens)`
 - Desc: 
 - Format: 
 - Status: 

`Study Website`
 - Desc: 
 - Format: 
 - Status: 

`Study Years`
 - Desc: 
 - Format: 
 - Status: 

`Study period`
 - Desc: 
 - Format: 
 - Status: 

`Study type`
 - Desc: 
 - Format: 
 - Status: 