# CC219-TP-TF-2026-2-CC92 – Detección de phishing en correos en español (SpaPhish)

**Curso:** CC219 Aplicaciones de Data Science – UPC, sección 4894 (profesor Richard Fernando Fernandez Vasquez)

**Integrantes**
- Ariatna Ximena Bravo Torres (U20241C593)
- Mijhail Jean Pierre Quispe Llancay (U20241C515)

## Objetivo
Clasificar correos electrónicos en español como legítimos (0) o phishing (1) a partir de su texto, comparando Bag of Words, TF-IDF y embeddings con Naive Bayes, regresión logística, SVM lineal y Random Forest, y evaluando cuánto dependen los resultados de los sesgos del dataset.

## Dataset
SpaPhish (Mendeley Data, versión 3): 1,395 correos y 47 columnas (664 legítimos y 731 phishing), con etiqueta manual y anotación de principios de persuasión. DOI: 10.17632/hz2d6gz7pc.3 – Licencia CC BY 4.0.
- `data/Spaphish dataset - DiB.csv`: dataset original.
- `data/spaphish_preparado.csv`: dataset final con texto normalizado (spaCy) y variables numéricas.

## Código
`code/TF_DataScience.ipynb`: carga, EDA, preprocesamiento, modelización, controles de sesgo y resultados. Requiere `spacy` y los modelos `es_core_news_sm` y `es_core_news_md`.

## Conclusiones
La SVM lineal con TF-IDF fue la mejor en partición aleatoria (accuracy 0.953, F1 0.954, recall de phishing 0.932), aunque varios modelos quedan muy cerca. Con partición por fecha el recall de phishing cae a 0.56–0.66, por lo que el principal sesgo es temporal. Trabajo futuro: Sentence Transformers/BETO, datos más recientes y de contexto peruano, evaluación temporal.

## Licencia
Dataset bajo CC BY 4.0 (Bustio-Martínez et al., 2026). Código del proyecto con fines académicos.

## Explicabilidad
El cuaderno incluye una sección con LIME (explicación de casos), análisis de errores de la SVM y permutation importance de las variables numéricas.
