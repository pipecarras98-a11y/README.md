# README.md
---
# ConnectaTel Customer Behavior & Segmentation – Sprint 7

Este repositorio contiene el análisis estratégico realizado para **ConnectaTel** durante el Sprint 7. El proyecto transforma datos crudos de telecomunicaciones en un pipeline de limpieza reproducible e insights de negocio para la optimización de planes tarifarios.

El dataset analizado comprende **4,000 registros** de clientes, procesados para corregir problemas de calidad de datos, valores centinela y comportamientos extremos (outliers).

## 📂 Contenido del repositorio

- `notebooks/connectatel_analysis.ipynb`
  → Notebook principal que documenta el proceso desde la ingesta de datos hasta la generación de recomendaciones ejecutivas.

## ▶ Cómo abrir el notebook en Github

Haz clic en el siguiente botón para ejecutar el entorno de análisis:

[![Open In GitHub]([https://colab.research.google.com/assets/colab-badge.svg)](URL_DEL_NOTEBOOK_EN_GITHUB](https://github.com/pipecarras98-a11y/sprint7-final-project.git))

## 🧠 Objetivo del análisis

- **Saneamiento de Datos**: Identificación y corrección de valores centinela en edad (`-999`), normalización de ciudades erróneas (aprox. **14.1%** de la columna `city`) y filtrado de registros con fechas futuras.
- **Análisis Estadístico**: Evaluación de métricas de consumo con una media de **23.31 minutos** y **4.47 llamadas** por usuario.
- **Tratamiento de Outliers**: Aplicación del método IQR para gestionar consumos extremos de hasta **155.69 minutos**, decidiendo mantenerlos por su alto valor estratégico.

## 📊 Segmentación y Comportamiento Identificado

### 🔍 Segmentos por Nivel de Uso
A través de lógica condicional, se categorizó la base en tres perfiles:
- **Bajo uso**: Usuarios con < 5 llamadas y < 5 mensajes.
- **Uso medio**: El núcleo de la base (~2,900 usuarios) con consumo equilibrado.
- **Alto uso**: Usuarios con consumos superiores a 10 llamadas o 10 mensajes, donde se concentran los outliers de facturación.

### 🔍 Perfil Demográfico
- El segmento **"Adulto"** es el predominante con más de **2,000 usuarios**.
- La mediana de edad de la base de ConnectaTel es de **48 años**.

## ➡️ Conclusiones del Análisis

El análisis revela un **desajuste comercial crítico**: el **64.88%** de los clientes están en el **Plan Básico**, sin embargo, muchos de estos usuarios presentan comportamientos de consumo que superan el límite superior de **61.86 minutos**, alcanzando niveles de "Alto Uso". 

Esto sugiere que ConnectaTel tiene una fuga de ingresos por usuarios que deberían estar en el plan Premium pero permanecen en el Básico debido a la falta de incentivos de migración.

## 💡 Recomendaciones
1.  **Migración de Valor**: Ejecutar campañas de *up-selling* dirigidas al grupo de "Alto Uso" en el plan Básico.
2.  **Rediseño de Plan Premium**: Diferenciar el plan Premium más allá del volumen de minutos, dado que la mediana de consumo es similar entre ambos planes.

---
**Analista:** [Andrés Felipe Carrasco]
**Tecnologías:** Python, Pandas, NumPy, Seaborn, Matplotlib.
