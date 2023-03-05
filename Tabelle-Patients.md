<br></br>
Die **Tabelle Patients** enthält die Stammdaten zu den im Behandlungszentrum behandelten Patient:innen. Im einzelnen wurden die folgenden Werte zusammengestellt:

### Spalten
|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung |  Link zur verbundenen Tabellen |Index | Index Name | Index Typ |
|---| ------------ | -------- | ------------------- | ----- |------------| --------- |----------------------- |
|🔑| Id |UUID| Primärschlüssel. Unique Identifier des Patienten| ||| ||
|| BIRTHDATE| Date <br>(`YYYY-MM-DD`) | Geburtstag des Patienten|||||
||DEATHDATE| Date <br>(`YYYY-MM-DD`) | Todestag des Patienten|||||
||SSN |STRING| Social security Nummer |||||
||DRIVERS |STRING| Führerscheinnummer|||||
||PASSPORT |STRING| Passnummer|||||
||PREFIX |STRING| Namenspräfix, z. B. "Herr", "Frau", "Dr." usw.|||||
||FIRST |STRING| Vorname||x| idx_contacts_name | string |
||LAST |STRING| Nachname||x| idx_contacts_name | string |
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
||LAT |NUMERIC| Breitengrad der Adresse des Patienten |||||
||LON |NUMERIC| Längengrad der Adresse des Patienten|||||
||HEALTHCARE_EXPENSES|NUMERIC| Die gesamten Lebenszeitkosten der Gesundheitsfürsorge für den Patienten (d. h. was der Patient bezahlt hat) |||||
||HEALTHCARE_COVERAGE|NUMERIC| Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den Kostenträgern übernommen wurden (d. h. was die Versicherungsgesellschaft bezahlt hat) ||||||

### SQL-Statments zur Herstellung einer Patients Tabelle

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
### Link zum Code, der die Relation Conditions aus den Datenbank Asthma Covid19 und Metabolic_Syndrom_Disease einließt
* [Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Rohdatenbank.ipynb#scrollTo=1iMcFG-majPK)

