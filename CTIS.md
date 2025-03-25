### how to get the data 
1. go to https://euclinicaltrials.eu/search-for-clinical-trials/?lang=en

1. search with no conditions, plus check all the needed fields to display (all?)

1.  Download them as csv. 


on 02/12/2024 there are 7816 records.

### header for the csv file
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

### TODO: check if all fields are needed (and eventually order them?)

---------------------------------------------------

## List of data fields with description, info on data type/structure, and current parsing status

`Trial number`
- Desc: CTIS trial ID
- Format: `2023-504518-31-00`
- Status: Fully parsed and used

`Protocol code`
- Desc: Sponsor protocol code
- Format: some ID or acronym (e.g. `BRONCHIPHARMA I`)
- Status: Fully parsed (raw value) and used for protocol DO `ObjectIdentifier`

`Title of the trial`
- Desc: Study title (scientific title?)
- Format: Free text
- Status: Fully parsed and used as display and scientific title

`Overall trial status`
- Desc: Global trial status
- Format: Free text from a limited list of possible values
- Status: Partially parsed (no normalisation of values) and used

`Location(s) and recruitment status`
- Desc: Study countries and their status
- Format: Comma-separated tuples of format `country:status`
- Status: Partially parsed and used (no link to CV countries)

`Age group`
- Desc: 
- Format: 
- Status: 

`Age range secondary identifier`
- Desc: 
- Format: 
- Status: 

`Gender`
- Desc: 
- Format: 
- Status: 

`Number of participants enrolled`
- Desc: 
- Format: 
- Status: 

`Trial region`
- Desc: 
- Format: 
- Status: 

`Medical conditions`
- Desc: 
- Format: 
- Status: 

`Therapeutic area`
- Desc: 
- Format: 
- Status: 

`Trial phase`
- Desc: 
- Format: 
- Status: 

`Product`
- Desc: 
- Format: 
- Status: 

`Primary endpoint`
- Desc: 
- Format: 
- Status: 

`Secondary endpoints`
- Desc: 
- Format: 
- Status: 

`Decision date`
- Desc: 
- Format: 
- Status: 

`Start date`
- Desc: 
- Format: 
- Status: 

`End date`
- Desc: 
- Format: 
- Status: 

`Global end of the trial`
- Desc: 
- Format: 
- Status: 

`Trial results`
- Desc: 
- Format: 
- Status: 

`Sponsor/Co-Sponsors`
- Desc: 
- Format: 
- Status: 

`Sponsor type`
- Desc: 
- Format: 
- Status: 

`Last updated`
- Desc: 
- Format: 
- Status: 