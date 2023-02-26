[#54](https://github.com/Fuenfgeld/DMA2023TeamD/issues/54) 

# Stern-Schema

```mermaid
---
title: Stern-Schema ReHealthCo
---
flowchart TD;

subgraph Faktentabelle
  A[(anonym_rhcpat)]
end
  
subgraph Dimensionstabellen
  B(rhcpat_df)
  C(rhccon_df)
  D(rhcmed_df)
  E(rhcenc_df)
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
  rhcpat_df |o--o{ rhccon_df : has
  rhcpat_df |o--o{ rhcmed_df : has
  rhcpat_df |o--o{ rhcenc_df : has
 
  rhcpat_df {
    offen offen
    offen offen
    offen offen
    string GENDER
    integer HEALTHCARE_EXPANSES
    integer HEALTHCARE_COVERAGE
  }

  rhccon_df {
    date START
    date STOP
    offen offen
    string CODE
    string DESCRIPTION
  }
  
  rhcmed_df {
    offen offen
    string CODE
    string DESCRIPTION
    numeric TOTALCOST
    string REASONCODE
    string REASONDESCRIPTION
  }

rhcenc_df {
    offen offen
    string Encounterclass
  }
```

# Faktentabelle: 

Die Faktentabelle ist die Zusammenführung der Dimensionstabellen in einer Tabelle. Dabei wird die Normalisierung vernachlässigt, um die Lesbarkeit der Daten zu optimieren. Dies vereinfacht die Auswertung der Daten.

* [Faktentabelle ReHealthCo](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-ReHealthCo)

# Dimensionstabellen: 

In den Dimensionstabellen werden die Daten aus den Relationen aufgeführt, die in die Faktentabelle einfließen. Sie basieren auf einer Auswahl der Relationsschemata der Quelldaten, die benötigt werden um die [Fragestellung](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Fragestellung-und-Hypothesen) zu beantworten.

* [Dimensionstabelle rhcpat_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_patients)
* [Dimensionstabelle rhccon_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_conditions)
* [Dimensionstabelle rhcmed_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_medication)
* [Dimensionstabelle rhcenc_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_encounters)