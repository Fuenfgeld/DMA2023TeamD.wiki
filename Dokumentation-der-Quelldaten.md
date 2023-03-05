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
  Patients |o--o{ Medications : has
  Patients |o--o{ Encounters : has
 
  Patients {
    UUID Id_KEY  
    Date BIRTHDATE
    Date DEATHDATE
    STRING SSN
    STRING DRIVERS
    STRING PASSPORT
    STRING PREFIX
    STRING FIRST
    STRING LAST
    STRING SUFFIX
    STRING MAIDEN
    STRING MARITAL
    STRING RACE
    STRING ETHNICITY
    STRING GENDER
    STRING BIRTHPLACE
    STRING ADDRESS
    STRING CITY
    STRING STATE
    STRING COUNTRY
    STRING ZIP
    NUMERIC LAT
    NUMERIC LON
    NUMERIC HEALTHCARE_EXPENSES
    NUMERIC HEALTHCARE_COVERAGE
  }

  Conditions {
    Date START
    Date STOP
    UUID PATIENT_FOREIGNKEY
    UUID ENCOUNTER_FOREIGNKEY
    STRING CODE
    STRING DESCRIPTION
  }
  
  Medications {
    Date START
    Date STOP
    UUID PATIENT_FOREIGNKEY
    UUID PAYER_FOREIGNKEY
    UUID ENCOUNTER_FOREIGNKEY
    STRING CODE
    STRING DESCRIPTION
    NUMERIC BASE_COST
    NUMERIC PAYER_COVERAGE
    NUMERIC DISPENSES
    NUMERIC TOTALCOST
    STRING REASONCODE
    STRING RESASONDESCRIPTION
  }

  Encounters {
    UUID Id
    Date START
    Date STOP
    UUID PATIENT_FOREIGNKEY
    UUID ORGANIZATION_FOREIGNKEY
    UUID PROVIDER_FOREIGNKEY
    UUID PAYER_FOREIGNKEY
    STRING ENCOUNTERCLASS
    STRING CODE   
    STRING DESCRIPTION
    NUMERIC BASE_ENCOUNTER_COST
    NUMERIC TOTAL_CLAIM_COST
    NUMERIC PAYER_COVERAGE
    STRING REASONCODE
    STRING REASONDESCRIPTION
  }
```

Eine ausführliche **Beschreibung der Stammdaten** findet sich unter folgenden Links:
[[Tabelle Patients]], [[Tabelle Conditions]], [[Tabelle Medications]], [[Tabelle Encounters]]

## [Code zur Herstellung der Rohdatenbank](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/source_dbs/sql_create.txt)


