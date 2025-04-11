BioLINCC (Biologic Specimen and Data Repository Information Coordinating Center) dataset

TODO: info about how to get the data (context behind dataset)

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
 - Desc: 
 - Format: 
 - Status: 

`Collection Type`
 - Desc: 
 - Format: 
 - Status: 

`Accession Number`
 - Desc: BioLINCC ID
 - Format: `HLB00010000a`, can be empty
 - Status: Fully parsed and used as `Study.primaryIdentifier`

`Background`
 - Desc: 
 - Format: 
 - Status: 

`BioLINCC URL`
 - Desc: 
 - Format: 
 - Status: 

`COVID study classification`
 - Desc: 
 - Format: 
 - Status: 

`Clinical trial urls`
 - Desc: 
 - Format: 
 - Status: 

`Cohort type`
 - Desc: 
 - Format: 
 - Status: 

`Conclusions`
 - Desc: 
 - Format: 
 - Status: 

`Conditions`
 - Desc: 
 - Format: 
 - Status: 

`Design`
 - Desc: 
 - Format: 
 - Status: 

`Extra Study Details`
 - Desc: 
 - Format: 
 - Status: 

`HIV study classification`
 - Desc: 
 - Format: 
 - Status: 

`Has Specimens`
 - Desc: 
 - Format: 
 - Status: 

`Has Study Datasets`
 - Desc: 
 - Format: 
 - Status: 

`Is public use dataset`
 - Desc: 
 - Format: 
 - Status: 

`Material Types`
 - Desc: 
 - Format: 
 - Status: 

`NHLBI Division`
 - Desc: 
 - Format: 
 - Status: 

`Objectives`
 - Desc: 
 - Format: 
 - Status: 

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