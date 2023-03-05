### Spalten
Die **Tabelle Medications** enthält die folgenden Spalten:

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Index | Index Name | Index Typ | Foreign Key constraint | Link zur verbundenen Tabellen |
|---| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |------------------------------ |
| | START | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) |Datum und Uhrzeit der Verschreibung des Medikaments. |
| | STOP | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | ggf. Datum und Uhrzeit der Beendigung der Verschreibung |
| :old_key: | PATIENT | UUID |Fremdschlüssel zum Patienten |
| :old_key: | PAYER | UUID | Fremdschlüssel zum Bezahler |
| :old_key: | ENCOUNTER | UUID | Fremdschlüssel zur Begegnung, bei der das Medikament verschrieben wurde.| 
| | CODE | String | Medikationscode von RxNorm. |
| | DESCRIPTION | String |Beschreibung der Medikation |
| | BASE_COST | Numeric | Die Einzelkosten des Medikaments|
| | PAYER_COVERAGE | Numeric | Der vom Bezahler übernommene oder erstattete Betrag |
| | DISPENSES | Numeric | Die Anzahl der Einlösungen des Rezepts |
| | TOTALCOST | Numeric | Die Gesamtkosten des Rezepts, einschließlich aller eingelöster Rezepte |
| | REASONCODE | String | Diagnoseschlüssel aus SNOMED-CT, der angibt, warum dieses Medikament verschrieben wurde |
| | RESASONDESCRIPTION | String | Beschreibung des Codes der Verschreibungsursache|


### SQL-Statements zur Herstellung der Tabelle Medication in der Rohdatenbank

### Link zum Code, der die Relation Medication aus den Datenbank Asthma Covid19 und Metabolic_Syndrom_Disease einließt
* [Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Rohdatenbank.ipynb#scrollTo=lWYbSmp_bZ-_)