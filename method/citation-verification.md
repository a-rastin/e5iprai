# Citation Verification

## Flowchart

```
flowchart TD
A["Scientific claim"] --> B["Identify associated citations"]
B --> C["Resolve DOI or PMID"]
C --> D{"Reference verified?"}
D -->|No| E["Investigate unresolved reference"]
D -->|Yes| F["Retrieve original publication"]
F --> G["Extract relevant evidence"]
G --> H["Compare claim with evidence"]
H --> I["Classify citation accuracy"]
I --> J["Independent verification"]
```

## Citation Classification

Unit of analysis is **claim-citation pair**.

- **C1:** Fully supported
- **C2:** Partially supported
- **C3:** Unsupported
- **C4:** Contradicted
- **C5:** Exaggerated
- **C6:** Irrelevant
- **C7:** Bibliographically incorrect
- **C8:** Non-existent
- **C9:** Insufficient information
- **C10:** Inaccessible source
