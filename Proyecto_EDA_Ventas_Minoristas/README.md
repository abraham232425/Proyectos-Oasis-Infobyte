# 🛒 Análisis Exploratorio de Datos (EDA): Ventas Minoristas

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-437861?style=for-the-badge&logo=matplotlib&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-6A7282?style=for-the-badge&logo=seaborn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

Proyecto realizado durante las prácticas de **Análisis de Datos en Oasis Infobyte**.

## 🎯 Objetivo
Entender cómo se comportan las ventas de una tienda minorista, quiénes son sus clientes y qué productos generan más ingresos, para proponer **recomendaciones de negocio basadas en datos**.

## 📁 Dataset
`retail_sales_dataset.csv`: **1,000 transacciones** (enero 2023 a enero 2024) con 9 columnas:

| Columna | Descripción |
|---|---|
| Transaction ID | Identificador de la transacción |
| Date | Fecha de la compra |
| Customer ID | Identificador del cliente |
| Gender | Género del cliente |
| Age | Edad del cliente |
| Product Category | Categoría: Beauty, Clothing o Electronics |
| Quantity | Unidades compradas |
| Price per Unit | Precio por unidad |
| Total Amount | Monto total de la compra (Quantity × Price per Unit) |

## 🔍 Contenido del análisis
1. Carga y limpieza de datos
2. Estadística descriptiva (media, mediana, moda y desviación estándar)
3. Series temporales: ventas mensuales y trimestrales
4. Análisis demográfico: grupos de edad y género
5. Análisis de productos: top 10 e ingresos por categoría
6. Mapa de calor: matriz de correlación
7. Visualización adicional: preferencias de compra por edad
8. Conclusiones y recomendaciones

## 📊 Principales hallazgos

**Ventas estables, sin crecimiento.** \$454,470 en 2023, con una tendencia casi plana (+\$145 por mes). Q2 y Q4 son los trimestres fuertes; septiembre fue el peor mes (\$23,620).

![Ingresos mensuales](imagenes/01_ingresos_mensuales.png)

**El ingreso depende del ticket alto.** Los productos de \$300 y \$500 son el 40% de las compras, pero generan el **88% de los ingresos**. El precio es la variable más relacionada con el monto de la compra (correlación de 0.85).

![Matriz de correlación](imagenes/08_matriz_correlacion.png)

**Cada edad compra distinto (hallazgo no obvio).** La edad no cambia *cuánto* se gasta, pero sí *en qué*: Belleza es el 37% del gasto de los clientes de 18-25 años y solo el 22% en los de 56-64, que destinan el 42% a Electrónica.

![Gasto por categoría según edad](imagenes/09_gasto_edad_categoria.png)

**Clientela equilibrada.** 51% mujeres y 49% hombres, con edades repartidas entre 18 y 64 años. Las tres categorías facturan casi lo mismo (Electronics 34.4%, Clothing 34.1%, Beauty 31.5%).

## 💡 Recomendaciones
1. **Campaña de reactivación para Q3**, con foco en septiembre (meta: +\$14,000 en ese mes).
2. **Proteger y hacer crecer las ventas de ticket alto** con inventario asegurado en los meses fuertes y facilidades de pago (meta: +\$50,000 anuales).
3. **Marketing segmentado por edad:** Belleza para 18-35 años, Ropa para 26-35 y Electrónica para 56-64.
4. **Programa de fidelización:** ningún cliente compró más de una vez (meta: +\$68,000 anuales).

## ⚠️ Limitaciones
- El dataset no incluye nombres de producto: el top 10 se construyó combinando categoría y precio.
- Solo hay un año de datos, por lo que la estacionalidad debe confirmarse con más años.
- Cada cliente aparece una sola vez, así que no se puede medir la recompra.

## ▶️ Cómo ejecutar el proyecto
```bash
git clone https://github.com/abraham232425/Proyectos-Oasis-Infobyte.git
cd Proyectos-Oasis-Infobyte/Proyecto_EDA_Ventas_Minoristas
pip install -r requirements.txt
jupyter notebook Proyecto_EDA_Ventas_Minoristas.ipynb
```

## 📂 Estructura
```
Proyecto_EDA_Ventas_Minoristas/
├── Proyecto_EDA_Ventas_Minoristas.ipynb   # Notebook con todo el análisis
├── retail_sales_dataset.csv               # Dataset
├── requirements.txt                       # Librerías necesarias
├── imagenes/                              # Gráficas exportadas del notebook
└── README.md
```

---
👤 **Abraham Gómez** · [GitHub](https://github.com/abraham232425) · [LinkedIn](https://www.linkedin.com/in/abraham-gomez-rangel)
