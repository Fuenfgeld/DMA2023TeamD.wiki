[#54](https://github.com/Fuenfgeld/DMA2023TeamD/issues/54) 

# Stern-Schema

```mermaid
---
title: Stern-Schema ReHealthCo
---
flowchart TD;

subgraph Faktentabelle
  A[(ReHealthCo)]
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

* [Dimensionstabelle WH_patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_patients)
* [Dimensionstabelle WH_conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_conditions)
* [Dimensionstabelle WH_medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_medication)
* [Dimensionstabelle WH_encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_encounters)