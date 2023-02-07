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