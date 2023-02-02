### SQL-Statments
_dictionary key: name of table, values: sql query to create table_
```
sql_table = {}

```
_sql query to create observations table_
```
sql_table["observations"] = """CREATE TABLE IF NOT EXISTS observations (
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

                       );"""
```
[Link to Code](fehlt zu sql text file)

### Spalten
Die Tabelle enthält die folgenden Spalten:

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Index | Index Name | Index Typ | Foreign Key constraint | Link zur verbundenen Tabellen |
|---| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |------------------------------ |
| | Date | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | The date and time the observation was performed. |
| :old_key: | Patient | UUID | Fremdschlüssel zu patients |
| :old_key: | Encounter | UUID | Fremdschlüssel Begegnung zu denen die Beobachtung gemacht wurde |
| | Category | String | Observation category. |
| | Code | String | Observation or Lab code from LOINC |
| | Description | String | Description of the observation or lab. |
| | Value | String | The recorded value of the observation. |
| | Units | String | The units of measure for the value. |
| | Type | String | The datatype of `Value`: `text` or `numeric` |


***

## Indexe (noch in Bearbeitung):

**COVID19**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_name" ; medications - PATIENT - Indexname "idx_patname_medications"; procedures - PATIENT - Indexname "idx_patname_procedures"; observations - PATIENT - Indexname "idx_patname_observations"; conditions - PATIENT - Indexname "idx_patname_conditions"

