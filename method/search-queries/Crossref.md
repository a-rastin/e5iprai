# Crossref

## Search A — Bibliographic search

```
curl --get 'https://api.crossref.org/works' \
--data-urlencode 'query.bibliographic=psychiatry Iran' \
--data-urlencode 'filter=from-pub-date:2021-01-01,until-pub-date:2026-12-31' \
--data-urlencode 'rows=1000' \
--data-urlencode 'cursor=*' \
--data-urlencode 'mailto=ahatami.md@gmail.com'
```

## Search B — Affiliation search

```
curl --get 'https://api.crossref.org/works' \
--data-urlencode 'query.title=psychiatry' \
--data-urlencode 'query.affiliation=Iran' \
--data-urlencode 'filter=from-pub-date:2021-01-01,until-pub-date:2026-12-31' \
--data-urlencode 'rows=1000' \
--data-urlencode 'cursor=*' \
--data-urlencode 'mailto=ahatami.md@gmail.com'
```

Repeat both searches with the following keywords:

```
psychiatry
psychiatric
mental health
mental disorder
mental illness
psychopathology
psychotherapy
psychopharmacology
depression
anxiety
schizophrenia
psychosis
bipolar disorder
personality disorder
obsessive compulsive disorder
posttraumatic stress disorder
suicide
self-harm
addiction
substance use disorder
autism
ADHD
eating disorder
insomnia
dementia
delirium
antipsychotic
antidepressant
electroconvulsive therapy
```
---

[`API documentation`](https://www.crossref.org/documentation/retrieve-metadata/rest-api/)


---

## Bee

```
Crossref returns bibliographic records rather than full-text papers, so I’ll preserve the search results and deduplicate them by DOI, then retrieve the available full texts.
```

```
One important finding: the first bibliographic query alone reports 229,814 hits, many unrelated to Iranian psychiatry. I’m retaining the exact query counts and collecting the relevant candidates rather than treating every hit as an eligible paper.
```

```
All 29 affiliation searches have now finished cursor pagination. The bibliographic searches are much broader (mental health Iran alone reports 1.86 million hits), so I’m collecting their highest-ranked records plus focused supplementary searches. The index will explicitly flag the non-exhaustive bibliographic queries. Full-text retrieval is underway.
```

```
Part 1 is ready: 167 unique papers (162 PDFs and 5 full-text JATS XML files), with a DOI/source manifest. The ZIP exceeds the chat attachment limit, so download it from your Library:

Download Crossref Part 1 (129 MiB) (https://chatgpt.com/library?file_id=libfile_2a9c2aedd21c81918fd999f9d05366f8&account_id=personal)

I’m continuing the remaining downloads.
```

```
Download Crossref Part 2 (159 MiB) (https://chatgpt.com/library?file_id=libfile_4f87220687e88191993cd1098f95953a&account_id=personal)

303 additional papers: 297 PDFs and 6 full-text XMLs. Total delivered so far: 470.
```

```
Download Crossref Part 3 (250 MiB) (https://chatgpt.com/library?file_id=libfile_34c3a01ce8e88191a01528e1b65bf3bd&account_id=personal)

209 more papers. Total delivered: 679 unique DOIs, with no overlap between the three ZIPs.
```

```
Download Crossref Part 4 (208 MiB) (https://chatgpt.com/library?file_id=libfile_f1ec2363e37081919a9b32333bccdbb5&account_id=personal)

276 new papers. Total delivered: 955.
```

```
Download Crossref Part 5 (133 MiB) (https://chatgpt.com/library?file_id=libfile_69f6d3e4d96481919fc71c9e28a75843&account_id=personal)

234 more papers; 1,189 unique full-text papers delivered so far.

Download the provisional master index (https://chatgpt.com/library?file_id=libfile_790fc8e92a148191a734b37255654ae9&account_id=personal). It contains 34,552 unique Crossref records, 7,786 candidate papers, query logs, DOI-to-filename mappings and retrieval statuses. The search and downloads are still in progress; I’ll send the remaining ZIPs and an updated final index.
```

```
Download Crossref Part 6 (89 MiB) (https://chatgpt.com/library?file_id=libfile_623c4c5f00fc8191b96da3b9cadb44eb&account_id=personal)

164 more full-text papers. Total delivered: 1,353 unique DOIs.
```

```
Download Crossref Part 7 (139 MiB) (https://chatgpt.com/library?file_id=libfile_8c9490b5760881918dd03b8bdb7435b8&account_id=personal)

230 additional papers; total delivered: 1,583 unique DOIs.
```
