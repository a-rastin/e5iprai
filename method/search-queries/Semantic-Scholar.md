# Semantic Scholar

We will use academic graph bulk search API.

## Endpoint

```
https://api.semanticscholar.org/graph/v1/paper/search/bulk
```

## Query Parameter

```
(
    psychiatr*
    | "mental health"
    | "mental illness"
    | "mental disorders"
    | psychopatholog*
    | psychopharmacol*
    | psychotherap*
    | depress*
    | anxiety
    | schizophren*
    | psychosis
    | bipolar
    | "mood disorder"
    | "personality disorder"
    | "obsessive compulsive"
    | OCD
    | PTSD
    | suicid*
    | "self-harm"
    | addict*
    | "substance use"
    | "substance abuse"
    | autis*
    | ADHD
    | "attention deficit"
    | neurodevelopmental
    | "eating disorder"
    | insomnia
    | dementia
    | delirium
    | antipsychotic*
    | antidepressant*
    | electroconvulsive
)
+
(Iran | Iranian*)
```

## Additional Parameters

```
year=2021-2026
fields=paperId,title,abstract,authors,year,publicationDate,externalIds,journal,openAccessPdf,url
```
------

[`API documentation`](https://api.semanticscholar.org/api-docs/graph)

