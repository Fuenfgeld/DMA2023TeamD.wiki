### Spalten
Die **Tabelle Conditions** enthält die folgenden Spalten:

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Index | Index Name | Index Typ | Foreign Key constraint | Link zur verbundenen Tabellen |
|---| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |------------------------------ |
| | Start | Date <br>(`YYYY-MM-DD`) | Datum, an dem die Krankheit diagnostiziert wurde|
| | Stop | Date (`YYYY-MM-DD`) | ggf. Datum, an dem die Krankheit behoben wurde|
| :old_key: | Patient | UUID | Fremdschlüssel zur Tabelle Patients |
| :old_key: | Encounter | UUID | Fremdschlüssel für die Begegnung, bei der die Krankheit diagnostiziert wurde (Tabelle Encounters)  |
| | Code | STRING | Diagnosen Code aus SNOMED-CT |
| | Description | STRING | Beschreibung der Erkrankung|

### SQL-Statements zur Herstellung der Tabelle Conditions in der Rohdatenbank

### Link zum Code, der die Relation Conditions aus den Datenbank Asthma Covid19 und Metabolic_Syndrom_Disease einließt
* [Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Rohdatenbank.ipynb#scrollTo=VfM3ll_Wats7)