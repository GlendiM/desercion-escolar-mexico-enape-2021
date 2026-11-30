# Deserción Escolar en México (ENAPE 2021) — Análisis Exploratorio y Limpieza de Datos

[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GlendiM/desercion-escolar-mexico-enape-2021/blob/main/proyecto_desercion_escolar.ipynb)

Proyecto de Ciencia de Datos enfocado en la **primera fase de procesamiento, exploración y limpieza de datos** con Python y Pandas, tomando como caso de estudio la **deserción escolar en México** entre los ciclos escolares **2020–2021** y **2021–2022**.

---

## Descripción del Proyecto

La deserción escolar ocurre cuando niñas, niños o jóvenes interrumpen sus estudios antes de concluir un ciclo o dejan de reinscribirse al ciclo siguiente sin haberse graduado. Este proyecto analiza los datos de la **Encuesta Nacional sobre el Acceso y Permanencia en la Educación (ENAPE 2021)** levantada por el **INEGI**, abarcando las **32 entidades federativas** de México.

El cuaderno está redactado paso a paso en **lenguaje sencillo** (explicando cada bloque antes y después de ejecutarse) y organizado en **8 fases**:

1. Introducción
2. Objetivos
3. Hipótesis y preguntas de investigación
4. Exploración de datos
5. Hallazgos de la exploración de datos
6. Limpieza y preparación de datos
7. Justificación de decisiones
8. Conclusión (hasta ahora) y recomendaciones

---

## Pregunta de Investigación e Hipótesis

- **Pregunta principal:** *¿Cuáles son los principales motivos por los que los estudiantes de 3 a 29 años en México abandonaron sus estudios entre los ciclos 2020–2021 y 2021–2022, y cómo se relaciona este abandono con las condiciones tecnológicas y económicas de su hogar?*
- **Hipótesis:** *Los estudiantes que viven en hogares sin internet fijo y con limitaciones económicas presentan una mayor proporción de abandono escolar o falta de reinscripción, siendo los factores económicos y la pandemia de COVID-19 los motivos principales.*

---

## Principales Hallazgos

Tras limpiar los **32,343 registros originales** (eliminando 99 duplicados exactos, excluyendo 2,037 bebés de 0 a 2 años fuera de edad escolar, corrigiendo códigos ocultos `0`, `9`, `98` y `99`, y separando a los 521 estudiantes que ya se habían graduado), se analizaron **30,207 personas de 3 a 29 años** y **20,020 estudiantes inscritos en 2020–2021**:

- **Tasa general de abandono en la muestra:** **6.73%** (`1,347` estudiantes no terminaron el ciclo 2020–2021 o no se reinscribieron en 2021–2022 sin haberse graduado).
- **Principales causas de no reinscripción (sin graduados):** falta de dinero o recursos (**25.8%**), falta de interés (**18.3%**), pandemia de COVID-19 (**15.5%**) y necesidad de trabajar (**8.7%**). Sumados, los motivos económicos directos explican **34.5%** de los casos.
- **Brecha de internet fijo en el hogar:** en hogares **sin internet fijo** la tasa de abandono sube a **9.64%** (promedio de `1.13` dispositivos), frente a **5.72%** en hogares **con internet fijo** (`2.20` dispositivos). Además, **73.81%** de quienes carecen de internet fijo reportan falta de recursos económicos.
- **Nivel educativo más vulnerable:** **Bachillerato general (18.97%)** y **Bachillerato tecnológico (16.49%)**, frente a **Primaria (1.89%)** y **Preescolar (1.69%)**.
- **Impacto de limpiar códigos ocultos:** al corregir los valores `0`, `98` y `99` en horas semanales de tarea, el promedio real pasó de **2.98** a **7.39 horas/semana**.

---

## Estructura del Repositorio

| Archivo | Descripción |
| :--- | :--- |
| `proyecto_desercion_escolar.ipynb` | Cuaderno principal de Google Colab con las 8 fases, código comentado, tablas resumen y 2 gráficas simples. |
| `deserción_escolar.zip` | Conjunto de datos original (`df03_Dataset_ENAPE.csv` y los 5 catálogos de Excel). |
| `enape_2021_limpio.csv` | Base de datos limpia resultante (**30,207 filas × 27 columnas** en `snake_case` y español). |
| `borrador_reporte_y_presentacion.md` | Texto base para el reporte escrito (Word/PDF) y guion de presentación de 5 minutos. |
| `README.md` | Documentación general del proyecto. |

---

## Cómo Ejecutar el Cuaderno (Sin Google Drive)

1. Haz clic en el botón **Abrir en Google Colab** al inicio de este README (o abre `proyecto_desercion_escolar.ipynb` desde Google Colab → pestaña *GitHub*).
2. En el menú superior selecciona **Entorno de ejecución → Ejecutar todas**.
3. El cuaderno descargará y descomprimirá automáticamente los datos desde este repositorio sin necesidad de conectar Google Drive ni subir archivos manualmente.

---

## Herramientas Utilizadas

- **Python 3** (Google Colab)
- **Pandas** y **NumPy** para exploración, limpieza y transformación de datos
- **Matplotlib** para visualización básica de resultados
- **OpenPyXL** para lectura de catálogos en Excel

---

## Fuente de Datos y Créditos

- **Fuente oficial:** Instituto Nacional de Estadística y Geografía (**INEGI**) — *Encuesta Nacional sobre el Acceso y Permanencia en la Educación (ENAPE 2021)* ([www.kaggle.com](https://www.kaggle.com/datasets/renecardoso/national-survey-on-school-dropout)).
- **Adaptación del dataset:** René Cardoso (versión procesada de la ENAPE 2021).

> Este análisis tiene fines académicos y exploratorios; para cifras oficiales y metodología completa, consulta directamente el portal del INEGI.
