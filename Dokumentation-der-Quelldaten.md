#6 [Datenmodell](https://github.com/Fuenfgeld/DMA2023TeamD/issues/6)

# ReHaelthCo Data Warehouses


ReHealthCo ist ein Data Management Projekt zu Studienzwecken basierend auf synthetischen Patientendaten, die mit Hilfe von [Synthea](https://synthetichealth.github.io/synthea/) erzeugt wurden (Walonoski et al. 2017).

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


Zur Herstellung eines **Stammdatensatz** im Data Warehouse werden daraufhin Daten der Tabellen gleicher Relationsschemata (patients, medications, procedures, observations, conditions) aus den Synthea-Modulen **COVID19**, **Asthma** und  **metabolic_syndrome_disease**    zusammengeführt in der ReHealthCo-Projektdatenbank.

![Kombination der Module](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Diagramme/DW_Schema.png)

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

# Datenbankschema
Schematische Darstellung des **ReHaelthCo Data Warehouses**:

![Datenbankschema ReHealthCo-Projektdatenbank](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Diagramme/Datenbankschema_ReHealthCo.jpg)

# Beschreibung der Stammdaten 
unter [Stammdaten im ReHealthCo Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Stammdaten-im-ReHealth-Data-Warehouse)