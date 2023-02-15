### patients
|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Quellrelation + Link | Ursprüngliche Bezeichnung |
|---|---|---|---|---|---|
|🔑| RHC_PSEUDONYM | INTEGER | Primärschlüssel. Unique Identifier des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|Id|
|| AGE | INTEGER | Geburtstag des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|BIRTHDATE|
|| LEBENDIG (0 oder 1 tot oder lebend) | INTEGER | Todestag des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|DEATHDATE|
||GENDER |STRING| Geschlecht. M" ist männlich, "F" ist weiblich.|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|GENDER|
||HEALTHCARE_EXPENSES| INTEGER| Die gesamten Lebenszeitkosten der Gesundheitsfürsorge für den Patienten (d. h. was der Patient bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_EXPENSES|
||HEALTHCARE_COVERAGE| INTEGER| Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den Kostenträgern übernommen wurden (d. h. was die Versicherungsgesellschaft bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_COVERAGE|