# PMC

## Search Query

```
(
    MESH:"Mental Disorders"
    OR MESH:"Psychiatry"
    OR MESH:"Mental Health"
    OR TITLE_ABS:(
        psychiatr*
        OR "mental health"
        OR "mental illness"
        OR "mental disorders"
        OR psychopatholog*
        OR psychopharmacol*
        OR psychotherap*
        OR depress*
        OR anxi*
        OR schizophren*
        OR psychosis
        OR psychotic
        OR bipolar
        OR "mood disorder"
        OR "personality disorder"
        OR "obsessive compulsive"
        OR OCD
        OR PTSD
        OR "posttraumatic stress"
        OR "post-traumatic stress"
        OR suicid*
        OR "self-harm"
        OR addict*
        OR "substance use"
        OR "substance abuse"
        OR "substance dependence"
        OR autis*
        OR ADHD
        OR "attention deficit"
        OR neurodevelopmental
        OR "eating disorder"
        OR anorexia
        OR bulimia
        OR insomnia
        OR dementia
        OR delirium
        OR antipsychotic*
        OR antidepressant*
        OR electroconvulsive
        OR neuropsychiatr*
    )
)
AND
(
    TITLE_ABS:(Iran OR Iranian*)
    OR AFF:Iran
    OR MESH:"Iran"
)
AND FIRST_PDATE:[2021-01-01 TO 2026-12-31]
```

## API Endpoint

```
https://www.ebi.ac.uk/europepmc/webservices/rest/search
```

## Recommended API Parameters

```
format=json
resultType=core
pageSize=1000
cursorMark=*
```
---

[`API documentation`](https://europepmc.org/RestfulWebService)

