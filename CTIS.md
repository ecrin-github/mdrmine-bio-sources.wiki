## How to get the data 
1. Go to https://euclinicaltrials.eu/search-for-clinical-trials/?lang=en

1. Search with no conditions, plus check all the needed fields to display (all?)

1. Download them as csv. 

Note: there is an arbitrary 10000 records limit on the CTIS search (applies to the API too), so all CTIS trials cannot be extracted just with this method. The search results can also only be exported to CSV, lacking a lot of fields compared to when viewing an individual trial page on CTIS (which internally is of JSON format instead of CSV). It is possible to circumvent both of these restrictions (see [ctis-scraper](https://github.com/ecrin-github/ctis-scraper)), but for now the parsing of the crMDR only done on the (full) CSV data.

## Header for the csv file
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/SCONTR~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/SCONTR~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
</head>

<body link="#467886" vlink="#96607D">

Trial number | Protocol code | Title of the trial | Overall trial status | Location(s) and recruitment status | Age group | Age range secondary identifier | Gender | Number of participants enrolled | Trial region | Medical conditions | Therapeutic area | Trial phase | Product | Primary endpoint | Secondary endpoints | Decision date | Start date | End date | Global end of the trial | Trial results | Sponsor/Co-Sponsors | Sponsor type | Last updated
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --

</body>

</html>

---------------------------------------------------

## List of data fields with description, info on data type/structure, and current parsing status

Most fields explained here:

- https://www.ema.europa.eu/en/documents/other/clinical-trial-information-system-ctis-public-portal-summary_en.pdf
- https://www.ema.europa.eu/en/documents/other/clinical-trial-information-system-ctis-public-portal-full-trial-information_en.pdf
- https://www.ema.europa.eu/en/documents/other/clinical-trial-information-system-ctis-public-portal-trial-documents_en.pdf
- https://www.ema.europa.eu/en/documents/other/clinical-trial-information-system-ctis-public-portal-trial-results_en.pdf
- https://www.ema.europa.eu/en/documents/other/clinical-trial-information-system-ctis-public-portal-locations-contact-points_en.pdf

Note on CTIS ID (EU CT number) last 2 digits here (search 'digit'): https://www.aemps.gob.es/legislacion/espana/investigacionClinica/docs/CTIS-Guidance.pdf

`Trial number`
- Desc: CTIS trial ID, created when submitting to CTIS (even if EudraCT number exists)
- Format: `2023-504518-31-00`, first 4 digits is year of submission, the next 6 digits are sequential? (= incremented id common for all trials), last 2 digits indicate a re-submission (`00` for no re-submission, `01` for 1 re-submission, etc.)
- Status: Almost fully parsed, ID is used to set `Study.primaryIdentifier` (see [Duplicate studies handling](https://github.com/ecrin-github/mdrmine-bio-sources/wiki/Duplicate-studies-handling) and to create a `StudyIdentifier` item, without the re-submission suffix (**the re-submission info is not stored**), in case of 2 trials with the same ID but different re-submission number, highest number is used, otherwise trial is skipped

`Protocol code`
- Desc: Sponsor protocol code
- Format: some ID or acronym (e.g. `BRONCHIPHARMA I`)
- Status: Fully parsed (raw value) to create a `Protocol` item

`Title of the trial`
- Desc: Study scientific title
- Format: Free text
- Status: Fully parsed (raw value) to set `Study.title` and `Study.scientificTitle`

`Overall trial status`
- Desc: Global trial status
- Format: Free text from a limited list of possible values
- Status: Partially parsed (no normalisation of values) to set `Study.status`

`Location(s) and recruitment status`
- Desc: Study countries and their status
- Format: Comma-separated tuples of format `country:status`
- Status: Almost fully parsed to create `StudyCountry` items with link to CV countries, not everything matches to a CV country

`Age group`
- Desc: "General" age ranges inclusion criteria
- Format: Comma-separated range text from a limited list of ranges: `In utero`, `0-17 years`, `18-64 years`, `65+ years`
- Status: Fully parsed to set `Study`'s `minAge`, `minAgeUnit`, `maxAge`, `maxAgeUnit` and `ageGroup`

`Age range secondary identifier`
- Desc: More precise age ranges inclusion criteria
- Format: Comma-separated range text from a limited list of possible ranges (e.g. `2-5 years, 6-11 years`)
- Status: Unused, `Age group` is used to populate the study age fields, and age range is used as a fallback, but `Age group` seems to never be empty so this fallback does not happen in practice. `Age group` is chosen over this field as it seems more coherent with the study's actual age IC. This field is sometimes contradictory with `Age group`, or only specifies more precise age ranges for only one of the study's age groups.

`Gender`
- Desc: Gender inclusion criteria
- Format: Either `Female`, `Male`, or `Female, Male`
- Status: Fully parsed to set `Study.genderElig`

`Number of participants enrolled`
- Desc: Global trial planned enrolment (in the EEA only?)
- Format: Number
- Status: Fully parsed to set `Study.plannedEnrolment`

`Trial region`
- Desc: Indicates if trial takes place only in EEA countries or also in non-EEA countries
- Format: `EEA only` or `In both EEA and non-EEA`
- Status: Unused

`Medical conditions`
- Desc: Study conditions
- Format: Free text, mostly just a name of a medical condition e.g. `Breast Cancer`, `Hepatitis B, Chronic`, multiple conditions might be comma-separated, e.g. `Alzheimer's Disease, Amyotrophic Lateral Sclerosis, Parkinson's Disease`
- Status: Partially parsed to create `StudyCondition` items, no matching with MedDRA or other medical terms CV, no separation of multiple conditions (single conditions can also contain commas)

`Therapeutic area`
- Desc: Study therapeutic areas
- Format: List of MeSH Tree codes and labels of this format `"[""Diseases [C] - Hormonal diseases [C19]"",""Diseases [C] - Nutritional and Metabolic Diseases [C18]""]"`, never goes further than first level under MeSH category, MeSH category is C, E, F, G, or N
- Status: **Unused, could possibly be used for `StudyCondition` but `Medical conditions` field already has the exact conditions, otherwise could maybe be used for a new class in the model?**

`Trial phase`
- Desc: Study phase(s)
- Format: Semi-structured text (e.g. `Human Pharmacology (Phase I)- Bioequivalence Study`, `Phase I and Phase II (Integrated)- First administration to humans`)
- Status: Almost fully or fully parsed to create `StudyFeature` items (phase type)

`Product`
- Desc: Product or list of products
- Format: Free text
- Status: Partially parsed (raw value) to set `Study.interventionsDescription`, and create an `Intervention` item of `Drug` `type`, no proper extraction of data from the free text, no link to CV

`Primary endpoint`
- Desc: Study primary outcome
- Format: Free text
- Status: Parsed (raw value) to set `Study.primaryOutcome` and construct `Study.description`

`Secondary endpoints`
- Desc: Study secondary outcomes
- Format: Free text
- Status: Parsed (raw value) to set `Study.secondaryOutcomes`

`Decision date`
- Desc: Ethics decision date
- Format: `13/07/2023`
- Status: Almost fully or fully parsed to create a `EthicsApprovalNotification` item and set its `datePublished`

`Start date`
- Desc: Trial start date
- Format: `13/07/2023`
- Status: Fully parsed to set `Study.startDate`

`End date`
- Desc: Last end date of all countries involved in the trial?
- Format: `13/07/2023`
- Status: Almost fully or fully parsed with `Global end of the trial` to set `Study.endDate`

`Global end of the trial`
- Desc: "Official" global trial end date?
- Format: `13/07/2023`
- Status: Almost fully or fully parsed with `End date` to set `Study.endDate`

`Trial results`
- Desc: Same field as `results_yes_no` in WHO data, unclear what this indicates
- Format: `Yes` or `No` (majority of no)
- Status: Fully parsed to set `Study.hasResults`

`Sponsor/Co-Sponsors`
- Desc: Trial sponsors
- Format: Comma(+space)-separated list of sponsor names
- Status: Partially parsed with `Sponsor type` to create `Organisation` items, `Organisation.ror` filled when matched with a ROR organisation

`Sponsor type`
- Desc: Type of sponsor organisation
- Format: Comma(+space)-separated list of sponsor types from a limited list of possible values (e.g. `Pharmaceutical company`, `Hospital/Clinic/Other health care facility`, etc.)
- Status: Partially parsed with `Sponsor/Co-Sponsors` to create `Organisation` items, no normalisation

`Last updated`
- Desc: Date of trial data last update
- Format: `13/07/2023`
- Status: Fully parsed to set `Study.lastUpdate`