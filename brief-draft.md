# Pittsburgh condemned properties: 2,917 parcels on the list, and two in five with a recorded result passed their latest inspection

**One-line summary:** The City of Pittsburgh's condemned and dead-end list holds 3,594 records covering 2,917 parcels, 2.0% of the city's parcels; where a latest inspection result is recorded (2,662 parcels), 60.6% are Fail and 39.4% are Pass, meaning more than a third of the listed parcels with a result passed and remained on the list.

## The list

The list is a current snapshot, pulled from the Western Pennsylvania Regional Data Center (WPRDC) on December 21, 2026. Every one of its 3,594 records carries inspection status Active; the records' create dates run from May 19, 2020 to October 26, 2026. Counted by parcel rather than by record, 2,917 distinct parcels are on the list. Against the county assessment base used across this project's Pittsburgh work (142,396 City of Pittsburgh parcels, Allegheny County Property Assessments as of November 30, 2026), that is 2.0% of the city's parcels, and every parcel ID on the list matches the assessment base.

Records were created in every year of the file's span, unevenly: 1,096 in 2020, 223 in 2021, 303 in 2022, 479 in 2023, 528 in 2024, 345 in 2025, and 620 in 2026. The 2020 cluster is consistent with a list stood up or consolidated that year; the file does not say, and this brief does not assert a mechanism.

## Pass, and still listed

Each parcel's latest record carries an inspection result. Of the 2,917 parcels, 2,662 have a recorded result on their latest record:

- Fail: 1,614 parcels (60.6% of those with a result)
- Pass: 1,048 parcels (39.4%)
- No result recorded on the latest record: 255 parcels

A parcel can remain on the condemned list after a passing inspection, and 1,048 parcels have done exactly that. The list, as published, does not distinguish a parcel whose building failed its last inspection from a parcel whose building passed and is listed for another reason (the list covers dead-end properties as well as condemned ones, and the file's property-type field reads "Condemned/Dead End Property" on every record, so the published file cannot separate the two populations either).

## Where it sits

By parcel count, the list concentrates in the same neighborhoods that lead the city's other distress files: Lincoln-Lemington-Belmar (173 parcels), Perry South (170), Homewood North (169), and Hazelwood (165), with Middle Hill, Knoxville, and Beltzhoover also carrying heavy counts at record level (181, 179, and 148 records respectively). No neighborhood in the city is untouched, but the deep end is consistent and named.

## What this might mean

One reading is that the condemned list is doing two jobs at once and saying so nowhere: it is both a current-condition register (the 60.6% Fail) and a longer-memory blight register (the 39.4% Pass, plus parcels carried for dead-end status), and anyone using the published list, a buyer, a lender, a reporter, a land bank, reads both populations as one. The strongest alternative explanation is that the Pass share is a timing artifact: a passing inspection may precede a demolition, a sale, or a removal that simply has not posted yet, so some of the 1,048 are in transit off the list rather than stuck on it. The file cannot distinguish those two readings, because it carries no removal date and no reason code; that absence is itself the actionable finding. A parcel that passed and stays listed for years carries real costs (insurability, financing, sale price) whether or not the listing is an error.

## Who can act

- **City of Pittsburgh, Department of Permits, Licenses and Inspections (PLI):** owns the condemned and dead-end list. Concrete action: publish, per parcel, the basis for listing (condemned, dead-end, or both) and the date of the latest inspection result, and reconcile parcels whose latest result is Pass against the listing criteria. Cost class: low-cost operational change. Outcome measure: the basis field appearing in the WPRDC dataset and the Pass-and-listed count falling; dataset that would show it: this one.
- **Allegheny County and city land recycling programs (Pittsburgh Land Bank, Urban Redevelopment Authority):** use the list in acquisition and disposition decisions. Concrete action: treat the Fail and Pass populations differently in scoring, since they are different problems (a failed structure versus a stale record). Cost class: low-cost operational change. Outcome measure: acquisition lists distinguishing the two populations; dataset that would show it: this list, re-pulled.

## Methods and limits

- Source: Condemned and Dead-End Properties, City of Pittsburgh, via WPRDC (data.wprdc.org/dataset/condemned-properties), datastore dump pulled December 21, 2026. License: Creative Commons Attribution.
- Inspection results are computed at parcel level using each parcel's latest record (2,917 parcels; 2,662 with a result; Fail 60.6% of those). Row-level counts (3,594 records; latest-result field Fail 2,152, Pass 1,135, blank 307 across records) differ and are not used for the rate.
- The list is a current snapshot; "on the list" means as pulled December 21, 2026. The file publishes no removal dates or delisting history, so time-on-list cannot be computed from it.
- Neighborhood names are the City of Pittsburgh's, as carried in the file. Parcel counts by neighborhood use the condemned file's neighborhood field; the four leading neighborhoods are parcel counts, and the Middle Hill, Knoxville, and Beltzhoover figures given alongside are record counts, labeled as such.
- Every figure in this brief was verified by an independent stdlib recount (code/audit.py): 3,594 records and 2,917 distinct parcels (verification.md).
- This brief reads the condemned list on its own. The same parcels read together with the city's tax delinquency and enforcement lists are the subject of the companion meta-analysis, The Blight Stack: https://github.com/adowlen/pittsburgh-blight-stack-data-brief
