Duplicates studies are defined as different records from the same or different data sources that have one or more clinical trial IDs in common.

These studies are merged as part of the building process of MDRMine to produce one record (one study).

A [Gradle task](https://github.com/ecrin-github/mdrmine-bio-sources/blob/main/commons/src/main/groovy/BuildIdFileTask.groovy) is used to generate an ID file using the data from the various sources. This ID file indicates all the unique clinical trial IDs and a primary identifier for each study (one record = one study). Then, when data for the various sources are parsed, this ID file is used to consistently merge duplicate studies together, and always assign the same primaryIdentifier to each study.
When generating a new ID file following data update, the previous ID file is re-used as base for the generation of the new ID file, for primary identifiers to be stable across different ID files. However, when building this new ID file, if we find new data that merges IDs that were previously separated into 2 different records, into a single record, then one of these entries will be missing in the new ID file compared to the previous one, and the IDs from that missing entry will be added to the remaining entry (meaning this remaining entry is merged from the 2 previous entries).

IDs are considered unique if they are recognised as corresponding to a known trial registry ID (main code is [here](https://github.com/ecrin-github/mdrmine-bio-sources/blob/main/commons/src/main/java/org/intermine/bio/dataconversion/ConverterUtils.java#L853)). Here is the current list of known registries:
- Australian New Zealand Clinical Trials Registry (ANZCTR)
- Chinese Clinical Trial Registry (ChiCTR)
- Chinese Medicine Clinical Trials Registry (ChiMCTR)
- Clinical Research Information Service (CRIS, South Korean registry)
- ClinicalTrials.gov (CTG)
- Clinical Trial Information System (CTIS)
- Clinical Trials Registry - India (CTRI)
- Deutschen Register Klinischer Studien (DRKS)
- EU Clinical Trials Register (EUCTR)
- Iranian Registry of Clinical Trials (IRCT)
- International Traditional Medicine Clinical Trial Registry (ITMCTR)
- ISRCTN (UK registry)
- Japan Primary Registry Network (JPRN, aggregate of Japanese registries)
- Lebanon Clinical Trial Registry (LCTR)
- National Heart Lung and Blood Institute (NHLBI)
- Nationaal Trial Register (NTR, old Dutch registry)
- Overzicht van Medisch-wetenschappelijk Onderzoek in Nederland (OMON, new Dutch registry)
- Pan African Clinical Trials Registry (PACTR)
- Registro Brasileiro de Ensaios Clínicos (REBEC)
- Registro Peruano de Ensayos Clínicos (REPEC)
- Registro Público Cubano de Ensayos Clínicos (RPCEC)
- Sri Lanka Clinical Trials Registry (SLCTR)
- Swiss National Clinical Trials Portal (SNCTP)
- Thai Clinical Trials Register (TCTR)
- World Health Organization (not a registry, but mints Universal Trial Number IDs)

Currently, studies are probably a bit "overmerged", as some studies from various data sources can have a field with many other trial IDs (potentially even of the same trial ID types), which we consider as synonym IDs (meaning, if we find these IDs in other studies records, we merge the records), but can sometimes be references to other different trials that are related in some way, but which are not the same trials in other registries.