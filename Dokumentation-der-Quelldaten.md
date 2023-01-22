#6 [Datenmodell](https://github.com/Fuenfgeld/DMA2023TeamD/issues/6)
ReHealthCo ist ein Data Management Projekt zu Studienzwecken basierend auf synthetischen Patientendaten, die mit [Synthea](https://synthetichealth.github.io/synthea/) erzeugt wurden (Walonoski et al. 2017)

## Datenbankschema
![DW_Schema](https://user-images.githubusercontent.com/122606103/213944173-e673f0c7-c3c8-4095-be77-c061a947e3bb.png)

![Datenbankschema_Rohdatenbank drawio](https://user-images.githubusercontent.com/122606103/213943566-ad06108a-e5db-4a29-ad08-e732f5d1be7d.png)



## Stammdaten
Die folgenden Module aus Synthea wurden für dieses Projekt als **Stammdaten** ausgewählt:

> **COVID19** enthält die folgenden Tabellen: patients, medications, procedures, observations, conditions

> **Asthma** enthält die folgenden Tabellen: patients, medications, procedures, observations, conditions

> **metabolic_syndrome_disease** enthält die folgenden Tabellen: patients, medications, procedures, observations, conditions


## Indexe:

**COVID19**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_name" ; medications - PATIENT - Indexname "idx_patname_medications"; procedures - PATIENT - Indexname "idx_patname_procedures"; observations - PATIENT - Indexname "idx_patname_observations"; conditions - PATIENT - Indexname "idx_patname_conditions"

**Asthma**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_asthma_name" ; medications - PATIENT - Indexname "idx_patname_asthma_medications"; procedures - PATIENT - Indexname "idx_patname_asthma_procedures"; observations - PATIENT - Indexname "idx_patname_asthma_observations"; conditions - PATIENT - Indexname "idx_patname_asthma_conditions"

**metabolic_syndrome_disease**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_metabolic_name" ; medications - PATIENT - Indexname "idx_patname_metabolic_medications"; procedures - PATIENT - Indexname "idx_patname_metabolic_procedures"; observations - PATIENT - Indexname "idx_patname_metabolic_observations"; conditions - PATIENT - Indexname "idx_patname_metabolic_conditions"