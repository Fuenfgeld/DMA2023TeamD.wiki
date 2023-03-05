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
title: ER-Modell des Data Warehouse ReHealthCo, bestehend aus Dimensionstabellen
---

erDiagram
  rhcpat_df |o--o{ rhccon_df : has
  rhcpat_df |o--o{ rhcmed_df : has
  rhcpat_df |o--o{ rhcenc_df : has
 
  rhcpat_df {
    integer RHC_PSEUDONYM 
    integer GENDER_PAT
    integer HEALTHCARE_EXPENSES_PAT
    integer HEALTHCARE_COVERAGE_PAT
    integer LEBENDIG
    integer AGE
  }

  rhccon_df {
    integer RHC_PSEUDONYM 
    string CODE_CON
    string DESC_CON
    integer CONDITIONDAUER
  }
  
  rhcmed_df {
    integer RHC_PSEUDONYM
    numeric TOTALCOST_MED
  }

rhcenc_df {
    integer RHC_PSEUDONYM
    string ENCOUNTERCLASS_ENC
    integer BEHANDLUNGSDAUER
  }
```

# Faktentabelle: 

Die Faktentabelle ist die Zusammenführung der Dimensionstabellen in einer Tabelle. Dabei wird die Normalisierung vernachlässigt, um die Lesbarkeit der Daten zu optimieren. Dies vereinfacht die Auswertung der Daten.

* [Faktentabelle anonym_rhcpat.csv](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-anonym_rhcpat.csv)

# Dimensionstabellen: 

In den Dimensionstabellen werden die Daten aus den Relationen aufgeführt, die in die Faktentabelle einfließen. Sie basieren auf einer Auswahl der Relationsschemata der Quelldaten, die benötigt werden um die [Fragestellung](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Fragestellung-und-Hypothesen) zu beantworten.

* [Dimensionstabelle rhcpat_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcpat_df)
* [Dimensionstabelle rhccon_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhccon_df)
* [Dimensionstabelle rhcmed_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcmed_df)
* [Dimensionstabelle rhcenc_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcenc_df)