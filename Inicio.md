Análisis Entregas Ventas

**## 1. Introducción**

Este proyecto tiene como finalidad aplicar técnicas de análisis de datos utilizando la plataforma **JupyterLab**, procesando información de ventas y entregas de productos tecnológicos. El análisis se realiza integrando dos fuentes distintas: un archivo CSV con los datos de ventas y una base de datos SQLite con los datos de entregas. El objetivo es evaluar el cumplimiento logístico, el desempeño comercial y encontrar patrones de comportamiento relevantes.

**## 2. Marco teórico de las tecnologías y librerías utilizadas**

- **JupyterLab**: entorno interactivo de notebooks ideal para ciencia de datos.
- **Pandas**: librería para manipulación y análisis de datos estructurados.
- **SQLite3**: motor de base de datos ligera y embebida, usado para consultar datos desde archivos `.db`.
- **Matplotlib**: herramienta de visualización para gráficos estáticos.
- **Bokeh**: librería interactiva para gráficos modernos, útiles en análisis exploratorios.
- **PyGWalker**: interfaz gráfica que permite analizar datasets de forma visual como si fuera una herramienta tipo Tableau.

**## 3. Descripción del dataset usado**

**### Dataset 1: `ventas_tecnologia_10000.csv`**
Contiene 10,000 registros de ventas. Columnas:
- `producto`, `fecha_venta`, `cantidad`, `precio_unitario`, `canal_venta`, `cliente_id`, `ciudad`.
Este dataset contiene 10,000 registros de ventas de productos tecnológicos, con atributos como producto, fecha de venta, cantidad, precio unitario, canal de ventas , identificación del cliente, simulando una fuente de datos de un sistema de ventas de una empresa.

**### Dataset 2: `entregas_tecnologia_10000.db` (tabla: `entregas`)**
Contiene registros de entregas. Columnas:
- `producto`, `fecha_entrega`, `cantidad_entregada`, `bodega_origen`, `ciudad_entrega`, `tipo_transporte`.
Este dataset contiene 10,000 registros de entregas de productos tecnológicos,con atributos como producto, fecha de entrega, cantidad entregada, ciudad de entrega y tipo de transporte, representando datos relacionados con la distribución de los productos.

Ambos datasets fueron fusionados utilizando las columnas `producto` y `ciudad`.

**## 4. Descripción de los pasos realizados en el proyecto**

1. **Carga de datos** desde CSV y SQLite con `pandas.read_csv()` y `pandas.read_sql_query()`.
2. **Fusión de datasets** usando `pd.merge()` por `producto` y `ciudad`.
3. **Creación de columnas nuevas**:
   - `ingreso`: calculado como `cantidad * precio_unitario`.
   - `diferencia_cantidades`: diferencia entre cantidad vendida y entregada.
4. **Agrupaciones**:
   - Por ciudad: para analizar ingresos y cumplimiento.
   - Por producto: para detectar diferencias entre lo vendido y entregado.
   - Por tipo de transporte: para visualizar modos de distribución.

**### 4.1 Visualizaciones generadas**

**- **Matplotlib**:**
  - **Comparación entre cantidad vendida y entregada**
Esta gráfica indica la diferencia entre las unidades de productos vendidos y las unidades entregadas, permite indentificar por producto si se entregaron menos o más o la misma cantidad que la vendida.
  - **Diferencia total de entregas por producto**
Este gráfico compara para cada ciudad la cantidad total de productos vendidos con la cantidad entregada. 

**- **Bokeh**:**
  - **Ingresos totales por ciudad (barras verticales)**
Este gráfico nos indica los ingresos totales generados en cada ciudad, representando visualmente el ingreso que se optuvo por ciudad, permitiendo indetificar que ciudades generan mayor o menor ingresos.
  - **Ingreso total por producto (barras horizontales)**
Este gráfico nos indica los productos ordenados de mayor a menor según el ingreso total generado po cada uno, permitiendo indentificar cúales productos han sido más rentables.
  - **Distribución de entregas por tipo de transporte (gráfico donut)**
Este gráfico nos indica la entregas realizadas según el tipo de transporte aéreo o terrestre, cada segmento representa un medio de transporte.

**- **PyGWalker**:**
  - Dashboard interactivo habilitado para exploración de datos sin código.

**## 5. Conclusiones**

- Se detectaron diferencias importantes entre lo vendido y lo entregado en ciertos productos.
- La ciudad con mayores ingresos fue claramente identificada gracias a los gráficos de Bokeh.
- La visualización de tipo de transporte permitió conocer las rutas logísticas más frecuentes.
- Las herramientas utilizadas permitieron automatizar el análisis y facilitar la visualización de hallazgos clave.

**## 6. Bibliografía**

- Python Software Foundation – https://www.python.org  
- Pandas Documentation – https://pandas.pydata.org  
- Matplotlib – https://matplotlib.org  
- Bokeh – https://docs.bokeh.org  
- PyGWalker – https://docs.kanaries.net/pygwalker  
- SQLite – https://sqlite.org