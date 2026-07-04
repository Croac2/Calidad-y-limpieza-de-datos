# Limpieza de Datos - Tech Coffee Shop - GRUPO 4
 
Proyecto de limpieza y preprocesamiento de datos utilizando el dataset **Cafe Sales (Dirty Data for Cleaning Training)** de Kaggle.
 
## Descripción
 
Este notebook realiza un proceso completo de limpieza, imputación, transformación y validación de datos de ventas de una cafetería, que originalmente contiene valores nulos, inconsistencias y errores de formato.
 
## Dataset
 
- **Fuente:** [Kaggle - ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)
- **Archivo:** `dirty_cafe_sales.csv`
## Tecnologías y librerías
 
- `pandas`, `numpy`
- `missingno` (visualización de valores faltantes)
- `ydata-profiling` (reporte automático de calidad de datos)
- `scikit-learn` (imputación y escalado: `SimpleImputer`, `MinMaxScaler`, `RobustScaler`, `MaxAbsScaler`, `PowerTransformer`, `Normalizer`)
- `pandera` (validación de esquema de datos)
- `matplotlib`, `seaborn` (visualización)
## Proceso realizado
 
1. **Exploración inicial:** inspección de tipos de datos, estadísticas descriptivas y visualización de valores faltantes con `missingno` y `ydata-profiling`.
2. **Limpieza de columnas numéricas:** conversión de `Quantity`, `Price Per Unit` y `Total Spent` a tipo numérico, imputando valores nulos con la mediana.
3. **Limpieza de fechas:** conversión de `Transaction Date` a `datetime`, imputando valores nulos con la moda.
4. **Limpieza de categóricas:** reemplazo de valores `UNKNOWN` y `ERROR` por nulos en `Item`, `Payment Method` y `Location`, imputados con la moda.
5. **Normalización y escalado:** aplicación de `MinMaxScaler`, `RobustScaler`, `MaxAbsScaler`, transformación Box-Cox y normalización L2.
6. **Validación del esquema:** verificación final de la calidad de los datos con `pandera`.
7. **Visualización:** boxplots para detección de valores atípicos y gráfico de barras de ingresos por producto.
## Cómo ejecutar
 
1. Descargar el dataset desde Kaggle (o usar `kagglehub` como se muestra en el notebook).
2. Instalar las dependencias:
```bash
   pip install pandas numpy missingno ydata-profiling scikit-learn pandera matplotlib seaborn kagglehub
```
3. Ejecutar el notebook `.ipynb` en Jupyter o Google Colab.
## Estructura del repositorio
 
```
├── dirty_cafe_sales.csv     # Dataset original
├── notebook.ipynb           # Notebook con el proceso de limpieza
└── README.md
```
 
## Autores
- Roberto Cobeña Cornejo
- Andrea Ruiz Vélez
- Monica Bravo Sabando
- Richard Tejena Moreira
- Israel Anrango Morales

![Reporte de calidad de datos](reporte_calidad_datos.png)
 
