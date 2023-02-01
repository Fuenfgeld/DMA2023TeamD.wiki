[#54](https://github.com/Fuenfgeld/DMA2023TeamD/issues/54)

```mermaid
---
title: Flowchart
---
flowchart TD;
  A[(ReHealthCo.db)];
  patients-- fließt in -->A;
  medication-->A;
  procedures-->A;
  conditions-->A;
  observations-->A;
```

```mermaid
---
title: Class Diagram
---
classDiagram
  ReHealthCo <|-- Asthma
  ReHealthCo <|-- Covid19
  ReHealthCo <|-- Metabolic_Syndrom_Disease

  note for ReHealthCo "Sammlung ausgewählter .csv files\naus Asthma, Covid19 und\nMetabolic_Syndrom_Disease"

  Asthma : Relationen:
  Asthma : patients.csv()
  Asthma : conditions.csv()
  Asthma : observations.csv()
  Asthma : medication.csv()
  Asthma : procedures.csv()
```


```mermaid
---
title: Class Diagram
---
classDiagram
  class patients
  patients : +ID
  patients : -first and last Name
  patients : Total-Cost
  patients : +death()
  patients : +age()
  
  class medication
  patients <|-- medication
  patients <|-- conditions
  patients <|-- procedures
  patients <|-- observations
```  

```mermaid
---
title: Entity Relationship Diagram Example
---

erDiagram
  patients |o--o{ conditions : has
  patients |o--o{ procedures : has
  patients |o--o{ medication : has
  patients |o--o{ observations : has


  patients {
    string ID
    date Birthdate
    date Deathdate
    string SSN
    int HEALTHCARE_EXPANSES
    int HEALTHCARE_COVERAGE
  }

  conditions {
    date START
    date STOP
    string PATIENT
  }
```

```mermaid
graph TD
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

```mermaid
graph LR
  A((patients))
  B[medication]
  C[conditions]
  D[procedures]
  E[observations]

  B-->A;
  C-->A;
  D-->A;
  E-->A;
```
```mermaid
mindmap
  Root
    A
      B
      C
```
