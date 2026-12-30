# 🏠 Predicción de Precios de Viviendas con Regresión Lineal

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-437861?style=for-the-badge&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-6A7282?style=for-the-badge&logo=seaborn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-0054A6?style=for-the-badge&logo=scipy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-B85C00?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

Proyecto realizado durante las prácticas de **Análisis de Datos en Oasis Infobyte**.

## 🎯 Objetivo
Construir y evaluar un modelo de regresión lineal que prediga el precio de una vivienda a partir de su área, ubicación, habitaciones, antigüedad y otras características.

## 📌 Resultado principal
**Con este dataset no es posible predecir el precio.** El modelo obtuvo un R² de -0.0067 y no superó a la estrategia de predecir siempre el precio promedio. Las pruebas estadísticas y los modelos Ridge y Lasso apuntan a la misma causa: las características casi no contienen información sobre el precio.

El valor del proyecto está en **detectarlo, comprobarlo y comunicarlo** antes de que el modelo se use para tomar decisiones.

## 📁 Dataset
`House Price Prediction Dataset.csv`: **2,000 viviendas** con 10 columnas, sin valores nulos ni duplicados. Fuente: Kaggle.

| Columna | Descripción |
|---|---|
| Id | Identificador de la vivienda |
| Area | Superficie (el archivo no indica la unidad) |
| Bedrooms | Número de habitaciones |
| Bathrooms | Número de baños |
| Floors | Número de pisos |
| YearBuilt | Año de construcción |
| Location | Ubicación: Downtown, Suburban, Urban o Rural |
| Condition | Estado: Excellent, Good, Fair o Poor |
| Garage | Si tiene garaje: Yes o No |
| Price | Precio, la variable objetivo (el archivo no indica la moneda) |

El resultado de la preparación, `house_prices_procesado.csv`, contiene 12 características numéricas y el precio. Incluye la variable **Antiguedad** y las categorías codificadas con One-Hot Encoding.

## 🔍 Contenido del proyecto
1. Análisis exploratorio: calidad de los datos, estadísticas y distribución del precio
2. Selección de características con correlación de Pearson, ANOVA y corrección de Bonferroni
3. Preparación: valores faltantes y One-Hot Encoding
4. División 80/20 y entrenamiento de la regresión lineal
5. Evaluación con MSE, RMSE y R² frente a un modelo base
6. Diagnóstico: precios reales y predichos, residuos y significancia de los coeficientes
7. Comparación con Ridge y Lasso, usando validación cruzada

## 📊 Resultados

Métricas en las 400 viviendas de prueba:

| Modelo | RMSE | R² |
|---|---|---|
| Regresión lineal | 279,860 | -0.0067 |
| Ridge | 278,982 | -0.0004 |
| Lasso | 279,024 | -0.0007 |
| Modelo base (precio promedio) | 279,024 | -0.0007 |

## 🧭 Cómo se llegó a la conclusión

**Ninguna característica se relaciona con el precio.** La correlación más alta es la del número de pisos, con solo 0.06. El área, que suele ser determinante en un mercado real, tiene una correlación de 0.00.

![Mapa de calor de correlación](imagenes/06_mapa_correlacion.png)

**El modelo predice casi lo mismo para todas las viviendas.** Los precios reales van de 51,082 a 999,656, pero las predicciones se quedan entre 462,858 y 601,890. Los puntos forman una franja horizontal en lugar de seguir la diagonal.

![Precios reales frente a precios predichos](imagenes/07_reales_vs_predichos.png)

**Los coeficientes no son concluyentes.** Solo el intervalo de confianza de Floors excluye el 0, y no supera la corrección de Bonferroni. Además, algunos signos contradicen la lógica del mercado, como que más baños reduzcan el precio.

![Impacto de cada característica](imagenes/09_impacto_coeficientes.png)

**Lasso descartó las 12 características.** Al elegir la penalización con validación cruzada, llevó todos los coeficientes a 0 y se redujo a predecir el promedio.

## 💡 Recomendaciones
1. **No usar este modelo** para fijar precios ni para tomar decisiones de inversión.
2. **Repetir el análisis con transacciones inmobiliarias reales**, usando este notebook como punto de partida.
3. **Verificar el origen y la calidad de los datos** antes de invertir en modelos más complejos.

## ⚠️ Limitaciones
- El precio se distribuye de forma casi uniforme y no se relaciona con las características. Esto sugiere que los datos podrían ser **sintéticos**, aunque no se pudo confirmar.
- El dataset no indica la moneda ni la unidad del área.
- Solo se evaluaron modelos lineales en el notebook.

## ▶️ Cómo ejecutar el proyecto
```bash
git clone https://github.com/abraham232425/Proyectos-Oasis-Infobyte.git
cd Proyectos-Oasis-Infobyte/Proyecto_Prediccion_Precios_Viviendas
pip install -r requirements.txt
jupyter notebook Proyecto_Prediccion_Precios_Viviendas.ipynb
```

## 📂 Estructura
```
Proyecto_Prediccion_Precios_Viviendas/
├── Proyecto_Prediccion_Precios_Viviendas.ipynb   # Notebook con todo el proyecto
├── House Price Prediction Dataset.csv            # Dataset original
├── house_prices_procesado.csv                    # Dataset preparado para el modelo
├── requirements.txt                              # Librerías necesarias
├── imagenes/                                     # Gráficas exportadas del notebook
└── README.md
```

---
👤 **Abraham Gómez** · [GitHub](https://github.com/abraham232425) · [LinkedIn](https://www.linkedin.com/in/abraham-gomez-rangel)
