### SQL-Statments
<del>_dictionary key: name of table, values: sql query to create table_</del>

### _Zunächst vorhandene Tabellen löschen_

```
DROP TABLE IF EXISTS patients; 

DROP TABLE IF EXISTS conditions; 

DROP TABLE IF EXISTS medications; 

DROP TABLE IF EXISTS procedures; 

DROP TABLE IF EXISTS observations;
```

<del>sql_table = {}<del>


### _sql query to create observations table_
```
CREATE TABLE IF NOT EXISTS observations (
                           DATE DATE,
                           PATIENT STRING,
                           ENCOUNTER STRING,
                           CODE STRING,
                           DESCRIPTION STRING,
                           VALUE STRING,
                           UNITS STRING,
                           TYPE STRING,
                           FOREIGN KEY (PATIENT)
                              REFERENCES patients (Id) 
                       );
```
[Link zum Textfile](https://drive.google.com/drive/folders/1tJWdd-nsDHzCD2q87734VLgJ7ZX5l5We)

### Spalten
Die Tabelle enthält die folgenden Spalten:

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Index | Index Name | Index Typ | Foreign Key constraint | Link zur verbundenen Tabellen |
|---| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |------------------------------ |
| | Date | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | The date and time the observation was performed. |
| :old_key: | Patient | UUID | Fremdschlüssel zu patients | x | idx_patname_observations| string | was ist das? | [Link zur Tabelle patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/patients)|
| | Encounter | UUID | Begegnung zu denen die Beobachtung gemacht wurde |
| | Category | String | Beobachtungskategorie |
| | Code | String | Beobachtungs- oder Labor Code (Loinc)|
| | Description | String | Beschreibung der Beobachtung oder des Labortests |
| | Value | String | Wert der Beobachtung |
| | Units | String | Messeinheit des Beobachtungswertes |
| | Type | String | Datentyp des Messwertes: 'textuell`' oder 'numerisch'|