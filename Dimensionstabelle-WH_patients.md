### patients
|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Quellrelation + Link | Quelle |
|---|---|---|---|---|---|
|🔑| RHC_PSEUDONYM | INTEGER | Primärschlüssel. Unique Identifier des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|Id|
|| AGE | INTEGER | Geburtstag des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|DEATHDATE - BIRTHDATE|
|| ALIVE | INTEGER | Todestag des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|DEATHDATE (NULL)|
||GENDER |STRING| Geschlecht. M" ist männlich, "F" ist weiblich.|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|GENDER|
||HEALTHCARE_EXPENSES| INTEGER| Die gesamten Lebenszeitkosten der Gesundheitsfürsorge für den Patienten (d. h. was der Patient bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_EXPENSES|
||HEALTHCARE_COVERAGE| INTEGER| Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den Kostenträgern übernommen wurden (d. h. was die Versicherungsgesellschaft bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_COVERAGE|

|| Bezeichnung| Datentyp| Inhaltsbeschreibung| Quellrelation (+Link)| Ursprüngliche Bezeichnung|
|---|---|---|---|---|---|
|🔑| RHC_PSEUDONYM |INTEGER| Primärschlüssel. Pseudonym für den Unique Identifier des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|Id|
|| GENDER_PAT |STRING| Geschlecht. M" ist männlich, "F" ist weiblich.|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|GENDER|
|| HEALTHCARE_EXPENSES_PAT |INTEGER| Die gesamten Lebenszeitkosten der Gesundheitsfürsorge für den Patienten (d. h. was der Patient bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_EXPENSES|
|| HEALTHCARE_COVERAGE_PAT |INTEGER| Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den Kostenträgern übernommen wurden (d. h. was die Versicherungsgesellschaft bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_COVERAGE|
|| LEBENDIG |INTEGER| Ist der Patient tot (0) oder lebendig (1) |[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|DEATHDATE|
|| AGE |INTEGER| Alter des Patienten |[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|DEATHDATE minus BIRTHDATE|
||-| Date <br>(`YYYY-MM-DD`) | Geburtstag des Patienten - Quelle für AGE |[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|BIRTHDATE|
||-| Date <br>(`YYYY-MM-DD`) | Todestag des Patienten - Quelle für AGE und LEBENDIG |[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|DEATHDATE|
|?| HEALTHCARE_COVERAGE_PAT |INTEGER| Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den Kostenträgern übernommen wurden (d. h. was die Versicherungsgesellschaft bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_COVERAGE|