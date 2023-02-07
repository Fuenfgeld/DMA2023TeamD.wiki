### conditions

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Index | Index Name | Index Typ | Foreign Key constraint | Link zur verbundenen Tabellen |
|---| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |------------------------------ |
| | Start | Date <br>(`YYYY-MM-DD`) | Datum, an dem die Krankheit diagnostiziert wurde|
| | Stop | Date (`YYYY-MM-DD`) | ggf. Datum, an dem die Krankheit behoben wurde|
| :old_key: | Patient | UUID | Fremdschlüssel zur Tabelle Patients |
| | Code | String | Diagnosen Code aus SNOMED-CT |
| | Description | String | Beschreibung der Erkrankung|