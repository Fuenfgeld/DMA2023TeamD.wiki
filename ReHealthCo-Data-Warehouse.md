[#54](https://github.com/Fuenfgeld/DMA2023TeamD/issues/54) 

# Schneeflockendiagram 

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
    offen offen
    offen offen
    offen offen
    string GENDER
    integer HEALTHCARE_EXPANSES
    integer HEALTHCARE_COVERAGE
  }

  conditions {
    date START
    date STOP
    offen offen
    string CODE
    string DESCRIPTION
  }
  
  medication {
    offen offen
    string CODE
    string DESCRIPTION
    numeric TOTALCOST
    string REASONCODE
    string REASONDESCRIPTION
  }

encounters {
    offen offen
    string Encounterclass
  }
```

# Faktentabelle: Relationsschemata im Data Warehouse

* [Faktentabelle WH_patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_patients)
* [Faktentabelle WH_conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_conditions)
* [Faktentabelle WH_medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)
* [Faktentabelle WH_encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_encounters)