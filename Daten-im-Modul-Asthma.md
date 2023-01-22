 enthalten sind folgenden Tabellen: 
## patients 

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

### Spalten
Die Tabelle enthält die folgenden Spalten:

| Bezeichnung  | Datentyp | Inhaltsbeschreibung | Index | Index Name | Index Typ | Foreign Key constraint | Link zur verbundenen Tabellen |
| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |------------------------------ |
| Content Cell | Content  | Content Cell        | Conte |Content Cel |Content Ce |Content Ce              | Content Ce                    |
| Content Cell  | Content Cell  |

## medications 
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

### Spalten
Die Tabelle enthält die folgenden Spalten:

| Bezeichnung  | Datentyp | Inhaltsbeschreibung | Index | Index Name | Index Typ | Foreign Key constraint | Link zur verbundenen Tabellen |
| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |------------------------------ |
| Content Cell | Content  | Content Cell        | Conte |Content Cel |Content Ce |Content Ce              | Content Ce                    |
| Content Cell  | Content Cell  |

## procedures 



## observations 


## conditions


***
noch zu verarbeitende Infos

Index

**Asthma**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_asthma_name" ; medications - PATIENT - Indexname "idx_patname_asthma_medications"; procedures - PATIENT - Indexname "idx_patname_asthma_procedures"; observations - PATIENT - Indexname "idx_patname_asthma_observations"; conditions - PATIENT - Indexname "idx_patname_asthma_conditions"
