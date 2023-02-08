[#50](https://github.com/Fuenfgeld/DMA2023TeamD/issues/50)

Anhand des ETL-Prozesses werden die Quelldaten in einer Datenbank zusammengeführt. Innerhalb der ausgewählten Relationen werden Attribute ausgewählt, die für die Beantwortung der Fragestellung benötigt werden. Dabei werden alle Attribute pseudonymisiert, die benötigt werden und auf private Patientendaten schließen lassen. Außerdem werden alle Daten ausgeschlossen (anonymisiert), die die Anonymität der Patienten gefährden und nicht für die Beantwortung der Hypothese benötigt werden. 
<p>Für den ETL-Prozess wurden folgende Relationen aus den Quelldaten für relevant erachtet:</p>

* [patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)
* [conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)
* [medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Medications)
* [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) 

<p>Die Relationen nach der Pseudonymisierung sind hier aufgelistet:</p>

* [WH_patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_patients)
* [WH_conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_conditions)
* [WH_medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_medication)
* [WH_encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-WH_encounters) 

# Pseudonymisierung
In den folgenden Tabellen werden alle Attribute aus den Relationen der Quelldaten: 'patients', 'conditions', 'medication' und 'encounters'
die anonymisiert oder pseudonymisiert werden aufgelistet. 
<p> Hier die Links zu den Tabellen: </p>

* [Anonymisiert](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Anonymisiert)
* [Pseudonymisiert](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Pseudonymisiert) 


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
Geburtsdatum zu Alter <br>
Todestag zu Alter zum Zeitpunkt des Todes