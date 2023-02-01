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