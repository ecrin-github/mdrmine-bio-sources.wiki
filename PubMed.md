### Study publications data from NIH's PubMed

`Publication` items are created in various sources and their `pubMedId` field is populated. Once all the sources have been parsed, the `update-publications` source (directly integrated in InterMine)is ran to fetch data from PubMed for these publications, fetched data is described below

[Unused] Code to download PubMed IDs and transforming them into [InterMine XML items](http://intermine.org/im-docs/docs/database/data-sources/apis/index) is [in this repo](https://github.com/ecrin-github/python-MDR-downloader/tree/main), data is then loaded in InterMine automatically (as in, no custom code)

---

### List core InterMine model fields populated by PubMed data with description and info on data type/structure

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
- Desc: /
- Format: Always empty

`Author.initials`
- Desc: /
- Format: Always empty

`Author.lastName`
- Desc: /
- Format: Always empty

`Author.name`
- Desc: Author name
- Format: Usually `{last name} {first name} {middle name initial, optional}`, can also be a group of people (e.g. `A5288 team`)

`MeshTerm.name`
- Desc: MeSH CV term, "MeSH (Medical Subject Headings) is the NLM controlled vocabulary thesaurus used for indexing articles for PubMed."
- Format: Free text terms (can contain commas), comma-separated for sub-categories (e.g. `Anemia, Hemolytic, Autoimmune`)