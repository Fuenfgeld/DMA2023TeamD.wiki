[#50](https://github.com/Fuenfgeld/DMA2023TeamD/issues/50)

Anhand des ETL-Prozesses werden die Quelldaten in einer Datenbank zusammengeführt. Innerhalb der ausgewählten Relationen werden Attribute ausgewählt, die für die Beantwortung der Fragestellung benötigt werden. Dabei werden alle Attribute pseudonymisiert, die benötigt werden und auf private Patientendaten schließen lassen. Außerdem werden alle Daten ausgeschlossen (anonymisiert), die die Anonymität der Patienten gefährden und nicht für die Beantwortung der Hypothese benötigt werden. 
<p>Für den ETL-Prozess wurden folgende Relationen aus den Quelldaten für relevant erachtet:</p>

* [patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)
* [conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)
* [medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Medications)
* [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) 

<p>Die Relationen nach der Pseudonymisierung sind hier aufgelistet:</p>

* [WH_patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_patients)
* [WH_conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_conditions)
* [WH_medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_medication)
* [WH_encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_encounters) 

## Darstellung der Zusammenführung von Daten im ETL-Prozess

```mermaid
---
title: Zusammenführung der Daten im ETL-Prozess
---
classDiagram 
  ReHealthCo <|-- Asthma
  ReHealthCo <|-- Covid19
  ReHealthCo <|-- Metabolic_Syndrom_Disease

  note for ReHealthCo "Sammlung ausgewählter .csv files\naus Asthma, Covid19 und\nMetabolic_Syndrom_Disease"

  ReHealthCo : Relationen
  ReHealthCo : WH_patients()
  ReHealthCo : WH_conditions()
  ReHealthCo : WH_medication()
  ReHealthCo : WH_encounters()
  
  Asthma : Relationen
  Asthma : patients.csv()
  Asthma : conditions.csv()
  Asthma : medication.csv()
  Asthma : encounters.csv()

  Covid19 : Relationen 
  Covid19 : patients.csv() 
  Covid19 : conditions.csv()  
  Covid19 : medication.csv() 
  Covid19 : encounters.csv() 

  Metabolic_Syndrom_Disease : Relationen 
  Metabolic_Syndrom_Disease : patients.csv()
  Metabolic_Syndrom_Disease : conditions.csv() 
  Metabolic_Syndrom_Disease : medication.csv()
  Metabolic_Syndrom_Disease : encounters.csv()
```


# Pseudonymisierung
In den folgenden Tabellen werden alle Attribute aus den Relationen der Quelldaten: 'patients', 'conditions', 'medication' und 'encounters'
die anonymisiert oder pseudonymisiert werden aufgelistet. 
<p> Hier die Links zu den Tabellen: </p>

* [Anonymisiert](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Anonymisiert)
* [Pseudonymisiert](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Pseudonymisiert) 


# Schlüsseltabelle - als csv in drive???
Aus den vier Relationen wird der jeweilige Schlüssel aufgeführt. Der Fremdschlüssel auf die Relation patients in den Relationen conditions, medication und encounters entspricht jeweils dem Schlüssel.

|Relation Quelldatenbank|IndexNummer Schlüsselattribut|Pseudonym PatientID|Relation Data Warehouse|
|---|---|---|---|
|patients|?|
|conditions|PATIENT|
|medication|PATIENT|
|encounters|PATIENT|

# Transitive Abhängigkeiten

In der Dimensionstabelle [WH_conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_conditions) ist 'Description' von 'Code' transitiv abhängig. <br>
In der Dimensionstabelle [WH_medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_medication) ist 'Description' von 'Code' 
und 'ReasonDescription' von 'ReasonCode' transitiv abhängig. <br>

# Transformation
Geburtsdatum zu Alter <br>
Todestag zu Alter zum Zeitpunkt des Todes <br>
Start Stop zusammengefasst

# Link zum Code

* [ETL-Code](---)