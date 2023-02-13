#6 [Datenmodell](https://github.com/Fuenfgeld/DMA2023TeamD/issues/6)

# ReHealthCo verwendete Quelldaten (Rohdaten)


ReHealthCo ist ein Data Management Projekt zu Studienzwecken. Es wird auszugsweise die Datenumgebung eines Behandlungszentrums ("Gesundheitszentrum") simuliert mit Hilfe synthetischer Patientendaten , die unter der Verwendung von [Synthea](https://synthetichealth.github.io/synthea/) (Synthetic Patient Generation) erzeugt wurden (Walonoski et al. 2017).

Zur Herstellung eines **Stammdatensatz** in einer Rohdatenbank werden Daten der Tabellen gleicher Relationsschemata ([[Tabelle Patients]], [[Tabelle Conditions]], [[Tabelle Medications]], [[Tabelle Encounters]]) aus den Synthea-Modulen **COVID19**, **Asthma** und  **metabolic_syndrome_disease** aufgenommen. 

![Kombination der Module](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Diagramme/DW_Schema.png)

## Datenbankschema
Exemplarisch wird hier das Relationsschema für die COVID 19 Datenbank gezeigt:
 
![Datenbankschema COVID 19](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Diagramme/Datenbankschema_Rohdatenbank.drawio.svg)

Eine ausführliche **Beschreibung der Stammdaten** findet sich unter folgenden Links:
[[Tabelle Patients]], [[Tabelle Conditions]], [[Tabelle Medications]], [[Tabelle Encounters]]

## [Code zur Herstellung der Rohdatenbank](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/source_dbs/sql_create.txt)


