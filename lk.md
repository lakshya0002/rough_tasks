```mermaid code block
flowchart TD
    A[Study identifies need for external data] --> B[CTM confirms external data requirement]
    B --> C[CTM connects with Clinical Outsourcing]
    C --> D[Clinical Outsourcing identifies / engages vendor]
    D --> E[Vendor is confirmed for external data delivery]
    E --> F[CTM initiates DTS creation process]
    F --> G[CTM / middle layer passes vendor and study information to CDP]
    G --> H[CDP creates data specifications]
    H --> I[Vendor-facing Data Transfer Specification is prepared]
    I --> J[Vendor uses DTS to prepare and send data]
    H --> K[Manifest is prepared for system loading]
    K --> L[System uses manifest to understand file format and loading rules]
    J --> M[External data is transferred by vendor]
    M --> N[System loads data based on manifest]
    N --> O[Data review / validation / downstream use]
```
