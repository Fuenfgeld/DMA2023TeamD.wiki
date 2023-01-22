#6 [Datenmodell](https://github.com/Fuenfgeld/DMA2023TeamD/issues/6)
ReHealthCo ist ein Data Management Projekt zu Studienzwecken basierend auf synthetischen Patientendaten, die mit [Synthea](https://synthetichealth.github.io/synthea/) erzeugt wurden (Walonoski et al. 2017)

## Stammdaten
Die folgenden Module aus Synthea wurden für dieses Projekt als **Stammdaten** ausgewählt:

> **COVID19** enthält die folgenden Tabellen: patients, medications, procedures, observations, conditions

> **Asthma** enthält die folgenden Tabellen: patients, medications, procedures, observations, conditions

> **metabolic_syndrome_disease** enthält die folgenden Tabellen: patients, medications, procedures, observations, conditions


## Datenbankschema
Als **Stammdatensatz** werden die folgenden äquivalent aufgebauten Datenbanken kombiniert:
COVID-19 , Asthma und Metabolic-Syndrom

![DW_Schema](https://user-images.githubusercontent.com/122606103/213944251-0f2036ec-29f5-437b-8122-147c5890b860.png)

Exemplarisch zeigt die folgende Abbildung das **Datenbankschema** der Datenbank COVID-19

![Datenbankschema_Rohdatenbank drawio](https://user-images.githubusercontent.com/122606103/213943566-ad06108a-e5db-4a29-ad08-e732f5d1be7d.png)


Interne Info:
## Indexe:

**COVID19**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_name" ; medications - PATIENT - Indexname "idx_patname_medications"; procedures - PATIENT - Indexname "idx_patname_procedures"; observations - PATIENT - Indexname "idx_patname_observations"; conditions - PATIENT - Indexname "idx_patname_conditions"

**Asthma**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_asthma_name" ; medications - PATIENT - Indexname "idx_patname_asthma_medications"; procedures - PATIENT - Indexname "idx_patname_asthma_procedures"; observations - PATIENT - Indexname "idx_patname_asthma_observations"; conditions - PATIENT - Indexname "idx_patname_asthma_conditions"

**metabolic_syndrome_disease**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_metabolic_name" ; medications - PATIENT - Indexname "idx_patname_metabolic_medications"; procedures - PATIENT - Indexname "idx_patname_metabolic_procedures"; observations - PATIENT - Indexname "idx_patname_metabolic_observations"; conditions - PATIENT - Indexname "idx_patname_metabolic_conditions"