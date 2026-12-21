# Verification - Pittsburgh Condemned and Dead-End Properties

## Independent recount (the decisive check)
Script: code/audit.py, a separate stdlib-only (csv/json/re) implementation written independently of the pandas build in code/pull_and_build.py. Full output: data/audit_output.txt in the companion meta-analysis repository (https://github.com/adowlen/pittsburgh-blight-stack-data-brief). Checks covering this brief PASS:
- Condemned rows 3,594; distinct parcels 2,917.
- Assessment city subset 142,396 rows; condemned parcel IDs match the assessment base at 100%.

## Definitions audited
- Condemned inspection results are computed at parcel level using each parcel's latest record (2,917 parcels; 2,662 with a result; Fail 1,614 = 60.6% of those; Pass 1,048 = 39.4%; 255 parcels have no result on their latest record). Row-level counts (3,594 records) differ and are not used for the rate; the brief says which basis each figure uses.
- All 3,594 records carry inspection_status Active and property type "Condemned/Dead End Property"; the file cannot separate condemned from dead-end parcels, and the brief says so rather than treating the whole list as condemned buildings.

## Known weaknesses (printed in the brief or held here)
- The list is an undated current snapshot as pulled 2026-12-21; it publishes no removal dates, so time-on-list and the timing-artifact alternative reading of the Pass share cannot be tested from the file.
- Record create dates cluster in 2020 (1,096 of 3,594); the brief notes the cluster and asserts no mechanism for it.

## Sync gate
Every number in brief-draft.md was cross-checked against stats.json after the final build: record and parcel counts (3,594; 2,917; 2.0% of the city base), parcel-level latest-result counts and shares (Fail 1,614 / 60.6%; Pass 1,048 / 39.4%; 255 without a result), records created by year, and the neighborhood figures (parcel counts for Lincoln-Lemington-Belmar 173, Perry South 170, Homewood North 169, Hazelwood 165; record counts for Middle Hill 181, Knoxville 179, Beltzhoover 148, labeled as record counts in the brief).
