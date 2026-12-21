# Sources

Dataset from the Western Pennsylvania Regional Data Center (WPRDC), data.wprdc.org, pulled December 21, 2026.

1. **Condemned and Dead-End Properties** - City of Pittsburgh. URL: https://data.wprdc.org/dataset/condemned-properties ; datastore dump used: https://data.wprdc.org/datastore/dump/0a963f26-eb4b-4325-bbbc-3ddf6a871410 . 3,594 records, 2,917 distinct parcels, all records inspection_status Active (current list snapshot), create_date 2020-05-19 to 2026-10-26. Fields used: parcel_id, owner, create_date, latest_inspection_result, inspection_status, neighborhood. License: Creative Commons Attribution.

Base used for the citywide share only:

2. **Allegheny County Property Assessments** - Allegheny County. URL: https://data.wprdc.org/dataset/property-assessments . Used via the CKAN datastore API resource 65855e14-549e-4992-b5be-d629afc676fa (the resource labeled "API version"; the 435 MB full-file download resource returned a 404 page on 2026-12-21 and is not used). City subset defined as MUNIDESC LIKE '%PITTSBURGH' (Pittsburgh ward municipality codes): 142,396 parcels of 584,996 county-wide, file ASOFDATE 2026-11-30. License: Creative Commons CCZero. Role in this brief: denominator base only.

The condemned list read together with the city's tax delinquency and enforcement lists, on the same parcel base, is the companion meta-analysis: The Blight Stack, https://github.com/adowlen/pittsburgh-blight-stack-data-brief (full source list, including scouted-and-not-joined datasets, is in that repository's sources.md).
