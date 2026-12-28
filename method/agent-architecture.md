# Agent Architecture

## Flowchart

```flowchart TD
A["Literature databases"] --> B["Retrieval agent"]
B --> C["Screening agent"]
C --> D["Full-text extraction"]
D --> E["Structured article database"]

E --> F["Statistical agent"]
E --> G["Logic agent"]
E --> H["Methodology agent"]
E --> I["Citation agent"]

E --> J["Consistency agent"]
E --> K["Reporting agent"]
E --> L["Integrity screening agent"]

F & G & H & I --> M["Independent verification"]
J & K & L --> M

M --> N["Human adjudication"]
N --> O["Validated findings database"]
O --> P["Statistical analysis"]
O --> Q["Cross-study comparison"]
P & Q --> R["Research publication"]
```

## Agents

1. **Screening:** Apply eligibility criteria via LLM + rules.
2. **Extraction:** Extract structured information via LLM and document parsing.
3. **Classification:** Identify study design via LLM + rules.
4. **Consistency:** Compare article sections via LLM + rules.
5. **Statistical:** Recalculate statistical results via python + R.
6. **Logical:** Evaluate reasoning via LLM + rules.
7. **Methodological:** Assess study methods via assessment frameworks.
8. **Citation:** Verify references and claims via LLM + rules.
9. **Reporting:** Assess reporting completeness via checklists.
10. **Integrity:** Detect suspicious patterns via statistical algorithms.
11. **Comparison:** Compare studies via structured evidence matching.
12. **Adjudication support:** Prepare evidence for human review via structured evidence synthesis.
