### medication

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Index | Index Name | Index Typ | Foreign Key constraint | Link zur verbundenen Tabellen |
|---| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |------------------------------ |
| :old_key: | Patient | UUID |Fremdschlüssel zum Patienten |
| | Code | String | Medikationscode von RxNorm. |
| | Description | String |Beschreibung der Medikation |
| | TotalCost | Numeric | Die Gesamtkosten des Rezepts, einschließlich aller eingelöster Rezepte |
| | ReasonCode | String | Diagnoseschlüssel aus SNOMED-CT, der angibt, warum dieses Medikament verschrieben wurde |
| | ReasonDescription | String | Beschreibung des Codes der Verschreibungsursache|
