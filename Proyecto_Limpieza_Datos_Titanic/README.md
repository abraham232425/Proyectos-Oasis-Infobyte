# 🧹 Limpieza de Datos: Titanic

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-437861?style=for-the-badge&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-6A7282?style=for-the-badge&logo=seaborn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

Proyecto realizado durante las prácticas de **Análisis de Datos en Oasis Infobyte**.

## 🎯 Objetivo
Transformar de forma sistemática un conjunto de datos con problemas de calidad en uno **limpio y listo para el análisis**, documentando y justificando cada decisión.

## 📁 Dataset
`train.csv`: **891 pasajeros del Titanic** con 12 columnas. Fuente: competencia [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic/data) de Kaggle.

| Columna | Descripción |
|---|---|
| PassengerId | Identificador del pasajero |
| Survived | Supervivencia (0 = No, 1 = Sí) |
| Pclass | Clase del boleto (1, 2 o 3) |
| Name | Nombre del pasajero |
| Sex | Sexo |
| Age | Edad en años |
| SibSp | Hermanos o cónyuges a bordo |
| Parch | Padres o hijos a bordo |
| Ticket | Número de boleto |
| Fare | Tarifa pagada |
| Cabin | Número de cabina |
| Embarked | Puerto de embarque |

El resultado, `titanic_limpio.csv`, añade dos columnas: **Tiene_Cabina** (1 = cabina registrada, 0 = no registrada) y **Fare_Acotada** (tarifa con un máximo de 65.63).

## 🔍 Contenido del proyecto
1. Informe de calidad: nulos, duplicados, tipos de datos y rangos de valores
2. Manejo de datos faltantes, con la estrategia de cada columna justificada
3. Eliminación de duplicados, estandarización de formatos y valores atípicos
4. Corrección de tipos de datos, comparación de antes y después, y exportación

## 📊 Resultados: antes y después

| Medida | Antes | Después |
|---|---|---|
| Filas | 891 | 891 |
| Columnas | 12 | 14 |
| Valores nulos | 866 | **0** |
| Filas duplicadas | 0 | 0 |
| Columnas con el tipo correcto | 7 de 12 (58.3%) | **14 de 14 (100%)** |

## 🛠️ Decisiones principales

**Los nulos se concentran en tres columnas.** Eliminar todas las filas con algún nulo habría dejado solo 183 de los 891 pasajeros, así que cada columna se trató por separado.

![Valores nulos por columna](imagenes/01_valores_nulos.png)

| Columna | Nulos | Estrategia |
|---|---|---|
| Cabin | 687 (77.1%) | Categoría "Desconocida" y columna Tiene_Cabina |
| Age | 177 (19.9%) | Mediana por clase y sexo |
| Embarked | 2 (0.2%) | Moda (Southampton) |

**La edad se imputó con el método de menor error.** Se ocultaron edades conocidas y se comparó cada estrategia: la mediana por clase y sexo falló 10.4 años en promedio, frente a 11.4 de la mediana general y de la media, y 15.9 del relleno hacia adelante.

![Edad antes y después de la imputación](imagenes/04_edad_antes_despues.png)

**Las tarifas atípicas se conservaron.** De las 116 detectadas con el método IQR, 104 son de primera clase y 107 corresponden a boletos compartidos, por lo que parecen reales. Se añadió una versión acotada para los análisis sensibles a valores extremos.

![Tarifa original y tarifa acotada](imagenes/05_tarifa_acotada.png)

**Formatos unificados.** Los prefijos de los boletos pasaron de 44 a 29 variantes, y se estandarizaron el sexo, los nombres y los puertos de embarque.

## ⚠️ Limitaciones
- 177 edades son estimadas, con un error medio de unos 10 años: sirven para analizar grupos, no personas concretas.
- La cabina se desconoce en el 77.1% de los pasajeros.
- 15 tarifas iguales a 0 se conservaron porque no se puede saber si son boletos gratuitos o datos ausentes.
- Un CSV no guarda los tipos de datos: hay que volver a aplicarlos al leer `titanic_limpio.csv`.

## ▶️ Cómo ejecutar el proyecto
```bash
git clone https://github.com/abraham232425/Proyectos-Oasis-Infobyte.git
cd Proyectos-Oasis-Infobyte/Proyecto_Limpieza_Datos_Titanic
pip install -r requirements.txt
jupyter notebook Proyecto_Limpieza_Datos_Titanic.ipynb
```

## 📂 Estructura
```
Proyecto_Limpieza_Datos_Titanic/
├── Proyecto_Limpieza_Datos_Titanic.ipynb   # Notebook con toda la limpieza
├── train.csv                               # Dataset original
├── titanic_limpio.csv                      # Dataset limpio
├── requirements.txt                        # Librerías necesarias
├── imagenes/                               # Gráficas exportadas del notebook
└── README.md
```

---
👤 **Abraham Gómez** · [GitHub](https://github.com/abraham232425) · [LinkedIn](https://www.linkedin.com/in/abraham-gomez-rangel)
