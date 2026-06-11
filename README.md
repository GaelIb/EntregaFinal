# EntregaFinal

Predicción del Comportamiento de Acciones con Random Forest
Descripción

Este proyecto utiliza técnicas de Machine Learning para predecir si el precio de cierre de una acción aumentará o disminuirá al día siguiente. Para el análisis se emplean datos históricos de Apple (AAPL) obtenidos desde Yahoo Finance.

Se realiza un proceso de ingeniería de características financieras, entrenamiento de un modelo Random Forest y evaluación de su desempeño mediante distintas métricas de clasificación.

#Objetivos
Obtener datos históricos de una acción.
Generar variables derivadas del comportamiento del mercado.
Entrenar un modelo de clasificación basado en Random Forest.
Optimizar hiperparámetros mediante GridSearchCV.
Evaluar la capacidad predictiva del modelo.

#Tecnologías utilizadas
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
Yahoo Finance (yfinance)
Variables utilizadas

Además de los precios de apertura, cierre, máximo, mínimo y volumen, se generaron variables como:
Rendimientos diarios y acumulados.
Medias móviles.
Volatilidad.
Cambios en volumen.
Rangos de precio.
Relación entre el precio y sus medias móviles.
Modelo

Se utilizó un Random Forest Classifier optimizado mediante búsqueda de hiperparámetros utilizando validación cruzada para series de tiempo.

Evaluación

El modelo fue evaluado mediante:

Accuracy
Precision
Recall
F1-Score
ROC-AUC
Matriz de confusión
Resultados

Los resultados permiten analizar qué tan bien el modelo identifica los movimientos diarios del precio de la acción y cuáles variables tienen mayor influencia en las predicciones.

Ejecución

Instalar las dependencias necesarias:

pip install pandas numpy matplotlib seaborn scikit-learn yfinance

Ejecutar el archivo principal:

python proyecto_financiero.py

El programa descargará los datos, entrenará el modelo y mostrará las métricas y gráficas generadas.
