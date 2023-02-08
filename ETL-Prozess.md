[#50](https://github.com/Fuenfgeld/DMA2023TeamD/issues/50)

Anhand des ETL-Prozesses werden die Quelldaten in einer Datenbank zusammengeführt. Innerhalb der ausgewählten Relationen werden Attribute ausgewählt, die für die Beantwortung der Fragestellung benötigt werden. Dabei werden alle Attribute pseudonymisiert, die benötigt werden und auf private Patientendaten schließen lassen. Außerdem werden alle Daten ausgeschlossen (anonymisiert), die die Anonymität der Patienten gefährden und nicht für die Beantwortung der Hypothese benötigt werden. 
<p>Für den ETL-Prozess wurden folgende Relationen aus den Quelldaten für relevant erachtet:</p>

* [patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)
* [conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)
* [medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Medications)
* [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) 

<p>Die Relationen nach der Pseudonymisierung sind hier aufgelistet:</p>

* [WH_patients](---)
* [WH_conditions](---)
* [WH_medication](---)
* [WH_encounters](---) 

# Pseudonymisierung
Im folgenden werden alle Attribute aus den Relationen der Quelldaten:
* [patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)
* [conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)
* [medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Medications)
* [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) 
<p> die aus ausgeschlossen oder pseudonymisiert werden aufgelistet. </p>

## Anonymisiert
|**Relation**|**Attribut**|
|---|---|
|_patients_|SSN|
|patients|DRIVERS|
|patients|PASSPORT|
|patients|PREFIX|
|patients|FIRST|
|patients|LAST|
|patients|SUFFIX|
|patients|MAIDEN|
|patients|MARITAL|
|patients|RACE|
|patients|ETHNICITY|
|patients|BIRTHPLACE|
|patients|ADRESS|
|patients|CITY|
|patients|STATE|
|patients|COUNTRY|
|patients|ZIP|
|patients|LAT|
|patients|LON|
|_conditions_|ENCOUNTER|
|conditions|PAYER|
|_medication_|START|
|medication|STOP|
|medication|PAYER|
|medication|ENCOUNTER|
|medication|BASE_COST|
|medication|PAYER_COVERAGE|
|medication|DISPENSES|
|_encounters_|ID|
|encounters|START|
|encounters|STOP|
|encounters|ORGANZATION|
|encounters|PROVIDER|
|encounters|PAYER|
|encounters|CODE|
|encounters|DESCRIPTION|
|encounters|BASE_ENCOUNTER_COST|
|encounters|TOTAL_CLAIM_COST|
|encounters|PAYER_COVERAGE|
|encounters|REASONCODE|
|encounters|REASONDESCRIPTION|

## Pseudonymisiert
|**Relation**|**Attribut**|**Pseudonym**|
|---|---|---|
|patients|ID|?|
|patients|BIRTHDATE|AGE|
|patients|DEATHDATE|AGE_DEATHDATE|
|conditions|PATIENT|?|
|medication|PATIENT|?|
|encounters|PATIENT|?|

# Schlüsseltabelle
Aus den vier Relationen wird der jeweilige Schlüssel aufgeführt. Der Fremdschlüssel auf die Relation patients in den Relationen conditions, medication und encounters entspricht jeweils dem Schlüssel.

|Relation|Schlüsselattribut| 
|---|---|
|patients|?|
|conditions|?|
|medication|?|
|encounters|?|

# Transitive Abhängigkeiten

In der Dimensionstabelle [WH_conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_conditions) ist 'Description' von 'Code' transitiv abhängig. <br>
In der Dimensionstabelle [WH_medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_medication) ist 'Description' von 'Code' 
und 'ReasonDescription' von 'ReasonCode' transitiv abhängig. <br>

# Transformation
Geburtsdatum zu Alter
Todestag zu Alter zum Zeitpunkt des Todes