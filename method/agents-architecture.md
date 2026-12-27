# Agents Architecture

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

**1. Screening:** Apply eligibility criteria via LLM + rules.
**2. Extraction:** Extract structured information via LLM and document parsing.
**3. Classification:** Identify study design via LLM + rules.
**4. Consistency:** Compare article sections via LLM + rules.
**5. Statistical:** Recalculate statistical results via python + R.


|                          |                                   |                               |
| ------------------------ | --------------------------------- | ----------------------------- |
| Agent                    | Responsibility                    | Main method                   |
| 01. Retrieval            | Retrieve publications             | Database APIs                 |
| 02. Screening            | Apply eligibility criteria        | LLM and rules                 |
| 03. Extraction           | Extract structured information    | Document parsing and LLM      |
| 04. Classification       | Identify study design             | LLM and rules                 |
| 05. Consistency          | Compare article sections          | Rules and LLM                 |
| 06. Statistical          | Recalculate statistical results   | Python or R                   |
| 07. Logical              | Evaluate reasoning                | LLM                           |
| 08. Methodological       | Assess study methods              | Structured assessment tools   |
| 09. Citation             | Verify references and claims      | Retrieval and LLM             |
| 10. Reporting            | Assess reporting completeness     | Checklists                    |
| 11. Integrity            | Detect suspicious patterns        | Statistical algorithms        |
| 12. Comparison           | Compare studies                   | Structured evidence matching  |
| 13. Verification         | Independently verify findings     | Separate model and rules      |
| 14. Adjudication support | Prepare evidence for human review | Structured evidence synthesis |

