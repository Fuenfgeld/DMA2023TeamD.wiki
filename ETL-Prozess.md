[#50](https://github.com/Fuenfgeld/DMA2023TeamD/issues/50)

ETL steht für Extraktion, Transformation sowie Laden und wird genutzt um Daten aus verschiedenen Quellen in eine Datenbank zu laden und aufzuarbeiten. Anhand des ETL-Prozesses werden die Quelldaten in einer Datenbank zusammengeführt. Innerhalb der ausgewählten Relationen werden Attribute ausgewählt, die für die Beantwortung der Fragestellung benötigt werden. Dabei werden alle Attribute pseudonymisiert, die benötigt werden und auf private Patientendaten schließen lassen. Außerdem werden alle Daten ausgeschlossen, die die Anonymität der Patienten gefährden und nicht der Beantwortung der Hypothese dienen. Ergänzend erfolgte eine Umbenennung der Attribute mit Anfügen eines Suffix, um auch nach Tabellenvereinigung die Ursprungstabelle identifizieren zu können.

Der gesamte Code der den ETL-Prozess durchführt, befindet sich hier:

* [ReHealthCo_ETL.ipynb](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb)

Für den ETL-Prozess wurden folgende Relationen aus den Quelldaten für relevant erachtet:

* [patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)
* [conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)
* [medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Medications)
* [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) 

Die transformierten Dimensionstabellen befindet sich hier:

* [Dimensionstabelle rhcpat_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcpat_df)
* [Dimensionstabelle rhccon_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhccon_df)
* [Dimensionstabelle rhcmed_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcmed_df)
* [Dimensionstabelle rhcenc_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcenc_df)


# Transformation
Bei dem Transformationsschritt werden die Daten aufgearbeitet um die Fragestelle möglichst genau zu beantworten. Dies erfolgt in den nächsten Schritten:

Zunächst wurden die Pandas DataFrames 'rhcpat_df', 'rhccon_df', rhcmed_df' und 'rhcenc_df' erstellt und im Erstellungsprozess mit den csv-Rohdaten 'rhcpat_df.csv', 'rhccon_df.csv', rhcmed_df.csv' und 'rhcenc_df.csv' der kombinierten Tabellen aus dem Schritt "Rohdatenbank" befüllt.

Die folgenden Transformationsschritte erfolgen unter der Verwendung der Pandas DataFrames.

Im ersten Schritt wird das Geschlecht des Patienten in der Spalte 'GENDER' von einem String in ein Integer umgewandelt. Dazu wird F (female) zu 1 und M (male) zu 0.

* [Link zum Code GENDER](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb#scrollTo=3rF_QCN60eIN)

In der Relation 'patients' wird während der Transformation die Spalte 'LEBENDIG' eingefügt. Dabei erhalten alle Patienten mit einem Todesdatum die Zahl 0 und alle Patienten ohne Todesdatum die Zahl 1. <br>
* [Link zum Code LEBENDIG](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=qtfq5OYq3uxu) <br>

Im nächsten Schritt wird das Geburtsdatum in das Alter des Patienten umgerechnet. Dazu wird zu allen Patienten, die noch kein Todesdatum haben der heutige Tag als Todesdatum definiert, um aus der Differenz zwischen dem Todesdatum und dem Geburtsdatum das Alter auszurechnen. Das Alter wird mit dem Namen 'AGE' in die Relation 'patients' eingefügt. <br>
* [Link zum Code AGE](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=hZ-oHcNziqC2) <br>

**Pseudonymisierung** <br>
Die Pseudonymisierung findet vorerst in der Relation 'patients' statt. Dabei wird jeder 'Id' der Patienten eine individuelle fortlaufende Nummer zugeordnet, die in der Spalte 'RHC_PSEUDONYM' aufgezählt werden. Die Erstellung dieser Spalte erfolgt durch Umbenennung der Index-Spalte in 'RHC-PSEUDONYM' und Erstellung eines neuen Index. <br>

* [Link zum Code RHC_PSEUDONYM](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=O788JFWG51i-)
 
**Schlüsseltabelle** - als csv in drive??? <br>
Im Schritt der Pseudonymisierung wird eine Schlüsseltabelle erstellt. Gleichsam des vorangegangenen Schrittes wird 'Id' wird der Index in 'RHC-PSEUDONYM' umbenannt und ein neuer Index erstellt. Mittels der Schlüsseltabelle ist es für die Verantwortlichen möglich auch die Pseudonymisierung der Patienten wieder rückgängig zu machen, um zum Beispiel zur Faktentabelle neue Daten hinzuzufügen. 

|Relation Quelldatenbank |IndexNummer Schlüsselattribut |Pseudonym |Relation Data Warehouse|
|---|---|---|---|
|patients |Id |RHC_PSEUDONYM |rhcpat_df |
|conditions |PATIENT |RHC_PSEUDONYM |rhccon_df |
|medication |PATIENT |RHC_PSEUDONYM |rhcmed_df |
|encounters |PATIENT |RHC_PSEUDONYM |rhcenc_df |

* [Link zum Code der Schlüsseltabelle](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=beqWQfYh4sDX)

Als nächstes wird aus dem 'START'- und 'STOP'-Datum in der 'encounters' Relation die 'BEHANDLUNGSDAUER' berechnet. <br>
* [Link zum Code BEHANDLUNGSDAUER](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=HGkKKv1uim5G) <br>

Nach dem selben Schem wird aus dem 'START'- und 'STOP'-Datum in der 'conditions' Relation die Erkrankungsdauer ('CONDITIONSDAUER') berechnet. <br>
* [Link zum Code CONDITIONSDAUER](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=alBizb9m16By)

Ergänzend erfolgte die Anhängung eines Suffix (_PAT/_CON/_MED/_ENC) um auch nach Tabellenvereinigung die Ursprungstabelle identifizieren zu können.
* [Link zum Code Anhängen eines Suffix](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=alBizb9m16By)


# Vereinigung (Laden) der Relationen 'rhcpat_df', 'rhccon_df', 'rhcmed_df' und 'rhcenc_df'
Nach der Transformation werden die vier Relationen 'rhcpat_df', 'rhccon_df', 'rhcmed_df' und 'rhcenc_df' aus den Dimensionstabellen in der Faktentabelle 'rhc_vereinall_df' vereinigt.

* [Link zum Code Vereinigung der Relationen](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb#scrollTo=B90jtn3lIMSn&line=1&uniqifier=1)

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


# Extraktion
Bei der Extraktion wird eine Auswahl an Spalten aus der Faktentabelle getroffen, die für die Beantwortung der Fragestellung notwendig sind. Dabei ist es besonders wichtig, dass alle Spalten die die Anonymität der Patienten gefährden entfernt werden. Zurück bleibt die bereinigte Faktentabelle aufgrund welcher die statistische Auswertung erfolgt.

* [Link zu den Metadaten der Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-anonym_rhcpat.csv)
* [Link zu Attributen die im Zuge der Extraktion entfernt werden](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Daten-die-bei-der-Extraktion-entfernt-werden)



## Ausgabe der Faktentabelle sowie der Schlüsseltabelle als csv-Datei
Abschließend wird das transformierte DataFrame 'anonym_rhcpat_df" als 'anonym_rhcpat.csv' und im G-Drive Ordner abgelegt. Gleichsam erfolgte die Ablage des DataFrames der Schlüsseltabelle 'rhcpat_schluesseltabelleidx_df' als 'rhc_keytbl.csv', wobei hier nur die Spalten "RHC_PSEUDONYM", "Id" übertragen werden.
* [Link zur Ablage der Fakten- und Schlüsseltabelle](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb#scrollTo=Qx80WLv-G1nP&line=1&uniqifier=1)