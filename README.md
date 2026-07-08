🚖 Predicción de Demanda de Taxis
Descripción del proyecto

Este proyecto desarrolla un modelo de aprendizaje automático para predecir la cantidad de pedidos de taxis durante la siguiente hora utilizando datos históricos de una empresa de transporte.

El objetivo es ayudar a la empresa a anticipar la demanda y atraer más conductores durante las horas de mayor actividad.

La métrica de evaluación utilizada fue la Raíz del Error Cuadrático Medio (RMSE), donde el objetivo del proyecto era obtener un valor menor a 48 en el conjunto de prueba.

Objetivos
Analizar el comportamiento temporal de los pedidos de taxis.
Remuestrear los datos en intervalos de una hora.
Crear variables temporales para mejorar la capacidad predictiva.
Entrenar distintos modelos de Machine Learning.
Comparar el desempeño de cada modelo mediante RMSE.
Seleccionar el mejor modelo para realizar predicciones.
Tecnologías utilizadas
Python
Pandas
NumPy
Matplotlib
Scikit-learn
Flujo de trabajo
Carga y exploración del conjunto de datos.
Conversión de la fecha al formato datetime.
Remuestreo de los datos por hora.
Análisis exploratorio de la serie temporal.
Ingeniería de características:
Hora
Día de la semana
Mes
Variables rezagadas (Lag Features)
Promedios móviles (Rolling Mean)
División de los datos respetando el orden temporal.
Entrenamiento y optimización de diferentes modelos.
Evaluación mediante RMSE.
Selección del mejor modelo.
Modelos evaluados
Regresión Lineal
Random Forest Regressor
Gradient Boosting Regressor
Resultados
Modelo	RMSE
Regresión Lineal	45.83
Random Forest	44.01
Gradient Boosting	41.76

El modelo Gradient Boosting obtuvo el mejor desempeño, superando el requisito del proyecto (RMSE < 48).

Conclusiones

Los modelos basados en árboles obtuvieron mejores resultados que la Regresión Lineal al capturar relaciones no lineales y patrones temporales presentes en la serie de tiempo.

La Regresión Lineal presentó el mayor error, mostrando limitaciones para representar la complejidad de los datos.
Random Forest mejoró significativamente la precisión gracias a su combinación de múltiples árboles de decisión.
Gradient Boosting obtuvo el menor RMSE (41.76), convirtiéndose en el modelo más preciso para este problema al corregir de manera secuencial los errores de los árboles anteriores.

En conclusión, Gradient Boosting fue seleccionado como el modelo final al cumplir ampliamente con el objetivo del proyecto y proporcionar las predicciones más precisas.

Estructura del proyecto
📁 Taxi-Demand-Prediction
│
├── notebooks/
│   └── Taxi_Demand_Prediction.ipynb
│
├── datasets/
│   └── taxi.csv
│
├── README.md
└── requirements.txt
Autor

Eduardo Camarena León

Data Analyst
Junior Data Scientist
Python | SQL | Machine Learning | Time Series# Pedidos_de_taxis_en_aeropuertos
