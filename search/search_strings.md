# Search log

## Scopus (run 17 December 2026; 404 records)

```
TITLE-ABS-KEY ( quantum OR QML OR QSVM OR VQC OR QCNN OR QNN )
AND TITLE-ABS-KEY ( "smart grid" OR "power grid" OR "power system" OR microgrid* OR substation*
  OR "state estimation" OR "power transmission" OR "power distribution" OR "advanced metering"
  OR "smart meter" OR AMI OR "net metering" OR "electricity theft" OR "energy theft"
  OR "differential relay" OR "protective relay" )
AND TITLE-ABS-KEY ( intrus* OR "false data injection" OR FDIA OR cyberattack* OR "cyber attack"
  OR cybersecurity OR "cyber security" OR "denial of service" OR DDoS OR anomal* OR theft
  OR tamper* OR "false trip" )
```

An earlier run of the same query on 13 December 2026 returned 403 records; the one added record
is a post-quantum-security review outside scope.

The full Scopus export is not redistributed here (Scopus terms of use). The record list with
screening decisions is in `screening/` once screening is complete.

## arXiv API (run 17 December 2026, 10:20 UTC; 14 records)

Same three concept groups, abstract field, wildcards removed (not supported by the API):

```
abs:quantum AND (abs:"smart grid" OR abs:"power grid" OR abs:"power system" OR abs:microgrid
  OR abs:substation OR abs:"state estimation" OR abs:"smart meter")
AND (abs:intrusion OR abs:"false data injection" OR abs:cyberattack OR abs:"cyber attack"
  OR abs:cybersecurity OR abs:"denial of service" OR abs:DDoS OR abs:anomaly OR abs:theft
  OR abs:"false trip")
```

Raw API response: `arxiv_2026-12-17.xml`.

## Citation searching

Backward and forward citation searching from seed papers (Saber et al. 2026; Islam & Shihavuddin 2026;
Kaissar et al. 2026). Counts reported in the PRISMA flow diagram of the paper.
