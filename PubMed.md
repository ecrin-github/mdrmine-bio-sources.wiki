### Study publications data from NIH's Pubmed

Code to download PubMed IDs and transforming them into [InterMine XML items](http://intermine.org/im-docs/docs/database/data-sources/apis/index) is [in this repo](https://github.com/ecrin-github/python-MDR-downloader/tree/main), data is then loaded in InterMine automatically (as in, no custom code)

---

### List of data fields with description and info on data type/structure

These classes and fields are all from the core InterMine model.

`Publication.abstractText`
- Desc: Publication abstract
- Format: Free text

`Publication.doi`
- Desc: DOI
- Format: DOI

`Publication.firstAuthor`
- Desc: Publication main author
- Format: `{last name} {first name} {middle name initial, optional}`

`Publication.issue`
- Desc: Publication issue number
- Format: Usually a number, or other formats: `17-18`, `6S`, `4 Suppl 3`, `48 Pt B`

`Publication.journal`
- Desc: Publication journal name
- Format: Free text (shortened) name of journal

`Publication.month`
- Desc: Study publication month
- Format: First 3 letters of month

`Publication.pages`
- Desc: Study publication page number
- Format: Most of the time a number or range, can sometimes contain letters (e.g. `e031532`)

`Publication.pubMedId`
- Desc: Publication PubMed ID
- Format: 8-digit number (e.g. `16310551`)

`Publication.title`
- Desc: Study publication title
- Format: Free text

`Publication.volume`
- Desc: Publication volume number
- Format: See `Publication.issue`

`Publication.year`
- Desc: Study publication year
- Format: Number

`Author.firstName`
- Desc: 
- Format: 

`Author.initials`
- Desc: 
- Format: 

`Author.lastName`
- Desc: 
- Format: 

`Author.name`
- Desc: 
- Format: 

`MeshTerm.name`
- Desc: 
- Format: 