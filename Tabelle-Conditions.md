### Spalten
Die **Tabelle Conditions** enthält die folgenden Spalten:

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Index | Index Name | Index Typ | Foreign Key constraint | Link zur verbundenen Tabellen |
|---| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |------------------------------ |
| | Start | Date <br>(`YYYY-MM-DD`) | Datum, an dem die Krankheit diagnostiziert wurde|
| | Stop | Date (`YYYY-MM-DD`) | ggf. Datum, an dem die Krankheit behoben wurde|
| :old_key: | Patient | UUID | Fremdschlüssel zur Tabelle Patients |
| :old_key: | Encounter | UUID | Fremdschlüssel für die Begegnung, bei der die Krankheit diagnostiziert wurde (Tabelle Encounters)  |
| | Code | String | Diagnosen Code aus SNOMED-CT |
| | Description | String | Beschreibung der Erkrankung|

### SQL-Statements zur Herstellung der Tabelle Conditions in der Rohdatenbank
[Link zum Code](---)