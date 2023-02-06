#6 [Datenmodell](https://github.com/Fuenfgeld/DMA2023TeamD/issues/6)

# ReHealthCo verwendete Quelldaten (Rohdaten)


ReHealthCo ist ein Data Management Projekt zu Studienzwecken. Es wird auszugsweise die Datenumgebung eines Behandlungszentrums ("Gesundheitszentrum") simuliert mit Hilfe synthetischer Patientendaten , die unter der Verwendung von [Synthea](https://synthetichealth.github.io/synthea/) erzeugt wurden (Walonoski et al. 2017).

Zur Herstellung eines **Stammdatensatz** in einer Rohdatenbank werden Daten der Tabellen gleicher Relationsschemata ([[Patients]], [[Conditions]], [[Medications]], [[Encounters]]) aus den Synthea-Modulen **COVID19**, **Asthma** und  **metabolic_syndrome_disease** aufgenommen. 

![Kombination der Module](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Diagramme/DW_Schema.png)

## Datenbankschema
Exemplarisch wird hier das Relationsschema für die COVID 19 Datenbank gezeigt:
 
@Sabine muss korrigiert werden
![Datenbankschema ReHealthCo-Projektdatenbank](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Diagramme/Datenbankschema_ReHealthCo.jpg)

## Code zur Herstellung der Rohdatenbank hier verlinken @Sabine
## Eine ausführliche Beschreibung der Stammdaten findet sich unter folgendem Link:
[Stammdaten im ReHealthCo Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Stammdaten-im-ReHealth-Data-Warehouse)

***
ab hier entweder löschen oder auf andere Seiten verschieben
***

Zunächst wird eine leere **ReHealthCo-Projektdatenbank** angelegt, im Weiteren als Data Warehouse bezeichnet. 
```
  {
      "cell_type": "code",
      "source": [
        "# create a temporary empty rhc_database in the memory\n",
        "rhc_db = f\"{material_path}/source_dbs/rehealthco.db\"\n",
        "rhc_conn = create_connection(rhc_db)\n",
        "rhc_cur = rhc_conn.cursor()\n",
        "print(\"Database connection is successfully\")"
      ],
      "metadata": {
        "id": "Etsz1N7Qp7zz"
      },
      "execution_count": null,
      "outputs": []
    },
```
[Link to Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/ReHealthCo.ipynb#scrollTo=Etsz1N7Qp7zz&line=1&uniqifier=1)



 
```mermaid
---
title: ReHealthCo
---
classDiagram
  ReHealthCo <|-- Asthma
  ReHealthCo <|-- Covid19
  ReHealthCo <|-- Metabolic_Syndrom_Disease

  note for ReHealthCo "Sammlung ausgewählter .csv files\naus Asthma, Covid19 und\nMetabolic_Syndrom_Disease"

  ReHealthCo : Relationen
  ReHealthCo : astpat_df()
  ReHealthCo : astcon_df()
  ReHealthCo : astobs_df()
  ReHealthCo : astmed_df()
  ReHealthCo : astpro_df()
  ReHealthCo : covpat_df()
  ReHealthCo : covcon_df()
  ReHealthCo : covobs_df()
  ReHealthCo : covmed_df()
  ReHealthCo : covpro_df()
  ReHealthCo : metpat_df()
  ReHealthCo : metcon_df()
  ReHealthCo : metobs_df()
  ReHealthCo : metmed_df()
  ReHealthCo : metpro_df()

  Asthma : Relationen
  Asthma : patients.csv as astpat_df()
  Asthma : conditions.csv as astcon_df()
  Asthma : observations.csv as astobs_df()
  Asthma : medication.csv as astmed_df()
  Asthma : procedures.csv as astpro_df()

  Covid19 : Relationen 
  Covid19 : patients.csv covpat_df()
  Covid19 : conditions.csv as covcon_df()
  Covid19 : observations.csv as covobs_df()
  Covid19 : medication.csv as covmed_df()
  Covid19 : procedures.csv as covpro_df()

  Metabolic_Syndrom_Disease : Relationen 
  Metabolic_Syndrom_Disease : patients.csv as metpat_df()
  Metabolic_Syndrom_Disease : conditions.csv as metcon_df()
  Metabolic_Syndrom_Disease : observations.csv as metobs_df()
  Metabolic_Syndrom_Disease : medication.csv as metmed_df()
  Metabolic_Syndrom_Disease : procedures.csv as metpro_df()
```

Auf Ebene der Tabellen wird dies durch Kopieren der Datensets pro gewähltem Modul und Einfügen in das **ReHaelthCo Data Warehouse** erreicht:

```# Get connections to the databases 
# von asthma nach rehealthco
def copy_table(rhc_conn, ast_cur, rhc_cur, table_name):
  ast_cur.execute(f'SELECT * FROM {table_name}')
  output = ast_cur.fetchall()   # Returns the results as a list.
  # Insert those contents into another table.
  for row in output:
      rowlen = len(row)
      repstring = ""
      for i in range(rowlen -1):
        repstring += "?,"
      repstring += "?"
      rhc_cur.execute(f'INSERT INTO {table_name} VALUES ({repstring})', row)
  # Cleanup
  rhc_conn.commit()
```

[Link to code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/ReHealthCo.ipynb#scrollTo=8rZy6v1iRZFC&line=15&uniqifier=1)

[Link to Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/ReHealthCo.ipynb#scrollTo=MRvMREOeW4tb&line=1&uniqifier=1)



```mermaid
---
title: Warehouse ReHealthCo
---

erDiagram
  patients |o--o{ conditions : has
  patients |o--o{ procedures : has
  patients |o--o{ medication : has
  patients |o--o{ observations : has


  patients {
    string ID-KEY
    date Birthdate
    date Deathdate
    string SSN
    string DRIVERS
    string PASSPORT
    string PREFIX
    string FIRST
    string LAST
    string SUFFIX
    string MAIDEN
    string SSN
    string MARITAL
    string RACE
    string ETHNICITY
    string GENDER
    string BIRTHPLACE
    string ADRESS
    string CITY
    string STATE
    string COUNTRY
    string ZIP 
    int LAT
    int LON
    int HEALTHCARE_EXPANSES
    int HEALTHCARE_COVERAGE
  }

  conditions {
    date START
    date STOP
    string PATIENT-FOREIGN-KEY 
    string PAYER
    string ENCOUNTER
    string CODE
    string DESCRIPTION
  }
  
  observations {
    date DATE
    string PATIENT-FOREIGN-KEY
    string ENCOUNTER
    string CODE
    string DESCRIPTION
    string VALUE
    string UNITS
    string TYPE
  }

  medication {
    date START
    date STOP
    string PATIENT-FOREIGN-KEY 
    string PAYER
    string ENCOUNTER
    string CODE
    string DESCRIPTION
    int BASE_COST
    int PAYER_COVERAGE
    int DISPENSES
    int TOTALCOST
    string REASONCODE
    string REASONDESCRIPTION
  }

  procedures {
    date DATE
    string PATIENT-FOREIGN-KEY
    string ENCOUNTER
    string CODE
    string DESCRIPTION
    int BASE_COST
    string REASONCODE
    string REASONDESCRIPTION
  }
```

```mermaid
---
title: Warehouse ReHealthCo
---

erDiagram
  patients |o--o{ conditions : has
  patients |o--o{ medication : has
  patients |o--o{ encounters : has
 
  patients {
    string ID-KEY-psy
    date Birthdate-psy
    date Deathdate-psy
    string GENDER
    int HEALTHCARE_EXPANSES
    int HEALTHCARE_COVERAGE
  }

  conditions {
    date START
    date STOP
    string PATIENT-FOREIGN-KEY-psy
    string CODE
    string DESCRIPTION
  }
  
  medication {
    string PATIENT-FOREIGN-KEY-psy
    string CODE
    string DESCRIPTION
    int TOTALCOST
    string REASONCODE
    string REASONDESCRIPTION
  }

encounters {
    string Patient
    string Encounterclass
  }
```
Rausgenommen: <br>
medication:
*    date START
*    date STOP
*    string PAYER
*    string ENCOUNTER
*    int BASE_COST
*    int PAYER_COVERAGE
*    int DISPENSES <br>
conditions:
*    string ENCOUNTER
*    string PAYER <br>
observations wird entfernt:
*    string PATIENT-FOREIGN-KEY-psy
*    string CODE(LOINC)
*    string DESCRIPTION
*    date DATE
*    string ENCOUNTER
*    string VALUE
*    string UNITS
*    string TYPE <br>
procedures wird entfernt:
*    date DATE
*    string PATIENT-FOREIGN-KEY-psy
*    string ENCOUNTER
*    string CODE
*    string DESCRIPTION
*    int BASE_COST
*    string REASONCODE
*    string REASONDESCRIPTION <br>
encounters:
*    UUID ID    
*    date Start
*    date Stop  
*    UUID organization
*    UUID provider
*    UUID payer
*    string Code
*    string Description
*    numeric Base_Encounter_Cost
*    numeric Total_Claim_Cost
*    Payer_Coverage
*    string ReasonCode
*    string ReasonDescription <br>
