### Spalten
Die **Tabelle Medications** enthält die folgenden Spalten:

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Index | Index Name | Index Typ | Foreign Key constraint | Link zur verbundenen Tabellen |
|---| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |------------------------------ |
| | Start | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) |Datum und Uhrzeit der Verschreibung des Medikaments. |
| | Stop | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | ggf. Datum und Uhrzeit der Beendigung der Verschreibung |
| :old_key: | Patient | UUID |Fremdschlüssel zum Patienten |
| :old_key: | Payer | UUID | Fremdschlüssel zum Bezahler |
| :old_key: | Encounter | UUID | Fremdschlüssel zur Begegnung, bei der das Medikament verschrieben wurde.| 
| | Code | String | Medikationscode von RxNorm. |
| | Description | String |Beschreibung der Medikation |
| | Base_Cost | Numeric | Die Einzelkosten des Medikaments|
| | Payer_Coverage | Numeric | Der vom Bezahler übernommene oder erstattete Betrag |
| | Dispenses | Numeric | Die Anzahl der Einlösungen des Rezepts |
| | TotalCost | Numeric | Die Gesamtkosten des Rezepts, einschließlich aller eingelöster Rezepte |
| | ReasonCode | String | Diagnoseschlüssel aus SNOMED-CT, der angibt, warum dieses Medikament verschrieben wurde |
| | ReasonDescription | String | Beschreibung des Codes der Verschreibungsursache|


### SQL-Statements zur Herstellung der Tabelle Medication in der Rohdatenbank

### Link zum Code, der die Relation Medication aus den Datenbank Asthma Covid19 und Metabolic_Syndrom_Disease einließt
* [Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Rohdatenbank.ipynb#scrollTo=lWYbSmp_bZ-_)