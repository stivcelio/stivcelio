<h1 align="center">Stiv Celio Inocente</h1>

<p align="center">
  <b>Data Analytics</b> · SQL · Python · Power BI · Databricks<br>
  Ingeniería de Sistemas, Universidad Tecnológica del Perú · Lima<br>
  <i>En búsqueda de prácticas en análisis e ingeniería de datos</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/stiv-celio-inocente-34a220249/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:stivcelio10@gmail.com">
    <img src="https://img.shields.io/badge/stivcelio10@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Correo" />
  </a>
</p>

---

## Proyectos

### Riesgo y precio en préstamos personales

**Pregunta:** ¿la tasa de interés de una plataforma de préstamos va acorde al
riesgo de cada tipo de cliente?

**Resultado:** analizando 38.577 préstamos reales, encontré que los destinados a
financiar un negocio propio incumplen un **27 %** frente al 14 % del resto, y
pagan prácticamente la misma tasa. Ese grupo devolvió un **0,48 %** sobre 22,5
millones colocados, frente al 10,59 % del resto.

**Lo que comprobé antes de concluir:** la primera hipótesis era que esos
préstamos ya recibían peores calificaciones de riesgo. Lo revisé calificación por
calificación y el patrón se repetía en las **siete**, con tasas casi idénticas.
Eso apunta a que el destino del préstamo aporta información que el modelo de
scoring no está usando.

**Para qué sirve:** da el orden de magnitud del ajuste de precio que necesitaría
ese segmento, unos 10 puntos, que es la diferencia de pérdida sobre el capital
colocado.

→ [portafolio-analisis-datos](https://github.com/stivcelio/portafolio-analisis-datos) · *SQL · Python · pandas*

### Carga diaria de datos que cambian

**Pregunta:** ¿cómo cargar cada día un archivo que crece, sin duplicar filas y
sin perder las correcciones que hace el origen?

**Resultado:** un pipeline incremental que se puede ejecutar las veces que sea
sin alterar el resultado, y que registra qué pasó en cada ejecución.

**Lo que aprendí por el camino:** al medir los 10.047 días de la serie vi que la
mayor variación diaria fue una caída del **47,47 %** en abril de 2020. No era un
dato corrupto, era el desplome real del petróleo en la pandemia. Un umbral del
tipo "más de 15 % es error" habría descartado el dato más relevante de la serie.

**Para qué sirve:** las validaciones quedaron en dos niveles. Bloquean solo lo
imposible, como un precio negativo, y avisan cuando algo es raro pero puede ser
real, dejando la decisión en manos del analista.

→ [py_data_analytics](https://github.com/stivcelio/py_data_analytics) · *Python · SQL · DuckDB · pytest*

---

## Herramientas

**Trabajo con esto**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-025E8C?style=flat-square&logo=amazondynamodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Aprendiendo ahora**

![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

## Sobre mí

Estudio Ingeniería de Sistemas en la UTP y trabajo como asesor de ventas en
eCommerce, donde atiendo clientes y resuelvo incidencias de posventa. Ese
contacto diario con los pedidos y los reclamos es lo que me llevó a interesarme
por los datos.

Cada proyecto que publico incluye cómo reproducirlo, las decisiones que tomé y
qué no se puede concluir con esos datos.
