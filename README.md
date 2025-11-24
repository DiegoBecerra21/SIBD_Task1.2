# Análisis de Datos - NYCitiBikes

## Descripción del Proyecto
Este proyecto realiza un análisis de los datos de viajes del sistema de bicicletas de Nueva York. El análisis incluye exploración de datos, estadísticas, análisis temporal, demográfico y geográfico.

## Objetivos
- Explorar y limpiar el dataset "ny_citibikes_raw.xlsx"
- Analizar patrones de uso por tiempo, demografía y ubicación
- Identificar factores que influyen en la duración de los viajes
- Proporcionar visualizaciones claras de los hallazgos principales

## Estructura del Análisis

### 1. Exploración del Dataset
- Dimensiones y tipos de datos
- Valores nulos y duplicados
- Período temporal cubierto

### 2. Estadísticas Básicas
- Duración promedio, mínima y máxima de viajes
- Estaciones más populares
- Distribución de duraciones

### 3. Usuarios y Demografía
- Tipos de usuario (Suscriptores vs. Ocasionales)
- Distribución por grupos de edad
- Bicicletas únicas utilizadas

### 4. Análisis Temporal
- Patrones por hora del día
- Distribución por días de la semana
- Variación por meses y temporadas

### 5. Análisis Geográfico
- Pares de estaciones más frecuentes
- Estaciones especializadas (solo inicio o solo fin)

### 6. Factores Ambientales
- Relación entre temperatura y duración de viajes
- Variación por temporadas

## Tecnologías Utilizadas
- **Python 3.x**
- **Pandas** - Manipulación y análisis de datos
- **NumPy** - Cálculos numéricos
- **Matplotlib** - Visualizaciones

## Requisitos
- Tener el archivo "ny_citibikes_raw.xslx" en la misma carpeta que "NYC_bikes_Notebook.ipynb"
```bash
pip install pandas numpy matplotlib openpyxl
