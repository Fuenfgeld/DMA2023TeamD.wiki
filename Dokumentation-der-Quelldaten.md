#6 [Datenmodell](https://github.com/Fuenfgeld/DMA2023TeamD/issues/6)

# ReHealthCo verwendete Quelldaten (Rohdaten)


ReHealthCo ist ein Data Management Projekt zu Studienzwecken. Es wird auszugsweise die Datenumgebung eines Behandlungszentrums ("Gesundheitszentrum") simuliert mit Hilfe synthetischer Patientendaten , die unter der Verwendung von [Synthea](https://synthetichealth.github.io/synthea/) (Synthetic Patient Generation) erzeugt wurden (Walonoski et al. 2017).

Zur Herstellung eines **Stammdatensatz** in einer Rohdatenbank werden Daten der Tabellen gleicher Relationsschemata ([[Tabelle Patients]], [[Tabelle Conditions]], [[Tabelle Medications]], [[Tabelle Encounters]]) aus den Synthea-Modulen **COVID19**, **Asthma** und  **metabolic_syndrome_disease** aufgenommen. 

![Kombination der Module](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Diagramme/DW_Schema.png)

## Datenbankschema
Exemplarisch wird hier das Relationsschema für die COVID 19 Datenbank gezeigt:
 
![Datenbankschema COVID 19](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Diagramme/Datenbankschema_Rohdatenbank.drawio.svg)

```mermaid
---
title: ER-Modell des Data Warehouse ReHealthCo, bestehend aus Dimensionstabellen
---

erDiagram
  Patients |o--o{ Conditions : has
  Patients |o--o{ Medication : has
  Patients |o--o{ Encounters : has
 
  Patients {
    UUID Id_KEY  
    DATE B
    integer HEALTHCARE_EXPENSES_PAT
    integer HEALTHCARE_COVERAGE_PAT
    integer LEBENDIG
    integer AGE
  }

  Conditions {
    integer RHC_PSEUDONYM 
    string CODE_CON
    string DESC_CON
    integer CONDITIONDAUER
  }
  
  Medication {
    integer RHC_PSEUDONYM
    numeric TOTALCOST_MED
  }

  Encounters {
    integer RHC_PSEUDONYM
    string ENCOUNTERCLASS_ENC
    integer BEHANDLUNGSDAUER
  }
```

Eine ausführliche **Beschreibung der Stammdaten** findet sich unter folgenden Links:
[[Tabelle Patients]], [[Tabelle Conditions]], [[Tabelle Medications]], [[Tabelle Encounters]]

## [Code zur Herstellung der Rohdatenbank](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/source_dbs/sql_create.txt)


