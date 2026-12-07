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
<!-- 
config:
  theme: mc
  layout: elk
-->
flowchart LR
 subgraph subGraphConsortia["NFDI Consortia"]
        NFDI_Consortia1["BERD"]
        NFDI_Consortia2["Microbiota"]
        NFDI_Consortia3["NFDI4Health"]
        NFDI_Consortia4["Biodiversity4NFDI"]
        NFDI_Consortia5["NFDI4Memory"]
        NFDI_Consortia6["NFDI4Objects"]
        NFDI_Consortia7["NFDI4Culture"]
        NFDI_Consortia8["NFDI4Chem"]
        NFDI_Consortia9["FAIRAgro"]
        kb1["BERD Knowledge Base"]
        kb2["Microbiota Knowledge Base"]
        kb3["NFDI4Health Knowledge Base"]
        kb4["Biodiversity4NFDI Knowledge Base"]
        kb5["NFDI4Memory Knowledge Base"]
        kb6["NFDI4Objects Knowledge Base"]
        kb7["NFDI4Culture Knowledge Base"]
        kb8["NFDI4Chem Knowledge Base"]
        kb9["FAIRAgro Knowledge Base"]
  end
 subgraph subGraphEduTrain["NFDI Section EduTrain"]
        eduTrain1["Working group 1"]
        eduTrain2["Working group 2"]
        eduTrain3["Working group 3"]
        eduTrain4["Working group 4"]
        eduTrain5["Working group 5"]
        eduTrain8["Working group 8"]
        plattform1["DALIA"]
        kb10["EduTrain Knowledge Base"]
  end
 subgraph subGraphBase["NFDI Base"]
        NFDI_BaseService1(["TS4NFDI"])
        NFDI_BaseService2(["Jupyter4NFDI"])
        NFDI_BaseService(["RDMTraining4NFDI"])
  end
 subgraph subGraph3["NFDI Ecosystem"]
    direction TB
        subGraphConsortia
        subGraphEduTrain
        subGraphBase
        NFDI_Interest_Groups["NFDI_Interest_Group"]
        kb11["IG Knowledge Base?"]
  end
    NFDI_Consortia2 --> NFDI_Interest_Groups & kb2
    NFDI_Consortia4 --> NFDI_Interest_Groups & kb4
    NFDI_BaseService --> eduTrain1 & eduTrain2 & eduTrain3
    subGraphConsortia --> subGraphEduTrain
    eduTrain5 --> NFDI_BaseService
    NFDI_Consortia3 --> NFDI_Interest_Groups & kb3
    NFDI_Consortia5 --> kb5
    NFDI_Consortia6 --> kb6
    NFDI_Consortia7 --> kb7
    NFDI_Consortia8 --> kb8
    NFDI_Consortia9 --> kb9
    NFDI_Consortia1 --> kb1
    NFDI_Interest_Groups --> kb11
    eduTrain1 & eduTrain2 & eduTrain3 & eduTrain4 & eduTrain5 & eduTrain8 --> kb10
    eduTrain4 --> plattform1

    kb1@{ shape: db}
    kb2@{ shape: db}
    kb3@{ shape: db}
    kb4@{ shape: db}
    kb5@{ shape: db}
    kb6@{ shape: db}
    kb7@{ shape: db}
    kb8@{ shape: db}
    kb9@{ shape: db}
    kb11@{ shape: db}
    kb10@{ shape: db}
```