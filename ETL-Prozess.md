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

# Transformation
In der Relation 'patients' wird während der Transformation die Spalte 'LEBENDIG' eingefügt. Dabei erhalten alle Patienten mit einem Todesdatum die Zahl 0 und alle Patienten ohne Todesdatum die Zahl 1. <br>
* [Link zum Code LEBENDIG](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=qtfq5OYq3uxu)
Im nächsten Schritt wird das Geburtsdatum in das Alter des Patienten umgerechnet. Dazu wird zu allen Patienten, die noch kein Todesdatum haben der selbe Tag als 'Todesdatum hinzugefügt, um aus der Differenz zwischen dem 'TODESDATUM' und dem 'GEBURTSDATUM' das Alter auszurechnen. Das Alter wird mit dem Namen 'AGE' in die Relation 'patients' eingefügt. <br>
* [Link zum Code AGE](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=hZ-oHcNziqC2)
Als nächstes wird aus dem 'START'- und 'STOP'-Datum in der 'encounters' Relation die 'BEHANDLUNGSDAUER' berechnet. <br>
* [Link zum Code AGE](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=HGkKKv1uim5G)
Danach folgt die Pseudonymisierung der Patientendaten.


# Pseudonymisierung
Die Pseudonymisierung findet vorerst in der Relation 'patients' statt. Dabei wird jeder 'Id' der Patienten eine individuelle fortlaufende Nummer zugeordnet. Diese Spalte stellt von nun an den Index in allen Relationen dar, die in den folgenden Schritten erstellt werden.

die anonymisiert oder pseudonymisiert werden aufgelistet. 
<p> Hier die Links zu den Tabellen: </p>

* [Anonymisiert](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Anonymisiert)
* [Pseudonymisiert](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Pseudonymisiert) 

# Vereinigung der Relationen 'patients', 'conditions', 'medication' und 'encounters'
Nach der Transformation werden die vier Relationen 'patients', 'conditions', 'medication' und 'encounters' aus den Dimensionstabellen in der Faktentabelle vereinigt.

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


# Link zum Code

* [ETL-Code](---)