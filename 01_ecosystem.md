<!--
author:   Sina Bock

email:    sina.bock@th-koeln.de

version:  0.0.1

language: de

narrator: Deutsch Female

comment:  Der minimalistische Anfang einer Dokumentation.

link:     https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.css

script:   https://cdn.jsdelivr.net/chartist.js/latest/chartist.min.js

import: https://raw.githubusercontent.com/LiaTemplates/mermaid_template/0.1.4/README.md
-->

## Parts of the NFDI Ecosystem RDMTraining4NFDI is embedded in

```mermaid @mermaid
flowchart LR
 subgraph subGraph2["NFDI Disciplines"]
        NFDI_Interest_Groups["NFDI_Interest_Groups"]
        NFDI_Consortia["NFDI_Consortia"]
  end
 subgraph subGraph0["NFDI Sections"]
        n3["Working groups"]
  end
 subgraph subGraph4["NFDI Base"]
        NFDI_Base["Basic Services"]
        NFDI_BaseService(["RDMTraining4NFDI"])
  end
 subgraph subGraph3["NFDI Community"]
    direction TB
        subGraph2
        subGraph0
        subGraph4
  end
    NFDI_Base --> NFDI_BaseService
    NFDI_Consortia --> NFDI_Interest_Groups & subGraph0
    NFDI_BaseService --> n3
```