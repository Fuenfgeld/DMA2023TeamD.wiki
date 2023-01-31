#6 [Datenmodell](https://github.com/Fuenfgeld/DMA2023TeamD/issues/6)



ReHealthCo ist ein Data Management Projekt zu Studienzwecken basierend auf synthetischen Patientendaten, die mit Hilfe von [Synthea](https://synthetichealth.github.io/synthea/) erzeugt wurden (Walonoski et al. 2017).

Zunächst wird eine leere **ReHealthCo-Projektdatenbank** angelegt. 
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
https://github.com/Fuenfgeld/DMA2023TeamD/blob/4e1d1218d618a9066fbefd52b145768759104d11/ReHealthCo.ipynb?short_path=856dabc#L159-L174


Zur Herstellung eines **Stammdatensatz** werden daraufhin Daten der Tabellen gleicher Relationsschemata (patients, medications, procedures, observations, conditions) aus den Synthea-Modulen **COVID19**, **Asthma** und  **metabolic_syndrome_disease**    zusammengeführt in der ReHealthCo-Projektdatenbank.


[rehealthco befüllen](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/ReHealthCo.ipynb#scrollTo=8rZy6v1iRZFC&line=15&uniqifier=1)https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/ReHealthCo.ipynb#scrollTo=8rZy6v1iRZFC&line=1&uniqifier=1









* ## Datenbankschema
Als  werden die folgenden äquivalent aufgebauten Datenbanken kombiniert:
COVID-19 , Asthma und Metabolic-Syndrom

![DW_Schema](https://user-images.githubusercontent.com/122606103/213944251-0f2036ec-29f5-437b-8122-147c5890b860.png)

Exemplarisch zeigt die folgende Abbildung das **Datenbankschema** der Datenbank COVID-19

![Datenbankschema_Rohdatenbank drawio](https://user-images.githubusercontent.com/122606103/213943566-ad06108a-e5db-4a29-ad08-e732f5d1be7d.png)

