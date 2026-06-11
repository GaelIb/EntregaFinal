# Entrega Final

## Proyectos de clasificación con Random Forest

Este repositorio contiene dos proyectos de Machine Learning desarrollados en Python. Ambos utilizan modelos de clasificación con **Random Forest** para predecir una variable objetivo a partir de datos procesados e ingeniería de características.

Los proyectos incluidos son:

1. **Predicción financiera:** predice si el precio de cierre de una acción subirá o bajará al día siguiente.
2. **Predicción de infidelidades:** predice si una persona reportó o no haber tenido affairs a partir de variables personales y de contexto del conjunto de datos `Fair` de `statsmodels`.

---

## Estructura del proyecto

```text
EntregaFinal/
│
├── proyecto_financiero.py
├── proyecto_infidelidades(1).py
└── README.md
```

---

# 1. Proyecto financiero

## Descripción

Este proyecto utiliza técnicas de Machine Learning para predecir si el precio de cierre de una acción aumentará o disminuirá al día siguiente. Para el análisis se usan datos históricos de **Apple (AAPL)** obtenidos desde Yahoo Finance mediante la librería `yfinance`.

El flujo general del proyecto incluye descarga de datos, visualización, creación de la variable objetivo, ingeniería de características financieras, entrenamiento de un modelo Random Forest, optimización de hiperparámetros y evaluación del desempeño del modelo.

## Objetivo

Predecir si el precio de cierre del día siguiente será mayor que el precio de cierre actual.

La variable objetivo se define así:

```python
Target = 1  # Si el cierre de mañana es mayor al cierre de hoy
Target = 0  # Si el cierre de mañana no es mayor al cierre de hoy
```

## Variables utilizadas

Además de las variables originales descargadas de Yahoo Finance, se generan variables derivadas para mejorar el aprendizaje del modelo.

Variables originales:

- Open
- High
- Low
- Close
- Volume

Variables creadas:

- Return_1d
- Return_3d
- Return_5d
- MA_5
- MA_10
- MA_20
- Volatility_5
- Volatility_10
- Volume_Change
- High_Low_Range
- Close_Open_Range
- Close_MA5_Ratio
- Close_MA20_Ratio

## Modelo utilizado

Se utiliza un modelo **Random Forest Classifier**. Para encontrar la mejor combinación de hiperparámetros se aplica **GridSearchCV** con **TimeSeriesSplit**, respetando el orden temporal de los datos financieros.

Hiperparámetros evaluados:

- n_estimators
- max_depth
- min_samples_split
- min_samples_leaf

## Evaluación

El modelo se evalúa con las siguientes métricas:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Reporte de clasificación
- Matriz de confusión

También se generan visualizaciones como:

- Precio de cierre histórico
- Distribución de rendimientos diarios
- Distribución de la variable objetivo
- Importancia de características
- Comparación entre valores reales y predichos
- Visualización de un árbol del Random Forest

---

# 2. Proyecto de infidelidades

## Descripción

Este proyecto utiliza el conjunto de datos `Fair` incluido en `statsmodels`. El objetivo es construir un modelo de clasificación que prediga si una persona reportó haber tenido affairs o no.

El flujo del proyecto incluye carga del dataset, análisis exploratorio, creación de la variable objetivo, ingeniería de características, transformación de variables categóricas, entrenamiento de un Random Forest, búsqueda de hiperparámetros y evaluación del modelo.

## Objetivo

Predecir si una persona pertenece a la clase **Affairs** o **No affairs**.

La variable objetivo se define así:

```python
Target = 1  # Si affairs > 0
Target = 0  # Si affairs = 0
```

## Variables utilizadas

El proyecto utiliza las variables originales del dataset `Fair` y además genera nuevas variables para complementar el análisis.

Variables creadas:

- Years_Married_Per_Age
- Children_Per_Year_Married
- SameOccupation

También se convierten variables categóricas mediante `pd.get_dummies`, específicamente:

- occupation
- occupation_husb

Después de la transformación, todas las variables predictoras se usan para entrenar el modelo, excepto `affairs` y `Target`.

## Modelo utilizado

Se utiliza un modelo **Random Forest Classifier**. La optimización de hiperparámetros se realiza mediante **GridSearchCV** con validación cruzada de 3 particiones.

Hiperparámetros evaluados:

- n_estimators
- max_depth
- min_samples_split
- min_samples_leaf

## Evaluación

El modelo se evalúa con las siguientes métricas:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Reporte de clasificación
- Matriz de confusión

Además, el proyecto analiza:

- Importancia de variables del Random Forest
- Árbol con mejor desempeño dentro del bosque
- Características del árbol ganador
- Importancia de variables del árbol ganador
- Comparación entre valores reales y predichos

---

# Tecnologías utilizadas

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Statsmodels
- Yahoo Finance / yfinance

---

# Instalación

Instalar las dependencias necesarias:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn statsmodels yfinance
```

---

# Ejecución

Para ejecutar el proyecto financiero:

```bash
python proyecto_financiero.py
```

Para ejecutar el proyecto de infidelidades:

```bash
python "proyecto_infidelidades(1).py"
```

Nota: el proyecto financiero requiere conexión a internet porque descarga datos históricos con `yfinance`.

---

# Resultados esperados

Al ejecutar los archivos, los programas muestran en consola:

- Información general del dataset
- Tamaño de los conjuntos de entrenamiento y prueba
- Mejores hiperparámetros encontrados
- Métricas de evaluación
- Reporte de clasificación
- Importancia de variables

También se generan distintas gráficas para interpretar el comportamiento de los datos y el desempeño de los modelos.

---

# Conclusión

Ambos proyectos aplican un flujo completo de Machine Learning supervisado para problemas de clasificación. El proyecto financiero trabaja con una serie de tiempo y por eso usa una separación temporal de los datos. El proyecto de infidelidades trabaja con un dataset tabular y utiliza una separación estratificada para mantener la proporción de clases.

En los dos casos, Random Forest permite evaluar el desempeño predictivo del modelo y analizar qué variables tienen mayor influencia en las predicciones.
