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
||SUFFIX |STRING| Namenszusatz, z. B. PhD, MD, JD, usw.|||||
||MAIDEN |STRING| Mädchenname der Patientin|||||
||MARITAL |STRING| Familienstand. M" ist verheiratet, "S" ist ledig. Derzeit keine Unterstützung für Scheidung (`D`) oder Verwitwung (`W`)||||
||RACE |STRING| Beschreibung der Hauptrasse des Patienten|||||
||ETHNICITY |STRING| Beschreibung der primären ethnischen Zugehörigkeit des Patienten
||GENDER |STRING| Geschlecht. M" ist männlich, "F" ist weiblich. 
||BIRTHPLACE |STRING| Geburtsort |||||
||ADDRESS |STRING| Adresse des Patienten ohne Kommas oder Zeilenumbrüche|||||
||CITY |STRING| Wohnort ||||
||STATE |STRING| Staat des Wohnortes|||||
||COUNTRY |STRING| Land des Wohnortes |||||
||ZIP |STRING| POSTLEITZAHL||||||
||LAT |INTEGER| Breitengrad der Adresse des Patienten |||||
||LON |INTEGER| Längengrad der Adresse des Patienten|||||
||HEALTHCARE_EXPENSES| INTEGER| Die gesamten Lebenszeitkosten der Gesundheitsfürsorge für den Patienten (d. h. was der Patient bezahlt hat) |||||
||HEALTHCARE_COVERAGE| INTEGER| Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den Kostenträgern übernommen wurden (d. h. was die Versicherungsgesellschaft bezahlt hat) ||||||




***

## Indexe (noch in Bearbeitung):

**COVID19**: patients - FIRST, LAST - Indexname (für beide Spalten) "idx_contacts_name" ; medications - PATIENT - Indexname "idx_patname_medications"; procedures - PATIENT - Indexname "idx_patname_procedures"; observations - PATIENT - Indexname "idx_patname_observations"; conditions - PATIENT - Indexname "idx_patname_conditions"

