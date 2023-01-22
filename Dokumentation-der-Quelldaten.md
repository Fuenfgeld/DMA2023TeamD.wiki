#6 [Datenmodell](https://github.com/Fuenfgeld/DMA2023TeamD/issues/6)

Datendank COVID19 enthält Tabellen: patients, medications, procedures, observations, conditions
Datendank Asthma enthält Tabellen: patients, medications, procedures, observations, conditions
Datendank metabolic_syndrome_disease enthält Tabellen: patients, medications, procedures, observations, conditions


Indexe:

**COVID19**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_name" ; medications - PATIENT - Indexname "idx_patname_medications"; procedures - PATIENT - Indexname "idx_patname_procedures"; observations - PATIENT - Indexname "idx_patname_observations"; conditions - PATIENT - Indexname "idx_patname_conditions"

**Asthma**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_asthma_name" ; medications - PATIENT - Indexname "idx_patname_asthma_medications"; procedures - PATIENT - Indexname "idx_patname_asthma_procedures"; observations - PATIENT - Indexname "idx_patname_asthma_observations"; conditions - PATIENT - Indexname "idx_patname_asthma_conditions"

**metabolic_syndrome_disease**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_metabolic_name" ; medications - PATIENT - Indexname "idx_patname_metabolic_medications"; procedures - PATIENT - Indexname "idx_patname_metabolic_procedures"; observations - PATIENT - Indexname "idx_patname_metabolic_observations"; conditions - PATIENT - Indexname "idx_patname_metabolic_conditions"