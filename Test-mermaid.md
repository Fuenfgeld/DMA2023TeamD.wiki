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

  ReHealthCo : Relationen
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  ReHealthCo : 
  Asthma : Relationen
  Asthma : patients.csv as astpat_df()
  Asthma : conditions.csv as astcon_df()
  Asthma : observations.csv as astobs_df()
  Asthma : medication.csv as astmed_df()
  Asthma : procedures.csv as astpro_df()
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
title: Datenbankschema ReHealthCo
---

erDiagram
  patients |o--o{ conditions : has
  patients |o--o{ procedures : has
  patients |o--o{ medication : has
  patients |o--o{ observations : has


  patients {
    string ID-KEY
    date Birthdate
    date Deathdate
    string SSN
    string DRIVERS
    string PASSPORT
    string PREFIX
    string FIRST
    string LAST
    string SUFFIX
    string MAIDEN
    string SSN
    string MARITAL
    string RACE
    string ETHNICITY
    string GENDER
    string BIRTHPLACE
    string ADRESS
    string CITY
    string STATE
    string COUNTRY
    string ZIP 
    int LAT
    int LON
    int HEALTHCARE_EXPANSES
    int HEALTHCARE_COVERAGE
  }

  conditions {
    date START
    date STOP
    string PATIENT-FOREIGN-KEY 
    string PAYER
    string ENCOUNTER
    string CODE
    string DESCRIPTION
  }
  
  observations {
    date DATE
    string PATIENT-FOREIGN-KEY
    string ENCOUNTER
    string CODE
    string DESCRIPTION
    int VALUE
    string UNITS
    string TYPE
  }

  medication {
    date START
    date STOP
    string PATIENT-FOREIGN-KEY 
    string PAYER
    string ENCOUNTER
    string CODE
    string DESCRIPTION
    int BASE_COST
    int PAYER_COVERAGE
    int DISPENSES
    int TOTALCOST
    string REASONCODE
    string REASONDESCRIPTION
  }

  procedures {
    date DATE
    string PATIENT-FOREIGN-KEY
    string ENCOUNTER
    string CODE
    string DESCRIPTION
    int BASE_COST
    string REASONCODE
    string REASONDESCRIPTION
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
