[#50](https://github.com/Fuenfgeld/DMA2023TeamD/issues/50)

ETL steht für Extract, Tranform und Load und wir genutzt um Daten aus verschiedenen Quellen in eine Datenbank zu laden und aufzuarbeiten. Anhand des ETL-Prozesses werden die Quelldaten in einer Datenbank zusammengeführt. Innerhalb der ausgewählten Relationen werden Attribute ausgewählt, die für die Beantwortung der Fragestellung benötigt werden. Dabei werden alle Attribute pseudonymisiert, die benötigt werden und auf private Patientendaten schließen lassen. Außerdem werden alle Daten ausgeschlossen (anonymisiert), die die Anonymität der Patienten gefährden und nicht für die Beantwortung der Hypothese benötigt werden. 

Der gesamte Code der den ETL-Prozess durchführt, befindet sich hier:

* [ReHealthCo_ETL.ipynb](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb)

Für den ETL-Prozess wurden folgende Relationen aus den Quelldaten für relevant erachtet:

* [patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)
* [conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)
* [medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Medications)
* [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) 

Die Relationen nach der Pseudonymisierung sind hier aufgelistet:

* [WH_patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_patients)
* [WH_conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_conditions)
* [WH_medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_medication)
* [WH_encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_encounters) 


## Darstellung der Zusammenführung (Load) von Daten im ETL-Prozess

```mermaid
---
title: Zusammenführung der Daten im ETL-Prozess
---
classDiagram 
  anonym_rehealthco <|-- Asthma
  anonym_rehealthco <|-- Covid19
  anonym_rehealthco <|-- Metabolic_Syndrom_Disease

  anonym_rhcpat <|-- anonym_rehealthco
  
  anonym_rhcpat : Faktentabelle - csv
  anonym_rhcpat : Zusammenfassung benötigter Infos()
  anonym_rhcpat : der Dimensionstabellen() 
  anonym_rhcpat : aus anonym_rehealtco()

  anonym_rehealthco : Relationen
  anonym_rehealthco : rhcpat_df()
  anonym_rehealthco : rhccon_df()
  anonym_rehealthco : rhcmed_df()
  anonym_rehealthco : rhcenc_df()
  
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
Bei dem Transformationsschritt werden die Daten aufgearbeitet um die Fragestelle möglichst genau zu beantworten. Dies erfolgt in den nächsten Schritten:

In der Relation 'patients' wird während der Transformation die Spalte 'LEBENDIG' eingefügt. Dabei erhalten alle Patienten mit einem Todesdatum die Zahl 0 und alle Patienten ohne Todesdatum die Zahl 1. <br>
* [Link zum Code LEBENDIG](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=qtfq5OYq3uxu) <br>

Im nächsten Schritt wird das Geburtsdatum in das Alter des Patienten umgerechnet. Dazu wird zu allen Patienten, die noch kein Todesdatum haben der selbe Tag als 'Todesdatum hinzugefügt, um aus der Differenz zwischen dem 'TODESDATUM' und dem 'GEBURTSDATUM' das Alter auszurechnen. Das Alter wird mit dem Namen 'AGE' in die Relation 'patients' eingefügt. <br>
* [Link zum Code AGE](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=hZ-oHcNziqC2) <br>

**Pseudonymisierung** <br>
Die Pseudonymisierung findet vorerst in der Relation 'patients' statt. Dabei wird jeder 'Id' der Patienten eine individuelle fortlaufende Nummer zugeordnet. Der Spaltenname ist 'RHC_PSEUDONYM'. Diese Spalte stellt von nun an den Index in allen Relationen dar, die in den folgenden Schritten erstellt werden. <br>

* [Link zum Code RHC_PSEUDONYM](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=O788JFWG51i-)
 
**Schlüsseltabelle** - als csv in drive??? <br>
Anhand der Pseudonymisierung wird eine Schlüsseltabelle erstellt die neben der 'Id' der Patienten auch das Pseudonym als Index enthält. Mittels der Schlüsseltabelle ist es für die Verantwortlichen möglich auch die Pseudonymisierung der Patienten wieder rückgängig zu machen, um zum Beispiel zur Faktentabelle neue Daten hinzuzufügen. 

|Relation Quelldatenbank |IndexNummer Schlüsselattribut |Pseudonym |Relation Data Warehouse|
|---|---|---|---|
|patients |Id |RHC_PSEUDONYM |rhcpat_df |
|conditions |PATIENT |RHC_PSEUDONYM |rhccon_df |
|medication |PATIENT |RHC_PSEUDONYM |rhcmed_df |
|encounters |Id |RHC_PSEUDONYM |rhcenc_df |

* [Link zum Code der Schlüsseltabelle](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=beqWQfYh4sDX)

Als nächstes wird aus dem 'START'- und 'STOP'-Datum in der 'encounters' Relation die 'BEHANDLUNGSDAUER' berechnet. <br>
* [Link zum Code BEHANDLUNGSDAUER](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=HGkKKv1uim5G) <br>

Nach dem selben Schem wird aus dem 'START'- und 'STOP'-Datum in der 'conditions' Relation die 'ERKRANKUNGSDAUER' berechnet. <br>
* [Link zum Code ERKRANKUNGSDAUER](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=alBizb9m16By)


# Vereinigung (Load) der Relationen 'rhcpat_df', 'rhccon_df', 'rhcmed_df' und 'rhcenc_df'
Nach der Transformation werden die vier Relationen 'rhcpat_df', 'rhccon_df', 'rhcmed_df' und 'rhcenc_df' aus den Dimensionstabellen in der Faktentabelle vereinigt.

* [Link zum Code Vereinigung der Relationen](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=z3FN0qX3jmul)

## Darstellung der Zusammenführung von Daten im ETL-Prozess

```mermaid
---
title: Zusammenführung der Daten im ETL-Prozess
---
classDiagram 
  anonym_rehealthco <|-- Asthma
  anonym_rehealthco <|-- Covid19
  anonym_rehealthco <|-- Metabolic_Syndrom_Disease

  anonym_rhcpat <|-- anonym_rehealthco
  
  anonym_rhcpat : Faktentabelle - csv
  anonym_rhcpat : Zusammenfassung benötigter Infos()
  anonym_rhcpat : der Dimensionstabellen() 
  anonym_rhcpat : aus anonym_rehealtco()

  anonym_rehealthco : Relationen
  anonym_rehealthco : rhcpat_df()
  anonym_rehealthco : rhccon_df()
  anonym_rehealthco : rhcmed_df()
  anonym_rehealthco : rhcenc_df()
  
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


# Anonymisierung (Extract)
Bei der Anonymisierung wird eine Auswahl an Spalten aus der Faktentabelle getroffen, die für die Beantwortung der Fragestellung notwendig sind. Dabei ist es besonders wichtig, dass alle Spalten die die Anonymität der Patienten gefährden entfernt werden. Zurück bleibt die bereinigte Faktentabelle aufgrund welcher die statistische Auswertung erfolgt.

* [Link zur Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-ReHealthCo)
* [Link zu Attributen die im Zuge der Anonymisierung entfernt werden](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Anonymisiertung-(Extraction))


# Transitive Abhängigkeiten
In der Dimensionstabelle [WH_conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_conditions) ist 'Description' von 'Code' transitiv abhängig. <br>
In der Dimensionstabelle [WH_medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_medication) ist 'Description' von 'Code' 
und 'ReasonDescription' von 'ReasonCode' transitiv abhängig. <br>
