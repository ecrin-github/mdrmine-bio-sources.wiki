### Mdrmine-bio-sources wiki

Check out the data description for the various sources: [CTIS](./CTIS), [EU_CTR](./EU_CTR), [ICTRP](./ICTRP), [CTG](./CTG), [BioLINCC](./BioLINCC), [PubMed](./PubMed)

Check out also: [merging priorities explanation](./Merging-priorities), [Notes on handling duplicate studies](./Notes-on-handling-duplicate-studies)

#### Lists of clinical trial registries
- [WHO Primary registries](https://www.who.int/tools/clinical-trials-registry-platform/network/primary-registries)
- [WHO "Other registries"](https://www.who.int/tools/clinical-trials-registry-platform/network/other-registries) (not included in WHO data)
- [Wikipedia's national and regional registries list](https://en.wikipedia.org/wiki/List_of_clinical_trial_registries)
- [Regularly updated Clinical Trials Registers, Databases and Portals list](https://sites.google.com/a/york.ac.uk/yhectrialsregisters/home/clinicaltrials?authuser=0) by Julie Glanville and Carol Lefebvre

#### List of other sources/registries not included in MDRMine so far
- [ISRCTN](https://www.isrctn.com/search?q=) (UK)
  - 27k studies
  - Registry already included already in WHO, but has a lot more data: 76 fields
  - See [ISRCTN](./ISRCTN)
- [Yoda](https://yoda.yale.edu/trials-search/) (Yale University)
  - ~500 studies
  - No export
  - Most if not all trials have NCT IDs
- [RCT/Russia state of registry medecines](https://grls.rosminzdrav.ru/CIPermitionReg.aspx) (Russia)
  - 11k studies (Ministry of Health) + 3.5k studies (Federal Service for Surveillance in Healthcare)
  - Russian language
  - No export 
  - 16 displayed fields
- [Registro Nacional de Investigaciones en Salud (RENIS)](https://sisa.msal.gov.ar/sisa/#sisa) (Argentina)
  - 4/5k studies
  - Spanish language
  - Export function but only exports 7 fields from 4k studies
  - [Bi-annual data export from the Ministry of Health website](https://datos.salud.gob.ar/dataset/registro-nacional-de-investigaciones-en-salud-renis) which has more studies (5.2k) and more fields (23)
- [Essais cliniques - Sante.fr](https://www.sante.fr/essais-cliniques/resultats) (France)
  - 18k studies
  - Online platform to search trials whose recruitment is open or to come (in France)
  - No export, very few data (results and single study page)
  - Data should already be included in parsed sources
- [Jordan Food & Drug Administration - National Clinical Trial Registry](https://services.jfda.jo/JFDA/ClinicalTrialRegistry/OlineSearchTrail.aspx) (Jordan)
  - \>700 studies
  - Mostly English language, some Arabic
  - No export, very few fields displayed in search results but a lot of fields when viewing an individual study
  - There is a [2021 export of the registry's data on Jordan's Open Governement Data website](https://opendata.gov.jo/en/dataset/national-registry-of-clinical-pharmacological-studies-840-2021), with 222 studies and 33 fields
- [Indonesia Clinical Research Registry (INA-CRR)](https://ina-crr.kemkes.go.id/en/studi) (Indonesia)
  - 1.3k studies
  - Mostly English language, some Indonesian as well
  - Export all results function to .xslx
  - 42 fields
  - [Previous website](https://ina-registry.org/index.php?act=registry_trials) (before December 2023) seems to have a bit more studies (1.8k), but no export function
- [National Medical Research Register (NMRR)](https://nmrr.gov.my/) (Malaysia)
  - 37k studies
  - Mostly English language, some studies are in Malay
  - No export, very few fields displayed in search results, a dozen or so fields when viewing an individual study
- [Clinical Trial Registry of Pakistan (CTRP)](https://ctr.dra.gov.pk/) (Pakistan)
  - 64 studies
  - English language
  - Export function but only to PDF
  - 7 fields displayed in search results, 20-30 when viewing a single study
- [Philippine Health Research Registry (PHRR)](https://registry.healthresearch.ph/index.php/registry?view=main&layout=result)
  - \>900 studies
  - English language
  - Export function (.xls) but seems to only be able to export a single study
  - 25 fields
  - Note: [HERDIN](https://www.herdin.ph/index.php?option=com_herdin&view=publiclistowp&layout=list&type=clinical&searchstr=&status=) lists slightly more trials (1k) and a lot of fields on individual study view but data can only be exported in PDF
- [HSA Clinical Trials Register - Singapore](https://eservice.hsa.gov.sg/prism/ct_r/enquiry.do?action=advancedSearch) (Singapore)
  - 500 studies
  - English language
  - No export function
  - Only 5 fields displayed in search results, about a dozen when viewing an individual study
- [South African National Clinical Trials Register (SANCTR)](https://sanctr.samrc.ac.za/Search_v2.aspx) (South Africa)
  - 4.7k studies
  - English language
  - Export function, works when selecting studies, "Download all" does not seem to work however
  - 106 fields
- [Registro Español de Estudios Clínicos (REEC)](https://reec.aemps.es/reec/public/advancedsearch.html) (Spain)
  - 11k studies
  - English language
  - Export function (.xls)
  - Many fields (something like 80) across 9 tables (Excel tabs) linked by an ID
  - The ID mentioned above looks like a EU_CTR/CTIS ID, data should already be included in these sources
- [Tanzania Clinical Trial Register (TzCTR)](https://imis2.tmda.go.tz/#/public/clinical-trials) (Tanzania)
  - 120 studies
  - English language
  - No export function
  - 12 fields displayed in search results, many more when viewing an individual study
- [Clinical Study Data Request (CSDR)](https://clinicalstudydatarequest.com/SearchAllPostings.aspx)
  - 3k studies
  - Studies are already listed in other registries, but available for data sharing, and include "Datasets and Documents Available for this Study" fields
  - English language
  - Export function (.xls)
  - 20 fields
- OMON?