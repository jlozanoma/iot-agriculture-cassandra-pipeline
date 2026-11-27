# Análisis Exploratorio y Pipeline de Datos IoT Agrícolas

Pipeline de ingeniería de datos, análisis exploratorio (EDA) y optimización de almacenamiento aplicado a series temporales provenientes de sensores IoT en agricultura inteligente. El proyecto abarca desde la limpieza y modelado de datos hasta la ingesta por lotes en una base de datos NoSQL distribuida en la nube (**Apache Cassandra / AstraDB**) y la conversión a formato columnar **Apache Parquet**.

---

## Descripción del Conjunto de Datos

El conjunto de datos corresponde a una serie temporal de monitoreo agrícola continuo:

* **Volumen:** 37.920 registros y 13 variables.
* **Cobertura temporal:** 124 días continuos con una frecuencia aproximada de 5 minutos por lectura.
* **Variables ambientales y de suelo:** Temperatura, humedad, nivel de agua y concentración de nutrientes (NPK).
* **Variables operativas:** Estados de actuadores automatizados de riego y ventilación.

---

## Flujo de Trabajo (Pipeline)

1. **Ingesta y Limpieza de Datos:** Carga del dataset original, tratamiento de valores nulos, estandarización de tipos de datos y tipificación de marcas temporales (*timestamps*).
2. **Análisis Exploratorio (EDA):** Evaluación de distribuciones, cuartiles, detección de valores atípicos y análisis de correlación entre variables ambientales y la activación de actuadores.
3. **Almacenamiento en la Nube (NoSQL):** Diseño del esquema de tabla en **Apache Cassandra (AstraDB)**, configuración de conexión segura e ingesta automatizada mediante lotes (*batches* de 256 filas) con validación posterior de integridad mediante consultas.
4. **Optimización Columnar:** Exportación del dataset depurado a formato **Apache Parquet** con compresión **Snappy** vía `PyArrow`, comparando rendimiento de disco y consumo de memoria RAM en Pandas.

---

## Resultados Clave y Optimización

La migración de formato tabular plano (CSV) a formato columnar comprimido (Parquet + Snappy) generó mejoras significativas en eficiencia de almacenamiento y memoria:

| Métrica | CSV (Original) | Apache Parquet (Snappy) | Mejora |
| :--- | :---: | :---: | :---: |
| **Tamaño en disco** | 2,36 MB | 0,44 MB | **-81,4%** |
| **Consumo en memoria (Pandas)** | 6,22 MB | 3,76 MB | **-39,5%** |

* **Ingesta NoSQL verificada:** Carga exitosa y validada de los 37.920 registros en AstraDB mediante procesamiento por lotes de 256 filas para optimizar el rendimiento de escritura.
* **Insights del EDA:** Identificación de patrones de comportamiento, rangos intercuartílicos y relaciones clave entre variables climáticas, nutrientes y la respuesta de los sistemas de riego y ventilación.

---

## Visualizaciones

> *(Reemplaza los nombres de archivo con las capturas de tus gráficos guardadas en la carpeta `images/`)*

* **Matriz de Correlación:** `![Matriz de Correlación](images/correlacion.png)`
* **Distribuciones y Boxplots:** `![Boxplots de Variables IoT](images/boxplots.png)`
* **Histogramas por Intervalos:** `![Histogramas](images/histogramas.png)`

---

## Tecnologías Utilizadas

* **Lenguaje:** Python
* **Manipulación y Análisis:** Pandas, NumPy
* **Visualización:** Matplotlib, Seaborn
* **Base de Datos NoSQL:** Apache Cassandra (DataStax AstraDB)
* **Almacenamiento Columnar:** PyArrow, Apache Parquet (compresión Snappy)
* **Entorno:** Jupyter Notebook / Google Colab

---

## Estructura del Repositorio

```text
iot-agriculture-cassandra-pipeline/
├── data/
│   └── sample_iot_data.csv        # Muestra del dataset o enlace a la fuente original
├── notebooks/
│   └── pipeline_iot_cassandra.ipynb
├── images/
│   ├── correlacion.png
│   ├── boxplots.png
│   └── histogramas.png
├── requirements.txt
└── README.md
