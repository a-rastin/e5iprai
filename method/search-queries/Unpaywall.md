# Unpaywall

## DOI-based query

```
https://api.unpaywall.org/v2/{DOI}?email=YOUR_EMAIL
```
## Title-based supplementary search

```
https://api.unpaywall.org/v2/search?query=psychiatry%20Iran&email=YOUR_EMAIL
```
Apply publication-year eligibility locally to returned records.

Extract the following fields:

```
doi
title
year
is_oa
oa_status
best_oa_location
best_oa_location.url_for_pdf
best_oa_location.url_for_landing_page
oa_locations
journal_name
```

---

[`API documentation`](https://unpaywall.org/products/api)
