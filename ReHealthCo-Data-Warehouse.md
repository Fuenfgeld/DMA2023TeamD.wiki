[#54](https://github.com/Fuenfgeld/DMA2023TeamD/issues/54) 

```mermaid
---
title: Schneeflocken-Schema ReHealthCo
---
flowchart TD;
  A[(ReHealthCo.db)]
  
subgraph Relationen in ReHealthCo
  B(patients);
  C(conditions)
  D(medication)
  E(encounters)
end 

subgraph Quelldaten
  F([Asthma])
  G([Covid19])
  H([MSD])
  I([Asthma])
  J([Covid19])
  K([MSD])
  L([Asthma])
  M([Covid19])
  N([MSD])
  O([Asthma])
  P([Covid19])
  Q([MSD])
end

  F-.->B
  G-.->B
  H-.->B
  I-.->C
  J-.->C
  K-.->C
  L-.->D
  M-.->D
  N-.->D
  O-.->E
  P-.->E
  Q-.->E
  
  B-->A
  C-->A
  D-->A
  E-->A
```

```mermaid
---
title: ER-Modell des Data Warehouse ReHealthCo
---

erDiagram
  patients |o--o{ conditions : has
  patients |o--o{ medication : has
  patients |o--o{ encounters : has
 
  patients {
    string ID-KEY-psy
    date Birthdate-psy
    date Deathdate-psy
    string GENDER
    int HEALTHCARE_EXPANSES
    int HEALTHCARE_COVERAGE
  }

  conditions {
    date START
    date STOP
    string PATIENT-FOREIGN-KEY-psy
    string CODE
    string DESCRIPTION
  }
  
  medication {
    string PATIENT-FOREIGN-KEY-psy
    string CODE
    string DESCRIPTION
    int TOTALCOST
    string REASONCODE
    string REASONDESCRIPTION
  }

encounters {
    string Patient
    string Encounterclass
  }
```

# Faktentabelle: Relationsschemata im Data Warehouse

* [Faktentabelle WH_patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_patients)
* [Faktentabelle WH_conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_conditions)
* [Faktentabelle WH_medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)
* [Faktentabelle WH_encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_encounters)