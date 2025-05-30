**Análisis Entregas Ventas**

**1. Introducción**

Este proyecto tiene como finalidad aplicar técnicas de análisis de datos utilizando la plataforma **JupyterLab**, procesando información de ventas y entregas de productos tecnológicos. El análisis se realiza integrando dos fuentes distintas: un archivo CSV con los datos de ventas y una base de datos SQLite con los datos de entregas. El objetivo es evaluar el cumplimiento logístico, el desempeño comercial y encontrar patrones de comportamiento relevantes.

**2. Marco teórico de las tecnologías y librerías utilizadas**

- **JupyterLab**: entorno interactivo de notebooks ideal para ciencia de datos.
- **Pandas**: librería para manipulación y análisis de datos estructurados.
- **SQLite3**: motor de base de datos ligera y embebida, usado para consultar datos desde archivos `.db`.
- **Matplotlib**: herramienta de visualización para gráficos estáticos.
- **Bokeh**: librería interactiva para gráficos modernos, útiles en análisis exploratorios.
- **PyGWalker**: interfaz gráfica que permite analizar datasets de forma visual como si fuera una herramienta tipo Tableau.

**3. Descripción del dataset usado**

Para el desarrollo del presente proyecto, se generaron dos datasets sintéticos con el fin de simular información realista relacionada con la comercialización y distribución de productos tecnológicos.

**Dataset 1: `ventas_tecnologia_10000.csv`**
Se creó un dataset denominado ventas_tecnologia_10000.csv con 10,000 registros de ventas simuladas.Columnas:
- `producto`, `fecha_venta`, `cantidad`, `precio_unitario`, `canal_venta`, `cliente_id`, `ciudad`
Los datos se almacenaron en un archivo CSV utilizando la librería pandas para su posterior análisis.

<img width="1021" alt="Captura de pantalla 2025-05-29 a la(s) 8 02 50 p  m" src="https://github.com/user-attachments/assets/9beadb84-c7a2-4bcf-b13a-3c92fd94dd9c" />

**Dataset 2: `entregas_tecnologia_10000.db` (tabla: `entregas`)**
Se creó un segundo dataset, almacenado en una base de datos SQLite con el nombre entregas_tecnologia_10000.db, que simula 10,000 registros de entregas de productos. Este dataset 
Contiene registros de entregas. Columnas:
- `producto`, `fecha_entrega`, `cantidad_entregada`, `bodega_origen`, `ciudad_entrega`, `tipo_transporte`

<img width="1010" alt="Captura de pantalla 2025-05-29 a la(s) 8 05 11 p  m" src="https://github.com/user-attachments/assets/d6dca6f3-184b-487b-ac2f-12539501d88e" />

Ambos datasets fueron fusionados utilizando las columnas `producto` y `ciudad`.

**4. Descripción de los pasos realizados en el proyecto**

1. **Carga de datos** desde CSV y SQLite con `pandas.read_csv()` y `pandas.read_sql_query()`.

<img width="1010" alt="Captura de pantalla 2025-05-29 a la(s) 7 52 47 p  m" src="https://github.com/user-attachments/assets/a4622e39-a298-4654-8bac-53fea8d433e0" />

2. **Fusión de datasets** usando `pd.merge()` por `producto` y `ciudad`.

<img width="1037" alt="Captura de pantalla 2025-05-29 a la(s) 8 07 26 p  m" src="https://github.com/user-attachments/assets/e3603cb7-c5f0-40e5-b90c-e83aed58e84c" />

3. **Creación de columnas nuevas**:
   - `ingreso`: calculado como `cantidad * precio_unitario`.
   - `diferencia_cantidades`: diferencia entre cantidad vendida y entregada.

<img width="1037" alt="Captura de pantalla 2025-05-29 a la(s) 8 08 27 p  m" src="https://github.com/user-attachments/assets/57c25af2-0869-49ed-927a-9916cceeb140" />

4. **Agrupaciones**:
   - Por ciudad: para analizar ingresos y cumplimiento.
   - Por producto: para detectar diferencias entre lo vendido y entregado.
   - Por tipo de transporte: para visualizar modos de distribución.

5. **Exportación dataset final**:
Una vez realizada la combinación de los datasets de ventas y entregas, y tras la creación de nuevas columnas, se generó un dataset final. 
El `merged_df` fue exportado como archivo CSV

<img width="708" alt="Captura de pantalla 2025-05-29 a la(s) 8 18 51 p  m" src="https://github.com/user-attachments/assets/794a2922-6de2-441b-abff-d69a1803db0b" />

**4.1 Visualizaciones generadas**

- **Matplotlib**:
  - **Comparación entre cantidad vendida y entregada**

<img width="1029" alt="Captura de pantalla 2025-05-29 a la(s) 8 11 09 p  m" src="https://github.com/user-attachments/assets/9efc12ef-e8c1-4202-8031-11e9a1c005f7" />

Esta gráfica indica la diferencia entre las unidades de productos vendidos y las unidades entregadas, permite identificar por producto si se entregaron menos o más o la misma cantidad que la vendida.

  - **Diferencia total de entregas por producto**

<img width="1043" alt="Captura de pantalla 2025-05-29 a la(s) 8 11 50 p  m" src="https://github.com/user-attachments/assets/6c7e642d-9043-4cc0-a040-c2e6220568c1" />

Este gráfico compara para cada ciudad la cantidad total de productos vendidos con la cantidad entregada. 

- **Bokeh**:
  - **Ingresos totales por ciudad (barras verticales)**

<img width="660" alt="Captura de pantalla 2025-05-29 a la(s) 8 12 47 p  m" src="https://github.com/user-attachments/assets/902310a4-2fd1-4a58-bdf8-697bf96b7b22" />

Este gráfico nos indica los ingresos totales generados en cada ciudad, representando visualmente el ingreso que se optuvo por ciudad, permitiendo identificar qué ciudades generan mayor o menor ingresos.

  - **Ingreso total por producto (barras horizontales)**

<img width="871" alt="Captura de pantalla 2025-05-29 a la(s) 8 13 02 p  m" src="https://github.com/user-attachments/assets/8b2de5a6-3ba9-4d9c-95d1-7630007bd2fb" />

Este gráfico nos indica los productos ordenados de mayor a menor según el ingreso total generado po cada uno, permitiendo indentificar cúales productos han sido más rentables.

  - **Distribución de entregas por tipo de transporte (gráfico donut)**

<img width="653" alt="Captura de pantalla 2025-05-29 a la(s) 8 13 58 p  m" src="https://github.com/user-attachments/assets/0b4ef4e7-4a5f-40e3-b778-633b997fdf18" />

Este gráfico nos indica la entregas realizadas según el tipo de transporte aéreo o terrestre, cada segmento representa un medio de transporte.

- **PyGWalker**:

<img width="990" alt="Captura de pantalla 2025-05-29 a la(s) 8 15 01 p  m" src="https://github.com/user-attachments/assets/5409c998-eea7-4c34-8070-8ddac23420b1" />

  - Dashboard interactivo habilitado para exploración de datos sin código.

**5. Conclusiones**

- Se detectaron diferencias importantes entre lo vendido y lo entregado en ciertos productos.
- La ciudad con mayores ingresos fue claramente identificada gracias a los gráficos de Bokeh.
- La visualización de tipo de transporte permitió conocer las rutas logísticas más frecuentes.
- Las herramientas utilizadas permitieron automatizar el análisis y facilitar la visualización de hallazgos clave.

**6. Bibliografía**

- Python Software Foundation – https://www.python.org  
- Pandas Documentation – https://pandas.pydata.org  
- Matplotlib – https://matplotlib.org  
- Bokeh – https://docs.bokeh.org  
- PyGWalker – https://docs.kanaries.net/pygwalker  
- SQLite – https://sqlite.org