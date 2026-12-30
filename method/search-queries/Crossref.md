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
