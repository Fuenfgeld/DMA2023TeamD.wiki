#6 [Datenmodell](https://github.com/Fuenfgeld/DMA2023TeamD/issues/6)



ReHealthCo ist ein Data Management Projekt zu Studienzwecken basierend auf synthetischen Patientendaten, die mit Hilfe von [Synthea](https://synthetichealth.github.io/synthea/) erzeugt wurden (Walonoski et al. 2017).

Zunächst wird eine leere **ReHealthCo-Projektdatenbank** angelegt. 
```
https://github.com/Fuenfgeld/DMA2023TeamD/blob/4e1d1218d618a9066fbefd52b145768759104d11/ReHealthCo.ipynb?short_path=856dabc#L159-L174

```


Zur Herstellung eines **Stammdatensatz** werden daraufhin Daten aus den Synthea-Modulen : 
**COVID19**, **Asthma** und  **metabolic_syndrome_disease** kombiniert und die Daten in Tabellen gleicher Relationsschemata (patients, medications, procedures, observations, conditions) zusammengeführt. 



> **COVID19** mit den folgenden Tabellen: patients, medications, procedures, observations, conditions

> **Asthma** mit den folgenden Tabellen: patients, medications, procedures, observations, conditions

> **metabolic_syndrome_disease** mit den folgenden Tabellen: patients, medications, procedures, observations, conditions


* ## Datenbankschema
Als  werden die folgenden äquivalent aufgebauten Datenbanken kombiniert:
COVID-19 , Asthma und Metabolic-Syndrom

![DW_Schema](https://user-images.githubusercontent.com/122606103/213944251-0f2036ec-29f5-437b-8122-147c5890b860.png)

Exemplarisch zeigt die folgende Abbildung das **Datenbankschema** der Datenbank COVID-19

![Datenbankschema_Rohdatenbank drawio](https://user-images.githubusercontent.com/122606103/213943566-ad06108a-e5db-4a29-ad08-e732f5d1be7d.png)

