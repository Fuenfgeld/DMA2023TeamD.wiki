### SQL-Statments
_dictionary key: name of table, values: sql query to create table_
```
sql_table = {}

```
_sql query to create patients table_
```
sql_table["patients"] = """CREATE TABLE IF NOT EXISTS patients (
                           Id STRING PRIMARY KEY,
                           BIRTHDATE DATE,
                           DEATHDATE DATE,
                           SSN STRING,
                           DRIVERS STRING,
                           PASSPORT STRING,
                           PREFIX STRING,
                           FIRST STRING,
                           LAST STRING,
                           SUFFIX STRING,
                           MAIDEN STRING,
                           MARITAL STRING,
                           RACE STRING,
                           ETHNICITY STRING,
                           GENDER STRING,
                           BIRTHPLACE STRING,
                           ADDRESS STRING,
                           CITY STRING,
                           STATE STRING,
                           COUNTRY STRING,
                           ZIP STRING,
                           LAT INTEGER,
                           LON INTEGER,
                           HEALTHCARE_EXPENSES INTEGER,
                           HEALTHCARE_COVERAGE INTEGER
                       );"""

```
[Link to Code](fehlt zu sql text file)

### Spalten
Die Tabelle enthält die folgenden Spalten:

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Index | Index Name | Index Typ | Foreign Key constraint | Link zur verbundenen Tabellen |
|---| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |------------------------------ |
|🔑| Id |STRING|Unique Identifier des Patienten| ||| PRIMARY KEY||
|| BIRTHDATE| DATE| Geburtstag des Patienten|||||
||DEATHDATE| DATE| Todestag des Patienten|||||
||SSN |STRING| Nummer der Social security |||||
||DRIVERS |STRING|Führerscheinnummer|||||
||PASSPORT |STRING| Passnummer|||||
||PREFIX |STRING| Namenspräfix, z. B. "Herr", "Frau", "Dr." usw.|||||
||FIRST |STRING| Vorname|||||
||LAST |STRING| Nachname|||||
||SUFFIX |STRING|
||MAIDEN |STRING|
||MARITAL |STRING||
||RACE |STRING|
||ETHNICITY |STRING|
||GENDER |STRING|
||BIRTHPLACE |STRING|
||ADDRESS |STRING|
||CITY |STRING|
||STATE |STRING|
||COUNTRY |STRING|
||ZIP |STRING|
||LAT |INTEGER|
||LON |INTEGER|
||HEALTHCARE_EXPENSES| INTEGER|
||HEALTHCARE_COVERAGE| INTEGER| 

# Patients
| | Column Name | Data Type | Required? | Description |
|-|-------------|-----------|-----------|-------------|
| :key: | Id | UUID | `true` | Primary Key. Unique Identifier of the patient. |
| | BirthDate | Date (`YYYY-MM-DD`) | `true` | The date the patient was born. |
| | DeathDate | Date (`YYYY-MM-DD`) | `false` | The date the patient died. |
| | SSN | String | `true` | Patient Social Security identifier. |
| | Drivers | String | `false` | Patient Drivers License identifier. |
| | Passport | String | `false` | Patient Passport identifier. |
| | Prefix | String | `false` | Name prefix, such as `Mr.`, `Mrs.`, `Dr.`, etc. |
| | First | String | `true` | First name of the patient. |
| | Last | String | `true` | Last or surname of the patient. |
| | Suffix | String | `false` | Name suffix, such as `PhD`, `MD`, `JD`, etc. |
| | Maiden | String | `false` | Maiden name of the patient. |
| | Marital | String | `false` | Marital Status. `M` is married, `S` is single. Currently no support for divorce (`D`) or widowing (`W`) |
| | Race | String | `true` | Description of the patient's primary race. |
| | Ethnicity | String | `true` | Description of the patient's primary ethnicity. |
| | Gender | String | `true` | Gender. `M` is male, `F` is female. |
| | BirthPlace | String | `true` | Name of the town where the patient was born. |
| | Address | String | `true` | Patient's street address without commas or newlines. |
| | City | String | `true` | Patient's address city. |
| | State | String | `true` | Patient's address state. |
| | County | String | `false` | Patient's address county. |
| | Zip | String | `false` | Patient's zip code. |
| | Lat | Numeric | `false` | Latitude of Patient's address. |
| | Lon | Numeric | `false` | Longitude of Patient's address. |
| | Healthcare_Expenses | Numeric | `true` | The total lifetime cost of healthcare to the patient (i.e. what the patient paid). |
| | Healthcare_Coverage | Numeric | `true` | The total lifetime cost of healthcare services that were covered by Payers (i.e. what the insurance company paid). |
| | Income | Numeric | `true` | Annual income for the Patient |



***

## Indexe (noch in Bearbeitung):

**COVID19**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_name" ; medications - PATIENT - Indexname "idx_patname_medications"; procedures - PATIENT - Indexname "idx_patname_procedures"; observations - PATIENT - Indexname "idx_patname_observations"; conditions - PATIENT - Indexname "idx_patname_conditions"

