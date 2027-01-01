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

## Qué hago

Analizo datos para responder una pregunta que tenga consecuencias: si el
resultado no cambia una decisión, el análisis no sirvió de nada.

Lo que busco siempre es lo mismo, porque casi siempre está ahí: **el promedio
general esconde un grupo donde se está perdiendo dinero.** Encontrarlo es
cuestión de partir la información por el lado correcto y de descartar la
explicación fácil antes de dar nada por bueno.

---

## Lo que he analizado

### Un segmento de crédito que no cubría su propio riesgo

**Pregunta:** ¿la tasa de interés que cobra una plataforma de préstamos compensa
el riesgo que asume?

**Lo que encontré:** en general sí, pero no en los préstamos pedidos para
financiar un negocio propio. Incumplen un **27 %** frente al 14 % del resto, y
pagan prácticamente la misma tasa. Ese segmento devolvió un **0,48 %** sobre 22,5
millones colocados, mientras el resto devolvía 10,59 %.

**La explicación que descarté:** lo lógico sería pensar que esos préstamos
reciben peores calificaciones y que el sistema ya los penaliza. Lo comprobé
calificación por calificación y no era así: el patrón se repite en las **siete**,
con tasas idénticas. Eso significa que el destino del dinero lleva información de
riesgo que el modelo de scoring no está usando.

**Qué decisión permite tomar:** ajustar el precio de ese segmento unos **10
puntos**, que es la diferencia real de pérdida sobre el capital colocado. No
cerrarlo: el problema no es prestar a negocios, es cobrarles como si no lo fueran.

→ [portafolio-analisis-datos](https://github.com/stivcelio/portafolio-analisis-datos) · *SQL, Python, pandas*

### Cuándo una anomalía es un error y cuándo es la realidad

**Pregunta:** ¿cómo cargo cada día un archivo que crece, sin duplicar datos ni
perder las correcciones que hace el origen?

**Lo que encontré:** que la respuesta obvia estaba mal. Medí los 10.047 días de
la serie del petróleo y la mayor variación diaria fue una caída del **47,47 %**
el 21 de abril de 2020. No era un dato corrupto: era el desplome real durante la
pandemia. Una regla del tipo "más de 15 % es imposible" habría borrado el dato
más importante de la serie.

**Qué decisión permite tomar:** separar las validaciones en dos niveles. Bloquear
solo lo imposible, como un precio negativo. Avisar, sin decidir por el analista,
cuando algo es raro pero puede ser real. Los umbrales salen de medir los datos,
no de estimarlos.

→ [py_data_analytics](https://github.com/stivcelio/py_data_analytics) · *Python, SQL, DuckDB, pytest*

---

## Cómo trabajo

- **Reproducible.** Se clona, se ejecutan dos comandos y salen las mismas cifras.
- **Con los límites escritos.** Lo que los datos no permiten afirmar va
  documentado con el mismo detalle que los hallazgos.
- **Probado.** Las pruebas verifican situaciones reales, no funciones sueltas.
  En el último proyecto encontraron un fallo que yo ya había dado por resuelto.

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

## De dónde vengo

Trabajo como asesor de ventas en eCommerce: atiendo clientes, cierro ventas y
resuelvo incidencias de posventa. De ahí viene mi forma de mirar los datos. Ver
todos los días qué producto genera reclamos y cuál no me enseñó que el dato
agregado casi nunca cuenta toda la historia.

---

<p align="center">
  <i>Cada proyecto incluye cómo reproducirlo, qué decidí por el camino y qué no se puede concluir con esos datos.</i>
</p>
