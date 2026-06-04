In sources where data for one study can contain multiple IDs (CTIS ID, NCT ID, EUCTR ID), there is a need for handling duplicate studies, where in one or across multiple sources, the study appears in different records. This mainly concerns WHO data [(ICTRP)](https://github.com/ecrin-github/mdrmine-bio-sources/wiki/ICTRP), which aggregates records from various registries. Here are some cases to handle in WHO:
- 1: 1 who study with euctr id, 1 who study with nct id, 1 who study with both ids
    - should be treated as different if ids from study with both IDs would override one the existing 2 (meaning one of the existing 2 records already has a different id set for another id field)
    - otherwise match one of the 2 and remove the other one
- 2: 1 prev source study with euctr id, 1 prev source study with nct id, 1 who study with both ids
    - studies can be considered the same only if they are from different sources (then merging is automatic), 
                      otherwise they probably should have been handled in their original source (as there are no ways to merge both later)
    - in this case, if IDs match other studies from WHO, studies should be merged here (always?)
    - should be treated as different if ids from who study would override one the existing 2 (meaning one of the existing 2 records already has a different id set for another id field)
    - in this case, matching on other fields (title), removing any id common with the non-matched study, local studies merge?
- 3: mix of both - prev source study with nct id, who study with euctr id, who study with both ids
    - should probably always be treated as same studies, local merge with other who study

Code matches on previous sources studies IDs first, then matches with existing WHO studies (if that was the other way around we would need to check existing WHO studies at the end again).