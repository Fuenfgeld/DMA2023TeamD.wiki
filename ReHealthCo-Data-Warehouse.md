[#54](https://github.com/Fuenfgeld/DMA2023TeamD/issues/54) 

# Stern-Schema

```mermaid
---
title: Stern-Schema ReHealthCo
---
flowchart TD;

subgraph Faktentabelle
  A[(ReHealthCo.db)]
end
  
subgraph Dimensionstabellen
  B(WH_patients);
  C(WH_conditions)
  D(WH_medication)
  E(WH_encounters)
end 
  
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