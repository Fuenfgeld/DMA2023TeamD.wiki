## Übersicht über die Stichprobe:

**Im gereinigten Datensatz sind Daten zu 3036 Patientinnen und Patienten eingeschlossen.**

### Übersicht der **missing values** über den gesamten Datensatz:
![image](https://user-images.githubusercontent.com/122606103/219951681-d45c382f-784d-49a4-9a1b-a97b74976c9a.png)


### Weitere Auswertungen die den Datensatz beschreiben (deskriptiv):
 * [Absolute Häufigkeit der Diagnosen im Datensatz](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Absolute-H%C3%A4ufigkeit-der-Diagnosen-im-Datensatz)
 * [Geschlechtsverteilung](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Geschlechtsverteilung)
 * [lebenden zu den verstorbenen Patienten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Verh%C3%A4ltnis-der-lebenden-zu-den-verstorbenen-Patienten-im-Datensatz) 
 * [Behandlungskosten über das Alter](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Behandlungskosten-%C3%BCber-das-Alter)
 * [Kosten für Medikamente je Alter](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Kosten-f%C3%BCr-Medikamente-je-Alter)
 * [Kombinierte Korrelationen aller Parameter](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Kombinierte-Korrelationen-aller-Parameter)

### Das Vorhersagemodell 
Nach eingehender Betrachtung der Daten und der Ergebnisse wurden mit Unterstützung von [scikit-learn](https://scikit-learn.org/stable/tutorial/machine_learning_map/index.html) passende Machine learning modelle ausgewählt. Diese Modelle wurden, nach [Training](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Prediction.ipynb#scrollTo=jMTuBEG-pzAt&line=3&uniqifier=1) auf Testdaten, auf [Prediktionsdaten](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Prediction.ipynb#scrollTo=C6x-nXvhzTkw&line=2&uniqifier=1) angewendet. Abschließend wurde das vorhergesagte Ergebnis mit den Originaldaten [verglichen](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Prediction.ipynb#scrollTo=C6x-nXvhzTkw&line=2&uniqifier=1) und beurteilt wie sehr der vorhergesagte Wert vom Originalwert abweicht.

Für unsere Daten haben wir uns für die scikit-learn-estimators ["LinearRegression"](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html), ["ElasticNet"](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.ElasticNet.html) und ["RandomForestRegressor"](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html) entschieden.

Das Vorhersagemodell hat beispielsweise ergeben, dass es für einen Mann im Alter von 40 Jhren mit einer Erkrankungsdiagnose zu 75% wahrscheinlich ist, dass er ca. 500.000$ Gesundheitskosten aufwenden muß. Für eine Frau gleichen Alters wären es ca. 750.000 $.

[Codelink](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Prediction.ipynb#scrollTo=Ca-1Et3QXc9D)
