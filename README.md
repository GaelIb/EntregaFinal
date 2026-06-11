# EntregaFinal

Este repositorio contiene dos experimentos de Machine Learning usando Random Forest:

1. Predicción del comportamiento de acciones.
2. Predicción de infidelidades en matrimonios.

---

# Proyecto financiero

Predicción del Comportamiento de Acciones con Random Forest

Descripción

Este proyecto utiliza técnicas de Machine Learning para predecir si el precio de cierre de una acción aumentará o disminuirá al día siguiente. Para el análisis se emplean datos históricos de Apple (AAPL) obtenidos desde Yahoo Finance.

Se realiza un proceso de ingeniería de características financieras, entrenamiento de un modelo Random Forest y evaluación de su desempeño mediante distintas métricas de clasificación.

# Objetivos

Obtener datos históricos de una acción.
Generar variables derivadas del comportamiento del mercado.
Entrenar un modelo de clasificación basado en Random Forest.
Optimizar hiperparámetros mediante GridSearchCV.
Evaluar la capacidad predictiva del modelo.

# Tecnologías utilizadas

Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
Yahoo Finance (yfinance)

# Variables utilizadas

Además de los precios de apertura, cierre, máximo, mínimo y volumen, se generaron variables como:
Rendimientos diarios y acumulados.
Medias móviles.
Volatilidad.
Cambios en volumen.
Rangos de precio.
Relación entre el precio y sus medias móviles.

# Modelo

Se utilizó un Random Forest Classifier optimizado mediante búsqueda de hiperparámetros utilizando validación cruzada para series de tiempo.

# Evaluación

El modelo fue evaluado mediante:

Accuracy
Precision
Recall
F1-Score
ROC-AUC
Matriz de confusión

# Resultados

Los resultados permiten analizar qué tan bien el modelo identifica los movimientos diarios del precio de la acción y cuáles variables tienen mayor influencia en las predicciones.

# Ejecución

Instalar las dependencias necesarias:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn yfinance
```

Ejecutar el archivo principal:

```bash
python proyecto_financiero.py
```

El programa descargará los datos, entrenará el modelo y mostrará las métricas y gráficas generadas.

---

# Proyecto de matrimonios

Predicción de Infidelidades con Random Forest

Descripción

Este proyecto utiliza técnicas de Machine Learning para predecir si una persona tuvo o no una infidelidad. Para el análisis se emplea el dataset Fair de statsmodels.

Se realiza limpieza de datos, creación de nuevas variables, entrenamiento de un modelo Random Forest y evaluación del desempeño con métricas de clasificación.

# Objetivos

Cargar el dataset de matrimonios.
Crear una variable objetivo a partir de la columna affairs.
Generar variables adicionales relacionadas con edad, años de matrimonio, hijos y ocupación.
Entrenar un modelo de clasificación basado en Random Forest.
Optimizar hiperparámetros mediante GridSearchCV.
Evaluar la capacidad predictiva del modelo.

# Tecnologías utilizadas

Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
Statsmodels

# Variables utilizadas

Se utilizaron variables del dataset como edad, años de matrimonio, hijos, educación, religión, satisfacción matrimonial y ocupaciones.
También se crearon variables como:
Años de matrimonio entre edad.
Hijos por año de matrimonio.
Si la ocupación de la persona coincide con la de su pareja.

# Modelo

Se utilizó un Random Forest Classifier optimizado mediante GridSearchCV.

# Evaluación

El modelo fue evaluado mediante:

Accuracy
Precision
Recall
F1-Score
ROC-AUC
Matriz de confusión

# Resultados

Los resultados permiten analizar qué variables influyen más en la predicción y qué tan bien el modelo clasifica los casos con y sin infidelidad.

# Ejecución

Instalar las dependencias necesarias:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels
```

Ejecutar el archivo principal:

```bash
python proyecto_infidelidades\(1\).py
```

El programa cargará los datos, entrenará el modelo y mostrará las métricas y gráficas generadas.
